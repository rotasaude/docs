# Módulo 26b — Contratos entre apps

**Fonte única** do que o api, o dashboard, o maintenance e o contracts combinam no 26b. As linhas do §12 prevalecem sobre o texto das seções anteriores. Os planos (`-api.md`, `-dashboard.md`, `-maintenance.md`, `-contracts-repo.md`) seguem este documento. Uma divergência vai para "Divergências propostas ao contrato" no plano, e a decisão volta aqui como Q-n.

- **Spec:** `docs/superpowers/specs/2026-11-25-module-26b-apac-oci-aih-design.md`, aprovada em 2026-11-25 com as decisões 1–22.
- **Pesquisa:** `docs/pesquisa/2026-11-24-apac-oci-teto-mac-26b.md`, achados 1–18.
- **Base:** 26a (ADR 0044), 26c (contrato de 2026-11-25), 22 (faturamento) e 19b (assinatura). Nada deles muda, salvo o que este documento diz.

**Convenções herdadas:**
- erros `{ "error" }` com `path`;
- step-up `401 mfa_required`;
- `403 feature_disabled` com `feature`;
- listas `{ items, next_before }`;
- `expected_version` → 409 `<entidade>_changed`;
- laudo, CID e justificativa só no corpo: nunca em log, URL, evento ou lista.

**Bases:** origin/main no dia da Task 0. O 26b é executado depois dos insumos do 27, que vêm depois do 26c (ordem do usuário: 27b → 26c → insumos → 26b).

**Valores fixos:**

| Item | Valor |
|---|---|
| Porta do api | 3064 |
| Vite do dashboard | 5225 |
| maintenance | 5177 |
| Migrações | as seguintes às do 26c, de cidade e de plataforma (confira na Task 0) |
| Branch | `feat/mod-26b-apac` |
| Worktrees | `apps/api/.claude/mod26b` (com `master.key`) e `rota-saude/.worktrees/<repo>-mod26b` |
| Testes | `bin/test api -w mod26b …`, `bin/test <app> -w <repo>-mod26b …`; suíte completa pela sessão "Testes" |
| Contracts | o esquema canônico do laudo entra no domínio `clinical`, como MINOR `clinical-v1.3.0` |

**Task 0 do api: o que precisa existir antes de seguir.** Sem estes três itens a execução para:
1. o layout do arquivo de APAC do SIA (FTP do DATASUS), com a versão;
2. o algoritmo do dígito verificador do número de APAC e de AIH;
3. o ZIP completo da SIGTAP da competência, com `tb_financiamento`, `rl_procedimento_compativel`, `rl_procedimento_habilitacao`, `tb_detalhe`, `VL_SH` e `VL_SP`.

O download desses arquivos precisa da autorização do usuário. Eles ficam em `vendor/regulation/<data>/`, com `SOURCE` e SHA-256, como a pasta do 26a.

**Mudança transversal.** O 26b toca:
- a SIGTAP da plataforma;
- a regra G11;
- o `Authorize` do 26a;
- o faturamento do 22 (`performed_procedures`, `BpaFile`, `Critic`);
- o signer;
- o envio ao MIRA (26c);
- o contracts.

A suíte completa do api é obrigatória.

## 1. Interruptor

`care_regulation_apac`, com o rótulo "Regulação por laudo (APAC, OCI e AIH)" e `requires: %w[feature:care_regulation sigtap_billing_data]`:
- `sigtap_billing_data` = existe uma release SIGTAP ativa com financiamento carregado (`missing`: `sigtap_billing_data_missing`).
- Sem o interruptor, o 26a continua como está e o pedido por laudo é recusado com 422 `invalid_target`.
- O teto em dinheiro (§4) vale com o interruptor ligado. Ele vale também para os pedidos BPA, quando há FPO.

## 2. SIGTAP completa (plataforma)

- **`sigtap_procedures` ganha colunas:** `amount_sh_cents`, `amount_sp_cents` e `financing_code` (tb_financiamento: `01` atenção básica, `04` FAEC, `06` MAC etc., com o nome em `sigtap_financings`).
- **Tabelas novas:**
  - `sigtap_financings` (código, nome, por release);
  - `sigtap_procedure_compatibilities` (principal, secundário, registro, tipo de compatibilidade, quantidade);
  - `sigtap_procedure_habilitations` (procedimento, habilitação);
  - `sigtap_attribute_catalog` (tb_detalhe, código e nome).
- **`Terminology::SigtapReader`** lê os arquivos novos. Todos são opcionais na leitura, mas o `sigtap_billing_data` só vale quando o financiamento entrou.

## 3. Pedido por laudo

**Alvo (G11, segundo caminho).** `config/regulation/procedures.yml` ganha:
- `apac_instruments: ["06"]` → `authorization_kind` `apac`;
- `aih_instruments` (os códigos de AIH da tb_registro, conferidos na Task 0) → `aih`;
- `oci_group: "09"` → `oci`.

`CareRegulation::Targets.resolve_procedure` aceita esses alvos com o interruptor ligado. O BPA continua na regra de hoje (`authorization_kind` `bpa`).

**`regulation_requests` ganha** `authorization_kind` (`bpa` | `apac` | `oci` | `aih`, padrão `bpa`).

**Tabela nova `regulation_laudos`** (1:1 com o pedido, cifrada):
- `clinical_summary` (20–4000), `cid_principal`, `cid_secondary` (opcional), `findings` (opcional);
- AIH: `character` (`elective` | `urgent`), `clinic` (código da clínica do SIH);
- `version`.

**Tabela nova `regulation_requested_procedures`:**
- `regulation_request_id`, `sigtap_code`, `role` (`principal` | `secondary`), `quantity`, `performed_at`;
- `performed_source` (`performed_procedure` | `manual`), `performed_procedure_id`.

**Rotas:** o `POST/PATCH consultations/:id/regulation_requests` aceita `authorization_kind`, `laudo` e `procedures`.

**Regras do OCI:**
- O principal é do grupo 09.
- Há pelo menos 2 secundários.
- Os secundários seguem as compatibilidades da SIGTAP (`sigtap_procedure_compatibilities`).

Sem compatibilidade, a recusa é 422 `incompatible_secondary` (`path` `procedures[i]`).

## 4. Autorização numerada e teto

**Faixas** (`authorization_number_ranges`, da cidade):
- `kind` (`apac` | `aih`), `fifth_digit` (APAC 2, 7, 6, 9; AIH 1, 5, 8), `year`;
- `first_number`, `last_number` e `next_number` (sem o dígito verificador);
- `active`, `created_by_user_id`.

As faixas são gravadas pelo `municipal_admin`, com step-up. Duas faixas não podem se sobrepor.

**Número:** `Regulation::AuthorizationNumber.next!(kind:, fifth_digit:)` trava a faixa (`FOR UPDATE`), monta UF + ano + tipo + sequencial e o dígito verificador (Task 0), e avança `next_number`.
- Faixa esgotada → 409 `number_range_exhausted`.
- O número é único na cidade (índice único em `regulation_authorizations.number`).

**`regulation_authorizations` ganha colunas:**
- `number` (13), `authorization_kind`, `stage` (`issued` | `awaiting_review` | `review_denied`);
- `valid_from_competence`, `valid_until_competence` (APAC Única e OCI: 2 competências; AIH: até 3 depois da alta);
- `financing` (`mac` | `faec` | `credits`, com `faec_program`), `fpo_line_id`, `reserved_cents`;
- `authorizer_professional_id`, `ceiling_override_reason` (cifrado).
- O `care_offer_id` continua obrigatório, porque a vaga é a oferta (decisão 17).

**Espelho da FPO:**
- **`fpo_lines`** (da cidade): `competence`, `care_provider_id`, `level` (`procedure` | `organization_form` | `subgroup` | `group`), `code`, `financing`, `faec_program`, `quantity`, `amount_cents`, `version`.
  - É único por (competência, prestador, nível, código, financiamento, programa).
  - É importado por CSV no dashboard (área de conferência e aplicação com step-up, como o saldo inicial do 27b) ou editado linha a linha.
- **`fpo_reservations`:** `fpo_line_id`, `regulation_authorization_id`, `competence`, `cents`, `quantity`, `released_at`, `moved_to_reservation_id`.

**`Authorize` estendido**, nesta ordem de travas: oferta → linha da FPO → faixa → pedido.
1. Ele confere o autorizador (APAC/AIH): CBO do vínculo ativo começando por `2`, nível superior; vínculo ativo numa unidade da cidade; e não pode ser o solicitante. Fora disso, 403 `authorizer_not_allowed`.
2. Escolhe a linha da FPO, a mais específica (procedimento → forma → subgrupo → grupo), para a competência prevista, o prestador e o financiamento escolhido. O padrão do financiamento vem do `financing_code` do SIGTAP.
3. Reserva `valor SIGTAP (SA + SH + SP) × quantidade`. Sem saldo, 409 `ceiling_exhausted`. Com `ceiling_override_reason` e o papel `care_regulator`, passa com step-up, marcado.
4. Tira o número (modo "antes") ou deixa `stage` `awaiting_review` (modo "depois", §5).

- **Onde vale o teto:** prestadores `own`, `contracted` e `consortium` que tenham FPO na competência. `ppi` e pedido `state_regulated` ficam fora da faixa e do teto (decisão 18).
- **Cancelamento e liberação:** devolvem a reserva (`released_at`).
- **Atendimento em outra competência:** a reserva migra, numa transação (`moved_to_reservation_id`).

**Configurações** (`regulation_apac_settings`, linha única): `authorization_moment` (`before` | `after`, padrão `before`) e `version`. Rota `GET/PUT /regulation/admin/apac_settings`, pelo `municipal_admin`, com step-up.

## 5. Modo "autorizar depois"

- **Liberação do acesso:** reserva o teto e deixa `stage` `awaiting_review`, sem número.
- **Atendimento:** a unidade registra o atendimento e os secundários.
- **Revisão:** o regulador faz `POST /regulation/authorizations/:id/review` com `decision` `issue` ou `deny`.
  - `issue`: tira o número.
  - `deny`: devolve a reserva, e os procedimentos realizados viram BPA-I (§7).

## 6. OCI

- **Andamento:** cada secundário é marcado como realizado, pelo `performed_procedure` ligado (rede própria) ou à mão pela regulação (externo: `POST /regulation/requests/:id/procedures/:pid/performed`).
- **Encerramento:** `POST /regulation/requests/:id/oci_close`, com o `exit_reason` da lista oficial (`config/regulation/oci_exit_reasons.yml`, Task 0).
- **OCI não concluída:** os secundários feitos viram BPA-I.
- **Oncologia:** o alarme mostra a OCI de oncologia aberta há mais de 25 dias corridos (prazo de 30).

## 7. Faturamento (22)

- **`performed_procedures`:**
  - ganha `regulation_authorization_id` (opcional);
  - `authorization_number` passa a ser preenchido a partir da autorização.
- **`Billing::BpaFile`:** escreve o `authorization_number` no BPA-I quando existir (hoje sai em branco).
- **`Billing::Critic`:** ganha `oci_secondary_active`. Um secundário de OCI ainda ativa não entra no BPA-I. Quando a OCI se encerra sem conclusão, o bloqueio cai.
- **Remessa APAC da rede própria:**
  - tabela `apac_exports` (competência, `health_unit_id`, `file` cifrado, `sha256`, `layout_version`, `version`, `generated_by_user_id`);
  - gerada por `POST /regulation/apac_exports` (unidade e competência), com `Regulation::ApacFile`, no layout da Task 0;
  - só das autorizações `apac` e `oci` emitidas para prestador `own`.

## 8. Fila nominal da OCI

- **`oci_queue_exports`** (competência, CSV cifrado, `sha256`, `generated_at`): no layout do e-SUS Captação de Filas (Task 0). É gerada pelo job no 1º dia útil ou à mão, e o `municipal_admin` baixa.
- **26c:** os pedidos `oci` já vão ao MIRA pelo 26c. Quando o Ministério confirmar que o MIRA cobre a fila nominal, a exportação vira só consulta.

## 9. AIH e MIRA

- **Laudo de AIH:** com `character` e `clinic`. O número sai da faixa de AIH.
- **Sem arquivo de AIH:** o hospital fatura no SISAIH01.
- **26c:** o pedido `aih` vai com a modalidade `04`. O `Regulation::RiraBundle` lê o `authorization_kind`.

## 10. Laudo em PDF e assinatura

- **PDF:** `Regulation::LaudoPdf` (Prawn, na folha do `Consultations::Print`), gerado na hora.
- **Assinatura:** o `RegulationLaudo` entra em `Signatures::DocumentTypes`, com o canônico `rotasaude.regulation_laudo.v1`, esquema novo no contracts (`clinical-v1.3.0`), e com o PDF assinado (PAdES).
- **Sem certificado:** `OpenRequest` devolve `:manual`, e o PDF sai para assinar à mão.

## 11. Telas, eventos e LGPD

**Dashboard:**
- **Consulta:** o pedido por laudo, com o tipo, o laudo e os procedimentos (OCI com secundários).
- **Fila:** o tipo do pedido. A autorização mostra a linha da FPO, o saldo, a reserva, o número emitido e o "autorizar acima do teto".
- **Regulação, configurações:**
  - faixas de numeração;
  - FPO (importação e edição);
  - momento da autorização.
- **"OCI em andamento":** os secundários, o encerramento e o alarme de oncologia.
- **"Remessa APAC":** por unidade própria e competência.
- **"Fila nominal da OCI".**
- **"Revisão de APAC":** só no modo "depois".
- **Frases:** `REGULATION_APAC_ERRORS` em `src/lib/regulationApacErrors.ts`.

**Maintenance:** o interruptor com `FEATURE_LABELS` e `MISSING_LABELS` (`sigtap_billing_data_missing`).

**Eventos** (só ids):
- `regulation_authorization.issued`
- `regulation_authorization.review_denied`
- `fpo_reservation.created`
- `fpo_reservation.released`
- `fpo_reservation.moved`
- `oci.closed`
- `apac_export.generated`
- `oci_queue_export.generated`

**LGPD:**
- O laudo é cifrado e não aparece em log, URL nem lista.
- O PDF é gerado na hora.
- Spec de sigilo: `spec/security/regulation_apac_secrecy_spec.rb`.

## 12. Decisões (Q-n)

| # | Decisão |
|---|---|
| Q1 (coordenador, contrato) | O nível superior do autorizador sai do CBO do vínculo ativo começando por `2` (grande grupo 2 da CBO, profissionais das ciências e das artes). O vínculo público é um vínculo ativo numa unidade da cidade. Não há tabela nova. |
| Q2 (coordenador, contrato) | A FPO é importada por CSV no dashboard, com área de conferência, no molde da Q11 do 27b. O maintenance não existe em produção. |
| Q3 (coordenador, contrato) | Os pedidos `oci` e `aih` já vão ao MIRA pelo 26c. A exportação da fila nominal é o plano B até o Ministério confirmar o canal. |
| Q4 (coordenador, contrato) | A assinatura do laudo exige um esquema canônico novo no contracts (`clinical-v1.3.0`). O plano do contracts é curto e vai junto com o do api. |
| Q5 (coordenador, contrato) | O teto em dinheiro dos pedidos BPA vale só com o `care_regulation_apac` ligado e com FPO cadastrada. A cidade que não liga o 26b continua só com a quantidade. |
| Q6 (api D1, D2, D3, D13) | **Ordem e alvo.**<br>- As travas seguem a ordem oferta → pedido → linha da FPO → faixa, a mesma dos comandos do 26a.<br>- `aih_instruments` é só `03`.<br>- O pedido por laudo vale só para procedimento sem instrumento BPA, dos grupos 02–04, e para a OCI do grupo 09. `Targets.resolve` e `search` ganham `kind`, e a busca devolve o `authorization_kind`.<br>- `cid_principal` é o `cid10` do pedido. A `justification` do 26a continua. O complemento não troca o CID de laudo já assinado.<br>- Na Task 0, só para a tarefa que é dona de um item faltante.<br>- A SIGTAP vai em ZIP completo no `vendor`, com SHA-256.<br>- O "1º dia útil" desconta os feriados nacionais de uma lista fixa no `config`. |
| Q7 (api D4; dashboard D5) | **OCI.**<br>- Ao menos um secundário é consulta ou teleconsulta, pela lista de códigos em `config/regulation/oci_consultation_codes.yml`.<br>- `oci_close` leva `outcome` (`concluded` \| `not_concluded`) e `exit_reason`.<br>- A OCI de oncologia é a que tem o principal em `config/regulation/oci_oncology.yml`. Os 25 dias contam do primeiro procedimento realizado.<br>- A OCI vencida (validade passada) aparece no alarme e é encerrada pelo regulador.<br>- Recusas: `oci_needs_two_secondaries`, `oci_needs_consultation`, `oci_principal_not_group_09`. |
| Q8 (api D5; dashboard D10–D11) | **Número.**<br>- O 5º dígito é escolhido pelo api. APAC: OCI → 7; créditos → 9; atributo 052 (eletiva) → 6; senão 2. AIH: créditos → 8; atributo 051 → 5; senão 1.<br>- A faixa guarda o sequencial de 7 dígitos, e o api devolve também o número inteiro.<br>- A UF sai do IBGE da cidade. |
| Q9 (api D6–D8) | **Financiamento e reserva.**<br>- O padrão vem do `financing_code` do SIGTAP: `06` → `mac`, `04` → `faec`. Os demais ficam `other`, sem reserva de teto.<br>- `faec_program` vem de `config/regulation/faec_programs.yml`. Créditos exigem a `budget_source` (Fonte Orçamentária) na autorização.<br>- A linha FAEC da FPO é só por procedimento (CHECK).<br>- O valor reservado é SIGTAP (SA + SH + SP) mais `complement_cents_per_unit` da linha da FPO, vezes a quantidade.<br>- Pedido BPA por especialidade usa o SIGTAP do mapeamento do 26c (`specialty_sigtap`).<br>- A reserva fica enquanto o pedido estiver aberto, inclusive depois da primeira falta. Ela sai no cancelamento ou no encerramento e migra quando o procedimento realizado cai em outra competência.<br>- A AIH vale até 3 competências depois da competência da alta. |
| Q10 (api D9–D11; dashboard D13, D15, D16) | **Faturamento, rotas e assinatura.**<br>- O api liga o procedimento realizado à autorização sozinho, quando o paciente, o SIGTAP e a unidade executante batem dentro da validade (gancho no `Billing::Record`).<br>- A remessa APAC da competência leva as autorizações `apac` e `oci` emitidas para unidade própria que tenham procedimento realizado na competência. Quem gera é o `municipal_admin` ou o `billing_clerk`. Unidade que não é própria → 422 `not_own_provider`.<br>- Rotas, corpos, códigos de recusa e a tabela `fpo_imports` de conferência são os do plano do api.<br>- A assinatura do laudo abre na promoção do pedido (finalização da consulta), com autor = solicitante. Os CHECKs de `signature_requests` aceitam `regulation_laudo`, e a rota do PDF é `laudo.pdf`.<br>- A negativa da revisão (modo "depois") leva motivo. |
| Q11 (api D12) | **26c.** Com o 26b, o `RiraBundle` usa a modalidade `04` para `aih` e `09` para os outros. `specialty_without_sigtap` só vale para alvo de especialidade. A mudança vai na Task 16 do plano do api do 26b. |
| Q12 (contracts D1–D3) | **Canônico do laudo.**<br>- O canônico traz cabeçalho comum, `request` e `laudo`, sem o número da autorização.<br>- Paciente sem CPF: o laudo sai impresso, para assinatura à mão, porque o `patient` comum exige CPF.<br>- Limites: `findings` até 4000, `quantity` de 1 a 999, até 30 procedimentos, `clinic` com 2 dígitos. |
| Q13 (dashboard D1–D4, D6–D9, D12, D14; maintenance DM1–DM2) | **Telas e convenções.**<br>- As ações sobre o pedido seguem o `version`/`stale_version` do 26a. As entidades novas usam `expected_version`.<br>- A lista de pedidos da própria consulta mostra o laudo (é o rascunho do autor). A fila nunca mostra.<br>- O complemento aceita laudo e procedimentos.<br>- Os pedidos por laudo aceitam a oferta do mês corrente e dos 2 seguintes.<br>- Há uma rota de prévia da autorização (linha da FPO, saldo, reserva), e o POST aceita o financiamento escolhido.<br>- O regulador lê o momento da autorização e a FPO.<br>- Competência em `AAAAMM`. O mês da oferta continua `YYYY-MM`.<br>- No maintenance, a frase de `care_regulation_disabled` vem do 26c, ou é acrescentada igual. A frase do `sigtap_billing_data_missing` diz "desligada ou incompleta". |
| Q14 (dashboard D17; maintenance DM2) | **Listas das telas e uma frase.**<br>- O api expõe `GET /regulation/apac_options`, com os motivos de saída da OCI, as clínicas do SIH, os programas FAEC e as fontes orçamentárias, lidos dos YAMLs do config.<br>- A frase "desligada ou incompleta" é a do `care_regulation_disabled` (DM2). A do `sigtap_billing_data_missing` diz que a SIGTAP da competência está incompleta. A Q13 citou o motivo errado. |
| Q15 (preparo do coordenador, 2026-11-29; B1) | **Numeração das migrações.** Os números `20261127600001` e `20261127900001` dos planos já são dos insumos (cidade até `20261127900006`, com a trava de `invalid_cid10` vinda da prova dos insumos; plataforma `20261127600001`). Confira a última migração da branch do dia antes de fixar. Os números dos planos passam a ser marcadores. Na Task 0, o api fixa os seguintes aos da branch do dia, já com os insumos, e corrige os planos. |
| Q16 (preparo; B2) | **Descarte de rascunho com laudo.** O `DiscardDraft` (`discard_draft.rb:21`) e o `ConsultationDrafts::Discard` (`discard.rb:39`) apagam, na mesma transação e antes do pedido, o `regulation_laudos` e o `regulation_requested_procedures` do rascunho, com delete explícito. As FKs ficam sem cascade. Só rascunho: um pedido fora de `draft` segue recusado. Specs: descarte do pedido e da consulta, os dois com laudo, sem erro de FK e sem sobra. |
| Q17 (preparo; B3) | **Guarda do `regulation_authorizations`.** A migração do 26b reescreve o `regulation_authorizations_guard` (`city_triggers.sql:2447-2462`). Ele passa a permitir:<br>- `released_at`/`release_reason`, uma vez, como hoje;<br>- `valid_until_competence` no `close_aih!`;<br>- `ceiling_override_reason` só pela re-cifra, no mesmo desvio que hoje aceita o `skip_reason`;<br>- a reserva, pelo caminho que a migração documentar.<br>Qualquer outra coluna continua recusada, e o DELETE também. Specs: uma por coluna permitida e uma de recusa para outra coluna. |
| Q18 (preparo; sequência) | **Começo antes do merge dos insumos.** O worktree do api do 26b só nasce depois do merge dos insumos na branch do dia (Tasks 0 Steps 1–2, 1, 2, 3, 5, 10, 15, 17 e 18 tocam o que os insumos mudaram). Antes, podem andar:<br>- o plano do contracts (Tasks 0–4, `clinical-v1.3.0`, livre);<br>- a Task 0 Steps 3–4: download dos três arquivos oficiais, com a autorização do usuário, e os YAMLs;<br>- o `CheckDigit` e o `FifthDigit`, puros, num worktree próprio que depois rebaseia;<br>- o resto da Task 16 (o 26c já limita `specialty_without_sigtap` à especialidade).<br>Os ajustes A da conferência (`evidencias/2026-11-29-mod26b-preparo/26b-deriva.md`) entram no pré-voo. Entre eles: branch do dia, o `CATALOG` terminando em `supply_programs`, o `SigtapSample` com 62/80 e sem `"03"`/`CO_FINANCIAMENTO`, o `authorization_number` no `Billing::Json`, uma task dona do `GET /regulation/apac_options` (Q14) e o `release_for` com fallback (Q25 dos insumos) na FPO, no laudo, no `Authorize` e na remessa. |
| Q19 (preparo; dígito verificador) | **DV da APAC e da AIH.** Não há fórmula oficial publicada. O `CheckDigit` usa os 12 primeiros dígitos mod 11, com resto 10 virando 0, a regra em que três fontes independentes concordam (`26b-fontes.md`). Gate de go-live: conferir contra números reais (o Autorizador do DATASUS ou APAC/AIH já processadas da cidade) antes da primeira remessa. As fontes: layout `layout_Exportacao_APAC.pdf` (09/07/2026, 416 KB) e SIGTAP `TabelaUnificada_202611_v2611051737.zip` (2,1 MB, pelo FTP, porque o site está fora do ar). |
| Q20 (api Task 0; ajusta a Q7) | **Consulta da OCI pela SIGTAP.**<br>- O `oci_consultation_codes.yml` passa a listar todo código de consulta ou teleconsulta que aparece como secundário de alguma OCI na SIGTAP carregada, inclusive o 0301010048 (nível superior, exceto médico). A lista sai da SIGTAP na Task 0, não de escolha à mão, e o `SOURCE` registra a competência.<br>- A regra da Q7 fica: ao menos um secundário está na lista **e** é secundário daquela OCI na SIGTAP. Assim as OCIs de saúde bucal 0907010016 e 0907010024 passam com a 0301010048, e nenhuma OCI aceita uma consulta que não é dela.<br>- Spec: OCI de saúde bucal com a 0301010048 aceita; com a 0301010072, `oci_needs_consultation`. |
| Q21 (api Task 0; ajusta a Q7) | **Oncologia fora da 0901.**<br>- O `oci_oncology.yml` é uma lista de códigos, não um subgrupo. Entram as 10 da 0901 e a 0905010051 (avaliação inicial em oncologia oftalmológica), com o comentário da fonte em cada uma.<br>- Vale o critério da finalidade: OCI de investigação diagnóstica de câncer recebe o alarme de 25 dias. Na Task 0, confira na SIGTAP 202611 se há outra OCI com "oncolog" ou "neoplasia" no nome fora dessas 11 e relate; não entra sem o relato.<br>- Spec: a 0905010051 aberta há 26 dias aparece no alarme. |
| Q22 (api Task 0; confirma o Valor 9) | **Validade da OCI.**<br>- Fica a validade de 2 competências para todas as OCIs, como no Valor 9. A regra é da Portaria SAES 1.640/2024 (APAC única, validade do 1º ao último secundário), e não do detalhe 054 da SIGTAP, que só marca a 0901.<br>- O número de competências vem de uma constante no `config/regulation`, para ser trocado sem migração.<br>- Gate de go-live, junto com o da Q19: confirmar no SIA real que uma OCI fora da 0901 com o atendimento na 2ª competência é aceita. Se não for, a constante passa a ser por OCI, pelo detalhe 054.<br>- Fontes conferidas em 2026-11-30 (o DOU estava fora do ar): o detalhe 054 vem da Portaria SAES 1.821/2024, art. 3, e o Manual PMAE (MS, 2024) diz que, com o 054, o SIA só aceita a APAC em até 2 competências. A NT SES-RS 003/2025 diz que todas as OCIs são APAC única de 2 competências. Com o 054 o limite é do SIA; sem ele, 2 é o teto que o Rota Saúde aplica, sem passar do que a SIGTAP aceita. A Q22 fica como está.<br>- Nota da Q20: a Portaria SAES 2.331/2024 exige a 0301010072 ou a 0301010307 como consulta. A SIGTAP 202611 traz a 0301010048 como secundária de 7 OCIs (as de saúde bucal), e a SIGTAP carregada prevalece, porque é o que o SIA critica. Entra no gate da Q19/Q22: confirmar no SIA uma OCI bucal com a 0301010048. |
| Q23 (api pré-voo B8; ajusta a Q10) | **Remessa APAC: campos sem fonte.**<br>- **OCI:** só entra na remessa a OCI encerrada com `outcome: concluded`, com o `exit_reason` do `oci_close` no `apa_motsaida`, na competência do encerramento. A OCI aberta fica fora, porque a APAC da OCI é única e não admite continuidade (detalhe 054, Manual PMAE). A encerrada `not_concluded` não vai na remessa APAC; o que foi feito segue em BPA-I (Portaria 1.640/2024, art. 15). Isso ajusta a Q10, que dizia "procedimento realizado na competência".<br>- **APAC fora da OCI:** o `apa_motsaida` vem de uma constante `apac_single_exit_reason` em `config/regulation/procedures.yml`. A sessão transcreve a tabela de motivos da Portaria SAS 719/2007 do layout já baixado (ou do manual do SIA, com download autorizado pelo usuário), escolhe o código de procedimento único realizado e o relata ao coordenador antes de fixar. Sem relato, a Task 12 para antes do Step 3.<br>- **`apa_tipate`:** o domínio vem do layout ou do Manual PMAE, nunca de palpite. A sessão relata o código e a fonte antes de fixar.<br>- **`apa_codemis`:** "M" + IBGE de 6 dígitos + "001", lido do `CityProfile`.<br>- Os padrões do B8 ficam: `apa_tipapac = 3`, `apa_carate = 01`, `apa_nascpcnte = 010` e o responsável pelo paciente pela regra do layout.<br>- Gate de go-live, junto da Q19/Q22: confirmar com a SES o código de órgão emissor da cidade, e no SIA real a remessa com o `apa_motsaida` e o `apa_tipate` escolhidos. |
| Q24 (api pré-voo B5) | **`TP_COMPATIBILIDADE`.**<br>- Até a fonte oficial, contam como compatíveis o tipo 1 e, só quando o principal é do grupo 09 (OCI), também o tipo 5. A extração da Q20 (consultas da OCI) é refeita com essa regra, e o resultado volta ao coordenador se a lista mudar.<br>- A documentação da SIGTAP no FTP (`documentacao/`) é um download novo: só com a autorização do usuário na janela da sessão do 26b. Com ela, a regra é conferida e, se mudar, vira Q nova.<br>- O índice único do B5 inclui o `compatibility_type`, como proposto. |
| Q25 (api pré-voo; dashboard complemento) | **Laudo no complemento.** Vale a opção (a): `GET /regulation/returned` traz o `laudo` só nas linhas em que o `requester_user_id` é o usuário atual, como a lista da própria consulta (Q13). Sem rota nova. Spec: outro usuário da mesma unidade vê a linha sem o `laudo`. |
| Q26 (api pré-voo; Q6) | **Clínica do laudo de AIH.** Vale a opção (b): o domínio é o `tb_tipo_leito` da SIGTAP carregada, sem download. O `sih_clinics.yml` sai dele, com a competência no `SOURCE`. Gate de go-live: conferir a equivalência no manual do SIH. |
| Q27 (api pré-voo, B1–B8) | **B do pré-voo do api.** As regras propostas em B1–B8 do pré-voo (`.superpowers/sdd/2026-11-25-module-26b-apac-api/preflight.md`) ficam aprovadas, inclusive a Q17 completa do B2 (`number`/`stage` na revisão, `fpo_line_id` e `reserved_cents` fixos desde o INSERT), a oferta para alvo por laudo no `SaveOffer` (B3, o formulário de ofertas do dashboard escolhe o instrumento), o parâmetro `q` da busca (B4), a re-cifra das remessas (B6) e o `review_denied` só em `EVENTS` (B7). |
| Q28 (dashboard pré-voo; api Task 4) | **Secundários da OCI.** Entra no api uma rota de leitura, `GET /regulation/targets/compatible?principal=<código>&limit=20`, no mesmo escopo `/regulation` da busca de alvos (o `care_regulation` é o módulo dos controllers, não o prefixo), com a mesma autorização, o mesmo limite de taxa e a mesma forma de `entry` da busca de alvos. Ela devolve os secundários compatíveis com o principal na SIGTAP carregada, pela regra da Q24 (tipo 1, e tipo 5 com principal do grupo 09). Vai na Task 4 do api, com spec de OCI, de principal fora do grupo 09 e de código inexistente (422 `invalid_request`, `path principal`). O dashboard escolhe os secundários dessa lista. O `incompatible_secondary` continua no envio, como guarda. |
| Q29 (dashboard e maintenance pré-voo) | **Pré-voos das telas.**<br>- Dashboard: B1–B4 aprovados como propostos: a prévia na forma do api, com o "Confirmar" pelo `ceiling_ok`; a Task 4b nova no `OfferForm`, com `kind` no `TargetSearch`; o `complement_cents_per_unit` na FPO; e o `ApacDraft` separado em `regulationApac.ts`. As 74 frases do pré-voo estão aprovadas, com um ajuste: "Os secundários feitos vão para o BPA-I, e a reserva volta ao teto." só aparece no encerramento como não concluída.<br>- Maintenance: B1–B3 aprovados: o worktree é o `mod26b-maint`, as bases são a branch do dia, e a varredura da Task 2 usa linha de base. O Step 6 (push da `main` e Verified) sai, porque é do Integrador (A8).<br>- Frase do `sigtap_billing_data_missing` no maintenance, com " — " por espelhar as do maintenance: "SIGTAP da competência incompleta — falta o financiamento (o operador carrega a tabela completa do DATASUS no api)". |
| Q30 (maintenance pré-voo) | **Descrição do interruptor.** A `description` do `care_regulation_apac` deixa de repetir o rótulo: "Laudo, numeração da faixa da SES, teto do prestador e remessa da APAC, da OCI e do laudo de AIH". |
| Q31 (api Task 12; fecha a Q23) | **Motivo de saída e tipo de atendimento provisórios.**<br>- As fontes oficiais não fixam os dois códigos (Portaria SAS 719/2007, art. 5; Manual PMAE, pp. 13–14; layout da APAC). Ficam provisórios, como constantes em `config/regulation/procedures.yml`, sem migração: `apac_single_exit_reason: "12"` (1.2 Alta melhorado) e `apac_care_type: "00"`.<br>- O código com ponto vira 2 dígitos sem o ponto (1.2 → "12"), e a mesma regra vale para o `exit_reason` da OCI. Um comentário no YAML marca cada valor como INFERÊNCIA, com a fonte.<br>- O Manual PMAE baixado vai para o `vendor/regulation/2026-11-30/`, com `SOURCE` e SHA-256.<br>- Gate de go-live, junto da Q19/Q22/Q23: conferir os dois códigos e a conversão sem ponto no SIA real (ou no VERSIA, ou com a SES) antes da primeira remessa. A tela da remessa já pede a conferência no VERSIA. |
| Q32 (dashboard Task 4) | **Secundários em APAC e AIH.** Vale a opção (a), que bate com o canônico `regulation-laudo-v1`: todo pedido por laudo aceita de 1 a 30 procedimentos, com um principal, escolhidos pela rota de compatíveis (Q28/Q33). A regra do grupo 09 e de 2 ou mais secundários, e a frase 60, ficam só na OCI. "Editar" e "Complementar" mandam a lista inteira, para não apagar secundários. Spec no dashboard: pedido APAC com 1 secundário editado mantém o secundário. |
| Q33 (dashboard Task 4; api Task 4; ajusta a Q28) | **Busca nos compatíveis.** A rota `GET /regulation/targets/compatible` aceita `q` (código ou nome, como a busca de alvos) e `limit` até 50 (padrão 20). A tela mostra os 50 primeiros e, quando a resposta vier cheia, um campo de busca. Specs no api: `q` filtra por código e por nome; `limit` acima de 50 → 422 `invalid_request`, `path limit`. |
| Q34 (dashboard Task 4; api Task 5) | **Quem pede por laudo.** O pedido por laudo exige o CID-10 principal, então só o faz quem pode registrar CID na consulta, pela regra que já existe (`cid10_allowed?(cbo, kind)`, de `Consultations::ItemsInput` e `Consultations::Cbos`: médico e, na consulta odontológica, o cirurgião-dentista). O api recusa os outros com 422 `cid10_not_allowed_for_cbo`, `path laudo.cid10`. O dashboard só oferece os instrumentos APAC, OCI e AIH a esses CBOs. O laudo de AIH pelo enfermeiro obstetra fica fora do 26b. O CIAP-2 continua opcional no laudo. |
| Q35 (api Task 5; Task 15) | **Laudo assinado não muda.** Depois que a assinatura do laudo é concluída, o complemento não muda nada do que está no canônico assinado: o CID, o resumo, os achados, a clínica e a lista de procedimentos. Ele aceita só a `justification` do 26a. Uma mudança no laudo assinado → 422 `laudo_signed`, `path laudo`. Se o regulador precisa de outro laudo, o pedido é cancelado e refeito. Com a assinatura pendente ou recusada, o complemento segue a regra da Task 5, e a assinatura pendente é reaberta sobre o laudo novo. Entra na Task 15, com spec de cada campo e do caso pendente. O dashboard esconde os campos do laudo no complemento de um laudo assinado e mostra "o laudo já foi assinado e não muda: para outro laudo, cancele e refaça o pedido". |
| Q36 (api Task 6; Task 8) | **Cidade sem IBGE.** Vale a opção (b): o POST da faixa continua aceito, e a falta do IBGE no `CityProfile` vira 409 `settings_missing` onde o número é emitido (Authorize na Task 8 e emissão na revisão da Task 9), lido antes da transação, nunca 500. A remessa da Task 12 trata o mesmo caso com a frase 26 já aprovada. Specs: Authorize e emissão sem IBGE → 409 `settings_missing`, sem número consumido nem reserva. A lista de faixas mostra os números nulos sem erro. |
| Q37 (api Task 8; ajusta "Onde vale o teto") | **Teto por financiamento.** O teto vale para o prestador que tem FPO na competência **no financiamento escolhido** (MAC, ou FAEC daquele programa, ou créditos), e não com qualquer linha. Um prestador com FPO só de FAEC fica com o MAC fora do teto, sem reserva, como o prestador sem programação. Assim uma cidade que espelha só parte da FPO não bloqueia os BPA MAC desse prestador. A frase do dashboard passa a "sem programação deste financiamento para este prestador: fora do teto". Specs no api: prestador só com linha FAEC → pedido MAC autorizado sem reserva; com linha MAC sem saldo → 409 `ceiling_exhausted`. O runbook do go-live explica que o teto só vale no financiamento espelhado. |
| Q38 (api Task 9) | **Motivo da negativa da revisão.** Vale a opção (a): o motivo do `review_denied` aparece no detalhe do pedido para o regulador, como os motivos do 26a (`denied`, `returned`, `cancelled`), e fica escondido só na resposta do POST de revisão. Nunca vai em lista, log, URL nem evento de domínio. Spec: o detalhe do regulador traz o motivo, e a lista de revisão não traz. |
| Q39 (api Task 9; dashboard Task 9) | **Trilha da lista de revisão.** Vale a opção (b): sem trilha, porque os itens não têm dado de paciente (id do pedido, `request_ref`, nome do alvo, contagem de realizados). O dashboard tira a "Revisão de APAC" do `NOMINAL_QUERY`. Se um campo de paciente entrar na lista depois, a trilha passa a ser obrigatória e vira Q nova. |
| Q40 (api Task 10) | **Reserva da AIH.** Na AIH, a reserva segue a competência do principal quando ele foi realizado. Sem principal realizado, segue o último procedimento realizado. Fora da AIH, a regra da Task 10 não muda. Spec: AIH com o principal realizado e um secundário registrado na competência seguinte → a reserva fica na do principal. |
| Q41 (api Task 10; Task 12) | **Secundário com quantidade maior que 1.** O modelo fica como está: cada linha solicitada liga só ao primeiro realizado. Duas regras impedem que o resto escape:<br>- O `OciBlock` bloqueia no BPA-I todo procedimento realizado do paciente com o código de um secundário de OCI ativa, dentro da validade, ligado ou não, até a quantidade solicitada. Sem isso, a 2ª unidade seria faturada duas vezes (Portaria 1.640/2024: o secundário não vai a outro instrumento).<br>- Na remessa da Task 12, a quantidade de cada procedimento da APAC é a contagem dos realizados do paciente com aquele código, na unidade executante e dentro da validade, limitada à quantidade solicitada, e não só o ligado.<br>- Specs: OCI com secundário de quantidade 2 e dois realizados → os dois bloqueados no BPA-I; APAC com quantidade 3 e três realizados → a remessa leva 3. |
| Q42 (api Task 10; ajusta a Q41) | **Realizado de OCI encerrada sem conclusão.** Vale a opção (b): o procedimento ligado a uma OCI encerrada como `not_concluded` fica no BPA-I (Portaria 1.640/2024, art. 15) e não ocupa vaga de outra OCI ativa do paciente. O "ligado ou não" da Q41 vale só para os realizados que não pertencem a uma OCI encerrada. A alocação da Task 10 (cada realizado livre ocupa uma vaga da OCI ativa que cobre a data, da que vence antes) fica como está, sem regra além dessa. Spec: OCI A encerrada não concluída com o secundário ligado e OCI B ativa com o mesmo secundário → o procedimento de A vai ao BPA-I, e a vaga de B continua livre. |
| Q43 (api Task 11; Tasks 9 e 12) | **OCI encerrada no modo "depois".** Valem as três propostas:<br>- (a) a OCI `not_concluded` sai da lista de revisão, e o `issue` dela dá 409 `invalid_transition`, para não gastar número da faixa numa OCI que não vai à remessa. A `deny` continua permitida, e o encerramento `not_concluded` solta a reserva, como na negativa.<br>- (b) a OCI `concluded` continua revisável, e a remessa só leva a OCI `concluded` com `stage` `issued`.<br>- (c) depois do encerramento, falta e cancelamento do 26a dão 409 `invalid_transition`.<br>- Specs: `issue` em OCI `not_concluded` → 409; lista de revisão sem ela; falta depois do encerramento → 409; remessa com OCI `concluded` em `awaiting_review` → fora. |
| Q44 (api Task 12; ajusta a Q41) | **APAC única apresentada uma vez.** A APAC única fora da OCI entra numa só remessa. Ela entra na remessa da competência C quando, em C, todas as unidades solicitadas já foram realizadas, ou quando C é a última competência da validade, o que vier primeiro. Leva todas as unidades realizadas dentro da validade até ali, limitadas à quantidade solicitada (Q41). Antes disso fica pendente, fora do arquivo, e as remessas seguintes pulam os números já exportados. Assim nenhuma unidade feita depois da primeira remessa se perde, e o número não sai duas vezes. A OCI segue a Q23 (entra no encerramento). Specs: quantidade 3 com 2 realizadas em C1 e 1 em C2 → nada em C1, as 3 em C2; quantidade 2 com as 2 em C1 → C1, e C2 não repete o número. |
| Q45 (api Task 10/12; ajusta a Q41) | **Secundário feito em outra unidade.** Vale a opção (a): só ocupa vaga da OCI, e sai do BPA-I, o procedimento realizado na unidade executante da OCI. O feito em outra unidade vai ao BPA-I dessa unidade. Assim nada fica sem faturamento. Spec: secundário da OCI realizado em outra unidade própria → no BPA-I e fora da APAC. |
| Q46 (api Task 12) | **Pendências da remessa.** A APAC com pendência sai do arquivo, e o POST da remessa devolve `skipped: [{authorization_id, reason}]` (`oci_without_secondary`, `missing_demographics`), sem dado pessoal, como o crítico do BPA. A remessa nunca cai inteira com 500. O dashboard mostra as pendências na tela da remessa, com frases que passam pelo coordenador. Gate de go-live, junto da Q19/Q22/Q23/Q31: conferir no VERSIA o campo de controle do header (se o número da APAC soma uma vez por APAC ou por procedimento). |
| Q47 (api Task 12; dashboard tela da remessa) | **Frases das pendências novas da remessa.** No dashboard, com ": ":<br>- `missing_patient_cns`: "paciente sem CNS: complete o cadastro e gere outra versão";<br>- `missing_requester_cns`: "profissional solicitante sem CNS: complete o cadastro do profissional e gere outra versão";<br>- `missing_authorizer`: "autorizador ausente: confira quem autorizou e o cadastro dele, e gere outra versão";<br>- `missing_cid`: "laudo sem CID principal: cancele e refaça o pedido com o laudo completo" (o laudo assinado não muda, Q35);<br>- `missing_cbo`: "solicitante sem CBO: complete o cadastro do profissional e gere outra versão";<br>- `invalid_field`: "um campo não passa na validação do layout da APAC: confira os cadastros e gere outra versão";<br>- `principal_not_performed` (Q48): "APAC vencida sem o procedimento principal realizado: não vai à remessa";<br>- 422 `nothing_to_export`: "nenhuma APAC desta competência entrou na remessa: corrija as pendências abaixo e gere outra versão".<br>A linha continua só com o número de referência e o procedimento principal, sem dado pessoal. Código novo depois deste → frase pelo coordenador. |
| Q48 (api Task 12; interpretações da Q44/Q45) | **Interpretações da Task 12.**<br>- (1) Aceita: a OCI de prestador externo não bloqueia o secundário feito em unidade própria, que vai ao BPA-I dessa unidade. A razão é a Q45 (o feito fora da executante vai ao BPA-I de quem fez); a APAC do externo não é remessa da cidade (`not_own_provider`).<br>- (2) Ajustada: a APAC única que chega à última competência da validade sem o principal realizado não vai à remessa e aparece em `skipped` com `principal_not_performed`, para a cidade ver. Os realizados ligados a ela voltam ao BPA-I pelo mesmo caminho da Q42, só os que o instrumento da SIGTAP aceita em BPA-I; o que a SIGTAP só aceita em APAC fica sem faturamento. Se o caminho da Q42 não servir sem mudança grande, relate antes de implementar. Spec: APAC com principal não realizado e um secundário BPA-I realizado → `skipped principal_not_performed` na última competência, e o secundário no BPA-I.<br>- (3) Aceita: os números já exportados e as unidades já consumidas saem da decifração das remessas da unidade, sem migração. A janela (C-2 a C+2) vem da constante de validade do `config/regulation`, nunca de um 2 fixo no código. |
| Q49 (api Task 12; regeração) | **Regerar competência anterior.** Ajuste no replay, sem vínculo persistido: ao gerar a competência C, uma APAC conta como já exportada só se está na versão mais recente da remessa de uma competência **anterior** a C. Versões anteriores da própria C e competências posteriores não contam. Assim regerar C1 depois de existir C2 mantém em C1 a APAC que já estava lá. Spec: APAC exportada em C1 v1, remessa C2 gerada, C1 regerada → a APAC continua em C1 v2 e fora de C2. Q48 (2) e Q49 entram como correção da Task 12 antes da Task 18. |
| Q50 (api Task 13; ajusta o brief) | **Quem não pode ler o laudo.** O `GET /regulation/requests/:id/laudo.pdf` responde 404 para todo usuário sem acesso, também quando o laudo existe, como a guia do 26a. Assim a resposta não revela se o pedido existe. O 403 sai. Entra na onda final da Task 13. Spec: usuário sem acesso → 404 para um laudo real e para um pedido inexistente, com o mesmo corpo. |
| Q51 (api Task 13; Task 15; §10) | **PDF do laudo e a release SIGTAP.** O PDF mostra o que está no canônico, não o que está na release ativa. O nome e a competência de cada procedimento saem do canônico (`sigtap_code` com o rótulo e a competência do ato), e não da release SIGTAP ativa. Enquanto o laudo não tem assinatura, o PDF é gerado na hora a partir do canônico. Depois da assinatura, a rota devolve os bytes do PAdES guardados em `signatures.signed_pdf`, como o `Signatures::PrintReport` do 19b, e não gera o PDF de novo. A troca da release ativa nunca muda um laudo já emitido. Spec da Task 15: laudo assinado, nova release com outro nome para o mesmo código → o PDF baixado é byte a byte o assinado. |
| Q52 (api correção da Task 12; substitui a Q48 (3) e o "sem vínculo persistido" da Q49) | **Vínculo persistido da remessa APAC.** Vale a opção (b). O replay de janela não reproduz uma cadeia de APACs (hemodiálise mensal: W, X e Y encadeadas contam o mesmo realizado duas vezes), e o replay do histórico inteiro fica caro e muda com o estado de hoje.<br>- **Tabela de cidade nova:** cada linha liga a versão da remessa, a autorização e o realizado contado. É gravada na mesma transação da geração, só INSERT; UPDATE e DELETE são recusados pela guarda, como nas outras tabelas de faturamento. Não guarda dado pessoal além dos ids.<br>- **Migração nova:** vem depois da última da branch do dia, e não dentro da 20261130900001, para não reescrever uma migração que já está nos bancos de teste.<br>- **Regra de "já contado":** ao gerar a competência C, conta como exportado o número ou o realizado que está na versão mais recente da remessa de **qualquer outra** competência da unidade, anterior ou posterior. A versão anterior da própria C não conta. Isso ajusta a Q49 e fecha o caso da APAC pendente em C1 v1, exportada em C2 e depois incluída em C1 v2: ela fica fora de C1 v2.<br>- **Invariante:** nenhum número de APAC e nenhum realizado aparece em duas remessas vigentes (a versão mais recente de cada competência).<br>- **Specs:** a cadeia W/X/Y do relato, com p3 só em X; C1 regerada depois de C2 mantém o que já estava em C1 e não repete o que C2 levou; o realizado cancelado depois da remessa não muda o que ela contou; e a guarda recusa UPDATE e DELETE.<br>- Remessas geradas antes da tabela: não há nenhuma em dev nem em produção, porque a migração do 26b não rodou fora dos testes. Por isso não há backfill. |
| Q53 (api Task 15; Q51) | **Número da autorização e PDF assinado.** Fica assim. Depois da assinatura, o PDF baixado é sempre o assinado, sem o número da autorização, porque o canônico não leva o número (Q12). O executante recebe o número pela guia do 26a e pela tela do pedido. A guia é o documento operacional, e o laudo assinado é o documento clínico do solicitante. |
| Q54 (api Task 15; Q35) | **Campos fora do canônico.** A leitura da sessão vale. A Q35 protege o que está no canônico assinado. O `ciap2` e o `suggested_color` ficam fora dele e seguem a regra do 26a no complemento. O "só a `justification`" quer dizer "nada do canônico". Spec: complemento de laudo assinado com outro `ciap2` → aceito; com outro `cid10` → 422 `laudo_signed`. |
| Q55 (api Task 15; Q25, Q50) | **Rotas de assinatura do laudo.** Valem as rotas genéricas `/signatures/:id`, `/pdf` e `/package` do 19b. Quando o `document_type` é `RegulationLaudo`, elas respondem 404 a todos, menos o solicitante e o regulador, inclusive ao `municipal_admin` e a quem tem acesso ao prontuário da consulta. Os outros tipos de documento continuam com a regra do 19b. A migração `20261201900001_allow_regulation_laudo_signatures` (CHECK do `document_type`) fica aprovada, e a da Q52 vem depois dela. Specs: municipal_admin e profissional com acesso à consulta → 404 nas três rotas; solicitante e regulador → 200; uma assinatura de consulta do 19b → sem mudança. |
| Q56 (api Task 15) | **Dois furos da assinatura do laudo.** Os dois são corrigidos na própria Task 15, sem card.<br>- (i) A validação (`LaudoRules`) e o rótulo do canônico usam a mesma release SIGTAP: a vigente no ato da promoção. A competência do canônico é a dessa release. Um código que existe na release usada para validar sempre tem rótulo. Spec: um código que só existe na release nova, com o pedido feito na competência anterior e promovido depois da carga → o canônico sai com o rótulo, e a assinatura abre.<br>- (ii) Se a leitura do gate falhar no `RequestJob`, o job levanta o erro e o ActiveJob tenta de novo. Ele nunca termina sem abrir o pedido de assinatura. Spec: na primeira execução a leitura falha, e a segunda abre o pedido de assinatura.<br>- Se algum dos dois for uma mudança grande, relate antes: o card de pendência é decisão do usuário. |
| Q57 (api Task 15; ajusta a Q56 (i) e a Task 5) | **Release SIGTAP do complemento.** O ato que gera o canônico é a promoção ou o complemento de um laudo ainda não assinado, que reabre a assinatura (Q35). A validação e o rótulo usam a release vigente **nesse ato**, sempre a mesma para os dois, e a competência do canônico é a dessa release. Assim o complemento feito meses depois valida contra a SIGTAP de hoje: um código que entrou depois passa, e um código que saiu é recusado, como o SIA faria. A coerência da Q56 (i) continua, porque é uma release só por canônico. Specs: complemento depois de uma carga nova com um código só da release nova → aceito, com o canônico na competência nova; com um código que saiu → recusado. |
| Q58 (api Task 15; Q56 (ii)) | **Limite do `RequestJob`.** Bastam as 10 tentativas (`retry_on GateUnreadable`, 1 minuto cada), sem redespacho periódico novo. O limite e o evento `pending` são os mesmos do 19b, porque o job é compartilhado. Uma rede de segurança para os pedidos de assinatura (como o `ResendPendingAlertsJob`, que hoje só cobre `triage.urgent`) vale para o 19b e o 26b juntos. Fica como pendência transversal, e o card é decisão do usuário. |
| Q59 (api Task 15) | **Trava da assinatura no complemento.** Aprovado: quando a trava da assinatura em andamento estoura o `lock_timeout`, a resposta é 409 `stale_version` ("releia e tente de novo"), um código que o dashboard já trata. Não sai `not_pending`. |
| Q60 (api Task 15; Q55) | **Interruptor nas rotas de assinatura.** A leitura do laudo assinado por `/signatures` segue a regra das outras assinaturas e não exige o `care_regulation_apac`. Um documento clínico assinado continua acessível ao solicitante e ao regulador mesmo com o 26b desligado na cidade. O `laudo.pdf` é rota do 26b e continua exigindo o interruptor. Para ler o laudo assinado com o 26b desligado, o caminho é `/signatures`. |
| Q61 (api correção da Q52; ajusta a Q52) | **Unidades no vínculo e efeito no SIA.**<br>- (1) Aceito: o `apac_export_links` guarda, além dos ids, a contagem `units`, que não é dado pessoal. É ela que diz quantas unidades de um realizado cada APAC contou.<br>- (2) O invariante da Q52 vale **por unidade**: nenhuma unidade de um realizado aparece em duas remessas vigentes. O mesmo realizado pode ter unidades diferentes em remessas diferentes. Os comentários do código seguem essa redação.<br>- (3) Entra no gate de go-live, junto da Q19/Q22/Q23/Q31/Q46, com nota no runbook. Regerar uma competência já enviada ao SIA pode tirar do arquivo uma APAC enviada (por exemplo, quando um realizado dela foi cancelado). Uma linha BPA-I pode levar no `prd_naut` o número de uma APAC pulada. Os dois casos são conferidos no VERSIA e no SIA real antes da primeira remessa. O runbook diz que, depois do envio ao SIA, regerar a competência só se faz com a conferência no VERSIA. |
| Q62 (api Task 17; sigilo) | **CID e justificativa nas listas do pedido por laudo.** Vale a opção (b), com o recorte do 26b.<br>- Na fila (`GET /regulation/requests`), o item de pedido por laudo (`apac`, `oci`, `aih`) vem sem `cid10` e sem `justification`. As duas chaves vêm `null`, para não mudar a forma do item. O pedido `bpa` do 26a não muda, nem com o interruptor desligado nem ligado. O dashboard já não mostra os dois campos na tabela da fila (`RequestTable`); o detalhe lê `GET /regulation/requests/:id`, que continua trazendo os dois para o regulador.<br>- Na lista de devolvidos (`GET /regulation/returned`), o item de pedido por laudo traz `cid10` e `justification` só nas linhas do próprio solicitante, como o `laudo` (Q25). O formulário de complemento (`RegulationReturned`) pré-preenche esses campos com eles.<br>- O spec de sigilo varre as duas listas com todas as marcas, sem exceção para esses campos nos pedidos por laudo.<br>- Specs: item `apac` na fila com `cid10` e `justification` `null`, e item `bpa` com os dois; `returned` de outro usuário da unidade sem os dois, e o do solicitante com eles. |
| Q63 (api Task 17; semente) | **FPO da semente.** A leitura da sessão vale: o teto cobre duas autorizações, e uma já está reservada pela OCI semeada. No navegador, a próxima autorização passa, e a seguinte cai em `ceiling_exhausted`, o que demonstra o override. |
| Q64 (api Task 17; ajusta a Q25 e a Q62) | **Quem lê o laudo nos devolvidos.** Nos devolvidos, o `laudo`, o `cid10` e a `justification` do pedido por laudo seguem o `laudo_reader?`: o solicitante ou o regulador. O "só do próprio solicitante" da Q25 e da Q62 passa a ser essa regra. O regulador da unidade já lê os mesmos campos no `GET /regulation/requests/:id`, então nada novo fica exposto. Os outros usuários da unidade continuam sem os três. |
| Q65 (api revisão final; ajusta a Q23 e a Q44) | **APAC emitida depois da competência de entrada.** Vale a opção (a). Ao gerar a competência C, entram também as APACs e OCIs `issued` que nunca foram exportadas e cuja competência de entrada (o encerramento da OCI, Q23, ou a competência da Q44) já passou. O vínculo da Q52 impede a duplicata. Assim nada emitido tarde fica fora de remessa, e ninguém precisa regerar competência já enviada (Q61). Spec: OCI concluída em novembro e emitida na revisão de dezembro, com a remessa de novembro já gerada → entra na remessa de dezembro, e só nela. Gate de go-live, junto da Q19/Q22/Q23/Q31/Q46/Q61: confirmar no SIA que ele aceita a APAC apresentada numa competência posterior à de entrada. |
| Q66 (api revisão final; 26a guia) | **Guia do pedido por laudo.** Vale a opção (b). A guia de um pedido `apac`, `oci` ou `aih` sai sem CID-10 e sem justificativa, e continua disponível a quem a baixa hoje, como no 26a. Os dados clínicos vão no laudo, que o solicitante ou o regulador imprime e entrega. A guia do pedido `bpa` não muda. Spec: a guia de um pedido `apac` não traz as marcas de CID nem de justificativa, e a guia de um `bpa` continua com as duas. |
| Q67 (api revisão final; ajusta a Q35) | **Complemento de pedido por laudo.** Vale a opção (a). Só quem passa no `laudo_reader?` (solicitante ou regulador) e na regra de complemento do 26a pode complementar um pedido por laudo devolvido. Os outros recebem 404, como na Q50, e não reescrevem um laudo que não podem ler. O pedido `bpa` não muda. Spec: colega da unidade, com CID permitido, complementa um `apac` devolvido → 404, sem mudança. |
| Q68 (api revisão final; remessa no modo "depois") | **Data e autorizador da APAC revisada.** Fica como está. Na remessa, a data de autorização é o `created_at` da autorização, e o autorizador é quem autorizou, não quem fez a revisão e emitiu o número. Os procedimentos do modo "depois" são feitos antes da revisão, e a data da revisão os deixaria antes da autorização. Gate de go-live, na mesma lista: conferir no VERSIA a data de autorização e o CNS do autorizador de uma APAC do modo "depois". |
| Q69 (api onda final; OciBlock) | **Dia do fechamento da OCI.** Fica inclusivo, como está. O fechamento da OCI cai no dia do seu último procedimento, e o que foi feito nesse dia pertence ao cuidado da OCI. Mandar ao BPA-I arrisca cobrança em dobro, que é pior que perder um exame raro do mesmo dia. A vaga é liberada a partir do dia seguinte ao fechamento. Spec: exame compatível no próprio dia do fechamento → bloqueado; no dia seguinte → BPA-I. Gate de go-live, na mesma lista: conferir no SIA se um BPA-I na data de fechamento de uma OCI do mesmo paciente é glosado. |
| Q70 (api onda final; ajusta a Q65) | **Pulada que volta.** Aceito. A APAC ou OCI pulada por pendência corrigível (`missing_demographics`, `oci_without_secondary`, os da Q47) volta em `skipped` em toda remessa seguinte da unidade, enquanto puder entrar pela Q65. É dinheiro não faturado, e sumir da lista esconderia a perda. A frase é a mesma da Q47. |
| Q71 (api onda final; ajusta a Q48(2)) | **APAC única vencida sem o principal.** Sim, relata uma vez. Ela sai em `skipped` com `principal_not_performed` na remessa da competência do último mês de validade, e nas regerações dessa mesma competência. Nas competências seguintes não volta: a pendência não tem correção. Os realizados vinculados seguem a Q48(2). Spec: APAC única vencida em novembro sem principal → `skipped` na remessa de novembro; não aparece na de dezembro. |
| Q72 (api onda final; ajusta a Q66) | **CIAP-2 no pedido por laudo.** Tirar também. A CIAP-2 diz o problema do paciente tanto quanto o CID. Ela segue o CID-10 em todo lugar onde a Q62, a Q64 e a Q66 o escondem: na guia, na fila, nos devolvidos de quem não passa no `laudo_reader?` e na resposta do complemento. O pedido `bpa` não muda. |
| Q73 (dashboard Task 12; frases) | **Frases novas do dashboard.** Aprovadas, com um ajuste. (a) `invalid_competence`: "competência deve ser AAAAMM (ano e mês de 01 a 12)". (b) `procedure_already_performed` em `procedures`: "um procedimento já realizado não sai do pedido: acrescente-o de novo à lista". (c) em `procedures[i]`: "este procedimento já foi realizado: o papel dele no pedido não muda". (d) Ajustada para plural de verdade, sem "(s)": "1 linha ficou de fora da aplicação porque o prestador deixou de valer para o teto: linha 3" e "N linhas ficaram de fora da aplicação porque o prestador deixou de valer para o teto: linhas 3, 7, …". (e) "Descartar esta importação? Nenhuma linha da programação muda." (f) A OCI de oncologia com `days_open` nulo mostra só "oncologia". Ficam registradas também duas decisões do dashboard: com `nothing_to_export` e `skipped` vazio vale a frase da Task 10, e a da Q47 só aparece quando há pendência listada; nos devolvidos, quem não lê o laudo não vê "Complementar" (Q67). |
| Q74 (dashboard Task 12; ajustes do api) | **O que o api acrescenta.** (1) Cada item de `skipped` da remessa APAC ganha a referência do pedido (o mesmo identificador que a fila do 26a mostra) e o `sigtap_code` do principal, para a cidade achar o pedido pela tela. No 422 `nothing_to_export`, o `skipped` continua no topo do corpo, fora de `details`, como o dashboard já lê. (2) O laudo no detalhe do pedido ganha `signed_at` (nulo enquanto não assinado). O dashboard esconde os campos editáveis e mostra o marcador de assinatura a partir dele, sem esperar a recusa `laudo_signed`. O campo só existe onde o laudo já aparece, para quem passa no `laudo_reader?`. (3) O bloco `authorization` ganha `budget_source`. (4) A "Fila nominal da OCI" sai do menu do dashboard até a Task 14 do api, que segue parada sem o layout do e-SUS Captação de Filas (Q3: plano B do MIRA). Os itens 1 a 3 são uma correção curta do api na branch do dia, com recorte e com o merge autorizado pelo usuário na janela do 26b. |
