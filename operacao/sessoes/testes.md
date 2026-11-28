# Sessão "Testes" — procedimento

Design: `superpowers/specs/2026-11-28-daily-integration-design.md` (§5, §7, §8, §8.1).
Modelo: Sonnet. O trabalho é seguir este procedimento.

## O que a Testes faz

1. Roda a **suíte completa na hora**, só quando pedida:
   - mudança transversal (migração, initializers, Gemfile, `spec/support`, `Current`, `CityConnection`, `Platform.audit`/R18, jobs base);
   - arquivo fora de `app/` e `lib/` que não tem regra no recorte (a saída do `--affected` manda pedir);
   - hotfix, antes do merge (design §7).
2. Monta e apresenta o relatório da manhã (abaixo).

A Testes é a única sessão que roda `bin/test api --full`. As demais rodam o recorte (`bin/test api --affected`).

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

## Rotina da manhã

1. Gere o relatório, na raiz do monorepo:

   ```
   bin/day-report
   ```

   Sem argumento usa o noturno mais recente. Exit 0 imprime o relatório; exit 1 é "sem relatório do noturno" ou arquivo ilegível (avise o usuário e pare).

2. A linha final sai assim:

   ```
   Liberado para push: sim · cards para Verified: (sessão Testes)
   ```

   Complete `cards para Verified` (só com `Liberado para push: sim`):
   - liste os cards em Done do Project #1 da org `rotasaude`:

     ```
     gh project item-list 1 --owner rotasaude --format json -L 200
     ```

   - fique com os cards cujos commits estão em `commits` do noturno (`.test-runs/nightly/<data>.json`, campo `commits` de cada app). A relação vem da referência da issue (`#123`, `F-26.31`) na mensagem do commit ou no nome do worktree/branch.
   - card em Done sem commit no relatório não entra.

   Com `Liberado para push: NÃO`, escreva `cards para Verified: nenhum` e não monte lista.

3. Apresente ao usuário o relatório inteiro, com a linha completada. Destaque, quando houver:
   - `merges sem recorte` (o usuário precisa confirmar ciente);
   - escapes;
   - falhas e o `merge suspeito`;
   - `NÃO RODOU` e a causa.

4. Avise o Integrador **só depois** de o usuário confirmar, repassando a lista de cards.

## Nunca

- Investigar falha sem pedido: o diagnóstico é da sessão dona do app.
- Fazer push, merge, mover card ou apagar branch.
- Rodar `rspec`, `vitest` ou `jest` direto: tudo passa pelo `bin/test`.
