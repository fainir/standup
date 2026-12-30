# git log since yesterday: the command that keeps the whole day

```bash
git log --since=yesterday.midnight
```

**Do not write `--since=yesterday`.** To git, "yesterday" means "24 hours ago", to the minute. At three in the afternoon it leaves out everything you did yesterday before three.

## Which command shows what?

| You want | Command |
|---|---|
| Since yesterday morning | `git log --since=yesterday.midnight` |
| Only yesterday | `git log --since=yesterday.midnight --until=midnight` |
| Only today | `git log --since=midnight` |
| Since Friday, on a Monday | `git log --since="last friday.midnight"` |
| The last 7 days, from the morning of the first | `git log --since=7.days.ago.midnight` |
| Since a date | `git log --since="2026-12-01 00:00"` |

A date without a time has the same trap: git fills in the time of day it is now. So write `00:00` after it. And `--since=today` shows nothing at all in git 2.54, because there it means "now". Write `midnight`.

Add what you need:

| Only this | Add |
|---|---|
| Only your own commits | `--author="$(git config user.email)"` |
| All your branches, not only the one you are on | `--branches` |
| Also what others have pushed | `--branches --remotes` |
| No merge commits | `--no-merges` |
| One line for each commit | `--oneline` |
| With the time of day | `--format='%ad  %s' --date=format:'%a %H:%M'` |

## What did I do yesterday?

All of it together: your own commits, on every branch, without merges.

```bash
git log --branches --no-merges --author="$(git config user.email)" --since=yesterday.midnight --until=midnight --oneline
```

`--all` looks shorter, but it also lists what you put aside with `git stash`, as if it were a commit.

To have it as `git yesterday` from now on:

```bash
git config --global alias.yesterday '!git log --branches --no-merges --author="$(git config user.email)" --since=yesterday.midnight --until=midnight --oneline'
```

## The trap, tried out

A repository with four commits from Tuesday and one from Wednesday. It is Wednesday, 14:41:

```console
$ git log --since=yesterday --format='%ad  %s' --date=format:'%a %H:%M'
Wed 00:30  today 00:30
Tue 23:00  yesterday 23:00

$ git log --since=yesterday.midnight --format='%ad  %s' --date=format:'%a %H:%M'
Wed 00:30  today 00:30
Tue 23:00  yesterday 23:00
Tue 12:00  yesterday, by a colleague
Tue 09:00  yesterday 09:00
```

The first command lost half of Tuesday and said nothing about it. The commit from Tuesday 11:00 is in neither list, because it is on another branch. That is what `--branches` is for.

You can ask git what it makes of a word. On a Mac: `date -r $(git rev-parse --since=yesterday | cut -d= -f2)`, on Linux: `date -d @$(git rev-parse --since=yesterday | cut -d= -f2)`.

## A commit is still missing?

- **It has another author.** `git log --all --format='%ae' | sort -u` shows every email address in the repository. You may have used a second one on another computer or on GitHub's website.
- **It is only on GitHub.** Run `git fetch` first.
- **It was rebased.** `--since` looks at the day of the commit, not the day it was written. After a rebase, old work counts as new.
- **The dates are out of order.** `--since` stops at the first commit that is too old. `--since-as-filter=yesterday.midnight` looks at all of them (git 2.37 or newer).

## For the daily standup

In several repositories at once:

```bash
for r in ~/code/*/; do
  [ -d "$r/.git" ] && echo "# $(basename "$r")" &&
    git -C "$r" log --branches --no-merges --author="$(git -C "$r" config user.email)" --since=yesterday.midnight --oneline
done
```

Or let [standup](../README.md), this repository, do it. In the repository you are in, or in all that you [list once](../README.md#configuration), it takes your own commits on every branch, starts on Friday when it is Monday, and prints two lines that you can paste:

```console
$ npx @fainir/standup --no-llm
Yesterday: billing-demo: Add invoice export
Today: billing-demo: Check export totals
```

Free, and with `--no-llm` nothing leaves your computer.

---

Tried on December 30, 2026 with git 2.54. The options are explained in [git's documentation](https://git-scm.com/docs/git-log). Something is wrong? [Open an issue](https://github.com/fainir/standup/issues/new).
