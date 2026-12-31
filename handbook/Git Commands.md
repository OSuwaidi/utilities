# Git Commands

<br>

## Repository Setup and Configuration

### Initialize a repository

```sh
git init
```

### Configure author identity globally

Set the name and email used for commits on every repository on this machine:

```sh
git config --global user.name "Your Name"
git config --global user.email "youremail@example.com"
```

### Clone a repository

Clone a repository with all of its history:

```sh
git clone <remote_repo_url>
```

Clone only one branch with a shallow history:

```sh
git clone -b <branch_name> --single-branch --depth 1 <repo_url>
```

<br>

## Working with the Staging Area

### Check repository status

```sh
git status
```

### Stage files

Stage one file:

```sh
git add file_name.ext
```

Stage all new and modified files, but not deleted files, in the current directory and its subdirectories:

```sh
git add .
```

Stage all changes to tracked files, including deletions, but leave untracked files unstaged:

```sh
git add -u
```

Stage all files with a particular extension:

```sh
git add '*.ext'
```

Stage all changes in the entire repository, including the current directory and all subdirectories:

```sh
git add -A
```

Open the interactive staging interface:

```sh
git add -i
```

Stage files by referring to the index numbers shown by `git status` in the interactive interface.

> **Note:** `git stash` temporarily stores working-tree changes rather than staging them. This is useful before operations such as pulling when there are unresolved local changes.

### Unstage files

Remove one staged file from the staging area:

```sh
git reset some_file.py
```

Remove all staged files from the staging area:

```sh
git reset
```

<br>

## Tracking and Ignoring Files

### List tracked files

```sh
git ls-files
```

### Stop tracking a file or directory

Remove a file or folder from the Git index while keeping it in the local file system:

```sh
git rm --cached -r {file_name.ext,folder_name}
```

The `-r` option recursively removes files in a directory. The `--cached` option removes files only from the Git index, not from the local file system.

### Temporarily ignore local changes to a tracked file

```sh
git update-index --skip-worktree <file.ext>
```

Resume tracking local changes to the file:

```sh
git update-index --no-skip-worktree <file.ext>
```

<br>

## Commits and Commit History

### Create a commit

Commit staged changes to the local repository:

```sh
git commit -m "Some message to display with commit"
```

Stage and commit all tracked modified or deleted files in one step:

```sh
git commit -am "<Some message to display with commit>"
```

### Rewrite local commit history

Rewind the local commit history back to the last pushed commit without changing any local files:

```sh
git reset --soft origin/main
```

This lets you combine all intermediate local commits made after the remote's last commit into one clean commit.

### Maintain repository storage

Run garbage collection to remove unnecessary files and optimize local repository storage:

```sh
git gc
```

<br>

## Tags and Releases

### Create and push an annotated tag

Create an annotated tag for a package version:

```sh
git tag -a v0.1.0 -m "<some_message>"
```

Push commits and follow the tags associated with those commits:

```sh
git push --follow-tags
```

Push tags only, without pushing commits:

```sh
git push --tags
```

<br>

## Remotes

### Connect a local repository to a remote

Add a remote repository and give it an alias:

```sh
git remote add <origin> <remote_repo_url>
```

`origin` is an alias for the remote repository URL. It can be renamed later:

```sh
git remote rename origin <new_name>
```

### Inspect remotes

Check whether the current repository is connected to remote repositories:

```sh
git remote -v
```

A local repository can be connected to multiple remotes.

### Disconnect a remote

```sh
git remote rm <origin>
```

<br>

## Branches

### Create a branch

Create and switch to a new branch:

```sh
git checkout -b <branch_name>
```

The modern equivalent is:

```sh
git switch -c <branch_name>
```

Commit changes on the current branch before creating or switching to another branch.

### Switch branches

```sh
git checkout <branch_name>
```

Switching branches updates the current working directory and its files.

### List branches

List local branches and show the currently checked-out branch:

```sh
git branch
```

Fetch first, then list all remote branches:

```sh
git branch -r
```

List all local and remote branches:

```sh
git branch -a
```

### Rename a branch

```sh
git branch -m <old_name> <new_name>
```

This is useful for matching a local branch name with a remote branch name for direct push and pull operations.

### Set or inspect an upstream branch

Check which remote repository and branch are configured as the upstream for the current local branch:

```sh
git branch -vv
```

The upstream branch is used for direct push and pull operations. Each local branch can track a different upstream branch.

Set the current local branch to track a remote branch:

```sh
git branch -u <origin>/<branch_name>
```

The `-u` flag is shorthand for `--set-upstream-to`.

### Merge a branch

Commit changes on the feature branch, switch to `main`, and merge the feature branch:

```sh
git checkout main
git merge <feature-branch>
```

### Delete a branch

Delete a local branch that is not currently checked out:

```sh
git branch -d <branch_name>
```

Delete the corresponding remote branch:

```sh
git push <origin> --delete <branch_name>
```

An alternative remote deletion syntax is:

```sh
git push <origin> :<branch_name>
```

Here, `:` means push "nothing," which deletes the branch from the remote.

Fetch remote branches and prune deleted remote-tracking branches locally:

```sh
git fetch <origin> --prune
```

<br>

## Fetching, Pulling, and Pushing

### Fetch remote changes

Download the latest commits and branches from a remote repository without merging them into the local branch:

```sh
git fetch <origin>
```

### View remote commits

Show commits that exist on the remote branch but not on the local branch:

```sh
git log HEAD..origin/main
```

### Push changes

Push all local changes to the remote repository and set the upstream for `main`:

```sh
git push -u origin main
```

The `-u` option tells Git to remember that local `main` tracks remote `main` on `origin`. Specify the upstream only once; later pushes can use:

```sh
git push
```

Push to a remote branch with a different name than the local branch:

```sh
git push <origin> <local_branch>:<remote_branch>
```

### Pull changes

Pull the latest changes from the remote repository:

```sh
git pull <origin> main
```

This is equivalent to fetching followed by merging:

```sh
git fetch
git merge
```

To rebase local changes on top of remote changes instead:

```sh
git pull --rebase
```

Rebase moves local commits to the top of the remote branch and keeps the commit history linear.

<br>

## Resolving Diverged Histories and Merge Conflicts

When local and remote branches have diverged, both histories contain commits that the other does not. Reconcile the histories with `rebase` or `merge`.

A conflict can occur when both branches modify the same lines in the same file. Resolve conflicts by:

1. Commit the local changes first.
2. Edit the conflicting file and remove the conflict markers.
3. Stage the resolved file:

```sh
git add <resolved-file>
```

4. Commit the merge or continue the rebase.

For a safer workflow, create a separate branch before resolving conflicts:

```sh
git switch -c <new-branch>
```

After resolving and committing the changes on the new branch:

```sh
git switch main
git merge <new-branch>
git branch -d <new-branch>
```

<br>

## Git Submodules

### Add a submodule

Create a submodule in a specified path inside the current repository:

```sh
git submodule add <remote_repo_url> <path/to/subdirectory>
```

### Initialize submodules after cloning

Initialize and update all submodules recursively:

```sh
git submodule update --init --recursive
```

Run this command from the root of the main repository.

### Clone a repository with submodules

```sh
git clone --recurse-submodules <remote_repo_url>
```

### Update submodules that track an upstream repository

In the submodule, switch to `main` and pull from the upstream repository:

```sh
git switch main
git pull <upstream> main
```

After making commits and pushing changes within the submodule, update the submodule reference in the root repository:

```sh
cd ..
git commit -am "update submodule"
```

<br>

## Git LFS

### Install Git LFS

```sh
git lfs install
```

### Migrate an already committed large file

```sh
git lfs migrate import --include="path/to/large_file.csv"
git push origin main
```

Use `--force` if necessary.

### Track a new large file

```sh
git lfs track "path/to/large_file.csv"
git add .gitattributes
git add path/to/large_file.csv
git commit -m "Add a new large CSV file"
git push origin main
```
