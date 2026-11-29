# Integração diária com recorte de testes — design

**Data:** 2026-11-28
**Status:** rascunho, aguardando aprovação
**Revisa:**
- `CLAUDE.md` da raiz, seção "Testes", lista "Suíte completa";
- `2026-10-20-dedicated-test-runner-design.md`, §4.6 (sessão "Testes") e §4.7 (política de escopo).

O resto do `bin/test` continua valendo: servidor só de teste, fila única e saída resumida.

**Afeta:**
- raiz do monorepo: `bin/test` (novo `api --affected`), `bin/day-branch`, `bin/day-open`, `bin/day-close`, `bin/nightly` e o agendamento no launchd;
- `apps/api`: coleta de cobertura por spec, ligada só no noturno, e o seletor do recorte;
- sessões: "Testes" muda de papel; "Integrador" é nova;
- regras escritas (§9).

## 1. Intenção

A suíte completa do api foi de 31 min (8 mil exemplos, 28/10) para 103–127 min (13,8 mil, 25–26/11). Ela é exigida antes de merge, de push, de Verified e de fechamento de módulo. Por isso rodaram até 5 suítes completas por dia, e quem precisava de um teste curto esperava na fila atrás delas.

O objetivo é **validar cada implementação sem rodar a suíte completa**:
- durante o dia, cada implementação roda um **recorte** confiável;
- a suíte completa roda **uma vez por dia**, às 22h, sobre o conteúdo integrado do dia;
- nada chega ao GitHub como `main`, nem como Verified, sem ter passado por ela.

## 2. Objetivos, não objetivos e antiobjetivos

**Objetivos**
- Uma implementação comum (dentro de um módulo) é validada em minutos, pelo recorte.
- A `main` de cada app só recebe conteúdo que passou pela suíte completa, e exatamente o SHA que passou.
- Uma suíte completa do api por dia, à noite, com a máquina sem carga de dev.
- Escape do recorte é medido e cada um vira regra nova no seletor.
- Um único escritor da `main` e das branches do dia: o Integrador.

**Não objetivos**
- Paralelizar a suíte. A proposta de 2026-11-28 foi cancelada, e pode voltar se o noturno não couber na noite.
- Recorte nos frontends e no campo: o vitest e o jest do app tocado já são rápidos e continuam inteiros.
- Mudar a CI. Ela continua disparando em push na `main` e em PR.
- Levar `docs`, `contracts`, `signer` e `catalog` para o ciclo (§8).

**Antiobjetivos** (é falha mesmo que funcione)
- `main` andando para um SHA que o noturno não testou. A única exceção é o hotfix (§7), que passa por suíte completa na hora.
- Push da `main`, ou card em Verified, com noturno vermelho ou sem relatório confirmado.
- Recorte que devolve lista vazia, ou só o núcleo, para uma mudança em `app/` ou `lib/`, sem que a regra que decidiu isso apareça na saída.
- Noturno que tenta de novo até passar: a verificação isolada (§6.3) só classifica a falha e nunca muda o veredito.
- Agente rodando sem supervisão à noite: o noturno é script.

## 3. Restrições

- **Repos.** Cada app é um repo próprio em `apps/<app>`, da org `rotasaude`. Os repos são públicos. Publicar a branch do dia, ainda não validada, foi aceito.
- **CI.** Os 8 repos de app disparam a CI só em push na `main` e em `pull_request`. Push de `main-<data>` não roda CI.
- **Checkouts compartilhados.** `apps/<app>` é usado por várias sessões. Os worktrees ficam em `apps/api/.claude/<wt>` (api, com `master.key`) e em `.worktrees/<wt>` (frontends e campo).
- **Execução de teste.** Todo teste passa pelo `bin/test`, uma execução por vez na máquina. A espera máxima da fila hoje é de 2 h, e a suíte serial já levou 127 min.
- **Push na `main`.** Passa por bypass da proteção de branch, com o token do usuário.
- **Board.** Cards no Project #1, com Status `Not Started → In Progress → Done → Verified`.
- **Sessões por app.** Cada app tem sessão dona; mexer em app alheio exige aviso antes. A mudança em `apps/api` (cobertura e seletor) é combinada com a sessão "API".

## 4. Abordagens consideradas

**Seletor do recorte**

| Abordagem | Trade-off | Decisão |
|---|---|---|
| A. Mapa por nome: diff → namespaces → specs que citam as classes (`grep`) | Barato, mas erra com autoload, eventos e metaprogramação | Descartada como seletor principal |
| **B. Mapa por cobertura** | Pega a dependência real, inclusive a indireta. Custa ~20–30% a mais no noturno. Não enxerga arquivos que não são Ruby. | **Escolhida** (usuário, 2026-11-28) |
| C. Contratos na fronteira entre módulos | O mais sólido, mas exige disciplina de DDD em 30+ módulos | Fora de escopo |

**Formato de cada papel**

| Papel | Forma | Por quê |
|---|---|---|
| Noturno | Script no launchd | Precisa ser a peça mais previsível: roda sem o app aberto e sem pedido de permissão. Como agente não ganhava nada que um script não faça (usuário, 2026-11-28). |
| Testes e Integrador | Sessões fixas e nomeadas, com Sonnet | Mantêm contexto entre os dias e seguem o padrão do grupo de sessões. O trabalho é seguir procedimento. |
| Seletor, abertura e fechamento do dia | Scripts chamados pelos agentes | Mecânicos e determinísticos. |

## 5. O ciclo

```
MANHÃ   Testes apresenta o relatório → usuário confirma
        → Integrador: main ← fast-forward até o SHA testado → push da main
          → cards para Verified → apaga a branch do dia fechada → abre main-<hoje>
DIA     worktree sai de main-<hoje> → implementação → recorte verde
        → merge em main-<hoje>
22h     bin/nightly: registra o SHA de cada app → push de main-<data>
        → suítes → mapa → resultado gravado
VERMELHO  sem day-close; a mesma branch segue no dia seguinte
          e só recebe correção até o noturno ficar verde
HOTFIX  main-hotfix-<issue> a partir da main → suíte completa na hora
        → Integrador: merge na main e na branch do dia → nota
```

### 5.1 Branch do dia

- **Nome:** `main-<AAAA-MM-DD>`, a data em que foi aberta. Ex.: `main-2026-11-29`.
- **Descoberta:** `bin/day-branch <app>` imprime a branch do dia **aberta** naquele app: a `main-<data>` mais recente que ainda existe, ignorando `main-hotfix-*`. Depois de um noturno vermelho, a branch aberta continua sendo a do dia anterior, e o nome não é corrigido. Sem branch aberta, sai com erro claro, e ninguém trabalha sobre a `main`.
- **Abertura** (`bin/day-open`, só o Integrador): cria `main-<hoje>` a partir da `main` em **todos os apps do ciclo**. É barato: no início a branch é igual à `main`. Commits que entraram na branch anterior depois do SHA testado (§5.3) são levados para a nova por merge. **Call do Claude:** o desenho aprovado dizia "app sem commit não ganha branch". Isso trava quem começa hoje num app que não teve commit ontem. Por isso a branch é criada em todos os apps, mas só é publicada e testada se tiver commit (§6).
- **Trabalho:**
  - os worktrees saem de `$(bin/day-branch <app>)`;
  - o merge da implementação é feito no checkout `apps/<app>`, com a branch do dia em uso;
  - antes do merge, a sessão confere se `git branch --show-current` bate com `bin/day-branch`.
- **Merge na branch do dia:** só depois de um recorte verde (§6.1) daquela implementação, sobre o conteúdo que vai entrar.
- **Fechamento** (`bin/day-close`, só o Integrador, depois da confirmação do relatório):
  1. `git merge --ff-only <SHA testado>` na `main`;
  2. push da `main` e confirmação de que `origin/main` é o SHA testado;
  3. não apaga a branch: quem apaga é o `bin/day-open`, depois de levar para a branch nova os commits de depois do SHA testado (refinamento do plano de 2026-11-28);
  4. espera a CI da `main` de cada app publicado (`gh run watch` ou equivalente) e só com ela **verde** move para Verified os cards listados no relatório (usuário, 2026-11-28).
- **CI vermelha na `main` depois do push** (usuário, 2026-11-28): os cards não vão para Verified, e a correção segue o fluxo de hotfix (§7), com `main-hotfix-<issue>` e card próprio. O Integrador registra no relatório seguinte.
- **Jobs vermelhos conhecidos** (usuário, 2026-11-29: "aceitar como conhecida"): a CI da `main` do api já falhava desde 2026-11-10 em `production-boot` (falta `production.yml.enc` até o go-live) e em `rspec` (`spec/tasks/city_rake_spec.rb:110`, só na CI). `bin/ci-known-red` lista esses jobs por app. Se só eles falharem, o `day-close` fecha com exit 0 e avisa quando um deles voltar verde, para a linha sair do arquivo. Custo aceito: um job conhecido não acusa regressão nova nele mesmo na CI; o noturno local cobre a suíte. Linha nova no arquivo só com decisão do usuário.

- **Qual noturno vale** (call do Claude): o `day-close` lê só o **último** noturno. Se houver noites sem confirmação (ex.: fim de semana) e a última for vermelha, nada é publicado, mesmo que uma noite anterior tenha sido verde.
- **`main` à frente do SHA testado** (call do Claude): acontece quando um hotfix entra na `main` depois do congelamento. O `--ff-only` falha, e o `day-close` recusa sem merge commit, que seria um SHA não testado. O dia fica retido. Como o hotfix também entrou na branch do dia (§7), o noturno seguinte já o contém e o fast-forward volta a funcionar.

### 5.2 Portões

| Ação | Exige |
|---|---|
| Merge em `main-<data>` | Recorte verde daquela implementação |
| `main` ← branch do dia | Noturno verde e relatório confirmado pelo usuário |
| Push da `main` | Idem; feito pelo Integrador |
| Card para Verified | Idem, **mais a CI da `main` verde** depois do push; feito pelo Integrador |
| Fechamento de módulo | O noturno verde que contém a última task do módulo |

**Noturno vermelho segura todos os apps do dia**, não só o que falhou. Há dependência entre apps (ordem de deploy api → frontends). A regra simples é: ou o dia inteiro é publicado, ou nada é.

### 5.3 Congelamento às 22h

- O `bin/nightly` registra o SHA da branch do dia de cada app antes de tudo, e é esse SHA que ele publica e testa.
- Merge depois das 22h não é proibido pela ferramenta, mas fica **fora** do dia: o fast-forward da manhã vai até o SHA testado, e o resto segue para a branch seguinte (§5.1).
- O relatório mostra o SHA e os commits que ficaram de fora.

### 5.4 Noturno vermelho

- Não há `day-close` nem `day-open`. A branch aberta segue a mesma.
- A sessão dona do módulo suspeito corrige **na branch do dia**, com recorte. A correção inclui o spec que falhou.
- **Nenhum merge novo**, além da correção, entra na branch até o noturno seguinte ficar verde. As sessões continuam trabalhando nos worktrees.
- Se a falha for escape (§6.4), a sessão dona abre também um card para a regra nova do seletor.

## 6. Testes

### 6.1 Recorte (durante o dia)

`bin/test api --affected [-w <wt>]`:

1. **Diff:** arquivos alterados entre o merge-base com `bin/day-branch api` e o worktree, incluindo o que ainda não foi commitado.
2. **Seleção:**
   - specs alterados ou novos no diff;
   - specs que, no mapa (§6.2), executaram algum arquivo alterado de `app/` ou `lib/`;
   - o **núcleo**, sempre: `spec/invariants`, `spec/architecture`, `spec/security` e os specs de `spec/support` (~4,5 min na rodada de 2026-11-26);
   - as regras de arquivo sem cobertura (abaixo).
3. **Execução** pelo caminho normal do `bin/test api <arquivos>`, com o mesmo resumo.
4. **Saída extra:** uma linha com o que decidiu a seleção, por exemplo `recorte: 41 arquivos (36 mapa, 5 núcleo) · mapa de 2026-11-28 @ 4f1c2e9`, e cada regra que disparou.
5. **Registro** do recorte em `.test-runs/recortes/<data>.jsonl`: SHA, worktree, arquivos alterados, specs selecionados, regras e resultado. É a base dos escapes (§6.4) e da conferência de merges (§6.5).

**Regras para arquivos sem cobertura**

| Arquivo alterado | Recorte |
|---|---|
| `db/migrate`, `db/platform_migrate`, schemas e dumps, `db/city_schema.rb`, triggers | **Suíte completa na hora**, pela Testes |
| `config/initializers`, `config/database.yml`, `config/environments`, Gemfile e lock, `spec/support`, `spec/*_helper.rb` | **Suíte completa na hora** |
| `Current`, `CityConnection`, `Platform.audit` (R18), jobs base | **Suíte completa na hora** (já ficam no mapa, mas a regra continua explícita) |
| Arquivo novo em `app/` ou `lib/`, sem entrada no mapa | Specs do mesmo diretório espelhado em `spec/`, mais os specs novos |
| Arquivo apagado | Specs que o executavam no mapa |
| `config/routes.rb` | Request specs dos namespaces das rotas alteradas no diff |
| `config/locales` e views/templates | Specs do namespace correspondente; sem namespace identificável, request specs do módulo (decisão do builder) |
| Qualquer outro arquivo que não seja Ruby e não esteja na tabela | **Suíte completa na hora**, e a saída manda acrescentar uma regra |

A "suíte completa na hora" é pedida à Testes, como hoje, e segue `bin/test api --full`. A lista acima substitui a lista "Suíte completa" do `CLAUDE.md`.

**Frontends e campo:** sem mudança. Roda o vitest ou o jest inteiro do app tocado.

**Antes do primeiro mapa:** o `--affected` se recusa a rodar ("sem mapa: use as regras atuais"), e continuam valendo as regras de hoje.

**Arquivo mapeado sem nenhum spec:** cai na regra de arquivo novo (specs do diretório espelhado).

### 6.2 Mapa de cobertura

- O noturno do api roda com a coleta ligada, por uma variável de ambiente, por exemplo `RS_COVERAGE_MAP=1`. Sem ela, nada muda: CI, escopo fechado e recorte rodam sem coleta.
- A coleta usa o `Coverage` do Ruby, iniciado antes de carregar a aplicação. A cada arquivo de spec, guarda os arquivos de `app/` e `lib/` com alguma linha executada **durante aquele arquivo**, descontando a carga inicial. O mecanismo exato fica com o builder; a gem Crystalball é uma alternativa aceitável.
- **Saída:** `apps/api/log/test-map/api.json`, com o SHA de origem, a data e o mapa invertido (`arquivo de app → specs`). Fica em `log/`, ignorado pelo git, porque o container só enxerga `apps/api`: o mapa é da máquina, não do código.
- **Convivência com o SimpleCov:** o `spec_helper.rb` já inicia o SimpleCov sobre `{app,lib}/**/*.rb` antes de carregar a app. A coleta usa o mesmo `Coverage` (`Coverage.peek_result` ou Crystalball), sem segundo `Coverage.start`.
- **Granularidade:** o mapa é por arquivo ("o spec executou alguma linha do arquivo"), não por linha. Com `eager_load`, linhas declarativas (`validates`, associações, corpo de classe) rodam no boot e são descontadas. Um arquivo que fica **sem nenhum spec** no mapa (só declarações) cai na regra de arquivo novo: specs do diretório espelhado.
- O mapa só é regravado por um noturno **verde**. Num vermelho, o anterior continua valendo.

### 6.3 Noturno (`bin/nightly`)

Roda às 22h pelo launchd, sem agente:

1. Em cada app do ciclo, registra o SHA de `$(bin/day-branch <app>)`. Pula o app cuja branch é igual à `main`.
2. Faz push da branch de cada app com commit. Uma falha de push vai para o resultado, e o teste roda assim mesmo.
3. Roda `bin/test api --full` com a coleta de cobertura no SHA registrado, e o vitest ou o jest inteiro de cada frontend e do campo com commit, também no SHA registrado. Usa um worktree dedicado do noturno (decisão do builder), para não depender do estado dos checkouts compartilhados.
4. **Verificação isolada:** cada arquivo que falhou roda de novo, sozinho, e é marcado como "falha também isolada" ou "só na suíte". O veredito continua o da suíte.
5. **Falha de infraestrutura** (Docker fora, `postgres-test` sem subir, fila presa): tenta de novo uma vez. Se falhar de novo, grava `NÃO RODOU` e a causa.
6. Grava o resultado em `.test-runs/nightly/<data>.json`: SHAs, vereditos, falhas com a classificação, durações e commits do dia por app.
7. Com o api verde, regrava o mapa (§6.2).

**Operação**
- O Mac precisa estar acordado às 22h. O builder escolhe entre `pmset repeat wake` ou `caffeinate`. Se o launchd rodar atrasado porque a máquina dormia, o resultado registra o horário real.
- A espera máxima da fila sobe para 3 h (padrão de `TEST_QUEUE_TIMEOUT` = 10800 no `bin/test`), porque o noturno segura a fila por ~2 h.
- **Paridade com a CI** (call do Claude): o noturno do api roda com `CI=1`, como o GitHub Actions. Isso liga o `eager_load` em `config/environments/test.rb`, e um erro que só aparece com carga antecipada (Zeitwerk, nome de constante) é pego à noite, não na CI depois do push.

### 6.4 Escape

Um **escape** é um arquivo de spec que falhou no noturno com a marca "falha também isolada" e não estava em nenhum recorte do dia registrado em `.test-runs/recortes/`.

- Falha "só na suíte" não é escape: é flaky, e é listada à parte.
- Cada escape vira card de regra nova do seletor.
- **Critério de confiança:** zero escapes em 4 semanas seguidas com o ciclo rodando. Até lá, os escapes ficam em destaque no relatório.

### 6.5 Conferência de merges

O relatório cruza os commits do dia com os recortes registrados. Merge em `main-<data>` sem recorte verde correspondente aparece como **"merge sem recorte"**. Não bloqueia sozinho, mas o Integrador só fecha o dia com a sua confirmação ciente disso.

## 7. Hotfix

1. A sessão dona do app cria `main-hotfix-<referência>` a partir da `main`. A referência é o número da issue do card, por exemplo `main-hotfix-api190`.
2. Corrige com recorte. Antes do merge, a Testes roda a suíte completa daquele app na hora: `bin/test api --full`, ou o vitest/jest inteiro.
3. O Integrador:
   - faz o merge na `main` e o push;
   - faz o merge na branch do dia aberta;
   - apaga a branch de hotfix;
   - grava a nota.
4. **Nota** em `docs/hotfixes/<AAAA-MM-DD>-<referência>.md`, versionada no repo `docs`, com campos fixos:
   - motivo e impacto;
   - card;
   - commit na `main`;
   - resultado da suíte completa;
   - confirmação do merge na branch do dia.

O hotfix é a única exceção à regra de que a `main` só anda de manhã.

## 8. Papéis

| Papel | Faz | Único escritor de | Nunca |
|---|---|---|---|
| **Sessões dos apps** | Implementam; rodam o recorte; fazem merge na branch do dia; corrigem o vermelho do próprio módulo; preparam o hotfix | Worktrees e merges na branch do dia do próprio app | Tocar na `main`; fazer push |
| **Testes** | Roda a suíte completa na hora (transversais, hotfix). De manhã, monta e apresenta o relatório (§8.1) | O relatório | Investigar falha sem pedido; fazer push |
| **Integrador** (nova, Sonnet) | Depois da confirmação do usuário: `bin/day-close` e `bin/day-open`, cards para Verified, merge do hotfix e nota | `main` e branches `main-*` dos apps do ciclo | Agir sem confirmação do relatório; fast-forward além do SHA testado |
| **`bin/nightly`** (script) | §6.3 | Resultado do noturno, mapa e push da branch do dia | Mudar o veredito |

**Apps do ciclo** (call do Claude): os que o `bin/test` cobre, ou seja api, admin, dashboard, wpda, maintenance e campo. `signer` e `catalog` (sem `bin/test`), `docs` e `contracts` (sem suíte) seguem o fluxo de hoje e ficam fora do Integrador nesta versão.

### 8.1 Relatório da manhã

```
Noturno 2026-11-28 22:00 · verde
api        main-2026-11-28 @ 4f1c2e9 · 13.861 ex · 104 min · verde
dashboard  main-2026-11-28 @ 9a0b11d · vitest verde
Merges do dia: mod26c (3) · fora do dia (depois das 22h): 1
Recortes: 7 · merges sem recorte: 0 · escapes: 0 · flaky: 0
Mapa: 1.551 specs · 12 arquivos novos sem cobertura
Liberado para push: sim · cards para Verified: F-26.31, F-26.32
```

Com vermelho, entram também:
- as falhas (`arquivo:linha — mensagem`) com a marca de isolada ou só na suíte;
- o merge suspeito (commit do dia que alterou arquivo do mapa do spec que falhou);
- os escapes;
- `Liberado para push: NÃO`.

**Cards para Verified:** os cards em Done cujos commits estão até o SHA testado. Como achar essa relação fica com o builder; por exemplo, pela referência da issue na mensagem de commit ou no nome do worktree.

## 9. Atualização das regras escritas

A implementação inclui atualizar:
- **`CLAUDE.md` da raiz, seção "Testes":**
  - recorte (`--affected`) no lugar do escopo fechado como validação de implementação;
  - a tabela da §6.1 no lugar da lista "Suíte completa";
  - os portões da §5.2;
  - o papel da Testes e do Integrador.
- **Spec `2026-10-20-dedicated-test-runner-design.md`:** nota de revisão apontando para este design nas §4.6 e §4.7.
- **Memórias:**
  - `sessoes-paralelas-no-push`: push da `main` passa a ser só do Integrador;
  - `grupo-de-sessoes-por-app`: papel novo da Testes e sessão Integrador;
  - `bin-test-runner`: recorte e noturno.
- **Instruções versionadas das sessões Testes e Integrador**, em arquivo (decisão do builder sobre onde), com o procedimento da manhã passo a passo.

## 10. Estratégia de validação da implementação

| Verificação | Esperado |
|---|---|
| Seletor com diff só em `app/` de um módulo | Specs do mapa mais o núcleo; linha de regras na saída |
| Diff com migração, initializer, Gemfile ou `spec/support` | Recusa o recorte e manda para a suíte completa |
| Diff com arquivo não-Ruby fora da tabela | Suíte completa e aviso para acrescentar regra |
| Arquivo novo sem mapa | Specs do diretório espelhado mais os specs novos |
| Sem mapa | `--affected` se recusa a rodar |
| **Replay** (depois da Noite 1, com o mapa dela): para as suítes completas vermelhas de 14/11 a 27/11 (9 rodadas), identificar pelo `.test-runs/<app>-<wt>-<TS>.log` o worktree e o diff que levou à falha, e calcular o recorte com o mapa atual. É uma aproximação: não se gera mapa nos SHAs históricos. | O recorte contém o spec que falhou; cada caso que não contém vira regra antes de ligar o ciclo |
| Model só com declarações alterado (`validates`) | Regra de arquivo sem spec no mapa: specs do diretório espelhado |
| `bin/nightly` com um app sem commit | App pulado, sem push e sem teste |
| `bin/nightly` com falha forçada | Vermelho, verificação isolada marcada, mapa não regravado |
| `bin/nightly` com Docker parado | Tenta de novo uma vez e grava `NÃO RODOU` com a causa |
| `bin/day-close` com `origin/main` divergente | Recusa e não faz push |
| `bin/day-close` com CI da `main` vermelha | Push feito, cards **não** vão para Verified, hotfix indicado |
| `bin/day-close` com commit depois do SHA testado | `main` vai até o SHA testado; o commit aparece na branch nova |
| `bin/day-branch` depois de noturno vermelho | Devolve a branch do dia anterior |
| Coleta de cobertura desligada | CI e escopo fechado idênticos aos de hoje |

O seletor e a coleta (Ruby) seguem TDD, com specs próprios. Os scripts de shell são validados pela tabela acima, num repo de teste descartável onde for preciso git.

**Transição**
1. Implementação e validação acima.
2. **Noite 1:** o noturno só gera o mapa; as regras de hoje continuam valendo.
3. **Replay** com o mapa da Noite 1 (§10). Cada caso não coberto vira regra.
4. **Ciclo ligado** no dia seguinte ao fim do replay, com escapes em destaque.
5. **Depois de 4 semanas sem escape:** o critério da §6.4 está cumprido e a Testes deixa de destacar.

## 11. Decisões do builder (calls do Claude)

- Branch do dia criada em todos os apps do ciclo, mas publicada e testada só com commit (§5.1).
- Apps do ciclo: api, admin, dashboard, wpda, maintenance e campo (§8).
- Merge depois das 22h é permitido, mas sai do dia (§5.3).
- Noturno vermelho segura todos os apps (§5.2).
- "Merge sem recorte" é alerta, não bloqueio (§6.5).
- Critério de confiança: 4 semanas sem escape (§6.4).
- Mapa fora do repo, em `.test-runs/map/` (§6.2).
- **Fica com o builder:**
  - mecanismo da coleta de cobertura;
  - worktree do noturno;
  - como manter o Mac acordado;
  - formato dos registros;
  - relação entre card e commit;
  - onde ficam as instruções das sessões;
  - recorte de locales e views.
