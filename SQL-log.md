## Retrieving the SQL log

```
PRAGMA branch_log [ [{start}] {end} ]
```

### Examples

```
PRAGMA branch_log
```
&#8627; returns all the logs from the current branch (and up to current commit)

```
PRAGMA branch_log test
```
&#8627; returns all the logs from the test branch

```
PRAGMA branch_log test.25
```
&#8627; returns all the logs from the test branch up to commit 25

```
PRAGMA branch_log test.12 test.25
PRAGMA branch_log test.12-25
```
&#8627; returns the logs from the test branch from commit 12 up to commit 25

```
PRAGMA branch_log test.12 .
PRAGMA branch_log test.12-.
```
&#8627; returns the logs from the test branch from commit 12 up to the last commit

```
PRAGMA branch_log -n 5
```
&#8627; returns 5 log items from the current branch starting at the last commit

```
PRAGMA branch_log test -n 5
```
&#8627; returns 5 log items from the test branch starting at the last commit

```
PRAGMA branch_log test.25 -n 5
```
&#8627; returns 5 log items from the test branch up to commit 25

```
PRAGMA branch_log --strict test
```
&#8627; returns only the logs that were generated on the test branch. no logs from source branches are returned
