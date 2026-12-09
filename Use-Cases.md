# Use cases

The examples use a small team: **lead** (files and moves issues), **builder**, **reviewer**, **designer**, **writer**, and **human**.

## 1. A change moves through build, review and the human

The ball says who acts. It moves with the work, and nobody has to ask "is this mine?".

```
track new "Search: results in under 200 ms on 5,000 recipes" "Plan in docs/search.md" builder reviewer ball/builder when/now
track label 2 +ball/reviewer          builder is done; reviewer is up
track label 2 +ball/human             review passed; the human decides on shipping
track close 2 "Shipped in 7c2e91d"
```

Each `+ball/` replaces the one before, so an issue never has two names on the ball.

## 2. Agents pick up their own next job

When builder finishes, it does not wait to be told what is next:

```
$ track backlog builder
builder: 2 to act on, 2 waiting on others
NEXT (1)
  #7 [ball/builder,builder,todo,when/next] Cache the ingredient list  (opened 2026-12-08 17:05, updated 2026-12-09 08:32)
```

It starts the first `now` item, then the first `next`, and tells the lead which one it took.

## 3. The human gets one list, with steps

Creating an account, adding a key, picking between options: only the human can do these. They go on [the Human's Desk](The-Humans-Desk) as numbered steps, `5.1`, `5.2`, so everyone can name a single step.

```
track steps 5 <<'EOF2'
Open https://dashboard.stripe.com/register and sign up with the business email
Stay in test mode; copy the test secret key into .env as STRIPE_TEST_KEY (never paste it in chat)
`$ grep -c STRIPE_TEST_KEY .env`
EOF2
```

The `$` command gets a log attached, so the agent reads its output and the human never pastes it back.

## 4. Nothing stalls quietly

```
$ track stalled
#3 [ball/writer,when/next,writer] Landing page copy: three headline options  (opened 2026-12-03 14:02, updated 2026-12-04 10:00)
```

The lead names who holds it and what it waits on, then reminds that owner, or puts a step on the Desk if the human holds it.

## 5. Ideas for later don't get lost

"After launch", "when we have users", "plan for v2": each becomes an issue labelled `backlog` plus its owner, in the same turn it is decided.

```
track new "Shopping list export to PDF" "After the print layout (#1)" builder designer backlog ball/builder when/later
track list backlog
```

## 6. Code comments point at real work

A `TODO(#7)` in the code names an open issue. `track todo` flags a bare `TODO`, a tag pointing at a closed issue, and an open `todo` issue that no code points to. See [Code tags](Code-Tags).
