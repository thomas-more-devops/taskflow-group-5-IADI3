# Mazan's Git practice

## Interactive rebase

Used `git rebase -i` to reword an earlier commit message on this branch
without changing its content, to clean up the history before it's reviewed.

## Cherry-pick

Cherry-pick copies a single commit from another branch onto the current one.
This section was written on a throwaway branch (`practice/mazan-cherry-source`)
and brought into `practice/mazan` with `git cherry-pick`.

## Stash

`git stash push -m "WIP: practicing git stash"` set aside an uncommitted edit
to this file, then `git stash pop` brought it back.

## Git log before rebase

```
db31f46 practice: add rebas section
0ff2572 practice: create Git practice notes
4e50d99 Merge pull request #23 from thomas-more-devops/setup/professional-repo
3050109 Merge pull request #24 from thomas-more-devops/feature/containerize-with-backend
7f7bb1f fix: check response.ok on API calls and clear tasks server-side
```

## Git log after rebase

```
97fc06a practice: add rebase section
5562adc practice: create Git practice notes
4e50d99 Merge pull request #23 from thomas-more-devops/setup/professional-repo
3050109 Merge pull request #24 from thomas-more-devops/feature/containerize-with-backend
7f7bb1f fix: check response.ok on API calls and clear tasks server-side
```

The first attempt reworded the wrong commit in the todo list (interactive
rebase lists commits oldest-first, not newest-first), swapping the typo onto
"create Git practice notes" instead of fixing it. A second `rebase -i HEAD~2`
corrected both messages.

## Git reflog

```
8f5ccf0 HEAD@{0}: reset: moving to HEAD
8f5ccf0 HEAD@{1}: cherry-pick: practice: explain cherry-pick
97fc06a HEAD@{2}: checkout: moving from practice/mazan-cherry-source to practice/mazan
530bde4 HEAD@{3}: commit: practice: explain cherry-pick
97fc06a HEAD@{4}: checkout: moving from practice/mazan to practice/mazan-cherry-source
97fc06a HEAD@{5}: rebase (finish): returning to refs/heads/practice/mazan
97fc06a HEAD@{6}: rebase (reword): practice: add rebase section
536da06 HEAD@{7}: rebase (reword): practice: add rebas section
```

## Git stash list before pop

```
stash@{0}: On practice/mazan: WIP: practicing git stash
```
