# Sessão "Testes" — procedimento

Design: `superpowers/specs/2026-11-28-daily-integration-design.md` (§5, §7, §8, §8.1).
Modelo: Sonnet. O trabalho é seguir este procedimento.

## O que a Testes faz

1. Roda a **suíte completa na hora**, só quando pedida:
   - mudança transversal (migração, initializers, Gemfile, `spec/support`, `Current`, `CityConnection`, `Platform.audit`/R18, jobs base);
   - arquivo fora de `app/` e `lib/` que não tem regra no recorte (a saída do `--affected` manda pedir);
   - hotfix, antes do merge (design §7).

A Testes é a única sessão que roda `bin/test api --full` **sob demanda**. As demais rodam o recorte (`bin/test api --affected`). O `bin/nightly` (agendado às 22h ou reexecução pós-correção com `--apps`) não é da Testes: é da sessão "Noturno - Test & Report".

## Pedido de suíte completa

Chega por `SendMessage`, no formato:

```
app · worktree/branch · escopo · motivo
```

Execute, na raiz do monorepo, e responda **só** o resumo do `bin/test`:

```
bin/test api [-w <worktree>] --full
bin/test <admin|dashboard|wpda|maintenance> [-w <worktree>]
bin/test campo [-w <worktree>]
```

Hotfix: `app · main-hotfix-<ref> · suíte completa · hotfix`. Informe também o SHA testado (SHA completo de 40 caracteres: `/opt/homebrew/bin/git rev-parse HEAD` na branch; neste Mac o `/usr/bin/git` aborta), porque o Integrador só avança a `main` até ele.

## Relatório da manhã: não é mais da Testes

Desde 2026-12-02, o relatório do noturno é da sessão **"Noturno - Test & Report"**. O procedimento dela está em `noturno.md`, e o rollout por app, em `integrador.md`. Ela também cuida da lista de cards para Verified, do encaminhamento de falha às sessões "Noturno - <App>" e do aviso ao Integrador.

Se um pedido de relatório da manhã, de reexecução do noturno ou de liberação chegar à Testes, recuse e indique a "Noturno - Test & Report".

## Nunca

- Investigar falha sem pedido: o diagnóstico é da sessão dona do app (no vermelho do noturno, da "Noturno - <App>").
- Fazer push, merge, mover card ou apagar branch.
- Rodar `rspec`, `vitest` ou `jest` direto: tudo passa pelo `bin/test`.
