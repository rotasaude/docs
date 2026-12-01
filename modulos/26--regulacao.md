# Módulo 26 — Regulação de média e alta complexidade

- **Estado:** 26a Entregue (2026-10-29; F-26.1–F-26.7 `Verified`); 26c Entregue (2026-11-28; F-26.8–F-26.12 `Done`, `Verified` na verificação do módulo); 26b Em andamento (F-26.13–F-26.18 `Done`; F-26.19 até a tag `clinical-v1.3.0`; F-26.20 parada sem o layout da Captação)
- **Tipo:** Ciclo 2

## Escopo (intenção)

Encaminhamento ao especialista, fila regulada, classificação de risco, cotas (próprias, PPI, consórcio), APAC/OCI e teto MAC.

**Divisão (ADR 0044), decidida em 2026-10-28:**

| Entrega | O que entra | Quando |
|---|---|---|
| 26a — Regulação municipal | Pedido estruturado na consulta, fila regulada por cor e espera, prestadores, ofertas e cotas em quantidade, agendamento e desfecho, convivência com o estado, situação no wpda | Agora |
| 26b — APAC e OCI | Laudo e faixa de números da APAC, OCI (PMAE), financiamento MAC/FAEC, teto em dinheiro | Depois do 26a |
| 26c — MIRA | Envio diário à RNDS no padrão de regulação | Com credencial |

Pesquisa do 26b (2026-11-24): [`pesquisa/2026-11-24-apac-oci-teto-mac-26b.md`](../pesquisa/2026-11-24-apac-oci-teto-mac-26b.md). Cobre a numeração e o laudo da APAC, a OCI como APAC do grupo 09 paga pelo FAEC com envio mensal da fila nominal, o teto em dinheiro por prestador como espelho da FPO e o laudo de AIH das eletivas. Antes de qualquer código, faltam o layout do arquivo APAC, o dígito verificador e a SIGTAP completa.

Pesquisa do 26c (2026-11-23): [`pesquisa/2026-11-23-mira-regulacao-rnds-26c.md`](../pesquisa/2026-11-23-mira-regulacao-rnds-26c.md). O padrão é o RIRA da RNDS, e a obrigação vem da Portaria GM/MS 6.656/2025. O texto cobre o credenciamento e os achados que mudam o desenho.

## ADRs governantes

| ADR | Papel no módulo |
|---|---|
| 0044 | Regulação municipal (26a) |
| 0029 | Agenda (rede própria) |
| 0031 | Consulta (origem do pedido) |

## Funcionalidades planejadas (26a)

| ID | Funcionalidade | Superfície | ADRs |
|---|---|---|---|
| F-26.1 | Interruptor, papel de regulador e prazos por cor | api, dashboard, maintenance | 0044 |
| F-26.2 | Pedido de regulação na consulta e guia | api, dashboard | 0044, 0031 |
| F-26.3 | Fila regulada e decisões do regulador | api, dashboard | 0044 |
| F-26.4 | Prestadores, ofertas e cotas | api, dashboard | 0044 |
| F-26.5 | Agendamento e desfecho (realizado, falta) | api, dashboard | 0044, 0029 |
| F-26.6 | Convivência com o sistema do estado | api, dashboard | 0044 |
| F-26.7 | Situação do pedido no wpda | api, wpda | 0044, 0017 |

## Funcionalidades do 26c

| ID | Funcionalidade | Superfície | ADRs |
|---|---|---|---|
| F-26.8 | Interruptor e credencial `rnds_regulation` | api, dashboard, maintenance | 0044, 0047 |
| F-26.9 | Estado por pedido e documento RIRA conferido | api | 0044, 0047 |
| F-26.10 | Envio contínuo, cadeia de substituição e reconciliação | api | 0044, 0047 |
| F-26.11 | Carga inicial, alarme D-1 e telas de envio | api, dashboard | 0044, 0047 |
| F-26.12 | Simulado e validação oficial na CI | api | 0044, 0047 |

Cards criados no board #1 em 2026-11-26 e em `Done` desde 2026-11-28 (spec `superpowers/specs/2026-11-25-module-26c-mira-design.md`; contrato `superpowers/plans/2026-11-25-module-26c-mira-contracts.md`).

## Funcionalidades do 26b

| ID | Funcionalidade | Superfície | ADRs |
|---|---|---|---|
| F-26.13 | SIGTAP completa e interruptor | api, maintenance | 0044 |
| F-26.14 | Pedido por laudo (APAC, OCI, AIH) | api, dashboard | 0044 |
| F-26.15 | Faixas de numeração e dígito verificador | api, dashboard | 0044 |
| F-26.16 | Espelho da FPO e reserva de teto | api, dashboard | 0044 |
| F-26.17 | OCI e faturamento | api, dashboard | 0044 |
| F-26.18 | Remessa APAC | api, dashboard | 0044 |
| F-26.19 | Laudo em PDF e assinatura | api, dashboard, contracts | 0044 |
| F-26.20 | Fila nominal da OCI (e-SUS Captação de Filas) | api, dashboard | 0044 |

Cards F-26.13–F-26.19 criados no board #1 em 2026-11-30 (spec `superpowers/specs/2026-11-25-module-26b-apac-oci-aih-design.md`; contrato `superpowers/plans/2026-11-25-module-26b-apac-contracts.md`). Em 2026-12-01 o usuário decidiu fechar o 26b com a remessa: o F-26.18 ficou só com a remessa APAC, e a fila nominal da OCI (Task 14 do api e a volta da tela ao menu do dashboard) virou o F-26.20, `Not Started` até haver o layout do e-SUS Captação de Filas. Ela é o plano B do envio da OCI, que já vai ao MIRA pelo 26c (Q3). O ADR do 26b sai no fechamento do módulo.

## Critério de fechamento (26a)

- F-26.1 a F-26.7 verificadas, com prova no navegador.

## Entrega do 26a (2026-10-29)

| Repo | Commit | Observação |
|---|---|---|
| `api` | `51c33aee` | 44 commits; suíte completa 8072/0; migração de cidade `20261028900001` (inclui `attendances.referral_regulated`) |
| `dashboard` | `75a2d06` | 25 commits; 4607/0 |
| `wpda` | `e699cd0` | 9 commits; "Meus encaminhamentos" |
| `maintenance` | `eb18725` | interruptor `care_regulation` |
| `catalog` | `4807d7e` | F-26.6 "em validação" até a secretaria piloto digitar pedidos reais no sistema do estado |
| `docs` | contrato §13 G1–G16 | runbook [`operacao/rollout-regulacao.md`](../operacao/rollout-regulacao.md) |

**Execução em paralelo** (pedido do usuário): três frentes (api; dashboard; wpda e maintenance) com até três implementadores, fronts contra dublês até a task do api correspondente ficar pronta.

**Prova no navegador (2026-10-28/29):** pedido na consulta até a fila; ordem com vencidos no topo; motivo para furar a fila; saldo e cota esgotada; devolvido e complemento; externo agendado e realizado; CSV e guia em PDF; prazos e lista do enfermeiro; cidadão no celular (agendado, autorizado, realizado, devolvido, só declarado, interruptor desligado), sem cor, posição, CID ou prazo; interruptor no maintenance.

**Decisões tomadas na execução** (contrato §13): SIGTAP regulável com BPA mesmo havendo APAC; patologia, radiologia, medicina nuclear, patologia bucal e endoscopia como procedimento; dentista e enfermeiro com CIAP-2 quando não podem CID-10; rascunho inválido nunca bloqueia a finalização nem o adendo; `attendances.referral_regulated`; cor confirmada × efetiva; o cidadão não recebe o prazo (revelaria a cor); desfecho só a partir do dia do agendamento; "Autorizado — aguardando o agendamento".

Página de status: https://claude.ai/artifact/TEtXBsJ5skPLaU4SoTTLvj

**Rodada de fechamento (2026-10-29):** api `ded8a0eb`, dashboard `fb18217`, wpda `886ab9a` — rastro da troca de número externo, CNES do prestador próprio lido da unidade, sementes de dev resistentes a óbito, paginação dos devolvidos (contrato G17), e2e do wpda sem api real, teste do formulário de domicílio estável; suíte completa 8087/0. Card api#102 (documento assinado com os pedidos de regulação).

**Evolução registrada:** fila de cirurgia eletiva (AIH) no 26b; documento assinado listando os pedidos de regulação.

## Entrega do 26c (2026-11-28)

O 26c envia à RNDS a situação de cada pedido regulado no Rota, no padrão RIRA/MIRA (Portaria GM/MS 6.656/2025). Cada mudança substitui o documento anterior, e a tela "Envio à RNDS" mostra os pedidos aceitos, parados e recusados, com o motivo e um atalho para o dado de origem. O contrato entre apps tem as decisões Q1–Q33 em [`superpowers/plans/2026-11-25-module-26c-mira-contracts.md`](../superpowers/plans/2026-11-25-module-26c-mira-contracts.md). O relato final está em `evidencias/2026-11-28-mod26c-relato-final.md`, e os ledgers em `evidencias/2026-11-28-mod26c-{api,dashboard,maintenance}`.

| Repo | Intervalo | Commits | Suíte final |
|---|---|---|---|
| `api` | `e3e83842..e3fa0b36` | 45 | completa, 14293/0 em `e3fa0b36` |
| `dashboard` | `3b1f573..dac6b28` | 14 | 8064/0; tsc e build ok |
| `maintenance` | `18e1c31..0eab9e8` | 4 | 788/0; tsc, codegen e build ok |

**Migração** (irreversível): a de cidade `20261126900001`. Ela cria as tabelas do envio e acrescenta à `regulation_request_events` as colunas da falta (Q24).

**CI da main** (run 46172144849), na 1ª execução do `rira-validate`:
- `rira-validate` verde: 12 exemplos, validador HL7 7.0.6 e pacote `br.gov.saude.rira.fhir#1.0.0`;
- `rspec` com uma única falha, a `city_rake_spec.rb:110`, que já existia (api#194);
- `production-boot` com a falha conhecida.

O dashboard e o maintenance só foram mergeados depois dessa CI.

**Prova no navegador (2026-11-28),** contra o api da branch e uma RNDS simulada própria:

Dashboard:
- credencial testada e trocada, sem segredo na resposta;
- configurações com step-up, 409 sem reenvio automático e SIGTAP vencido;
- atalho do CBO no mês da oferta;
- carga inicial com 10 aceitos;
- 6 pedidos parados, cada um com a sua frase;
- recusado reenviado;
- visão do regulador sem "Reenviar";
- sem paciente na URL nem na lista, 375 px e teclado.

Maintenance:
- o interruptor `rnds_regulation`, sem cascata;
- o aviso do simulado para os dois envios.

**Limite conhecido (Q24/Q31):** as faltas registradas antes do deploy, sem horário e prestador, nunca vão ao MIRA. Quando estão no meio do histórico, são puladas. Quando são a situação atual, o pedido fica parado.

**Decisões de contrato na execução:**
- Q15: cor efetiva.
- Q16–Q18: janela de 15 dias, purga e data da falta.
- Q20–Q23: fim estimado, `occurrenceDateTime`, só o `no_show` como falta, esqueleto do documento.
- Q24: horário e prestador da falta.
- Q25: só códigos da RNDS; DELETE com 204 ou EHR-ERR825.
- Q26–Q27: reenvio por ajuste na fila lenta; prazos e lista do enfermeiro fora dos gatilhos.
- Q28–Q30: frase da falta antiga, atraso e fila lenta, mês da oferta.
- Q31: falta antiga intermediária pulada.
- Q32–Q33: frases das telas.

**Pendências (board #2):**
- Alta: api#191, homologação na RNDS real.
- Média:
  - api#192: mudança em massa adia o alarme D-1;
  - api#193: contratado agendado sem prestador;
  - api#194: `city_rake_spec:110` só na CI.
- Baixa:
  - api#195: conexões do `worker-dev`;
  - api#196: linha em envio de processo morto;
  - api#197: falta sem `no_show`.
- Transversal: dashboard#34, confirmação de ação sensível pelo teclado.

**Gates de go-live:**
- homologação na RNDS real (api#191);
- credencial `rnds_regulation` por cidade: PFX, `requester_id` e CNS do responsável;
- CBO do executante, SIGTAP e cor→caráter cadastrados antes de ligar;
- maintenance em produção.

Runbook de staging, no relato final:
- o maintenance liga o interruptor, e depois o administrador grava a credencial;
- trocar de ambiente só com a fila vazia;
- o simulado nunca fora da rede interna;
- deploy do api antes do dashboard e do maintenance.

Página de status: https://claude.ai/artifact/KCgHhj8h2X3Q5gX9yDsWBC

## Integrações externas

MIRA diário à RNDS se a cidade regular no Rota Saúde (Portaria 6.656/2025); convivência com SISREG (sem novas adesões), e-SUS Regulação e sistemas estaduais (CARE-PR, CROSS), todos sem API de escrita. Detalhe e fontes em
[`pesquisa/2026-10-05-mapa-de-integracoes.md`](../pesquisa/2026-10-05-mapa-de-integracoes.md).

## Depende de

Módulos 19, 17.

## Histórico

- 2026-10-05 — Registrado como `Stub` no portfólio do Ciclo 2 (brainstorm de
  novos módulos; decisão de suíte completa).
- 2026-10-28 — Desenho do 26a aprovado e `Planejado` (ADR 0044, spec
  `superpowers/specs/2026-10-28-module-26a-care-regulation-design.md`).
- 2026-10-29 — 26a **implementado, publicado e Entregue** (ver "Entrega do 26a").
- 2026-11-25 — Desenho do 26c aprovado e `Planejado` (spec `superpowers/specs/2026-11-25-module-26c-mira-design.md`).
- 2026-11-28 — 26c **implementado, publicado e Entregue** (ver "Entrega do 26c").
