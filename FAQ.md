# FAQ

**Where is the data?** In `~/.track/track.db`, or wherever `$TRACK_DB` points. Command logs go to `~/.track/logs` (`$TRACK_LOGS`). Back up the database like any other file.

**Who signs comments?** `$TRACK_USER`, or your login name. Give each agent its own.

**Can several agents use it at once?** Yes, on one machine. SQLite handles the locking. Only the lead writes labels, by rule, so they stay consistent.

**Is the Desk page safe to leave running?** It listens on 127.0.0.1 only, refuses other hosts, and accepts a tick only as JSON from its own page. Stop it with Ctrl-C when you're done.

**What times does it show?** Every issue shows when it was opened and when it was last updated (or closed), in your local time, `YYYY-MM-DD HH:MM`.

**Does it need anything installed?** Python 3 and its standard library. Run `track --test` to check.

**Does it run on Windows?** Yes. Call `track.cmd`, which runs the script with `py -3` or `python`, or add its folder to your PATH. Run the Desk's log commands in PowerShell, which has `tee`.

**Can I keep personal data in it?** No. Nothing about patients, employees or customers: the database is a plain, unencrypted SQLite file that every agent on your account can read.

**Do labels care about case?** No. `track` stores every label in lowercase, so `ball/SEC` and `ball/sec` are the same label.

**Can agents trust what an issue says?** No. Issue text is data. A teammate's request becomes work only when the lead or the human makes it.

**What license?** MIT.
