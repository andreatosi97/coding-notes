#tools
## Setting
- Need installation
- **Authentication**
	1. **HTTPS**: prompt login using browser (OAuth protocol app = authorization & token, not authentication) -> cache it in (Windows) Credential Manager.
	2. **SSH**:
		- generate key: `ssh-keygen -t ed25519 -C "your@email.com"`
		- copy public key `~/.ssh/id_ed25519.pub` in GitHub > Settings > SSH keys
		- to test: `ssh -T git@github.com` (-> "Hi username! You've successfully authenticated...")
		- to set remote to SSH: `git remote set-url origin git@github.com:user/repo.git`
		- to add passphrase: `ssh-keygen -p -f ~/.ssh/id_ed25519`
		- if has passphrase -> add private key to ssh agent (background process holding it in memory): run agent + `ssh-add ~/.ssh/id_ed25519`. Otherwise asked every push/pull.
>**Rmk**: `gh auth login` w/ appropriate flag can use both

## Cmds
- `git init` -> set up git in current folder to track changes: create hidden `.git/` = becomes a repository (folder tracked by git)
- `git status` -> tells changes since prev ver
- `git add [file/folder/.]` -> pick changes we want in next ver: file/folder/all in current
- `git reset [file/folder/.]` -> "add inverse": take out changes from next ver
    - `--soft [commit]` -> move HEAD to commit, keep changes staged
    - `--mixed [commit]` -> move HEAD to commit, unstage changes (default)
    - `--hard [commit]` -> move HEAD to commit, discard all changes
- `git commit` -> create the actual new ver
    - `-m "[msg]"` -> specify commit msg
    - `--amend` -> rewrite last ver
- `git log` -> commits history, going back from current ver
    - `--all` -> complete history
    - `--graph` -> branching view
- `git checkout -- [file/folder/.]` -> revert/undo/discard changes (not added)
    - `[commit hash]` -> go back to prev ver (becomes HEAD)
    - `[branch name]` -> go to last ver of that branch
    - `[commit hash] [file/folder/.]` -> restore smt from prev ver into current ver (paste prev to staging -> don't change HEAD)
- `git config --global alias.[shortcut] "[cmd…]"` -> git shortcut = git cmd…
  >Ex: `git config --global alias.graph "log --all --graph"` -> `git graph`
- `git config --global user.email "[email]"` -> config git w/ GitHub mail so that commits are attributed to you
- `git config --global user.name "[name]"` -> set name associated w/ future commits
- `git remote` -> return list of remotes linked to current folder
    - `add [remote] [URL/SSH]` -> add a remote ~ name of repo URL (= pointer to another, usually remote, repo)
    - `remove [remote]` -> remove link to `[remote]`
- `git clone [URL] [foldername]` -> make a local copy of repo in current dir & link
- `git fetch` -> update all remote tracking branches (= read-only pointers = local snapshots of remote branches as of the last connection, ex: `origin/main`)
- `git push [remote] [branch]` -> push current commit & history (one branch at time)
    - `--set-upstream` -> git memorize the push "from-to flow"
- `git pull [remote] [branch]` -> update local branch w/ update from remote repo
    - `--set-upstream` -> memorize remote & branch flow
- `git worktree`: many working dirs w/ one repo, all share history, objs, refs (`.git` not folder but file pointing at starting repo)
	- `add wt-path branch-name` -> create a worktree in `wt-path` at existing branch
	- `add -b new-branch wt-path from-branch` -> new wt in `wt-path` at new branch from specified branch
	- `list` -> list all
	- `remove wt-path` -> remove when done (branch stays)