# Code tags

A to-do in code names its issue: `TODO(#7)`. A note about a future feature does too: `BACKLOG(#12)`. `track todo [PATH]` checks every tag against the tracker.

```python
def cached_ingredients():
    return load_all()  # TODO(#7)
```

| `track todo` reports | Meaning | Fix |
|---|---|---|
| **untracked** | a `TODO` or `BACKLOG` with no number | file the issue, add the number |
| **stale** | the tag points at a closed or missing issue | finish the work, or remove the tag |
| **no tag in code** | an open issue labelled `todo` that no code points to | tag the code, or close the issue |

The scan skips hidden folders, `node_modules` and `__pycache__`, reads only regular files under 1 MB, and never follows special files, so it is safe to run on a repository you just cloned.
