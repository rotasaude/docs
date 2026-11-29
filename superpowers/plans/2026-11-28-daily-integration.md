# Integração diária com recorte de testes — plano de implementação

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Validar cada implementação por um recorte de specs escolhido por cobertura, rodar a suíte completa uma vez por noite sobre a branch do dia e publicar a `main` só a partir do SHA testado.

**Architecture:** Esta entrega tem quatro partes:
- **api:** grava, no noturno, um mapa `arquivo de app → specs`, a partir do `Coverage` que o SimpleCov já liga. Um seletor em Ruby puro (`script/test_select.rb`) cruza o diff com esse mapa.
- **raiz do monorepo:** scripts em bash orquestram o ciclo (`bin/day-branch`, `bin/test api --affected`, `bin/nightly`, `bin/day-report`, `bin/day-close`, `bin/day-open`), testados com repos git descartáveis.
- **docs:** os procedimentos das sessões Testes e Integrador.
- **operação:** a transição (Noite 1, replay, primeira manhã).

**Tech Stack:** Ruby 3 + RSpec (api, via `bin/test`); bash, git (`/opt/homebrew/bin/git`), `gh`, launchd (macOS); Docker Compose (`postgres-test`, `api-test`).

**Spec:** `docs/superpowers/specs/2026-11-28-daily-integration-design.md`

## Global Constraints

- Branch do dia: `main-<AAAA-MM-DD>`. Hotfix: `main-hotfix-<referência>`, onde a referência é a issue (ex.: `main-hotfix-api190`).
- Apps do ciclo: `api admin dashboard wpda maintenance campo`. Ficam fora: `signer`, `catalog`, `docs`, `contracts`.
- A `main` só anda por fast-forward até o **SHA testado** (`--ff-only`), nunca por merge commit. A única exceção é o hotfix.
- Push da `main`, branches `main-*` e Verified são **só do Integrador**. Verified só com a CI da `main` verde. CI vermelha na `main` segue o fluxo de hotfix.
- O noturno do api roda com `CI=1` e `RS_COVERAGE_MAP=1`.
- Mapa: `apps/api/log/test-map/api.json`. É regravado só por noturno verde do api.
- Núcleo, sempre no recorte: `spec/invariants`, `spec/architecture`, `spec/security` e `spec/support/*_spec.rb`.
- Espera máxima da fila: padrão de `TEST_QUEUE_TIMEOUT` = `10800`.
- Teste só via `bin/test`. Nunca rodar `rspec` ou `vitest` direto, nem contra o Postgres do host.
- Git sempre por `/opt/homebrew/bin/git` (o `/usr/bin/git` aborta). Nos scripts: `GIT="${GIT:-/opt/homebrew/bin/git}"`.
- Commits em inglês, Conventional Commits com o tipo por extenso. A raiz do monorepo **não é repo git**: os arquivos de `bin/` não são commitados.
- Mudança em `apps/api` é combinada antes com a sessão "API". As suítes do 26c têm prioridade na fila.
- Critério de confiança: 4 semanas seguidas sem escape.

## Review Focus

1. **Worktree com mudança não commitada ou arquivo novo não rastreado** rodando `--affected`: o recorte inclui esses arquivos (teste na Task 5).
2. **Checkout `apps/<app>` sujo, ou numa branch de feature**, quando o `day-open` roda: recusa aquele app e não mexe em nada (teste na Task 9).
3. **Arquivo renomeado ou apagado:** o nome antigo, que ainda está no mapa, continua selecionando os specs dele (teste na Task 2).
4. **Docker parado ou Mac acordando atrasado às 22h:** o noturno tenta de novo uma vez, grava `not_run` com a causa, e o `day-close` recusa (testes nas Tasks 6 e 8).
5. **Shared examples e helpers de `spec/support` executados durante um spec:** o mapa guarda só caminhos `app/` e `lib/`, nunca `spec/` (teste na Task 1).

---

## Fase A — api

Worktree `apps/api/.claude/test-map` (branch `feat/test-impact-map`, a partir de `origin/main`), com `config/master.key` copiada. Antes de começar, avise a sessão "API" por `SendMessage`.

### Task 1: Gravador do mapa de cobertura

**Files:**
- Create: `apps/api/spec/support/coverage_map.rb`
- Test: `apps/api/spec/support/coverage_map_spec.rb`

**Interfaces:**
- Produces:
  - `CoverageMap.enabled?(env = ENV) -> Boolean`: true só com `env["RS_COVERAGE_MAP"] == "1"`.
  - `CoverageMap.touched(before, after, root:) -> Array<String>`: caminhos relativos a `root`, só sob `app/` ou `lib/`, com alguma contagem de linha maior em `after` que em `before`. Aceita o valor como `Array` (modo legado) ou `{lines: Array}`; arquivo ausente em `before` conta como zeros.
  - `CoverageMap::Recorder.new(root:)`:
    - `#record(spec_path, files)` agrega por arquivo de spec; normaliza `./spec/x_spec.rb` → `spec/x_spec.rb`;
    - `#to_h(sha:, generated_at:) -> {"sha"=>, "generated_at"=>, "files"=>{app_path=>[spec_paths ordenados e únicos]}}`;
    - `#write(path, sha:)` grava o JSON com `mkdir_p`.
  - Hooks, registrados só com `enabled?`:
    - `config.before(:context)`: só nos grupos de topo; guarda `Coverage.peek_result`;
    - `config.after(:context)`: chama `record(metadata[:file_path], touched(...))`;
    - `config.after(:suite)`: `write(Rails.root.join("log/test-map/api.json"), sha: ENV.fetch("RS_COVERAGE_SHA", "unknown"))`.

    Usa o `Coverage` que o SimpleCov já iniciou em `spec/spec_helper.rb`. Nunca chama `Coverage.start` de novo.

- [ ] **Step 1: Write the failing tests** em `coverage_map_spec.rb`:
  - `enabled?` é true só para `"1"` e false para `nil`, `""` e `"0"`;
  - `touched` com `before = {"/r/app/models/a.rb"=>[1,0,nil], "/r/app/models/b.rb"=>[0,0]}` e `after = {"/r/app/models/a.rb"=>[1,2,nil], "/r/app/models/b.rb"=>[0,0], "/r/spec/support/x.rb"=>[5], "/r/lib/c.rb"=>{lines: [1]}}`, com `root: "/r"`, devolve `["app/models/a.rb", "lib/c.rb"]`;
  - arquivo que aparece só em `after` com contagem > 0 entra;
  - `Recorder#to_h` agrega dois `record` do mesmo arquivo de app vindos de specs diferentes e ordena: `{"app/models/a.rb"=>["spec/models/a_spec.rb", "spec/requests/a_spec.rb"]}`;
  - `#write` grava um JSON legível com as chaves `sha`, `generated_at` e `files`.
- [ ] **Step 2: Run** `bin/test api -w test-map spec/support/coverage_map_spec.rb`. Expected: `resultado: FALHOU` (`CoverageMap` não definido).
- [ ] **Step 3: Implement** `CoverageMap` e os hooks em `spec/support/coverage_map.rb`.
- [ ] **Step 4: Run** o mesmo comando. Expected: `resultado: ok`.
- [ ] **Step 5: Smoke com a coleta ligada.** Rode `RS_COVERAGE_MAP=1 CI=1 bin/test api -w test-map spec/models/current_spec.rb`; o `bin/test` só repassa essas variáveis depois da Task 5, então antes disso rode com o `-e` manual no `docker compose run`. Expected: `apps/api/.claude/test-map/log/test-map/api.json` existe e lista `app/models/current.rb` → `spec/models/current_spec.rb`.
- [ ] **Step 6: Commit:** `test: record per-spec coverage map behind RS_COVERAGE_MAP`.

### Task 2: Seletor do recorte

**Files:**
- Create: `apps/api/script/test_select.rb`
- Test: `apps/api/spec/script/test_select_spec.rb`

**Interfaces:**
- Consumes: o formato do mapa da Task 1.
- Produces:
  - `TestSelect.call(changed:, map:, root:, routes_diff: "") -> TestSelect::Result`, onde `Result = Struct.new(:full, :specs, :reasons, :map_sha)`:
    - `full`: Boolean;
    - `specs`: caminhos ordenados e únicos, só os que existem em `root`;
    - `reasons`: Array<String>.
  - CLI: `ruby script/test_select.rb --map <json> --root <dir> [--routes-diff <file>] < changed.txt` imprime um JSON `{"full","specs","reasons","map_sha"}` e sai com exit 0. Mapa ausente: imprime `{"error":"sem mapa"}` e sai com exit 2.

**Regras, aplicadas a cada arquivo alterado em ordem.** Basta uma regra de suíte completa para `full = true`.

| Arquivo | Resultado |
|---|---|
| `db/**`, `config/initializers/**`, `config/environments/**`, `config/database.yml`, `config/application.rb`, `config/boot.rb`, `Gemfile`, `Gemfile.lock`, `.rspec`, `spec/support/**`, `spec/spec_helper.rb`, `spec/rails_helper.rb`, `app/models/current.rb`, `app/models/city_connection.rb`, `app/events/platform.rb`, `app/jobs/application_job.rb`, `app/jobs/concerns/**`, `Dockerfile*`, `bin/**` | **full**. Razão: `suíte completa: <arquivo> (transversal)` |
| `**/*.md`, `.github/**`, `.gitignore` | Nada além do núcleo |
| `spec/**/*_spec.rb` | Ele mesmo, se existir |
| `app/**/*.rb` ou `lib/**/*.rb` **no mapa**, mesmo que apagado | Specs do mapa. Razão: `mapa: <arquivo> → N specs` |
| `app/**/*.rb` ou `lib/**/*.rb` fora do mapa, ou no mapa com lista vazia | Specs do diretório espelhado: `app/<tipo>/<ns>/x.rb` → `spec/<tipo>/<ns>/**/*_spec.rb`, e `lib/<ns>/x.rb` → `spec/lib/<ns>/**`. Se vier vazio, `spec/**/<ns>/**/*_spec.rb`; se ainda vazio, **full**. Razão: `sem mapa: <arquivo> → <dir>` |
| `config/routes.rb` | Identificadores das linhas `+` e `-` de `routes_diff` que casam `/\b(?:namespace\|scope\|resources?\|get\|post\|patch\|put\|delete)\s+[:"']?(\w+)/` → `spec/requests/**/*_spec.rb` cujo caminho contém algum deles. Sem identificador ou sem spec: **full** |
| `app/views/<ns>/**` | `spec/requests/<ns>/**/*_spec.rb` e `spec/**/<ns>/**/*_spec.rb`. Vazio: **full** |
| `config/locales/<nome>.*.yml` | Specs cujo caminho contém `<nome>`. Vazio: **full** |
| `lib/tasks/<nome>.rake` | `spec/tasks/<nome>*_spec.rb`. Vazio: **full** |
| `script/<nome>.rb` | `spec/script/<nome>_spec.rb`. Vazio: **full** |
| Qualquer outro | **full**. Razão: `suíte completa: <arquivo> (sem regra — acrescente uma)` |

O núcleo (Global Constraints) entra sempre, com a razão `núcleo`.

- [ ] **Step 1: Write the failing tests.** Use `Dir.mktmpdir` com uma árvore mínima (`spec/invariants/i_spec.rb`, `spec/support/s_spec.rb`, `spec/models/a_spec.rb`, `spec/services/dental/x_spec.rb`, `spec/requests/pharmacy/lookup_spec.rb`) e o mapa `{"sha"=>"abc", "files"=>{"app/models/a.rb"=>["spec/models/a_spec.rb"], "app/models/gone.rb"=>["spec/models/a_spec.rb"]}}`. Exemplos:
  - `app/models/a.rb` → `specs` = `[a_spec, núcleo...]`, `full` false, uma razão `mapa: app/models/a.rb → 1 specs`;
  - `app/models/gone.rb`, que não existe em disco, → `spec/models/a_spec.rb` (renomeado ou apagado);
  - `app/services/dental/novo.rb`, fora do mapa, → `spec/services/dental/x_spec.rb`;
  - `app/services/zzz/novo.rb`, sem spec espelhado, → `full` true;
  - `db/migrate/1_x.rb`, `Gemfile` e `spec/support/foo.rb` → `full` true, com a razão `(transversal)`;
  - `README.md` → só o núcleo;
  - `config/routes.rb` com `routes_diff` `"+    resources :pharmacy\n"` → `spec/requests/pharmacy/lookup_spec.rb`; com `routes_diff` vazio → `full`;
  - `Procfile` → `full`, com a razão `sem regra — acrescente uma`;
  - spec apagado no diff fica fora de `specs`;
  - CLI com `--map` inexistente → exit 2 e `{"error":"sem mapa"}`.
- [ ] **Step 2: Run** `bin/test api -w test-map spec/script/test_select_spec.rb`. Expected: FALHOU.
- [ ] **Step 3: Implement** `TestSelect` e a CLI em `script/test_select.rb`. Ruby puro, sem Rails, como o `script/test_summary.rb`.
- [ ] **Step 4: Run** o mesmo comando. Expected: `resultado: ok`.
- [ ] **Step 5: Commit:** `feat: add coverage-based test selector script`.

### Task 3: Fechar a Fase A pelas regras atuais

- [ ] **Step 1:** Rode os vizinhos diretos: `bin/test api -w test-map spec/script spec/support/coverage_map_spec.rb spec/support/seed_once_spec.rb`. Expected: ok.
- [ ] **Step 2:** Peça a suíte completa à sessão "Testes": `api · test-map/feat/test-impact-map · --full · spec/support novo (transversal)`. Expected: `resultado: ok`. Contagem de exemplos = a da main + os exemplos novos.
- [ ] **Step 3:** Com autorização do usuário nesta janela e combinado com a sessão "API": merge na `main` do api e push. O ciclo ainda não está ligado, então vale a regra de push de hoje.

## Fase B — scripts da raiz

A raiz não é repo git: aqui não há commit. Os testes ficam em `bin/tests/` e cada um monta repos descartáveis.

**Convenções comuns a todos os scripts:**
- Variáveis de ambiente, para os testes:
  - `RS_ROOT`: raiz, padrão o pai de `bin/`;
  - `RS_CYCLE_APPS`: padrão `api admin dashboard wpda maintenance campo`;
  - `RS_TODAY`: padrão `date +%F`;
  - `GIT`;
  - `RS_GH`: padrão `gh`;
  - `RS_BIN_TEST`: padrão `$RS_ROOT/bin/test`.
- Repos em `$RS_ROOT/apps/<app>`; registros em `$RS_ROOT/.test-runs/`.

### Task 4: Harness de teste e `bin/day-branch`

**Files:**
- Create: `bin/tests/run`, `bin/tests/lib.sh`, `bin/tests/test_day_branch.sh`, `bin/day-branch`

**Interfaces:**
- Produces:
  - `bin/tests/lib.sh`:
    - `make_sandbox <apps...>`: exporta `RS_ROOT=$(mktemp -d)`; cria `$RS_ROOT/origin/<app>.git` (bare) e `$RS_ROOT/apps/<app>` (clone com 1 commit em `main`, já publicado);
    - `commit_on <app> <branch> <file> <msg>`;
    - asserções `assert_eq <esperado> <obtido> <nome>`, `assert_contains <texto> <agulha> <nome>` e `assert_exit <código> <nome> -- <cmd...>`.
  - `bin/tests/run [filtro]`: roda cada `bin/tests/test_*.sh`, imprime `ok`/`FALHOU` por teste e sai com exit ≠ 0 se algum falhar.
  - `bin/day-branch <app>`: imprime a `main-AAAA-MM-DD` local mais recente de `apps/<app>`, ignorando `main-hotfix-*`. Sem nenhuma: stderr `sem branch do dia aberta em <app>` e exit 1.

- [ ] **Step 1: Write the failing test** `test_day_branch.sh`:
  - sem branch → exit 1 e a mensagem;
  - com `main-2026-11-27`, `main-2026-11-28` e `main-hotfix-api190` → imprime `main-2026-11-28`.
- [ ] **Step 2: Run** `bin/tests/run day_branch`. Expected: FALHOU (script inexistente).
- [ ] **Step 3: Implement** `bin/day-branch`, ordenando com `for-each-ref --sort=-refname 'refs/heads/main-[0-9]*'`.
- [ ] **Step 4: Run** de novo. Expected: ok.

### Task 5: `bin/test`: variáveis repassadas, id da rodada, espera da fila e `api --affected`

**Files:**
- Modify: `bin/test`, nestes pontos:
  - `QUEUE_TIMEOUT` (linha 27);
  - `TS` (linha 34);
  - o `docker compose run` do api (~linha 182);
  - o parse de argumentos.
- Create: `bin/tests/test_bin_test_affected.sh`

**Interfaces:**
- Consumes: `bin/day-branch` (Task 4) e `script/test_select.rb` (Task 2).
- Produces:
  - Padrão de `TEST_QUEUE_TIMEOUT` = `10800`.
  - `TS="${RS_TEST_RUN_ID:-$(date +%Y%m%d-%H%M%S)}"`: com isso, o JSON do api fica em `apps/api/log/test-runs/$RS_TEST_RUN_ID.json`.
  - O `docker compose run` do api acrescenta `-e CI -e RS_COVERAGE_MAP -e RS_COVERAGE_SHA` quando cada uma estiver definida no host.
  - `bin/test api [-w <wt>] --affected`:
    1. `base=${RS_AFFECTED_BASE:-$(bin/day-branch api)}`;
    2. dir = `apps/api` ou `apps/api/.claude/<wt>`;
    3. `changed` = `git diff --name-only $(git merge-base HEAD $base)` (inclui o que ainda não foi commitado) mais `git ls-files --others --exclude-standard`;
    4. `routes_diff` = `git diff -U0 <merge-base> -- config/routes.rb`;
    5. `ruby apps/api/script/test_select.rb --map apps/api/log/test-map/api.json --root <dir> --routes-diff <tmp>`.
  - **Resultados possíveis:**
    - exit 2 do seletor: imprime `resultado: NÃO RODOU (sem mapa: use as regras atuais, exit 5)` e sai com exit 5;
    - `full`: imprime as razões e `resultado: NÃO RODOU (recorte exige suíte completa: peça à sessão Testes, exit 4)`, e sai com exit 4;
    - senão: imprime `recorte: <N> arquivos (<m> mapa, <k> núcleo, <o> outros) · mapa <generated_at[0,10]> @ <map_sha[0,7]>` e até 20 razões, e segue o caminho normal com `ARGS=specs`.
  - **Registro:** depois de rodar, acrescenta uma linha em `.test-runs/recortes/$(date +%F).jsonl`:
    `{"ts","app":"api","worktree","head_sha","dirty":bool,"base","changed":[],"specs":[],"reasons":[],"exit":N}`.
    A linha é gravada inclusive nos casos de exit 4 e 5.

- [ ] **Step 1: Write the failing tests** `test_bin_test_affected.sh`, com sandbox de `apps/api` contendo `script/test_select.rb` (cópia real), um mapa e `RS_BIN_TEST_RUNNER` apontando para um stub no lugar do `docker compose run`. **Cenários:**
  - arquivo do mapa alterado e commitado → o stub recebe os specs do mapa mais o núcleo, e a saída contém `recorte: `;
  - arquivo novo **não rastreado** → entra no `changed` registrado;
  - mudança em `db/migrate/x.rb` → exit 4, a linha `NÃO RODOU (recorte exige suíte completa`, e o stub não é chamado;
  - sem mapa → exit 5;
  - cada execução acrescenta 1 linha válida (JSON) no `.jsonl` do dia, com `dirty` correto.

  Para o stub: o `docker compose run` passa a ser chamado por `${RS_BIN_TEST_RUNNER:-docker compose}`. É o único ponto de injeção.
- [ ] **Step 2: Run** `bin/tests/run bin_test_affected`. Expected: FALHOU.
- [ ] **Step 3: Implement** as mudanças no `bin/test`. Atualize também o cabeçalho de uso (linhas 5–7) com `--affected`.
- [ ] **Step 4: Run** `bin/tests/run`. Expected: tudo ok.
- [ ] **Step 5: Regressão real.**
  - Rode `bin/test api spec/lib/test_database_suffix_spec.rb` e `bin/test dashboard`. Expected: o resumo de sempre e `resultado: ok`.
  - Rode `RS_AFFECTED_BASE=main bin/test api -w test-map --affected`, depois que a Task 1 tiver gerado um mapa de smoke. Expected: `recorte:` impresso.

### Task 6: `bin/nightly`

**Files:**
- Create: `bin/nightly`, `bin/tests/test_nightly.sh`

**Interfaces:**
- Consumes: `bin/day-branch`, e `bin/test` com `RS_TEST_RUN_ID`, `CI`, `RS_COVERAGE_MAP` e `RS_COVERAGE_SHA` (Task 5).
- Produces:
  - **`bin/nightly`, modo normal**, para cada app de `RS_CYCLE_APPS`:
    - `branch=$(bin/day-branch app)`. Sem branch, ou com `sha == main`: `"skipped": true`.
    - Registra `sha`, `main_sha` e `commits` (`git log --format='%H%x09%s' main..sha`).
    - `git push origin <sha>:refs/heads/<branch>`. Falha de push vai para `"push_error"` e o teste roda assim mesmo.
    - Worktree do noturno no SHA (detached): `apps/api/.claude/nightly`, com `config/master.key` copiada; para os outros apps, `.worktrees/nightly-<app>`. Cria se não existir; senão, `checkout --detach <sha>`.
    - **api:** `CI=1 RS_COVERAGE_MAP=1 RS_COVERAGE_SHA=<sha> RS_TEST_RUN_ID=nightly-<data>-api bin/test api -w nightly --full`.
    - **Os outros apps:** `bin/test <app> -w nightly-<app>`.
    - **Falha de infraestrutura:** exit 3, ou saída com `NÃO RODOU`, `não rodou` ou `não subiu`. Tenta de novo uma vez depois de 60 s (`RS_RETRY_SLEEP`, padrão 60). Na segunda falha: `"verdict":"not_run"` e `"cause"` com as últimas 5 linhas.
    - **api vermelho:** cada arquivo com falha no JSON roda de novo isolado (`RS_TEST_RUN_ID=nightly-<data>-iso-<n> CI=1 bin/test api -w nightly <arquivo>`). Exit 0 marca `"isolated":"suite_only"`; ≠ 0 marca `"also_isolated"`. O veredito não muda.
    - **api verde:** copia `apps/api/.claude/nightly/log/test-map/api.json` para `apps/api/log/test-map/api.json` e registra `"map_updated": true`.
  - **`bin/nightly --map-only`:** só o api, no SHA da `main`, sem push. O mapa é copiado se a rodada for verde. É o modo da Noite 1.
  - **Resultado** em `.test-runs/nightly/<RS_TODAY>.json`:
    ```json
    {"date":"2026-11-28","started_at":"…","finished_at":"…","mode":"normal|map_only","map_updated":true,
     "apps":{"api":{"skipped":false,"branch":"main-2026-11-28","sha":"…","main_sha":"…","pushed":true,
       "verdict":"ok|failed|not_run","exit":0,"examples":13861,"duration_s":6240,
       "failures":[{"file":"spec/…_spec.rb","line":88,"message":"…","isolated":"also_isolated|suite_only"}],
       "commits":[{"sha":"…","subject":"…"}],"log":".test-runs/…","cause":null}}}
    ```
    - `examples`, `duration_s` e `failures` vêm do JSON do rspec (`apps/api/log/test-runs/<RS_TEST_RUN_ID>.json`).
    - Nos frontends e no campo: `verdict` pelo exit, e `failures` = `[]`, com o veredito valendo pelo `bin/test` (call do Claude: a verificação isolada fica só no api).
  - **Saída** de `bin/nightly`: exit 0 quando nada ficou `not_run`; senão, exit 1.

- [ ] **Step 1: Write the failing tests** `test_nightly.sh`, com sandbox de `api` e `dashboard` e `RS_BIN_TEST` como stub. O stub grava as chamadas recebidas e devolve exit e JSON por cenário.
  - **Cenários:**
    - app sem commit na branch → `skipped`, sem push e sem chamada ao stub;
    - api com commit → push feito (a branch existe no bare), stub chamado com `CI=1 RS_COVERAGE_MAP=1` e `RS_COVERAGE_SHA=<sha>`, e `verdict` `ok`;
    - stub com falha em 1 arquivo, e o arquivo isolado também falhando → `failures[0].isolated == "also_isolated"` e `map_updated` false;
    - stub com exit 3 duas vezes → `not_run` com `cause` e exit 1; exit 3 uma vez seguido de ok → `ok`;
    - commit feito depois do SHA registrado → fora de `commits`;
    - `--map-only` → nenhum push, só o api.
  - `RS_RETRY_SLEEP=0` nos testes.
- [ ] **Step 2: Run** `bin/tests/run nightly`. Expected: FALHOU.
- [ ] **Step 3: Implement** `bin/nightly`. Monte o JSON com `ruby -rjson`, como o `test_summary.rb`: o jq não é garantido no host.
- [ ] **Step 4: Run** `bin/tests/run`. Expected: ok.

### Task 7: `bin/day-report`

**Files:**
- Create: `bin/day-report`, `bin/tests/test_day_report.sh`

**Interfaces:**
- Consumes:
  - o JSON do noturno (Task 6);
  - os `.test-runs/recortes/*.jsonl` (Task 5);
  - o mapa (Task 1).
- Produces: `bin/day-report [<nightly.json>]` (padrão: o mais recente em `.test-runs/nightly/`) imprime o bloco da §8.1 do design. **Regras:**
  - **Recortes do dia:** as linhas `.jsonl` com `ts` entre o `started_at` do noturno anterior e o deste.
  - **Merges sem recorte:** os commits de `git rev-list --no-merges main..sha` que não são ancestrais (`merge-base --is-ancestor`) de nenhum `head_sha` de recorte com `exit == 0` e `dirty == false`.
  - **Escapes:** as falhas `also_isolated` cujo `file` não está na união dos `specs` dos recortes do dia. **Flaky:** a contagem de `suite_only`.
  - **Fora do dia:** `git rev-list --count <sha>..<branch>`, contado agora.
  - **Merge suspeito** para cada falha: os commits do dia que alteraram algum arquivo cujo mapa lista o spec que falhou.
  - **Mapa:** número de specs distintos no mapa. **Arquivos novos sem cobertura:** os `.rb` em `git ls-tree -r --name-only <sha> app lib` que não estão em `files`.
  - **`Liberado para push: sim`** só se todo app não pulado tiver `verdict == "ok"`.
  - A linha de cards sai sempre como `cards para Verified: (sessão Testes)`. Quem preenche é a sessão Testes.

- [ ] **Step 1: Write the failing tests** `test_day_report.sh`, com sandbox, um noturno verde e outro vermelho, recortes e mapa montados à mão. **Asserções:**
  - verde → contém `· verde`, `escapes: 0` e `Liberado para push: sim`;
  - vermelho com falha `also_isolated` fora dos recortes → `ESCAPE: spec/…` e `Liberado para push: NÃO`;
  - falha `suite_only` → `flaky: 1` e não conta como escape;
  - commit sem recorte → `merges sem recorte: 1`, com o SHA curto listado;
  - app `not_run` → `NÃO RODOU` com a causa, e `Liberado para push: NÃO`.
- [ ] **Step 2: Run** `bin/tests/run day_report`. Expected: FALHOU.
- [ ] **Step 3: Implement** `bin/day-report`, em bash com `ruby -rjson` para os JSON.
- [ ] **Step 4: Run** `bin/tests/run`. Expected: ok.

### Task 8: `bin/day-close`

**Files:**
- Create: `bin/day-close`, `bin/tests/test_day_close.sh`

**Interfaces:**
- Consumes: o JSON do noturno (Task 6).
- Produces: `bin/day-close [<nightly.json>]`. O padrão é o mais recente, e só o mais recente vale (design §5.1).
  1. **Pré-condição:** todo app não pulado com `verdict == "ok"`. Senão, exit 2 e `dia retido: noturno não verde`.
  2. **Preflight de todos os apps antes de qualquer push:**
     - `git fetch origin`;
     - `merge-base --is-ancestor origin/main <sha>`. Se falhar: exit 3 e `dia retido: main à frente do SHA testado em <app>`;
     - `main` local igual a `origin/main` ou ancestral dele. Senão: exit 3.
  3. **Para cada app:**
     - `git push origin <sha>:refs/heads/main`;
     - atualiza a `main` local: `git fetch . <sha>:main`, ou `merge --ff-only <sha>` se a `main` estiver em uso no checkout.
  4. **CI**, para cada app publicado:
     - `$RS_GH run list -R <owner/repo de origin> --branch main --commit <sha> --json databaseId,status,conclusion`, consultado a cada 15 s por até 10 min;
     - depois `$RS_GH run watch <id> -R … --exit-status`, com teto de 60 min;
     - registra `ci: green|red|timeout`.
  5. **Saída e registro:**
     - imprime `<app>: main ← <sha7> · push ok · CI verde|VERMELHA|sem resposta`;
     - grava `.test-runs/nightly/<date>.close.json`: `{"apps":{"api":{"sha","pushed":true,"ci":"green"}}}`;
     - exit 0 se toda CI estiver verde; senão, exit 4 com `cards NÃO vão para Verified: corrigir por hotfix`.
  - Não apaga branch: quem apaga é o `day-open` (Task 9). Assim os commits de depois das 22h são levados antes de a branch sumir. É um refinamento do §5.1 do design: o passo de apagar sai do fechamento e vai para a abertura.

- [ ] **Step 1: Write the failing tests** `test_day_close.sh`, com sandbox e `RS_GH` como stub que devolve um run `success` ou `failure`. **Cenários:**
  - noturno verde → `origin/main` == SHA testado, `main` local == SHA e exit 0;
  - commit depois do SHA na branch do dia → `origin/main` == SHA testado, **não** a ponta;
  - noturno vermelho ou `not_run` → exit 2 e `origin/main` inalterado;
  - commit direto em `origin/main` (hotfix depois do congelamento) → exit 3 e nenhum app publicado, nem os outros;
  - CI `failure` → exit 4 e o `.close.json` com `"ci":"red"`.
- [ ] **Step 2: Run** `bin/tests/run day_close`. Expected: FALHOU.
- [ ] **Step 3: Implement** `bin/day-close`.
- [ ] **Step 4: Run** `bin/tests/run`. Expected: ok.

### Task 9: `bin/day-open`

**Files:**
- Create: `bin/day-open`, `bin/tests/test_day_open.sh`

**Interfaces:**
- Consumes: `bin/day-branch` (Task 4).
- Produces: `bin/day-open`, para cada app do ciclo, com `new=main-$RS_TODAY`:
  - `new` já existe → `<app>: já aberta`, e segue para o próximo app;
  - checkout `apps/<app>` com `git status --porcelain` não vazio, ou numa branch que não é `main` nem a `main-*` anterior → recusa o app (`<app>: checkout sujo ou em <branch>`) e não mexe nele;
  - `prev=$(bin/day-branch app)`, se houver. Se a `main` não for ancestral de `prev` → recusa o app (`<app>: dia anterior não fechado`);
  - cria `new` na `main`. Se `prev` estiver à frente da `main`: `git branch -f new prev`, que é o fast-forward dos commits de depois das 22h;
  - `git switch new` no checkout;
  - apaga `prev`, se houver: localmente (`branch -D`, depois de confirmar com `merge-base --is-ancestor prev new`) e no origin (`push origin --delete prev`, se `ls-remote --heads` a encontrar);
  - saída: exit 0 se nenhum app foi recusado; senão, exit 1 com a lista.

- [ ] **Step 1: Write the failing tests** `test_day_open.sh`. **Cenários:**
  - primeira abertura, sem `prev` → `main-<hoje>` == `main` e checkout nela;
  - `prev` já fechado (`main` == `prev`) → `prev` apagado, local e no bare;
  - `prev` com 1 commit depois do SHA fechado → `new` contém o commit e `prev` é apagado;
  - `main` não ancestral de `prev` → recusado e nada criado;
  - checkout com arquivo modificado → recusado, sem `switch` e o arquivo intacto;
  - checkout numa branch de feature → recusado;
  - segunda execução no mesmo dia → `já aberta`, sem mudança.
- [ ] **Step 2: Run** `bin/tests/run day_open`. Expected: FALHOU.
- [ ] **Step 3: Implement** `bin/day-open`.
- [ ] **Step 4: Run** `bin/tests/run`. Expected: tudo ok.

## Fase C — procedimentos e regras

### Task 10: Procedimentos das sessões no `docs`

**Files:**
- Create:
  - `docs/operacao/sessoes/testes.md`
  - `docs/operacao/sessoes/integrador.md`
  - `docs/hotfixes/_modelo.md`
- Modify: `docs/superpowers/specs/2026-10-20-dedicated-test-runner-design.md` (nota de revisão nas §4.6 e §4.7, apontando para o design de 2026-11-28).

**Conteúdo exigido:**
- **`testes.md`:**
  - o que roda: suíte completa para transversais e hotfix (pedidos no formato `app · worktree/branch · escopo · motivo`);
  - rotina da manhã: `bin/day-report`, completar `cards para Verified` com os cards em Done do Project #1 cujos commits estão em `commits`, e apresentar ao usuário;
  - nunca investiga sem pedido, nunca faz push.
- **`integrador.md`:**
  - **Manhã, só depois da confirmação do usuário:**
    1. `bin/day-close`;
    2. com exit 0, mover os cards listados para Verified (`gh project item-edit`, Status `Verified`);
    3. com exit 4, não mover e abrir o hotfix;
    4. `bin/day-open`.
  - **Hotfix:** os comandos exatos para:
    1. fast-forward de `main-hotfix-<ref>` na `main` e push;
    2. merge em `$(bin/day-branch <app>)` no checkout;
    3. apagar a branch de hotfix, local e no origin;
    4. gravar a nota a partir de `_modelo.md`.
  - **Proibições:** fast-forward além do SHA testado, merge commit na `main`, agir sem confirmação.
- **`_modelo.md`:** os campos fixos do §7 do design (motivo e impacto, card, commit na `main`, resultado da suíte completa, confirmação do merge na branch do dia).

- [ ] **Step 1:** Escreva os quatro arquivos.
- [ ] **Step 2:** Confira que todo comando citado existe com essa interface: compare com os blocos Interfaces das Tasks 4–9.
- [ ] **Step 3: Commit** no repo `docs`: `docs: add daily integration session procedures and hotfix note template`. Antes de commitar, confira `git status` e `git log origin/main..main`, pela regra de sessões paralelas.

### Task 11: Regras escritas, agendamento e memória

**Files:**
- Modify:
  - `CLAUDE.md` da raiz, seção `## Testes`;
  - memórias `sessoes-paralelas-no-push.md`, `grupo-de-sessoes-por-app.md` e `bin-test-runner.md`, mais o `MEMORY.md`.
- Create: `~/Library/LaunchAgents/solutions.ioit.rotasaude.nightly.plist`.

- [ ] **Step 1:** Prepare o texto novo da seção `## Testes`, **marcado como "vigente a partir de <data da Task 12, Step 4>"**. Até lá, a seção atual continua valendo. O texto novo traz:
  - recorte (`bin/test api --affected`);
  - a tabela de regras da Task 2;
  - os portões (§5.2 do design);
  - os papéis da Testes e do Integrador;
  - o `bin/day-branch` como base dos worktrees;
  - a regra do noturno vermelho: só a correção entra na branch do dia até o noturno seguinte ficar verde.
- [ ] **Step 2:** Prepare o plist, sem instalar ainda:
  - `StartCalendarInterval` às 22:00;
  - `ProgramArguments` = `[<raiz>/bin/nightly]`;
  - `EnvironmentVariables.PATH` = `/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin`;
  - `StandardOutPath` e `StandardErrorPath` = `<raiz>/.test-runs/nightly/launchd.log`.
- [ ] **Step 3: Pedir permissão ao usuário** (configuração persistente do sistema). Com o sim:
  - `launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/solutions.ioit.rotasaude.nightly.plist`;
  - o usuário roda, ele mesmo, `sudo pmset repeat wakeorpoweron MTWRFSU 21:55:00`.
- [ ] **Step 4:** Atualize as memórias:
  - o push da `main` passa a ser só do Integrador;
  - o papel novo da Testes e a sessão Integrador;
  - o recorte e o noturno.

## Fase D — transição

### Task 12: Noite 1, replay e primeira manhã

- [ ] **Step 1: Noite 1.** Às 22h, rode `bin/nightly --map-only` (manual ou pelo launchd). Expected: api verde, `map_updated: true` e `apps/api/log/test-map/api.json` com cerca de 1.550 specs distintos.
- [ ] **Step 2: Replay** das 9 suítes completas vermelhas de 14/11 a 27/11. Para cada uma:
  1. pegue o worktree pelo nome `.test-runs/api-<wt>-<TS>.log` e os arquivos que falharam pelo JSON da mesma hora em `apps/api/log/test-runs/`;
  2. ache no `git log` da main do api o merge da branch daquele worktree que veio depois da rodada, e use `diff = merge-base..ponta da branch`;
  3. rode `ruby apps/api/script/test_select.rb` com esse diff e o mapa da Noite 1;
  4. registre em `evidencias/2026-11-<dd>-replay-seletor.md` uma linha `rodada · worktree · spec que falhou · selecionado? · regra`.

  Caso não reconstruível vira `não reconstruível`. Cada spec que falhou e não foi selecionado ganha regra nova na Task 2: TDD, commit no api e suíte completa pelas regras atuais.
- [ ] **Step 3:** Inicie a sessão fixa "Integrador" (Sonnet), com o `docs/operacao/sessoes/integrador.md` como instrução. Use `start_session`, com o pedido feito ao usuário.
- [ ] **Step 4: Primeira manhã.** O Integrador roda `bin/day-open`. Expected: `main-<hoje>` em todos os apps do ciclo, e os checkouts nela. Troque a seção `## Testes` do `CLAUDE.md` pelo texto da Task 11, avise todas as sessões do grupo por `SendMessage` e marque o início das 4 semanas de medição de escapes.
- [ ] **Step 5:** Às 22h do mesmo dia, o primeiro noturno normal. Na manhã seguinte, `bin/day-report` pela Testes. Expected: o relatório no formato da §8.1, e o ciclo completo rodado uma vez.
