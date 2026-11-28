# Hotfix <app> · <referência>

Copie para `hotfixes/<AAAA-MM-DD>-<referência>.md` (ex.: `2026-11-29-api190.md`) e preencha todos os campos. Design: `superpowers/specs/2026-11-28-daily-integration-design.md` §7.

## Motivo e impacto

<o que quebrou, quem foi afetado, desde quando>

## Card

<link da issue no Project #1 e F-ID, se houver>

## Commit na `main`

<app>: `<SHA completo>` (`main-hotfix-<referência>`, fast-forward)

## Resultado da suíte completa

<comando, ex.: `bin/test api -w <wt> --full`> · <N exemplos> · <duração> · <verde/vermelho> · SHA testado `<SHA>`

## Confirmação do merge na branch do dia

<branch do dia, ex.: `main-2026-11-29`> · merge em <AAAA-MM-DD HH:MM> · commit do merge `<SHA>`

## CI da `main` depois do push

<verde/vermelha e link da run>

Preencha depois que a CI terminar. Verde: o Integrador move o card do hotfix para Verified. Vermelha: o card não vai para Verified e a correção segue como novo hotfix.
