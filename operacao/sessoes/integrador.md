# Sessão "Integrador" — procedimento

Design: `superpowers/specs/2026-11-28-daily-integration-design.md` (§5, §7, §8).
Modelo: Sonnet. O trabalho é seguir este procedimento.

É a única sessão que escreve na `main` e nas branches `main-*` dos apps do ciclo (api, admin, dashboard, wpda, maintenance, campo). Todos os comandos rodam na raiz do monorepo.

## Manhã

**Só depois de o usuário confirmar o relatório apresentado pela Testes.** Sem confirmação, não faça nada.

1. Feche o dia:

   ```
   bin/day-close
   ```

   Faz fast-forward exato da `main` até o SHA testado, empurra e espera a CI da `main` de cada app publicado. Registra `.test-runs/nightly/<data>.close.json`.

2. Veja o exit:

   | Exit | Significado | O que fazer |
   |---|---|---|
   | 0 | Tudo verde (CI incluída) | Passo 3 |
   | 2 | Noturno não verde ou ausente (`dia retido`) | Nada é publicado. Avise o usuário e pare. Não rode `bin/day-open` |
   | 3 | Preflight ou push falhou (`main à frente do SHA testado`, fetch, main local divergente, push) | Dia retido. Avise o usuário com a mensagem e pare. Não rode `bin/day-open`. Se o push falhou no meio, os apps anteriores já foram publicados: diga quais |
   | 4 | CI da `main` não verde (`cards NÃO vão para Verified`) | Passo 4 |

3. **Exit 0:** mova para Verified os cards listados no relatório confirmado.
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

4. **Exit 4:** **não mova nenhum card.** O push já foi feito e a `main` está com CI vermelha. Registre no próximo relatório, avise o usuário e a sessão dona do app. A correção segue o fluxo de hotfix (abaixo), com card próprio.

5. Abra o dia seguinte, só com exit 0 do passo 1 ou com o exit 4 já tratado:

   ```
   bin/day-open
   ```

   Cria `main-<hoje>` em todos os apps, leva para ela os commits de depois do SHA testado, troca o checkout e apaga a branch do dia anterior (local e origin).
   - Exit 0: cada app imprime `<app>: aberta main-<hoje>`.
   - Exit 1: `recusados: <apps>` no stderr, com o motivo de cada um na saída: checkout sujo ou fora de `main`, main local diferente de `origin/main`, `origin/<anterior>` com commits que a branch local não tem, ou falha ao apagar a anterior. Nada é perdido. Não force: avise o usuário com a lista e o motivo, e a sessão dona do app resolve.

Em noturno vermelho (exit 2), a branch aberta continua a mesma e não há `day-open`.

## Hotfix

Pré-requisitos: a sessão dona criou `main-hotfix-<ref>` a partir da `main` (`<ref>` = número da issue, ex. `main-hotfix-api190`) e a Testes rodou a suíte completa **sobre ela**, informando o SHA testado. O usuário confirmou.

Variáveis do exemplo: `APP=api`, `REF=api190`, `SHA=<SHA testado pela Testes>`.

1. **Fast-forward da `main` até o SHA testado e push.** Confira que o SHA é a ponta testada e que a `main` não andou:

   ```
   git -C apps/$APP fetch origin
   git -C apps/$APP rev-parse main-hotfix-$REF
   git -C apps/$APP merge-base --is-ancestor main origin/main
   git -C apps/$APP merge-base --is-ancestor origin/main $SHA
   ```

   O primeiro deve imprimir o `$SHA`. Se não imprimir, ou se um `is-ancestor` falhar (exit 1), pare e avise: há commit não testado, ou a `main` andou. Se estiver tudo certo:

   ```
   git -C apps/$APP fetch . $SHA:main
   git -C apps/$APP push origin $SHA:refs/heads/main
   git -C apps/$APP rev-parse origin/main
   ```

   `fetch .` só aceita fast-forward. O checkout do app está na branch do dia, não na `main`. O último comando (após `fetch origin`) deve imprimir `$SHA`.

2. **Merge na branch do dia**, no checkout (`apps/$APP`, que `bin/day-open` deixa na branch do dia):

   ```
   test "$(git -C apps/$APP branch --show-current)" = "$(bin/day-branch $APP)"
   git -C apps/$APP merge --no-ff main-hotfix-$REF
   ```

   O `test` tem de sair com 0 (checkout na branch do dia) e o checkout deve estar limpo. Com conflito, pare e avise: não resolva sozinho.
   O hotfix na branch do dia garante que o noturno seguinte contenha a `main`, e o fast-forward do `day-close` volte a funcionar.

3. **Apague a branch de hotfix**, local e no origin:

   ```
   git -C apps/$APP branch -d main-hotfix-$REF
   git -C apps/$APP push origin --delete main-hotfix-$REF
   ```

   Se a branch nunca foi publicada, o segundo comando falha com "remote ref does not exist": sem problema. Não use `-D`: `-d` recusa se a branch não está integrada.

4. **Grave a nota** a partir de `hotfixes/_modelo.md`, no repo `docs`, em `hotfixes/<AAAA-MM-DD>-<ref>.md` (ex.: `hotfixes/2026-11-29-api190.md`). Preencha todos os campos e commite no `docs` (`docs: add hotfix note <ref>`).

5. A CI da `main` roda no push do passo 1. Se ficar vermelha, não há Verified para o card: a correção segue como novo hotfix.

O hotfix é a única exceção à regra de que a `main` só anda de manhã.

## Proibições

- Fast-forward da `main` além do SHA testado (noturno ou hotfix).
- Merge commit na `main`. Se o fast-forward não for possível, o dia fica retido.
- Agir sem a confirmação do usuário (relatório da manhã, hotfix).
- Mover card para Verified sem exit 0 do `bin/day-close` (inclui a CI verde), ou fora da lista do relatório confirmado.
- Apagar branch do dia na mão: quem apaga é o `bin/day-open`.
- `push --force` ou `-D` em qualquer branch.
- Rodar teste: pedido à Testes.
