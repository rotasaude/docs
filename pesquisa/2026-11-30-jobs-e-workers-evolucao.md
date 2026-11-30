# Jobs e workers: avaliação inicial para a evolução do processamento

- **Data:** 2026-11-30
- **Situação:** levantamento. Esta nota é só análise: nenhum código foi alterado e nenhum card foi criado. O encaminhamento fica para o plano.
- **Objetivo:** servir de base para um processo de evolução em etapas: processar mais rápido e de forma mais dinâmica, e avaliar se vale migrar jobs para Go, inclusive numa máquina separada.
- **Escopo:** os 82 jobs do `apps/api` (Solid Queue), o `bin/city_workers` e as filas. Os apps de front, o wpda e o campo ficam de fora.
- **Evidências:** `evidencias/2026-11-30-inventario-jobs-workers/` (data.json, jobs.tsv, medições e scripts). A página está em <https://claude.ai/artifact/VT8FUMh8Z2tjyCSMEADQzq>.

## 1. Como roda hoje

- **Stack (ADR 0001):** Rails 8, Active Job sobre Solid Queue, fila no Postgres, sem Redis. O papel `worker` é a mesma imagem com outro `cmd`.
- **Banco por cidade (ADR 0020):** a fila mora no banco **da cidade**, porque o payload carrega telefone e conteúdo de mensagem. O `bin/city_workers` (`CityWorkers::Manager`) faz um fork de **um supervisor Solid Queue por cidade ativa**, mais o da plataforma. Ele relê o catálogo a cada 30 s e reinicia, com backoff, o supervisor que morrer.
- **Filas por SLA (ADR 0006):** a `urgent` fica isolada. Os pools são `urgent`, `realtime`+`default`, `reports`+`housekeeping` e `signatures`.
- **Threads por cidade:** 12 em dev (3+5+2+2) e 21 em produção (5+10+3+3).
- **Garantias que qualquer substituto precisa manter:**
  - consumidor exactly-once por `processed_events` (ADR 0005);
  - efeito colateral (HTTP, SMTP, SMS) em job próprio, fora do lock;
  - enqueue só depois do COMMIT (ADR 0004, no `ApplicationJob`);
  - `Platform.audit` com a lista fechada R18;
  - triggers de guarda no banco;
  - o `Current.city` nunca é atribuído solto.
- **Processos por cidade (medido em 30/11):** são 7 por cidade (supervisor, dispatcher, scheduler e 4 workers), com 125 a 175 MB de RSS cada. O container `worker-dev` usa **1,31 GiB** com 2 cidades mais a plataforma, ou seja, cerca de **1 GB por cidade**, crescendo de forma linear.

## 2. Inventário

| Recorte | Quantidade |
|---|---|
| Jobs (sem concerns e sem `ApplicationJob`) | 82 |
| Recorrentes | 41 (40 de cidade + 1 de plataforma) e mais 2 `command:` de limpeza da fila |
| Por evento de domínio | 24 |
| Disparados pelo código ou pelo maintenance | 17 |
| Execuções recorrentes por dia, **por cidade** | ≈ 7.560 |
| Execuções das 4 sondagens de 1 min (`Campaigns::DueJob`, `Ledi::DeliverJob`, `Rnds::DeliverJob`, `Regulation::RndsDeliverJob`) | 5.760 por dia por cidade (76%) |

Classificação para a migração (coluna `go_class` do TSV):

| Classe | Jobs | Código alcançado (mediana) | Tocam modelo cifrado | O que é |
|---|---|---|---|---|
| **Transporte** | 13 | ~190 linhas | 10 | Laços de entrega e envio: LEDI, RNDS (2), BNAFAR, SMS de campanha, SMTP (4), WhatsApp, PSC/signer e mapas offline. Pouca regra e muito I/O. |
| **Domínio** | 45 | ~500 linhas | 35 | Consumidores de evento e regras diárias: BPA, linhas de cuidado, vigilância, CAPS, transporte, LEDI (geração), vacinação. Transação na cidade, `processed_events`, eventos e auditoria. |
| **Varredura e purga** | 22 | ~60 linhas | 12 | Expirar, marcar falta, purgar, reconciliar, consolidar. Quase SQL puro sobre o banco da cidade. |
| **Plataforma** | 2 | ~510 linhas | 2 | `ProvisionCityJob` (migrações em subprocesso) e `ReencryptionJob`. |

O "código alcançado" conta as linhas do job e do que ele chama até dois níveis, sem modelos nem infraestrutura comum. Serve como ordem de grandeza, não como medida exata. São **126 modelos** com Active Record Encryption, com chave derivada por cidade (Plano 7).

## 3. Medições no dev (30/11/2026, 13h)

Tudo foi medido no `worker-dev` e nos bancos de Curitiba e Maringá. Os scripts estão em `scripts/` e as saídas em `medicoes/`.

### M1 (alto): o worker do dev não conclui jobs desde 29/11, 23h40 UTC

- **Zero jobs concluídos nas últimas 16 h**, nas duas cidades.
- Os workers saem sozinhos com **status 0** e o supervisor sobe outro cerca de **uma vez por minuto**. Aparece uma linha nova em `solid_queue_processes` a cada minuto, e os processos `waiting for jobs` têm de 30 s a 2 min de vida.
- Cada saída falha os jobs que o worker tinha pegado, com `SolidQueue::Processes::ProcessExitError`: 5.679 em Curitiba e 6.442 em Maringá em 3 dias, atingindo 42 e 32 classes. Na última hora foram 240 e 52.
- A fila acumula **43.064 falhas** no total e tem **300 (Curitiba) e 793 (Maringá)** jobs `ready` esperando. O mais antigo em Maringá é de 02h48 UTC.
- O supervisor está vivo e com heartbeat em dia, então não é poda por heartbeat (houve só 24 + 18 `ProcessPrunedError`).
- Consequência para esta análise: **não existe hoje linha de base de vazão no dev.** Os tempos de espera da fila (finished − scheduled, com média de 16 h em Curitiba) medem o acúmulo, não o custo dos jobs.

**Causa (diagnosticada em 30/11, 13h50):** o reload de código do Rails em dev desfaz a ligação da fila ao banco da cidade.

1. O `CityWorkers::Child#prepare` liga a fila do processo ao banco da cidade com `SolidQueue::Record.establish_connection(...)`.
2. O `SolidQueue::Record` fica em `app/models` da gem, que o Zeitwerk recarrega em dev. Ao recarregar, o corpo da classe roda de novo `connects_to(**SolidQueue.connects_to)`, ou seja `{ shards: { default: { writing: :platform } } }`, e a fila do processo volta a apontar para o **banco de plataforma**. Isso foi reproduzido com `scripts/repro2.rb`: antes do `reloader.reload!`, `current_database` = `rota_saude_city_curitiba` e o `with_lock` do registro do processo funciona; depois, é `rota_saude_platform_development` e dá `RecordNotFound`.
3. O heartbeat do worker (a cada 60 s) faz `SELECT … FOR UPDATE` do próprio registro em `solid_queue_processes`, não acha no banco de plataforma (está no log: `SolidQueue::Process Load … FOR UPDATE [["id", 23888]]`, seguido de `ROLLBACK`), zera o `process` e o Solid Queue desliga o worker (`Shutdown Worker … process_id: nil`). O supervisor sobe outro, com status 0. O job que estava com ele falha com `ProcessExitError`.
4. **O que dispara o reload:** o `FileUpdateChecker` do supervisor guarda a data dos arquivos do momento em que ele subiu. O `worker-dev` subiu em 29/11 às 23h40m05 UTC, e o merge `feat/mod-27-supplies` no checkout `apps/api` mudou 148 arquivos às 23h54m52 UTC. Cada worker novo nasce de um fork do supervisor com essa data antiga. Por isso o primeiro job que ele roda (o ActiveJob envolve a execução em `app.reloader.wrap`) vê os arquivos como alterados e recarrega. Com isso, ele morre no heartbeat seguinte, e o próximo fork repete o ciclo. O worker que não roda job (o de `signatures`) não morre.
5. A linha do tempo bate: o último job concluído foi às 23h54m53 (Curitiba) e 23h54m02 (Maringá), e a primeira `ProcessExitError` às 23h55m15.

**Alcance:** só desenvolvimento. Produção e staging têm `enable_reloading = false`. O mesmo mecanismo explica parte de M2 (o reload a cada job recarrega o código) e de M6 (o worker roda código velho até reiniciar).

**Correções possíveis (decisão da sessão dona do api):**

| Opção | O que muda | A favor | Contra |
|---|---|---|---|
| a. Worker sem reload em dev | `enable_reloading = false` quando o processo é o `bin/city_workers` (por exemplo, por variável de ambiente), mais reiniciar o `worker-dev` depois de cada merge | Igual a produção; o fork já roda código velho de qualquer jeito | Código novo só entra no worker com restart (escrever no procedimento do merge) |
| b. Religar a fila depois do reload | Um hook `ActiveSupport.on_load(:solid_queue_record)` que, num processo com `CityWorkers::Context.city_slug`, refaz o `establish_connection` da cidade | Mantém o reload | Corrige o sintoma no ponto do Solid Queue; outros estados do processo (pools e contexto) continuam expostos ao reload |
| c. Fila da cidade por configuração | Definir `SolidQueue.connects_to` com a config da cidade no fork, antes de carregar a classe | O reload reaplica a cidade | Depende de como o `connects_to` resolve uma config que não está no `database.yml`; precisa de spike |

**Mitigação imediata:** reiniciar o `worker-dev` (`docker restart worker-dev`) faz o supervisor subir com a data atual dos arquivos. Vale até o próximo merge no checkout. Aplicada em 30/11 às 16h56 UTC: em 2,5 min foram 569 jobs concluídos (288 em Curitiba, 281 em Maringá), nenhuma falha nova e os workers seguem vivos depois do heartbeat. O acúmulo está sendo drenado.

**Restart automático (instalado em 30/11, 17h08 UTC):** hooks locais `post-merge`, `post-checkout` e `post-rewrite` em `apps/api/.git/hooks/` chamam `restart-worker-dev`. Esse script roda `docker restart worker-dev` em segundo plano e grava em `apps/api/.git/worker-restart.log`. Ele ignora:

- os worktrees de `apps/api/.claude/<wt>` (quando `git-dir` ≠ `git-common-dir`);
- o checkout de arquivo isolado;
- o container parado.

Testes: um checkout da branch do dia reiniciou o container (17h08m53); rodado de dentro do worktree `mod26b` e num checkout de arquivo, nada aconteceu. Os hooks não estão no repositório. Num clone novo ou noutra máquina, é preciso instalar de novo. A correção definitiva continua sendo a do reload (opção a ou b), junto com o restart automático no próprio Manager.

**Correção aplicada (30/11): opção a.** Commit `a4814bab` (`fix: keep city queue connection across dev reloads in city workers`), com merge na `main-2026-11-30` em `7c084b2a`, sem push.

- O `bin/city_workers` marca `ENV["CITY_WORKERS_PROCESS"] = "1"` antes do boot. Em `config/environments/development.rb`, `config.enable_reloading = ENV["CITY_WORKERS_PROCESS"] != "1"`, e a linha redundante `config.cache_classes = false` saiu. O servidor web de dev segue recarregando.
- A opção b não bastaria: `CityWorkers::Context` também fica em `app/services` e é recarregável, então um reload zera o `city_slug` e o worker da cidade passa a agir como o da plataforma (`EachCityJob`, `CityScopedJob`, `PlatformQueue`). Sem reload no processo, os dois estados ficam de pé.
- O spec `spec/services/city_workers/dev_reload_spec.rb` boota o app em development num subprocesso, repete o `establish_connection` do `Child#prepare`, marca a cidade e força `reloader.reload!`. No RED, a fila voltou para `rota_saude_platform_development` e a cidade virou `nil`. No GREEN, ficam `city_probe` e `probe`. O caso de controle, sem a variável, confirma que o reload continua ligado. Os 35 exemplos de `spec/services/city_workers` passaram. O recorte saiu com exit 4 (`bin/**` e `config/environments` são transversais). O usuário cancelou a suíte completa pedida à "Testes", e ela fica para o noturno das 22h.
- Validação no dev (30/11, 20h02 UTC): depois do restart feito pelo hook do merge, a data de um arquivo de `app/` foi alterada para forçar a condição de reload. Em 3 min, foram 15 jobs concluídos em Curitiba e 15 em Maringá, sem nenhuma `ProcessExitError`, com os 9 workers vivos e o container sem restart. A checagem está em `scripts/m1_check.rb` das evidências.
- Efeito colateral: código novo só entra no worker com restart, como em staging e produção. Os hooks `post-merge`, `post-checkout` e `post-rewrite` continuam fazendo isso.

### M2: custo fixo de cerca de 3 s por execução no dev é partida, não trabalho

- A mediana de execução no log (`Performed … in N ms`, 5.746 execuções) fica entre **2,8 e 3,5 s para quase todos os jobs**, inclusive sondagens sem nada a fazer. A exceção é o `CareLines::SuggestJob`, com 51 s.
- O primeiro `CityConnection.with(city)` num processo novo leva **3,0 s** e os seguintes, **0,03 s**. O DNS e o `PG.connect` levam cerca de 0,02 s.
- O dev roda com `eager_load = false` e o worker é recriado a cada minuto (M1), então quase todo job paga a carga do código e da conexão.
- **Produção tem `eager_load = true`. O número real de produção ainda precisa ser medido.**

### M3: a maior parte da carga é sondagem

- São cerca de 7.560 execuções recorrentes por dia por cidade, e 76% vêm de 4 laços de 1 minuto que abrem a cidade mesmo sem trabalho.
- Com 50 cidades, seriam cerca de **378 mil execuções por dia**, quase todas vazias.
- O `Ledi::DeliverJob` já é disparado também pelo `Ledi::Enqueue`, ou seja, o caminho por gatilho já existe para ele.

### M4: memória e conexões crescem por cidade

- São cerca de 1 GB de RSS por cidade em dev, e produção tem mais threads.
- O `max_connections` do Postgres de dev é 100. Houve `too many clients already` em 28 e 29/11: 10 + 8 falhas, mais 3 + 3 agregadas do `EachCityJob`.
- Cada cidade nova soma 7 processos e até 21 threads de worker com conexão própria, sem contar o api.

### M5: a fila `realtime` não tem nenhum job

Um pool inteiro (5 threads em dev, 10 em produção) escuta `realtime` junto com `default`, mas nenhum job declara `queue_as :realtime`.

### M6: versões trocadas entre produtor e consumidor

- Em 28/11, às 15h00, aconteceu `ActiveJob::UnknownJobClassError` para `Regulation::RndsSyncJob` e `RndsRecomputeAllJob`: o api enfileirou uma classe que o worker antigo não tinha.
- Em 29/11, às 23h17, aconteceu `ArgumentError: wrong number of arguments` em Maringá, com 6 ocorrências.
- O contrato entre quem enfileira e quem executa hoje é implícito (nome da classe e argumentos). Com dois runtimes, esse risco cresce.

## 4. Go: o que pesa a favor e o que pesa contra

**A favor:**

- Um único processo atende N cidades, com uma goroutine por cidade e pools pequenos. A memória passa de cerca de 1 GB por cidade para algo como dezenas de MB no total, e as conexões ficam sob controle explícito.
- HTTP concorrente e barato para RNDS, LEDI, BNAFAR, PSC e SMS, que são os laços de entrega.
- Binário estático: rodar numa máquina separada é trivial.
- Gatilho por `LISTEN/NOTIFY` do Postgres é natural e acaba com a sondagem.

**Contra:**

- **Dado cifrado:** 126 modelos usam Active Record Encryption com chave derivada por cidade. O Go teria duas saídas:
  - reimplementar o envelope e a derivação, o que cria um risco de compatibilidade a cada upgrade do Rails;
  - nunca ler coluna cifrada pelo AR e receber do Ruby um payload com envelope próprio.
- **Regra de domínio:** 45 jobs de domínio somam cerca de 24 mil linhas alcançadas, com transação na cidade, `processed_events`, `DomainEvents.publish`, `Platform.audit` (R18) e RSpec. Portar isso significa manter a mesma regra em duas linguagens e testar de novo.
- **Garantias de hoje:** idempotência, enqueue depois do commit e efeito fora do lock são convenções do Ruby (concerns e `ApplicationJob`). Em Go, cada uma precisa ser refeita e provada.
- **Fila no banco da cidade (ADR 0020):** um worker Go precisaria ler a fila de N bancos ou ter uma fila própria. Ler `solid_queue_*` de fora acopla o Go ao formato interno da gem.

**Neutro:**

- **Rodar em outra máquina não depende de Go.** O papel `worker` já é um processo separado da mesma imagem (ADR 0001). Ele precisa só de acesso aos bancos (cidades e plataforma), da `master.key` e do `PROVISIONER_DATABASE_URL`. Ainda não existe `config/deploy.yml`.
- Os triggers de guarda no banco valem para qualquer linguagem, e isso ajuda.

## 5. Opções e trade-offs

| Opção | O que é | Ganho | Custo e risco |
|---|---|---|---|
| **A. Ruby afinado** | Consertar M1; medir em staging com `eager_load`; trocar as 4 sondagens de 1 min por gatilho (enqueue no commit ou `LISTEN/NOTIFY`); tirar ou usar a fila `realtime`; worker em máquina própria | Resolve M1 a M3 e M5; baixo risco; nada muda de linguagem | Não resolve memória e conexões lineares por cidade (M4) |
| **B. Ruby com worker multicidade** | Um processo Ruby atende várias cidades | Ataca M4 | O Solid Queue assume um banco por processo; exigiria fila central na plataforma, contra a razão do ADR 0020 (payload com telefone), ou um runner próprio |
| **C. Híbrido: Go só no transporte** | O Ruby decide e monta o envio numa tabela de saída da cidade (outbox); o Go lê, envia, tenta de novo e grava o resultado; o Ruby reage ao resultado | Concorrência de HTTP, memória fixa e máquina própria para os 13 jobs de transporte, que são os mais frequentes | Contrato novo de outbox por integração; decidir como o Go lê payload cifrado (J7); dois runtimes em produção |
| **D. Tudo em Go** | Reescrever os 82 jobs | Máximo de A a C | Duplica cerca de 30 mil linhas de regra clínica e LGPD; retestar tudo; risco alto. **Não recomendado** |

**Recomendação para o plano:**

1. **A primeiro.** Sem um worker saudável e sem números de produção não há linha de base, e M1 a M3 explicam a lentidão observada melhor do que a linguagem.
2. **C como piloto**, só se a medição depois de A mostrar gargalo no transporte ou no custo por cidade. O candidato é um laço só (por exemplo `Bnafar::DeliverJob` ou `Rnds::DeliverJob`), com o resultado comparado ao do Ruby.
3. **Domínio, varredura e plataforma ficam em Ruby.** A varredura pode virar SQL agendado se M3 e M4 pesarem, mas o ganho é pequeno.

## 6. Decisões em aberto (J1–J9)

| # | Pergunta | Recomendação |
|---|---|---|
| J1 | Diagnosticar M1 antes de tudo? | Resolvido em 30/11: diagnosticado e corrigido (merge `7c084b2a`, ver M1) |
| J2 | Onde medir a linha de base? | Staging com `eager_load`, 2 cidades reais e N sintéticas, medindo latência por fila, execuções por minuto e RSS e conexões por cidade. Primeira etapa no dev: 24 h a partir de 30/11 às 20h47 UTC (`evidencias/2026-11-30-linha-de-base-dev/`) |
| J3 | Sondagem ou gatilho nos 4 laços de 1 min? | Gatilho (enqueue no commit, que o `Ledi::Enqueue` já faz) e sondagem lenta só como rede de segurança |
| J4 | Até quantas cidades o modelo de 7 processos por cidade aguenta? | Definir um teto de memória e conexões por máquina e uma métrica de corte; decide se B ou C entra |
| J5 | Worker em máquina própria, quando? | Já é possível. Junto com A; avaliar PgBouncer por causa de M4 |
| J6 | Piloto Go: qual laço e qual contrato? | Um laço de transporte, com outbox versionada em `contracts/` |
| J7 | Como o Go lida com dado cifrado? | O Go nunca lê coluna cifrada pelo AR; recebe payload com envelope próprio e chave fora do `master.key` |
| J8 | Contrato entre produtor e consumidor (M6) | Nome e argumentos de job tratados como contrato; ordem de deploy (worker antes do api) escrita no runbook |
| J9 | Como dar nome humano e código aos jobs nas telas? | Catálogo único `config/job_catalog.yml` (seção 7, caminho C) |

## 7. Nomes e códigos dos jobs (proposta, 30/11)

**Problema.** Nas telas de Filas e de Saúde do dashboard e do admin, o operador vê nomes técnicos:

- **Tarefas recorrentes:** aparece a chave do `recurring.yml` (`care_lines_suggest`). O `Admin::QueuesQuery.recurring_tasks` já usa `task.description` quando existe, mas nenhuma das 40 tarefas tem descrição.
- **Falhas:** aparece a classe (`CareLines::SuggestJob`).
- **Agenda:** sai crua, em inglês (`every day at 6:45am America/Sao_Paulo`).
- **Identificador:** não há nenhum para citar um job numa conversa, num card ou num alerta.

**Caminhos.**

| Caminho | Como | A favor | Contra |
|---|---|---|---|
| A. `description:` no `recurring.yml` | Escrever o nome em cada uma das 40 tarefas recorrentes | Não muda código: a API já lê esse campo | Não cobre os 42 jobs por evento ou disparados, nem a lista de falhas. Não tem um campo próprio para o código |
| B. Declarar na classe | Cada job declara código e nome (por exemplo, `job_label "LC-02", "…"` no `ApplicationJob`) | O nome mora junto do código | Mexe em 82 arquivos; a lista fica espalhada e é difícil de revisar de uma vez |
| **C. Catálogo único** (recomendado) | `config/job_catalog.yml`, por classe: código, nome, grupo e descrição | Uma lista só, fácil de revisar, que cobre os 82 jobs | Um arquivo a mais para manter (um spec garante isso) |

**Como seria o C.**

1. **Código estável:** prefixo do grupo mais um número, por exemplo AGD-01 (Agenda), LC-02 (Linhas de cuidado) e LEDI-03 (Integrações LEDI/PEC). O código nunca é reaproveitado: um job removido deixa o número vago.
2. **Ponto de partida:** o catálogo é gerado do inventário (`evidencias/2026-11-30-inventario-jobs-workers/data.json`), que já traz grupo e descrição em português para os 82 jobs, e depois passa por revisão. Exemplo: `care_lines_suggest` → `CareLines::SuggestJob` → **LC-02 · Gerar as sugestões diárias das linhas de cuidado**.
3. **Proteção:** um spec de arquitetura garante que toda subclasse de `ApplicationJob` tenha entrada no catálogo, que os códigos sejam únicos e que nenhum código some. É o mesmo padrão da guarda R18.
4. **API:** passa a mandar `code`, `label` e `group` nas tarefas recorrentes (pela `class_name` da tarefa) e nas falhas (pela `class_name` do job). As tarefas de `command:` (limpeza da própria fila) ganham entrada pela chave.
5. **Telas:** mostram "código · nome" em destaque, com a chave ou a classe em letra menor, para quem depura. A agenda sai em português ("todo dia às 6h45", "a cada 1 min") por um formatador simples sobre o texto do Fugit.
6. **Ganho com o Go:** o catálogo independe de linguagem e serve de contrato de identificação dos jobs se parte deles migrar (J6 e J8).

**Quem faz:** a sessão do api cuida do catálogo, do spec e da API; as sessões do dashboard e do admin cuidam das telas. O encaminhamento (card) fica para o plano.

## 8. Arquivos

- `evidencias/2026-11-30-inventario-jobs-workers/index.html`: a página, que abre sem servidor.
- `data.json` e `jobs.tsv`: os 82 jobs com grupo, gatilho, agenda, fila, o que fazem, integração, classe de migração, execuções por dia, p50 e p95 no dev, falhas na fila e acoplamento.
- `medicoes/`: `sq_stats.json` (fila de cada cidade), `perf.json` (tempo por job no log) e `deps.json` (acoplamento).
- `scripts/`: o que gerou cada medida, rodado com `bin/rails runner` no `api-dev` ou no `worker-dev` e com `python3 -I` no host.
