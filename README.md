# Mac-format backup for santi020k/santi020k

This is a recovery branch, not a deployment or an app branch.

The files and history for your primary checkout are intact at commit **40ce2172999ab75369e5fe921186eac39ba59701**.

To restore it after cloning:

```sh
git fetch origin backup/mac-2026-12-07
git switch -c recovered-mac 40ce2172999ab75369e5fe921186eac39ba59701
```

See recovery.json for every local branch, stash, and linked-worktree snapshot. To recreate another branch, use the recorded commit with git branch or git switch -c. Ignored files, caches, or dangling Git objects are not included. The backup branch itself holds this index only and should never be merged or deployed.
