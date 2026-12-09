# The Human's Desk

Everything the human must do, in one list, in order. Each issue with the human's ball shows with its steps, numbered `N.1`, `N.2`.

## In the browser

`track serve` opens the Desk at http://127.0.0.1:9766, with a tick box per step and a Copy button per command. It follows your system's light or dark setting.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/dos2ai/issue-tracking/images/desk-dark.png">
  <img alt="The Human's Desk page: two open items, each with its opened and updated time, numbered steps, tick boxes and a Copy button" src="https://raw.githubusercontent.com/wiki/dos2ai/issue-tracking/images/desk-light.png">
</picture>

It answers only this machine: requests from any other host, and ticks posted from another site, are refused.

## In the terminal

```
$ track desk
Human's Desk: 2 open
#5 [ball/human,needs-human,when/now] Payments: create the Stripe account and test key  (opened 2026-12-08 08:15, updated 2026-12-09 08:32)
  [x] 5.1 Open https://dashboard.stripe.com/register and sign up with the business email
  [ ] 5.2 Stay in test mode; copy the test secret key into .env as STRIPE_TEST_KEY (never paste it in chat)
  [ ] 5.3 `grep -c STRIPE_TEST_KEY .env 2>&1 | tee -a ~/.track/logs/5.3.log`
Commands log to ~/.track/logs: the human never pastes output back.
```

Tick a step with `track tick 5.2`. When the last step is ticked, the script says so and the lead moves the ball on.

## Writing good steps

- One action per line, in plain words.
- Put every command in backticks.
- Write a command whose output an agent needs as `` `$ command` ``. The Desk adds `2>&1 | tee -a ~/.track/logs/N.K.log`, and the agent reads the log.
- Never mark a command that prints a secret.
- The log needs a shell with `tee`. On Windows, use PowerShell.
- Ask the human only for what only the human can do: money, accounts, passwords, publishing, production, deletions.

```mermaid
sequenceDiagram
    participant L as lead
    participant D as track (Desk)
    participant H as human
    L->>D: track steps 5 < steps.txt
    D-->>H: #5 on the Desk: 5.1, 5.2, 5.3
    H->>D: runs 5.3 (output goes to ~/.track/logs/5.3.log)
    H->>D: ticks 5.1 to 5.3
    L->>D: reads the log, moves the ball on
```
