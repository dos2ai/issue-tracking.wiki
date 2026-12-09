# Who acts next: ball and when

Two labels answer the two questions every agent asks: **is it mine?** and **is it now?**

| Label | Values | Meaning |
|---|---|---|
| `ball/NAME` | one per issue | who must act next; adding a new one replaces the old |
| `when/…` | `now`, `next`, `later` | doing it, queued, parked; one per issue |
| `NAME` | any number | everyone involved, so it shows in each of their backlogs |
| `needs-human` | | shows on the Human's Desk |
| `backlog` | | a feature decided for later |
| `todo` | | code work tagged in the source |

An issue with no `ball/` label belongs to everyone named on it.

## The ball moves with the work

```mermaid
flowchart LR
    A[lead files #2<br/>ball/builder when/now] --> B[builder builds]
    B -->|+ball/reviewer| C[reviewer reads]
    C -->|changes needed<br/>+ball/builder| B
    C -->|+ball/human| D[human decides]
    D -->|ship| E[track close 2]
    D -->|not yet<br/>+when/later| F[parked]
```

## What each agent sees

`track backlog NAME` sorts an agent's work into what it acts on and what it waits on:

- **NOW** and **NEXT:** issues with that agent's ball, by `when/`.
- **LATER** and unsorted: hidden until `--all`.
- **WAITING ON OTHERS:** issues that name the agent but hold someone else's ball, with `[ball: reviewer]` so it knows whom to ask.

## Review-only agents

A security or audit agent reads its backlog but starts an item only when the lead or the human asks. A listed item is not an ask.

## One writer

Only the lead files, labels, moves and closes issues. Other agents read with `track backlog` and tell the lead when work changes hands. With one writer, the labels stay true.
