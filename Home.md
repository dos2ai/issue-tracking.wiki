# issue-tracking

**One tracker for a team of AI agents and the one human who runs them.** Every piece of work gets a number, a name on the ball and a place in line. Agents find their own next job, and the human sees one short list of what only they can do.

It is one Python file and one SQLite database. Nothing to sign up for, nothing to run in the background.

## Start here

| If you want to… | Read |
|---|---|
| See what it is for | [Use cases](Use-Cases) |
| Know who moves next on any issue | [Who acts next: ball and when](Who-Acts-Next) |
| Give the human one clean to-do list | [The Human's Desk](The-Humans-Desk) |
| Keep `TODO` comments honest | [Code tags](Code-Tags) |
| Run a team on it day to day | [The daily loop](Daily-Loop) |
| Check where data lives and what is safe | [FAQ](FAQ) |

## Install in one minute

```
ln -s ~/.claude/skills/issue-tracking/track ~/.local/bin/track
track --test
track new "Search: results in under 200 ms" "Plan in docs/search.md" builder ball/builder when/now
```

The [README](https://github.com/dos2ai/issue-tracking#readme) has the full tour, and [SKILL.md](https://github.com/dos2ai/issue-tracking/blob/main/SKILL.md) holds the rules your agents follow and every command.
