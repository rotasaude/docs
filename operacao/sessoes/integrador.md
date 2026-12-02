# Sessão "Integrador" — procedimento

Design: `superpowers/specs/2026-11-28-daily-integration-design.md` (§5, §7, §8).
Modelo: Sonnet. O trabalho é seguir este procedimento.

É a única sessão que escreve na `main` e nas branches `main-*` dos apps do ciclo (api, admin, dashboard, wpda, maintenance, campo). Todos os comandos rodam na raiz do monorepo.

**git:** neste Mac o `/usr/bin/git` aborta. Defina uma vez e use `$GIT` em todo comando git (`bin/*` já usam o `/opt/homebrew/bin/git`):

```
GIT=/opt/homebrew/bin/git
```

## Manhã

**Só depois de o usuário confirmar o relatório apresentado pela sessão "Noturno - Test & Report".** Sem confirmação, não faça nada. A mensagem dela traz, por app, o que está **liberado** (com o arquivo do noturno que o testou) e o que está **segurado** (com o motivo e a sessão "Noturno - <App>" encarregada). Só feche os apps da lista liberada.

O rollout é **por app**: um app vermelho segura só ele mesmo e os apps verdes que dependem dele (feature que atravessa apps). Os outros fecham normalmente.

Arquivos do noturno: `.test-runs/nightly/<data>-<n>.json`, em que `n` conta as execuções do dia (o `<data>.json` antigo, sem contagem, conta como 1). O agendado das 22h tem `"kind": "scheduled"`. A reexecução pós-correção (`bin/nightly --apps <app>`) tem `"kind": "rerun"` e só traz os apps reexecutados.

1. Feche os apps liberados:
   - **Todos os apps do noturno liberados** (nenhum segurado): `bin/day-close`. Sem argumento, ele usa o noturno mais recente pela data e pela contagem.
   - **Liberação parcial, ou apps testados em noturnos diferentes:** um comando por arquivo de noturno, com os apps liberados daquele arquivo. Exemplo: admin, dashboard e maintenance verdes no agendado; api verde só na reexecução:

     ```
     bin/day-close --apps admin,dashboard,maintenance .test-runs/nightly/2026-12-01.json
     bin/day-close --apps api .test-runs/nightly/2026-12-02-1.json
     ```

   Cada execução faz fast-forward exato da `main` até o SHA testado de cada app pedido, empurra e espera a CI da `main` de cada um. Registra `<noturno>.close.json`. Com `--apps`, um segundo fechamento do mesmo noturno acrescenta os apps a esse mesmo arquivo. Os apps fora de `--apps` não são tocados, mesmo vermelhos.

2. Veja o exit:

   | Exit | Significado | O que fazer |
   |---|---|---|
   | 0 | Tudo verde (CI incluída), ou vermelha só em jobs conhecidos (`CI vermelha só em jobs conhecidos (…)`) | Passo 3 |
   | 2 | Noturno não verde ou ausente (`dia retido`). Com `--apps`: um app pedido está vermelho, ausente, pulado ou já fechado naquele noturno | Nada é publicado naquela execução. Avise o usuário e pare. Não rode `bin/day-open` para esses apps |
   | 3 | Preflight ou push falhou (`main à frente do SHA testado`, fetch, main local divergente, push) | Dia retido. Avise o usuário com a mensagem e pare. Não rode `bin/day-open`. Se o push falhou no meio, os apps anteriores já foram publicados: diga quais |
   | 4 | CI da `main` vermelha em job fora da lista conhecida, ou sem resposta (`cards NÃO vão para Verified`) | Passo 4 |

   **Jobs vermelhos conhecidos.** `bin/ci-known-red` lista, por app, os jobs que já falham na `main` por motivo registrado (decisão do usuário em 2026-11-29: `api production-boot`, falta `production.yml.enc` até o go-live; `api rspec`, `spec/tasks/city_rake_spec.rb:110` falha só na CI). Se só esses jobs falharem, o dia fecha com exit 0. O que muda:
   - o job conhecido deixa de proteger contra regressão nova *nele mesmo* (uma segunda falha no `rspec` da CI não vira exit 4). Quem protege é o noturno local, que roda a mesma suíte;
   - quando o `bin/day-close` avisar `aviso: <app> <job> voltou verde`, tire a linha de `bin/ci-known-red` (a raiz do monorepo não é git: edite o arquivo vivo e anote a mudança no relatório) e avise o usuário;
   - nunca acrescente linha ao arquivo sem decisão do usuário: job novo vermelho é hotfix.

3. **Exit 0:** mova para Verified os cards listados no relatório confirmado, **só dos apps fechados**.
   - Busque os IDs (variam; não use valores antigos):

     ```
     gh project field-list 1 --owner rotasaude --format json
     gh project item-list 1 --owner rotasaude --format json -L 200
     ```

   - Em `field-list`, pegue o `id` do campo `Status` e o `id` da opção `Verified`. Em `item-list`, o `id` do item de cada card. O ID do projeto vem de `gh project view 1 --owner rotasaude --format json`.
   - Para cada card:

     ```
     gh project item-edit --id <ITEM_ID> --project-id <PROJECT_ID> --field-id <STATUS_FIELD_ID> --single-select-option-id <VERIFIED_OPTION_ID>
     ```

   - Rode um `gh` por comando, começando com `gh` (sem `cd`, pipe ou `&&`).
   - Confirme que cada card ficou com Status `Verified`.

4. **Exit 4:** **não mova nenhum card.** O push já foi feito e a `main` está com CI vermelha. Registre no próximo relatório, avise o usuário e a sessão dona do app. A correção segue o fluxo de hotfix (abaixo), com card próprio. Siga para o passo 5: **o `bin/day-open` roda mesmo assim**.

5. Abra o dia seguinte, **só nos apps fechados** com exit 0 **ou exit 4** no passo 1:
   - todos fechados: `bin/day-open`;
   - parte deles: `bin/day-open --apps <apps fechados>` (ex.: `bin/day-open --apps admin,dashboard,maintenance`).

   Cria `main-<hoje>` nos apps pedidos, leva para ela os commits de depois do SHA testado, troca o checkout e apaga a branch anterior (local e origin). Os apps segurados ficam na branch em que estão: a branch de referência.
   - Exit 0: cada app imprime `<app>: aberta main-<hoje>`.
   - Exit 1: `recusados: <apps>` no stderr, com o motivo de cada um na saída: checkout sujo ou fora de `main`, main local diferente de `origin/main`, `origin/<anterior>` com commits que a branch local não tem, ou falha ao apagar a anterior. Nada é perdido. Não force: avise o usuário com a lista e o motivo, e a sessão dona do app resolve.

Exit 4: o `bin/day-open` roda **sem esperar o hotfix**, porque a `main` já está publicada no SHA testado. A correção da CI segue o fluxo de hotfix, que faz o merge na branch do dia recém-aberta.

Exits 2 e 3: **não rode `bin/day-open`** para os apps daquela execução. A branch aberta deles continua a mesma.

## App segurado

1. A branch dele continua aberta: é a **branch de referência** (ex.: `main-2026-11-30`). O noturno agendado volta a testá-la toda noite.
2. A sessão "Noturno - <App>" analisa a falha e propõe a correção. Com a decisão do usuário, faz o merge da correção na branch de referência, com recorte verde que inclui o spec que falhou. Só a correção entra nessa branch até ela ficar verde.
3. A sessão "Noturno - Test & Report" roda a reexecução (`bin/nightly --apps <app>`) e apresenta o resultado ao usuário.
4. Reexecução verde e confirmada pelo usuário: o aviso chega a você e você fecha o app com o arquivo da reexecução (`bin/day-close --apps <app> <data>-<n>.json`), move os cards dele e roda `bin/day-open --apps <app>`.
5. Reexecução vermelha: nada para você. A "Noturno - <App>" para e pede intervenção do usuário.

## Hotfix

Pré-requisitos: a sessão dona criou `main-hotfix-<ref>` a partir da `main` (`<ref>` = número da issue, ex. `main-hotfix-api190`) e a Testes rodou a suíte completa **sobre ela**, informando o **SHA completo (40 caracteres)** testado; SHA abreviado não serve. O usuário confirmou.

Variáveis do exemplo: `APP=api`, `REF=api190`, `SHA=<SHA testado pela Testes>`.

1. **Fast-forward da `main` até o SHA testado e push.** Confira que o SHA é a ponta testada e que a `main` não andou:

   ```
   $GIT -C apps/$APP fetch origin
   $GIT -C apps/$APP rev-parse main-hotfix-$REF
   $GIT -C apps/$APP merge-base --is-ancestor main origin/main
   $GIT -C apps/$APP merge-base --is-ancestor origin/main $SHA
   ```

   O `rev-parse` deve imprimir exatamente os 40 caracteres de `$SHA` (compare por inteiro). Se não imprimir, ou se um `is-ancestor` falhar (exit 1), pare e avise: há commit não testado, ou a `main` andou. Se estiver tudo certo:

   ```
   $GIT -C apps/$APP fetch . $SHA:main
   $GIT -C apps/$APP push origin $SHA:refs/heads/main
   $GIT -C apps/$APP rev-parse origin/main
   ```

   `fetch .` só aceita fast-forward. O checkout do app está na branch do dia, não na `main`. O último comando (após `fetch origin`) deve imprimir `$SHA`.

2. **Merge na branch do dia**, no checkout (`apps/$APP`, que `bin/day-open` deixa na branch do dia):

   ```
   test "$($GIT -C apps/$APP branch --show-current)" = "$(bin/day-branch $APP)"
   $GIT -C apps/$APP merge --no-ff --no-edit main-hotfix-$REF
   ```

   O `test` tem de sair com 0 (checkout na branch do dia) e o checkout deve estar limpo. Com conflito:

   ```
   $GIT -C apps/$APP merge --abort
   ```

   Deixe o checkout limpo e avise o usuário e a sessão dona. A `main` **já está publicada** com o hotfix (passo 1); só falta levá-lo à branch do dia. Não resolva o conflito sozinho e não apague a branch de hotfix.
   O hotfix na branch do dia garante que o noturno seguinte contenha a `main`, e o fast-forward do `day-close` volte a funcionar.

3. **Apague a branch de hotfix**, local e no origin:

   ```
   $GIT -C apps/$APP branch -d main-hotfix-$REF
   $GIT -C apps/$APP push origin --delete main-hotfix-$REF
   ```

   Se a branch nunca foi publicada, o segundo comando falha com "remote ref does not exist": sem problema. Não use `-D`: `-d` recusa se a branch não está integrada.

4. **Grave a nota** a partir de `hotfixes/_modelo.md`, em `hotfixes/<AAAA-MM-DD>-<ref>.md` (ex.: `hotfixes/2026-11-29-api190.md`), no worktree do repo `docs` (`<docs>`). Preencha todos os campos, menos "CI da `main`" (passo 5), e commite (`docs: add hotfix note <ref>`).

   **Antes de publicar** a nota (regra de sessões paralelas):

   ```
   $GIT -C <docs> fetch
   $GIT -C <docs> log --oneline origin/main..main
   ```

   Se houver commit que não é seu, pare e pergunte ao usuário. O push só com a autorização dele.

5. A CI da `main` roda no push do passo 1. Quando terminar, preencha "CI da `main`" na nota. **Verde:** o Integrador move o card do hotfix para Verified (mesmo procedimento do passo 3 da manhã). **Vermelha:** o card não vai para Verified e a correção segue como novo hotfix.

O hotfix é a única exceção à regra de que a `main` só anda de manhã.

## Proibições

- Fast-forward da `main` além do SHA testado (noturno ou hotfix).
- Merge commit na `main`. Se o fast-forward não for possível, o dia fica retido.
- Agir sem a confirmação do usuário (relatório da manhã, hotfix).
- Mover card para Verified sem exit 0 do `bin/day-close` (inclui a CI verde ou vermelha só em jobs conhecidos), ou fora da lista do relatório confirmado.
- Acrescentar linha a `bin/ci-known-red` sem decisão do usuário.
- Apagar branch do dia na mão: quem apaga é o `bin/day-open`.
- `bin/day-close`/`bin/day-open` em app que não está na lista liberada do relatório confirmado, ou `bin/day-open` em app que não foi fechado.
- `push --force` ou `-D` em qualquer branch.
- Rodar teste: a suíte sob demanda é da Testes; o noturno fora do horário, da "Noturno - Test & Report" (a seu pedido ou na reexecução pós-correção).
