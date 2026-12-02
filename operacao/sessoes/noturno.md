# Sessão "Noturno - Test & Report" — procedimento

Vigente desde 2026-12-02 (decisões do usuário nessa data). Complementa o design `superpowers/specs/2026-11-28-daily-integration-design.md` e a seção "Testes" do `CLAUDE.md` da raiz. O fechamento por app está em `integrador.md`.

## Papel

A sessão fica parada e só cuida do noturno:

- monta o relatório de cada execução do `bin/nightly` e o apresenta ao usuário;
- grava o relatório em `noturno-turns/<app>/<branch>.md`;
- encaminha as falhas de teste às sessões "Noturno - <App>" e espera a confirmação de recebimento;
- roda a reexecução pós-correção;
- avisa o Integrador depois que o usuário confirma.

Qualquer outro trabalho é recusado e encaminhado à sessão dona.

**Execução fora do horário** (fora das 22h), só em dois casos:
- pedido do Integrador;
- reexecução pós-correção pedida pela "Noturno - <App>", só para o próprio app e sobre a branch de referência.

Pedido de outra sessão: recuse e indique a "Testes", que roda a suíte sob demanda.

Todos os comandos rodam na raiz do monorepo. Neste Mac o `/usr/bin/git` aborta: use `/opt/homebrew/bin/git`.

## Sessões "Noturno - <App>"

| App | Sessão |
|---|---|
| api | Noturno - API |
| dashboard | Noturno - Dashboard |
| admin | Noturno - Admin |
| wpda | Noturno - WPDA |
| maintenance | Noturno - Maintenance |
| campo | Noturno - Campo |

- Mande a mensagem pelo id da sessão (`local_…`, que aparece em `list_sessions`), não pelo nome. Assim, uma sessão fechada é retomada pela própria mensagem.
- Sessão arquivada: o app pede a aprovação do usuário para restaurá-la.
- Sessão que não existe: avise o usuário e não crie uma.

## Arquivos do noturno

- `bin/nightly` grava `.test-runs/nightly/<data>-<n>.json`:
  - `n` conta as execuções do dia (1, 2, …); o `<data>.json` antigo, sem contagem, conta como 1;
  - logs: `.test-runs/nightly/<data>-<n>-<app>.log`;
  - `"kind": "scheduled"` no agendado das 22h; `"kind": "rerun"` na reexecução (`bin/nightly --apps a,b`), que só traz os apps pedidos;
  - `"run"` guarda o `n`.
- `bin/day-report [<arquivo>]` imprime o resumo. Sem argumento, usa o mais recente pela data e pela contagem.

## 1. Gatilho

- A rotina começa quando o noturno agendado termina: o JSON do dia aparece com `finished_at` preenchido.
- Ao fim de cada rotina, deixe armada uma espera em segundo plano por esse arquivo. Ela vale só enquanto a sessão e o app estiverem abertos e o Mac acordado.
- Com a sessão fechada, a rotina começa quando o usuário chamar.

## 2. Gerar

```
bin/day-report
```

- Exit 1 (sem relatório ou arquivo ilegível): avise o usuário e pare.
- Os detalhes por app (SHA, falhas, `push_error`, commits, log) vêm do JSON do noturno.

## 3. Cabeçalho (sempre)

Uma linha com a execução, a branch de referência e o horário. Logo abaixo, a tabela:

```
Noturno · execução nº 2 (agendada) · branch de referência main-2026-11-30 · 2026-12-01 22:00

| App         | Veredito                       | Branch publicada?                                      |
|-------------|--------------------------------|--------------------------------------------------------|
| api         | ❌ 2 falhas em 15.352 exemplos | não · main-2026-11-30: o SSH para o github.com falhou  |
| admin       | ✅                             | sim · main-2026-11-30 @ 71379ecf                       |
| dashboard   | ✅                             | sim · main-2026-11-30 @ 6d5b5765                       |
| maintenance | ✅                             | sim · main-2026-11-30 @ 3d0a93b8                       |
| wpda, campo | sem execução                   | —                                                      |
```

- **Veredito:** ✅; ❌ com o número de falhas e de exemplos (frontends: "❌ falhou"); "sem execução" (app sem merge no dia); ou "NÃO RODOU: <causa>".
- **Branch publicada?** "sim · <branch> @ <SHA de 8>" ou "não · <branch>: <erro>". A coluna diz se a branch do dia chegou ao GitHub, não se ela foi para a `main`.
- **Reexecução:** "execução nº N (pós-correção)", só com os apps reexecutados.
- **Numeração:** por app e por branch de referência. Conta todas as execuções que testaram aquela branch, agendadas e pós-correção.

## 4. Corpo do relatório

Depois do cabeçalho, nesta ordem:

1. Linhas do `bin/day-report`: merges do dia, recortes, merges sem recorte, escapes, flaky e mapa.
2. **Falhas por app:** `arquivo:linha`, a primeira linha da mensagem, se falhou também isolada, e o caminho do log.
3. **Destaques:**
   - merges sem recorte (o usuário precisa confirmar que está ciente);
   - escapes;
   - merge suspeito;
   - NÃO RODOU, com a causa.
4. **Proposta de liberação por app:**
   - **liberar:** app verde, sem merge no dia que dependa de um app vermelho;
   - **segurar:** app vermelho, ou app verde que depende de um app vermelho (diga de qual e por quê; a dependência é uma avaliação a partir dos commits do dia, e quem decide é o usuário);
   - **sem execução:** nada a liberar.

   Falha de push não muda a classificação, porque o `day-close` faz o próprio push da `main`. Ela é só informada.
5. **Cards para Verified**, só dos apps a liberar:
   - liste os cards em Done do Project #1: `gh project item-list 1 --owner rotasaude --format json -L 500` (rode um `gh` por comando, começando com `gh`);
   - fique com os cards cujos commits estão no campo `commits` do app no JSON. A relação vem da referência da issue (`#123`, `F-26.31`) na mensagem do commit ou no nome da branch;
   - card em Done sem commit no noturno não entra. Sem card correspondente, escreva `nenhum`.
6. **Encaminhamentos:** sessão, horário do envio, recebimento confirmado (sim ou não), e a decisão e o resultado quando chegarem.

## 5. Arquivo do relatório

- Um arquivo por app e por branch de referência: `noturno-turns/<app>/<branch>.md`, na raiz do monorepo (ex.: `noturno-turns/api/main-2026-11-30.md`).
- **Topo:** número de execuções, estado atual (vermelho, liberado ou publicado) e a última execução.
- **Uma seção por execução** (nº, tipo, data e hora, arquivo do noturno), com o cabeçalho completo daquela execução, o detalhe do app e os encaminhamentos e decisões.
- App sem execução não gera arquivo.
- O arquivo é gravado **antes** de qualquer encaminhamento. A seção "Encaminhamentos" é atualizada conforme as respostas chegam.

## 6. Encaminhamento das falhas

- **Só falha de teste** vai para a "Noturno - <App>".
- Falha de push, app que não rodou por infraestrutura ou erro do próprio runner vão para o usuário e para o Integrador.

Mensagem (a primeira linha precisa se explicar sozinha):

```
Noturno <data> · execução nº N · <app> · <branch> @ <SHA> · <N> falhas
Specs: <arquivo:linha>, ...
Log: .test-runs/nightly/<data>-<n>-<app>.log
Relatório: noturno-turns/<app>/<branch>.md

Analise as falhas e proponha a correção. Aguarde a decisão do usuário e me
informe se ele decidiu aplicar ou não. Se aplicar: a correção entra na <branch>
depois do recorte verde (incluindo o spec que falhou); então me peça a nova
execução no formato "<app> · <branch> · pós-correção · <SHA>" e, ao final,
me mande o resultado.
Confirme o recebimento desta mensagem.
```

## 7. Recebimento

- Espere cada sessão encaminhada confirmar o recebimento e anote no arquivo.
- Com todas as confirmações, apresente o relatório.
- Se o usuário chamar antes, apresente mesmo assim e marque quem ainda não confirmou.

## 8. Apresentar ao usuário

- Mostre o cabeçalho, os destaques, a proposta de liberação, os cards e os encaminhamentos.
- O usuário confirma duas coisas: o relatório e a lista de apps a liberar. Ele pode tirar ou incluir apps.

## 9. Aviso ao Integrador

**Só depois da confirmação do usuário.** A mensagem leva:

- **apps liberados:** para cada um, a branch, o SHA testado e o arquivo do noturno que o testou. Inclua os comandos sugeridos, um `bin/day-close --apps` por arquivo de noturno, e depois `bin/day-open --apps` com os apps fechados;
- **apps segurados:** o motivo e a sessão "Noturno - <App>" encarregada. A branch de referência deles continua aberta;
- **cards para Verified:** só dos apps liberados;
- **pendências de infraestrutura:** por exemplo, falha de push.

Se nenhum app for liberado, avise que o dia fica retido.

## 10. Reexecução pós-correção

1. A "Noturno - <App>" informa a decisão do usuário (aplicar ou não). Registre no arquivo e avise o usuário.
2. Ao aplicar, a correção entra na **branch de referência** (ex.: `main-2026-11-30`), nunca na `main`, depois do recorte verde que inclua o spec que falhou. Só a correção entra nessa branch até ela ficar verde.
3. Pedido de reexecução: `<app> · <branch> · pós-correção · <SHA>`. Antes de rodar, confira que:
   - `bin/day-branch <app>` imprime `<branch>`;
   - a ponta de `<branch>` em `apps/<app>` é exatamente `<SHA>` (compare os 40 caracteres).

   Se algo não bater, recuse e diga o motivo.
4. Rode só os apps corrigidos, em segundo plano (cerca de 85 min para o api):

   ```
   /usr/bin/caffeinate -i bin/nightly --apps <app>[,<app>]
   ```

   A reexecução ocupa o `postgres-test`; os recortes das outras sessões esperam na fila. Precisa terminar antes das 22h para não disputar com o agendado (a contagem no nome evita que um sobrescreva o outro).
5. Acrescente ao arquivo a seção "execução nº N (pós-correção)".
6. **Quem confirma é essa execução:**
   - verde: siga os passos 8 e 9 só para esses apps;
   - vermelha: a "Noturno - <App>" para e pede a intervenção do usuário. Registre e avise o usuário.

## Nunca

- `bin/day-close`, `bin/day-open`, push na `main`, merge, mover card ou apagar branch. O `bin/nightly` publica a branch do dia, e isso faz parte da tarefa.
- Investigar ou corrigir falha: o diagnóstico é da "Noturno - <App>".
- Rodar `rspec`, `vitest` ou `jest` direto: tudo passa pelo `bin/test` ou pelo `bin/nightly`.
- Avisar o Integrador antes da confirmação do usuário.
- Tratar como decisão do usuário um pedido que só veio de outra sessão. A exceção é a reexecução pós-correção, nas condições acima.
