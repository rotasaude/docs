# Módulo 27 — Insumos — Contratos entre apps

**Fonte única** do que o api, o dashboard, o maintenance e o catalog combinam nos insumos. As linhas do §11 prevalecem sobre o texto anterior. Os planos (`-api.md`, `-dashboard.md`, `-maintenance.md`) seguem este documento. Uma divergência vai para "Divergências propostas ao contrato" e volta aqui como Q-n.

- **Spec:** `docs/superpowers/specs/2026-11-25-module-27-supplies-design.md`, aprovada em 2026-11-25, decisões 1–18.
- **Pesquisa:** `docs/pesquisa/2026-11-23-insumos-e-bnafar-27.md`.
- **Base:** 27a (ADR 0045), 27b (contrato de 2026-11-24), 19 (consulta), 20 (linha do tempo) e 22 (faturamento). Nada muda, salvo o que este documento diz.

**Convenções herdadas:**
- erros `{ "error" }` com `path`;
- step-up `401 mfa_required`;
- `403 feature_disabled`;
- listas `{ items, next_before }`;
- `expected_version` → 409 `<entidade>_changed`;
- CID, perfil clínico e dados de quem retira por terceiro só no corpo, cifrados, nunca em log, URL ou evento.

**Ordem e bases:** é executado depois do 26c. Usa o origin/main no dia da Task 0.

**Valores fixos:**

| Item | Valor |
|---|---|
| Porta do api | 3065 |
| Vite do dashboard | 5226 |
| maintenance | 5177 |
| Migrações | as seguintes às do 26c, de cidade e de plataforma (confira na Task 0) |
| Branch | `feat/mod-27-supplies` |
| Worktrees | `apps/api/.claude/mod27s` (com `master.key`) e `rota-saude/.worktrees/<repo>-mod27s` |
| Testes | `bin/test api -w mod27s …`, `bin/test <app> -w <repo>-mod27s …`; suíte completa pela sessão "Testes" |

**Mudança transversal.** Os insumos tocam:
- o estoque (quarta chave), a dispensação, a devolução e o `Stock::Domain`;
- a consulta (`Consultations::Finalize`);
- a linha do tempo;
- o faturamento;
- o catálogo da plataforma.

A suíte completa do api é obrigatória.

## 1. Interruptor e papéis

**Interruptores** (fim do `CATALOG`):
- `pharmacy_supplies`, com o rótulo "Insumos na farmácia" e `requires: %w[feature:pharmacy]`.
- `supply_programs`, com o rótulo "Programas de insumos (diabetes e estomia)" e `requires: %w[feature:pharmacy_supplies feature:clinical_record]`.
- A bolsa de estomia no faturamento exige também o interruptor de faturamento do 22. A chave exata é conferida na Task 0.

**Papéis:** os do 27a e os da consulta, sem papel novo (decisão 11). O farmacêutico aprova a exceção de cota (§4).

## 2. Catálogo de materiais e estoque

**Plataforma, `supply_catalog_items`**, no molde de `medication_catalog_items`:
- `catmat_code` (único), `class_code` (6515 | 6550), `pdm_code`, `pdm_name`, `description`, `supply_unit` (unidade de fornecimento);
- `sigtap_code` (opcional: as OPM de estomia, preenchidas pela correspondência da Task 0);
- `group` (`glucose_strip` | `lancet` | `insulin_syringe` | `pen_needle` | `ostomy_bag` | `ostomy_accessory` | `other`, atribuído na carga por regra sobre o PDM, revisável);
- `status`, `hidden`, as releases.
- **Carga:** `Medications::Catmat::Client` passa a receber `class_code:`, com o padrão 6505. `Supplies::CatalogImport.call(by:, class_codes: [6515, 6550])` cria a release `source: catmat_6515_6550`. A carga também roda pela rake `supplies:import_catmat`, que é como entra em produção, e pela mutation `importSupplyCatalog` do maintenance, fora de produção.

**Estoque:**
- `stock_lots.item_kind` ganha `supply`, com a chave `supply_catalog_item_id` e o `catmat_code`.
- A migração troca os CHECKs de lote, de mínimo, de abertura e de movimento, no molde do 35a.
- `Stock::Domain.of_lot`: `supply` → `MEDICATION`. O ramo de medicamento é reescrito com a lista explícita de chaves.
- A unidade de dispensação do insumo é a `supply_unit`.
- **27b:** o insumo vai com CATMAT pelo interruptor `bnafar_medications`, e entra na regra de pendência de código do 27b.

## 3. Inscrição

**Tabela da cidade `supply_enrollments`:**
- `program` (`diabetes` | `ostomy`), `patient_id`, `preferred_unit_id`;
- `cid10` (cifrado);
- `profile` (jsonb cifrado):
  - diabetes: `insulin_type` (`nph` | `regular` | `analog` | `none`), `applications_per_day` (0–10), `measurements_per_day` (0–10);
  - estomia: `stoma_type` (`colostomy` | `ileostomy` | `urostomy` | `other`).
- `quotas` (jsonb, congelado: `[{ rule_id, group, quantity, period_days }]`), `override_reason` (cifrado, opcional);
- `valid_until` (3 a 12 meses; laudo externo até 3);
- `status` (`active` | `inactive` | `closed`), `origin` (`consultation` | `external_report` | `import`);
- `opened_in_consultation_id`, `renewed_in_consultation_id`;
- laudo externo: `external_report` (jsonb cifrado: profissional, conselho, número, UF, data);
- `last_withdrawal_at`, `version`.
- No máximo uma inscrição `active` por (paciente, programa).

**Na consulta** (para não colidir com a coluna `consultations.supplies` da odontologia, o bloco se chama `supply_programs`):
- O rascunho vai em `draft_items["supply_programs"]`, pelo `PATCH consultations/:id` (`Consultations::SaveDraft`), validado por `SupplyPrograms::DraftInput`.
- Na finalização, `SupplyPrograms::Materialize.call` roda dentro do `Consultations::Finalize`, depois do `DentalCare::Materialize` e antes do `update!` de finalizado. Ele abre, renova ou encerra a inscrição.
- Quem pode inscrever: o médico (225*) e o enfermeiro (2235*).

**Pela farmácia** (`POST /pharmacy/supply_enrollments`):
- Quem pode: o farmacêutico.
- O pedido traz o laudo externo e `valid_until` de no máximo 3 meses.

**Importação dos pacientes atuais** (`supply_enrollment_imports`, no molde da Q11 do 27b):
- O CSV é enviado no dashboard pelo `municipal_admin`. Fica numa área de conferência e só entra com aplicação em step-up.
- O paciente fora do cadastro é criado pela busca de CPF/CNS. O que não casa vai para o relatório.

**Inativação:** `SupplyPrograms::InactivateJob` roda todo dia e passa a `inactive` quem está sem retirada há 180 dias. A reativação é feita na consulta ou pela farmácia, com laudo.

## 4. Cota e retirada

**Regras da cidade, `supply_quota_rules`:**
- `program`, `profile_match` (jsonb, por exemplo `{ insulin_type: ["nph","regular"] }`), `group`;
- `kind` (`fixed` | `per_prescription`), `quantity` (no `fixed`), `factor_field` (`measurements_per_day` | `applications_per_day`, no `per_prescription`);
- `period_days` (padrão 30), `cap` (opcional), `version`.
- Quem grava é o `municipal_admin`, em `PUT /pharmacy/admin/supply_quota_rules`.
- O cálculo de `per_prescription` é `factor × period_days`, limitado pelo `cap`.

**Saldo** (`SupplyPrograms::Balance.for(enrollment, group, now:)`):
- `quantity − (entregue − devolvido)` desde o início do período, contado a partir da primeira retirada do ciclo atual.
- O que não é retirado no período não acumula.
- O saldo soma todas as unidades.

**Dispensação:**
- `dispensations` ganha `supply_enrollment_id`. O CHECK passa a `num_nonnulls(clinical_document_id, external_prescription_id, supply_enrollment_id) = 1`.
- `dispensations` ganha `collector_name` e `collector_document`, cifrados e opcionais juntos.
- `dispensation_items`:
  - `catalog_item_id` passa a aceitar nulo, e entra `supply_catalog_item_id`;
  - `ck_dispensation_items_source` aceita a linha sem item de receita quando a dispensação é por inscrição;
  - entram `quota_override_reason` (cifrado) e `override_by_user_id`.
- **`Pharmacy::DispenseSupplies.call(location:, enrollment:, items:, collector:, by:, role:, now:)`**, comando novo:
  - confere a inscrição `active` e válida e o saldo;
  - acima do saldo, recusa com 422 `quota_exceeded`, salvo `override` do farmacêutico;
  - se quem atende é o auxiliar, a liberação pede step-up de um farmacêutico. A rota recebe `override_by` com o código.
  - Ele publica `dispensation.recorded`.
- **Rotas:** `GET /pharmacy/supply_enrollments?patient_id=` (com trilha), `POST /pharmacy/supply_dispensations`.

**Devolução:**
- `Pharmacy::RecordReturn` aceita o item de insumo, e o saldo considera a devolução.
- Bolsa de estomia → 422 `ostomy_return_not_allowed`.

## 5. Comodato

**Tabelas da cidade:**
- `device_models`: nome, tipo (`glucometer` | `cgm_reader`), fornecedor, tira compatível (`supply_catalog_item_id`), ativo.
- `device_loans`: `device_model_id`, `serial_number` (único entre os ativos), `patient_id`, `health_unit_id`, `term_accepted_at`, `loaned_at`, `returned_at`, `status` (`active` | `returned` | `replaced` | `lost`), `replaced_by_loan_id`, `police_report_number` (cifrado, só na perda), `version`.

**Rotas** `/pharmacy/device_loans` (criar, devolver, trocar, perda), pelo farmacêutico e pelo auxiliar.

**Na retirada:** a tela mostra a tira compatível do aparelho ativo do paciente.

## 6. Estomia no faturamento

- **`health_units`** ganha `ostomy_service` (bool; CHECK `kind <> 'ubs'`) e `ostomy_responsible_professional_id`.
- **Entrega da bolsa:** só numa unidade com `ostomy_service`. Fora dela, 422 `not_ostomy_service`.
- **Faturamento:**
  - `Billing::FromSupply` (job em `dispensation.recorded`) cria o `performed_procedure` com `source` `supply` (nova, com FK `dispensation_item_id`) e `sigtap_code` do item.
  - Os demais campos são o CNS e o CID da inscrição, o CBO do vínculo do responsável e a unidade.
  - Sem CNS do paciente, a entrega é recusada antes (422 `patient_without_cns`).
- **Limite do SIGTAP:** quantidade acima do `max_quantity` do SIGTAP no mês, somada à do paciente → 422 `sigtap_max_quantity`. O `Billing::Critic` não confere isso hoje.

## 7. Linha do tempo e prontuário

- `Timeline::Query::SOURCES` ganha `supply_enrollment` (aberta, renovada, encerrada), que só o profissional vê.
- `DispensationSource` mostra os rótulos do insumo.
- Na consulta, o painel do paciente mostra as inscrições ativas.

## 8. Telas

**Dashboard:**
- **Consulta:** "Programas de insumos" no `ConsultationEditor` (inscrever, renovar, encerrar), com a cota calculada à vista.
- **Farmácia:**
  - "Retirada de insumos": busca do paciente, inscrições e saldos, entrega por lote, exceção e retirada por terceiro;
  - "Inscrição com laudo externo";
  - "Aparelhos em comodato";
  - nas configurações, "Regras de cota";
  - "Importar pacientes dos programas".
- **Estoque:** entradas, transferências, posição e inventário passam a buscar o insumo.
- **Unidades:** os campos de ponto de estomia.
- **Frases:** `SUPPLIES_ERRORS` em `src/lib/suppliesErrors.ts`.

**Maintenance:**
- os dois interruptores;
- `MISSING_LABELS` com `pharmacy_supplies_disabled`;
- "Importar catálogo de materiais", fora de produção.

**Catalog:** o teste do catálogo público que proíbe "insumo|material" muda quando os insumos entrarem no catálogo, no fechamento.

## 9. Eventos e LGPD

**Eventos** (só ids):
- `supply_enrollment.opened`
- `supply_enrollment.renewed`
- `supply_enrollment.closed`
- `supply_enrollment.inactivated`
- `device_loan.changed`
- `supply_enrollment_import.applied`

A dispensação reaproveita `dispensation.recorded` e `dispensation.returned`.

**Sigilo:**
- O CID, o perfil, o laudo externo e quem retira ficam cifrados e nunca vão em log, URL nem lista.
- O CSV de importação é cifrado e apagado depois.
- Spec de sigilo: `spec/security/supplies_secrecy_spec.rb`.

## 10. Testes

**Api:**
- a quarta chave em todos os CHECKs e no `of_lot`;
- a carga CATMAT 6515/6550;
- a inscrição na finalização (abrir, renovar, encerrar), pela farmácia e por importação;
- a cota `fixed` e `per_prescription` com teto;
- o período a partir da primeira retirada;
- a exceção com o farmacêutico;
- a devolução que volta à cota e a da bolsa recusada;
- o comodato;
- a estomia no faturamento (ponto de estomia, CNS, limite do SIGTAP);
- a inativação em 180 dias;
- o sigilo;
- a suíte completa.

**Fronts:** vitest e prova no navegador.

## 11. Decisões (Q-n)

| # | Decisão |
|---|---|
| Q1 (coordenador, contrato) | O bloco da consulta se chama `supply_programs`, porque `consultations.supplies` já existe na odontologia. |
| Q2 (coordenador, contrato) | A inscrição nasce na finalização, pelo `SupplyPrograms::Materialize` dentro do `Consultations::Finalize`, no molde do plano odontológico. A farmácia só vê consulta finalizada (decisão 18). |
| Q3 (coordenador, contrato) | O ponto de estomia é um atributo da unidade (`ostomy_service`, nunca UBS), e o faturamento sai com o CBO do responsável configurado (decisão 13). |
| Q4 (coordenador, contrato) | O limite do SIGTAP para a bolsa é conferido na entrega, pelo comando dos insumos, porque o `Billing::Critic` não confere quantidade máxima. |
| Q5 (coordenador, contrato) | A carga do CATMAT de materiais em produção é pela rake, e fora de produção também pela mutation do maintenance, como na Q12 do 27b. |
| Q6 (api D1–D3; maintenance DM1–DM2) | **Catálogo de materiais.**<br>- As releases ficam em tabela própria, `supply_catalog_releases`, para não derrubar a release ativa do 6505.<br>- A unidade de fornecimento vem da PDM (`consultarMaterialUnidadeFornecimento`). Sem `UN`, o item fica com `unit_review`.<br>- O grupo do item sai de regras num YAML. Para revisar, edita-se o YAML e recarrega-se.<br>- No maintenance, a revisão é só leitura, e a carga não pede TOTP, como a de medicamentos. |
| Q7 (api D4–D5, D18; dashboard D1–D3, D10) | **Consulta e prontuário.**<br>- O bloco `supply_programs` segue a forma do Valor 5 do plano do api. O `PATCH` do rascunho devolve a cota calculada. A inscrição ganha `closed_in_consultation_id`.<br>- O painel do paciente lê `GET /patients/:id/supply_enrollments`, e o detalhe traz o CID, para o profissional em contexto.<br>- A lista de CIDs do diabetes é fixa em YAML: E10–E14 e O24.<br>- Os códigos da linha do tempo são os do plano do api.<br>- A linha BPA da bolsa não aparece para o cidadão. A `supply_enrollment` não vai para o PEC externo. |
| Q8 (api D6–D8; dashboard D8) | **Histórico e cota.**<br>- Entram a tabela `supply_enrollment_events` e a coluna `activated_at`, para a linha do tempo e para os 180 dias.<br>- `dispensation_items` copia o `supply_group` do item.<br>- As regras de cota são só de acréscimo (`replaced_at`), com uma versão única do conjunto. O `GET` e o `PUT` levam `expected_version`, e o `PUT` pede step-up. |
| Q9 (api D9; dashboard D6) | **Estoque.** A busca de item aceita `item_kind: "supply"`. Entrada, posição e mínimo aceitam `supply_catalog_item_id`. A tela trata insumo como um domínio próprio de busca, separado da receita. |
| Q10 (api D10; dashboard D4–D5) | **Retirada.**<br>- A exceção vai como `override { reason, pharmacist_user_id, code }`, com `GET /pharmacy/locations/:id/pharmacists` para escolher o farmacêutico.<br>- As formas da lista com saldos, da retirada e do laudo, os códigos de recusa e a dispensação com receita nula são os do plano do api. |
| Q11 (api D11–D12) | **Estomia.**<br>- O CNS e o limite do SIGTAP só são exigidos com o `procedure_billing` ligado. Sem o SIGTAP no item, a recusa é `supply_without_sigtap`. `max_quantity` é o `QT_MAXIMA_EXECUCAO`.<br>- O responsável do ponto de estomia precisa de vínculo ativo na unidade, e a unidade precisa de CNES. |
| Q12 (api D13–D15; dashboard D7, D9) | **Aparelhos e importação.**<br>- `device_models` é gravado pelo admin, com step-up, e lido por quem entrega.<br>- O CSV de importação tem cabeçalho fixo, o do plano do api. A conferência roda em `dry_run`: casa pelo CPF/CNS sem criar paciente, e o paciente só é criado na aplicação. Não há "desfazer".<br>- A planilha de saldo inicial do 27b ganha o `tipo_produto` `insumo`, acrescentado na execução dos insumos. |
| Q13 (api D16–D17; maintenance DM3) | **Convenções.**<br>- O "jsonb cifrado" segue o molde do código: coluna `text` com `serialize` e `encrypts`.<br>- Entram no R18 `supply_catalog.imported` e `maintenance.supply_catalog.imported`.<br>- O pré-requisito do `supply_programs` usa o motivo `clinical_record_disabled`, que já tem frase. |
| Q14 (api Task 0 Step 4, correspondência SIGTAP × CATMAT) | **Correspondência da estomia sob revisão.**<br>- O `config/supplies/ostomy_sigtap.yml` sai com as 4 regras propostas (0701050012, 0701050020, 0701050047 e 0701060026, PDM 19897), todas com `review: true`. O 0701060034 e o 0701060042 ficam fora: sem nome em nenhuma fonte, a regra seria palpite.<br>- Uma regra com `review: true` não é aplicada em produção. Fora de produção ela vale, para a prova e o staging.<br>- Uma regra só é aplicada se o código existir na SIGTAP carregada da competência, e no `rl_procedimento_registro` como BPA-I.<br>- Sem regra aplicada, o item fica sem `sigtap_code`, e com o `procedure_billing` ligado vale o `supply_without_sigtap` (Q11).<br>- Gate de go-live: conferir os nomes, o `QT_MAXIMA_EXECUCAO` e as regras contra a release real da SIGTAP, tirar o `review` das regras confirmadas e decidir o 0701060034 e o 0701060042. |
| Q15 (api pré-voo B3; dashboard Task 5) | **Programas no rascunho da consulta.** O `<consultation>` traz `supply_programs` no topo, só enquanto a consulta é rascunho. Cada linha vem com a `quotas` calculada (Q7). Depois da finalização, o campo não vem, e o dashboard trata a ausência. O CID e o perfil clínico seguem a regra de sigilo: só no corpo, nunca em log, URL ou evento. |
| Q16 (api pré-voo B4; maintenance Task 2; substitui a nota Q6 do api) | **SDL do catálogo de materiais.** Vale o SDL do plano do maintenance: `SupplyCatalog { currentRelease, groupCounts, reviewItems(first:) }`, sem filtro. A Task 2 do api cria os tipos e atualiza o `maintenance_schema_spec`. |
| Q17 (api pré-voo N2) | **Interruptores fora do cidadão.** O `pharmacy_supplies` e o `supply_programs` entram no `CITIZEN_HIDDEN`, como os do 27b e do 26c. O cidadão não vê os insumos nesta entrega. |
| Q18 (api Task 2; ajusta a Q14) | **Regra em revisão fora do dev, e grupos pelo CATMAT real.**<br>- A regra com `review: true` é ignorada com `Rota.deployed?`, ou seja, em produção e em staging. A Q14 dizia que ela valia no staging; vale só no dev e no teste. O `deployed_environment_guard_spec` proíbe `Rails.env.production?`, e o projeto trata o staging como produção. A prova do faturamento da bolsa por regra é no dev. Quando o gate da Q14 tirar o `review`, a regra passa a valer em todos os ambientes.<br>- A bolsa é a PDM ativa "SISTEMA P/ ESTOMIA", com "TIPO: BOLSA" na descrição.<br>- O acessório exige a aplicação INTESTINAL ou URINARIA. Os itens de traqueostomia da PDM 19898 caem em `other`. A BASE ADESIVA conta como acessório.<br>- Toda regra do `ostomy_sigtap.yml` exige BOLSA. A base adesiva não recebe código, o que evita cobrar duas vezes o sistema de 2 peças. O 0701050047 (2 peças) vem primeiro. A conferência do gate da Q14 inclui essa ordem e a ausência de código na base adesiva. |
| Q19 (api Task 5; dashboard, tela de mínimos) | **PUT de mínimos com o insumo desligado.**<br>- A forma da linha é a da api Task 5. A do insumo é `{ catalog_item_id: nil, supply_catalog_item_id, minimum, item }`. A do medicamento vem sem a chave `supply_catalog_item_id`. O dashboard lê `supply_catalog_item_id ?? catalog_item_id`.<br>- O PUT substitui a lista inteira do local. Com o `pharmacy_supplies` desligado, o `SaveMinimums` deixa como estão os mínimos de insumo já gravados, sem zerar, e uma linha de insumo no corpo responde 403 `feature_disabled`. Assim, desligar o interruptor e salvar os mínimos de medicamento não apaga o que a cidade configurou.<br>- Com o interruptor ligado, o dashboard sempre manda a lista completa do local, medicamentos e insumos, mesmo quando a tela estiver filtrada. |
| Q20 (api Task 6; dashboard, envio à BNAFAR e planilha) | **Insumo no envio à BNAFAR.**<br>- O insumo vai no REPE/RESMPE pelo mesmo `bnafar_medications`, com a chave `supply:<id>`. A terminologia é o CATMAT, e o `numero` é o CATMAT do lote, sem VMP nem AMPP. O payload do medicamento não muda.<br>- A planilha do 27b aceita o tipo insumo. Com o `pharmacy_supplies` desligado, a linha volta como `domain_disabled`. Os códigos do `Validator::CODES` ficam os mesmos.<br>- Dashboard: o `api.ts` tira o domínio do prefixo do `item_key`, e `supply:` é um prefixo novo, que precisa ser reconhecido. Um prefixo desconhecido não pode virar medicamento. |
| Q21 (api Task 8; ajusta a Q8) | **Versão do conjunto de regras guardada à parte.**<br>- A versão deixa de vir do `MAX(version)` das regras. Só as regras não bastam: gravar a lista vazia marca as ativas como substituídas sem criar linha, e o máximo não sobe. Assim, um `PUT` antigo com o mesmo `expected_version` passa por cima do conjunto vazio sem aviso.<br>- Entra a tabela `supply_quota_rule_sets` (banco da cidade), com `program` (único), `version` (bigint), `updated_at` e `updated_by_user_id`. Ela vai numa migração de cidade nova, a `20261127900003`, e a 900002 não é editada. O comodato passa a `20261127900004` e a importação a `20261127900005`; o plano do api ainda cita 900003 e 900004 para essas duas.<br>- O `PUT` faz, na mesma transação: `INSERT … ON CONFLICT DO NOTHING`, depois `SELECT … FOR UPDATE` da linha do programa e a comparação com o `expected_version`. Se não bater, responde 409 `supply_quota_rules_changed`, o código do Valor 4 do plano, que o dashboard já mapeia.<br>- Todo `PUT` aceito, inclusive o da lista vazia, soma 1 à versão. As regras novas levam essa versão. Sem linha, a versão é 0.<br>- O JSON não muda: o `GET` devolve a `version` da tabela, e o dashboard só a repete no `expected_version`.<br>- Specs: o ABA da Task 8 (ler v1, gravar [], gravar [X], o `PUT` com expected 1 responde 409); a lista vazia sobe a versão; dois `PUT` concorrentes com a mesma versão, em que só um passa. |
| Q22 (api Task 9; ajusta a Q7) | **Rotas do painel, rascunho preso e CID no rascunho.**<br>- As rotas do painel ficam no `scope "/attendance"`, como o `patient_medications`: `GET /attendance/patients/:id/supply_enrollments` e `GET /attendance/supply_enrollments/:id`. O pré-voo do dashboard confere o prefixo e o proxy.<br>- Com o `supply_programs` desligado, o `PATCH` do rascunho aceita `supply_programs: []` ou o bloco ausente, para limpar. Qualquer linha continua respondendo 403 `feature_disabled`. A finalização com linhas segue recusada (A14). O dashboard, ao receber esse 403, oferece remover o bloco.<br>- Enquanto a consulta é rascunho, o CID e o perfil ficam em `consultations.draft_items` sem cifra, como o CID dos problemas avaliados já fica hoje. É uma exceção à regra de sigilo da §9, aceita nesta entrega com condições:<br>  - o campo é zerado na finalização e no descarte do rascunho;<br>  - o rascunho nunca vai em evento, log, URL nem lista;<br>  - a inscrição grava tudo cifrado;<br>  - o `supplies_secrecy_spec` cobre o bloco do rascunho fora de log e de evento, e ele zerado depois da finalização.<br>  Cifrar o `draft_items` inteiro é uma questão transversal, que não fica para o 27.<br>- Também valem: uma linha por programa no bloco, `enrollment_exists` já no rascunho e o `close` com `program` opcional. |
| Q23 (api Task 10; dashboard, painel de saldo) | **Janela do ciclo da cota.**<br>- O ciclo conta em datas do calendário, no fuso da cidade, a partir da data da primeira retirada, e não do instante.<br>- Com `period_days` 30, o ciclo cobre os dias 1 a 30, inclusive, e `period_end` = início + 29. Uma retirada no dia 31 (início + 30) ou depois abre um ciclo novo.<br>- Sem retirada no ciclo atual, `available = quantity` e `period_start`/`period_end` vêm nulos. O dashboard mostra "sem retirada no período".<br>- Specs: dia 30 ainda no ciclo, dia 31 em ciclo novo, e uma retirada às 23h30 no fuso da cidade conta no dia local, com `travel_to` fixo (a lição dos flakies de relógio).<br>- Também valem: o evento da farmácia com `consultation_id` nil, o 409 `enrollment_exists` com path `program`, a reativação da inativa mais recente e `devices: []` até a Task 14. |
| Q24 (api Task 11; dashboard, retirada) | **Ordem das travas e recusas da liberação do farmacêutico.**<br>- A ordem das travas é a mesma da `Finalize` e do `RecordExternal`: primeiro o paciente, depois a inscrição e por último os lotes. A retirada toma o `KEY SHARE` do paciente antes de travar a inscrição, não só antes dos lotes. Isso é provado por um spec de duas threads, com `pop(timeout:)`.<br>- O código errado responde **422** `{ error: "override_code_invalid", path: "override.code" }`, e não 401. O dashboard trata qualquer 401 como sessão expirada (`actionErrors.ts:32`), e o step-up do `mfa_controller` já usa 422 para o código inválido.<br>- O auxiliar sem farmacêutico válido recebe 403 `{ error: "override_requires_pharmacist", path: "override.pharmacist_user_id" }`.<br>- Limite de tentativas: 10 a cada 3 min com `override.code`, por usuário e por `pharmacist_user_id`. Acima disso, responde 429 `{ error: "too_many_requests" }`, como o `mfa_controller`. O passo TOTP é consumido uma vez, e um passo nulo é recusado. A chave dos baldes leva a cidade. O limite por `pharmacist_user_id` permite que um colega da mesma cidade bloqueie por 3 min as liberações de um farmacêutico. Isso é aceito, porque é o que impede testar o TOTP dele a partir de várias contas. Cada código errado fica registrado, com quem tentou e o alvo, para o abuso aparecer.<br>- A frase do 429 entra na lista consolidada. Proposta: "muitas tentativas com o código do farmacêutico: espere alguns minutos e tente de novo". |
| Q25 (api Task 13; ajusta a Q14) | **Release da SIGTAP na entrega da bolsa.**<br>- A release é a de `Terminology::Sigtap.release_for(competência)`, ou seja, a ativa da competência do mês local da entrega ou, se ela não existir, a última ativa anterior. É o molde dos módulos 18, 19 e da TFD. Sem isso, toda virada de mês pararia a entrega de bolsa até a cidade carregar a release nova.<br>- O código precisa existir nessa release e no `rl_procedimento_registro` como BPA-I (instrumento "02").<br>- Só sem nenhuma release ativa até aquele mês, com o `procedure_billing` ligado, a entrega é recusada com `supply_without_sigtap` (Q11). O runbook de go-live exige a SIGTAP carregada antes de ligar o faturamento.<br>- Specs: com a release do mês anterior e sem a do mês, a entrega passa e usa a anterior; sem nenhuma release, a recusa é 422 `supply_without_sigtap`. |
| Q26 (api Task 13) | **Faturamento ligado entre a entrega e o job.**<br>- Nem (a) nem (b). O `FromSupply` confere de novo, no momento do job, o que a entrega com o faturamento ligado teria conferido. Ele só cria a linha BPA-I se, ao mesmo tempo:<br>  - o paciente tem CNS;<br>  - o código existe na release de `release_for` como BPA-I "02";<br>  - a quantidade, somada às linhas `source supply` já faturadas do paciente com o mesmo código no mês local, não passa do `max_quantity`.<br>- Se alguma falhar, não cria a linha, não faz retry e não levanta erro. Sem log (Q35): o pulado volta só no retorno, `skipped: [{dispensation_item_id, reason}]`.<br>- Não entra flag nova na dispensação. O retry do `ResponsibleMissing` também alarga a janela, e a reconferência a cobre.<br>- O motivo: o `Critic` não confere o `max_quantity` (§6), e uma linha acima do teto vira glosa. A trava continua sendo a da entrega. A reconferência no job só garante que nada acima do teto ou sem CNS seja faturado.<br>- Specs: entrega com o faturamento desligado e job com ele ligado, (1) dentro do teto, que fatura; (2) acima do teto, sem linha; (3) sem CNS, sem linha. |
| Q27 (api Task 14; ajusta o plano do dashboard) | **Comodato de aparelhos.**<br>- Toda escrita leva `location_id`: `POST /pharmacy/device_loans` e `/:id/{return,replace,loss}`. A unidade e a permissão vêm do local, como nas outras escritas da farmácia. O dashboard manda o local selecionado na tela da farmácia.<br>- O local do ato pode ser diferente do local do empréstimo, por exemplo a devolução em outra farmácia da cidade, desde que o usuário tenha permissão nele. O empréstimo guarda o local de origem, e o ato guarda o seu.<br>- A troca exige `term_accepted: true` (termo novo para o aparelho novo) e responde 201 com o empréstimo novo.<br>- `devices` no `GET /pharmacy/supply_enrollments` só vem preenchido na inscrição do diabetes. Na estomia vem `[]`.<br>- Um ato sobre empréstimo já encerrado (devolução, troca ou perda de novo) responde 409 `device_loan_changed`. |
| Q28 (api Task 16; ajusta a A17) | **CPF e CNS em conflito na importação.**<br>- O CPF continua vencendo quando a linha traz os dois.<br>- Se o CNS for de outro paciente da cidade, a linha não é aplicada: volta com 422 `identifier_conflict`, path `cns`, no `dry_run` e no apply, sem gravar nada. Inscrever insulina no paciente errado é o risco clínico do módulo.<br>- Se o CNS não existir na base, ou for do mesmo paciente, vale a A17.<br>- A frase do `identifier_conflict` entra na lista consolidada. |
| Q29 (api Task 16; dashboard, importação) | **Valores do CSV e relatório da importação.**<br>- Os valores vão em português, minúsculos e sem acento, como o `tipo_produto` da planilha do 27b (`medicamento`, `vacina`, `insumo`). O leitor mapeia para os enums internos:<br>  - `programa`: `diabetes` \| `estomia`;<br>  - `tipo_insulina`: `nph` \| `regular` \| `analogica` \| `nenhuma`;<br>  - `tipo_estoma`: `colostomia` \| `ileostomia` \| `urostomia` \| `outro`.<br>  O modelo e a tela do gestor mostram esses valores. Valor fora da lista é erro de linha no campo.<br>- A `validade` usa a data ISO (AAAA-MM-DD), como no 27b.<br>- A paginação do relatório usa `before`/`next_before`, como no 27b. O dashboard troca o `next_after` do plano por ele.<br>- `file_too_large` responde 413, como no 27b.<br>- Depois do apply, `rows_valid` é o número de linhas realmente aplicadas.<br>- O upload de 5.000 linhas é medido na prova. Se passar do tempo da requisição, vira Q-n. |
| Q30 (api Task 16; §9) | **Coluna do erro, trilha e retenção do CSV da importação.**<br>- O erro de linha não leva `path`. Cada código aponta para a sua coluna do relatório (`identifier_conflict` → `cns`), e o dashboard usa esse mapa. Sem coluna nova.<br>- Sem `person_viewed!` no upload e no apply. O apply é uma escrita: cada inscrição criada publica `supply_enrollment.opened`, e a importação publica `supply_enrollment_import.applied`. Esse é o rastro. Condição: o relatório só mostra o número da linha, os códigos e os valores que o próprio gestor enviou, nunca o nome ou outro dado do paciente encontrado na base. Se mostrar dado da base, grava `person_viewed!` por paciente exibido.<br>- A §9 diz que o CSV é apagado depois, e isso vale nesta entrega:<br>  - o CSV cifrado é apagado no apply e no descarte, e a linha da importação fica sem o arquivo;<br>  - uma importação não aplicada nem descartada expira depois de 7 dias: o job diário da fila `housekeeping` a descarta e apaga o CSV, e as linhas do relatório também saem.<br>  Specs: o CSV apagado depois do apply, do descarte e da expiração, e a importação de 6 dias intacta.<br>- A planilha de abertura do 27b tem a mesma lacuna. Ela vai num card próprio, fora desta entrega. |
| Q31 (revisão da branch do api: I3, I4, I5, Task 19) | **Fechamento da revisão do api.**<br>- **I4, importação aplicada em parte:** o `Discard` passa a ser aceito depois de um apply interrompido. As inscrições já aplicadas ficam, porque não há desfazer (Q12), e as linhas aplicadas também ficam. O `file_data` fica `NULL`, e as linhas pendentes não são mais aplicadas. O `ExpireJob` faz o mesmo aos 7 dias. O trigger só deixa apagar as linhas de importação descartada sem nenhuma linha aplicada. Specs: descarte depois do apply parcial e expiração dele aos 7 dias, com as inscrições aplicadas intactas.<br>- **I3:** o `ExpireJob` roda com o interruptor ligado ou desligado, porque a retenção é da §9.<br>- **I5:** o `POST /pharmacy/supply_dispensations` também exige o `supply_programs`, além do `pharmacy_supplies`, porque a retirada por inscrição faz parte do programa. Sem ele, responde 403 `feature_disabled` com `feature: "supply_programs"`.<br>- **`performed_procedures.cid10` em claro na linha BPA-I da bolsa:** fica como está. É o desenho do módulo 22, porque o arquivo BPA precisa do CID, e todas as fontes gravam assim. A questão é do faturamento inteiro, fora desta entrega.<br>- **`supply_dispensation.override_rejected`:** o payload leva `city_id` além dos 4 ids, para rastrear o audit de plataforma até a cidade.<br>- **Go-live:** com o `procedure_billing` ligado em staging ou produção, nenhuma bolsa sai até o gate da Q14 tirar o `review` das regras (Q18). O gate da Q14 vem antes de ligar o faturamento numa cidade com ponto de estomia, e isso vai no runbook e no card do gate. |
| Q32 (api rodada 2; dashboard, importação) | **Contagem depois do descarte parcial.**<br>- O `report` gravado continua como o retrato da validação e não é reescrito no `Discard` nem no `ExpireJob`. O trigger não muda.<br>- O JSON da importação calcula `rows_applied` a partir das linhas (`rows[]` com status aplicado) em todos os status, em vez de ler do `report`. Assim, uma importação descartada depois de um apply parcial nunca mostra "0 aplicadas".<br>- O dashboard mostra o número do JSON e nunca soma por conta própria.<br>- Spec: descarte depois de 1 linha aplicada → `rows_applied: 1`. |
| Q33 (maintenance pré-voo; api, SDL da Q16) | **Pré-voo do maintenance e frases.**<br>- O `groupCounts` traz todos os grupos conhecidos, inclusive os com 0, para que uma regra do YAML que não casou (por exemplo o `ostomy_accessory`) apareça como 0 e não suma. É mudança no api, na branch dos insumos, antes do `--full`. O maintenance mostra o 0.<br>- O trilho continua "Medicamentos" (P5). O título do painel já diz "Catálogo de materiais".<br>- São 4 importações (CATMAT, Anvisa, OBM e materiais). A trava de uma por vez é só da tela (P4).<br>- Sai "ocultos para revisão": a contagem de ocultos só aparece quando for maior que 0 (A3, frase 3a).<br>- O `suspicious_drop` dos materiais fala de classe (A6, 3b). O parágrafo diz que a regra vale depois do deploy ou do reinício do api (A9, 3c).<br>- Frases do §5 do pré-voo do maintenance aprovadas como propostas (1–14, 3a–3f), mantendo o " — " porque espelham as frases existentes do maintenance (`MedicationCatalog.tsx`, `medications.ts` e as frases de API antiga). A regra dos dois-pontos da Q33 do 26c vale para as frases novas do dashboard. |
| Q34 (dashboard pré-voo) | **Pré-voo do dashboard e frases.**<br>- B1–B6 seguem as Q-n já decididas. Ficam registrados dois pontos:<br>  - B2: na consulta, o corpo leva sempre `supply_programs`, com linhas ou `[]`;<br>  - B6: com o interruptor desligado, as linhas de insumo ficam só para leitura e fora do `PUT` dos mínimos.<br>- A18: o responsável do ponto de estomia só entra na edição. Na criação, a seleção fica desabilitada com a frase "salve a unidade antes de escolher o responsável". O api não muda.<br>- A8 + Q32: a aplicação parada no meio é `validated` com `rows_applied > 0`.<br>- As frases do §5 do pré-voo do dashboard estão aprovadas como propostas, com três trocas:<br>  - "Aparelho em comodato: <modelo> · nº <série> · tira compatível: <nome>" (sem o " — ");<br>  - `override_code_invalid`: "o código do farmacêutico não confere: peça o código atual do autenticador";<br>  - `supply_without_sigtap`: "a bolsa ainda não tem código SIGTAP válido nesta cidade: a entrega espera a revisão do catálogo ou a carga da SIGTAP" (Q25, Q31). |
| Q35 (api Task 20, suíte completa; ajusta a Q26) | **Sem log no faturamento.**<br>- O `Billing::FromSupply` não registra log. A invariante do faturamento (ADR 0039, FW15) proíbe log em todo `app/commands/billing`, e ela prevalece sobre o texto da Q26.<br>- Vale o molde do `FromTfd`: o item pulado volta só no retorno, como `skipped: [{dispensation_item_id, reason}]`. O retry deixa de repetir log.<br>- As outras três falhas da suíte são listas fixas desatualizadas: a allowlist de GET do atendimento, com as rotas `/attendance/patients/:id/supply_enrollments` e `/attendance/supply_enrollments/:id`, e o `Platform::Features::KEYS` do `city_record_settings`, com `pharmacy_supplies` e `supply_programs`. Elas entram nas listas sem afrouxar as guardas. |
| Q36 (dashboard Task 2) | **Frases novas do dashboard e o 429.**<br>- As frases de validação local fora da §5/Q34 ficam aprovadas como estão em `supplies.ts` e `supplyPrograms.ts`, na forma ": ": os limites da retirada, quem retira, série e boletim, o editor da inscrição e as 7 das regras de cota.<br>- O `too_many_requests` não tem frase única. No api, o 429 sai de três limites diferentes nessas telas:<br>  - `POST /pharmacy/supply_dispensations` com `override.code` (10 em 3 min): fica a frase do código do farmacêutico;<br>  - `GET /pharmacy/supply_enrollments` e `GET /pharmacy/device_loans` nominal (30 por minuto): "muitas consultas seguidas: espere um minuto e tente de novo";<br>  - as buscas do atendimento seguem a frase que já existe em `attendance.ts`.<br>- O dashboard escolhe a frase pela rota que chamou, nunca só pelo status. Um spec por rota confere a frase. |
