These study notes are designed to be a comprehensive guide to learning Git, structured for optimal understanding and retention. They cover both fundamental and advanced concepts, drawing directly from the provided transcript.

---

# Git Mastery: Comprehensive Study Notes (Boot.dev Course Overview)

## Learning Objectives

Upon completing these notes, you should be able to:

*   Understand Git's history and its role as a distributed version control system.
*   Set up Git with your user information and manage configurations.
*   Initialize and manage Git repositories, grasping the core `.git` directory structure.
*   Master the basic Git workflow: tracking, staging, and committing changes.
*   Comprehend Git's internal object model (commits, trees, blobs) and how history is stored.
*   Navigate and inspect Git history using `git log` with various flags.
*   Create, switch, and manage branches for isolated development.
*   Perform merges, understand fast-forward merges, and interpret merge commits.
*   Confidently undo local changes using `git reset` (soft and hard) and recover work with `git reflog`.
*   Connect local repositories to remote ones (like GitHub) and use `git fetch`, `git pull`, and `git push`.
*   Utilize `.gitignore` files to exclude unwanted files from version control.
*   Understand the concept of forking and its role in open-source collaboration.
*   Use `git commit --amend` and `git reset --soft` for quick, local commit adjustments.
*   Resolve both merge and rebase conflicts effectively.
*   Apply Git rebase to maintain a clean, linear project history.
*   Leverage `git rerere` to automate conflict resolution for recurring conflicts.
*   Squash multiple commits into a single, cohesive commit.
*   Temporarily save work-in-progress using `git stash`.
*   Undo changes on shared branches safely with `git revert`.
*   Selectively apply commits from one branch to another using `git cherry-pick`.
*   Efficiently find the origin of bugs or changes using `git bisect`.
*   Manage multiple working directories from a single repository with `git worktree`.
*   Create and manage tags for marking significant points in history (e.g., releases).

---

## Course Overview & Setup

Git is the de facto standard for version control among developers, used by approximately 93% (though likely higher in many professional environments). It offers robust capabilities for tracking code changes, collaborating with teams, and managing project history.

This content covers two comprehensive Git courses:
*   **Course 1: Git as a Solo Developer** - Focuses on core Git concepts and commands for individual project management.
*   **Course 2: Git with a Team** - Delves into advanced features and best practices for collaborative development.

**Interactive Learning:**
*   The courses are highly interactive and recommend hands-on practice.
*   **Recommendation:** Take the course on `boot.dev`, attempt lessons, and then watch the video for explanations and solutions.
*   **Access:** All content is free on YouTube and `boot.dev`. Interactive features like assignment submission, solution viewing, AI chatbot, and certificates require a paid `boot.dev` membership.
*   **Discount Code:** Use `PrimeYT` for 25% off your first month or year.
*   **Support:** A Discord community is available for help if you get stuck.

---

## Course 1: Git as a Solo Developer

### Chapter 1: Git Fundamentals & Setup

#### 1.1 What is Git? (History & Definition)

*   **Origin**: Created by **Linus Torvalds** (creator of Linux) in 2005, within just 5 days, after license disputes with BitKeeper.
*   **Purpose**: To track code changes over time, by author, with commands to search, manipulate, and revert history.
*   **Key Distinction**: Git is *not* GitHub, GitLab, or Bitbucket. These are hosting services that *use* Git. Git is the underlying version control system.
*   **Core Unit**: A **commit** – a snapshot of changes tied to an author, timestamp, and other information.
*   **History as a Graph**: Commits form a graph, allowing branches to diverge and merge, with changes being squashed or reverted.

#### 1.2 Git Commands: Porcelain vs. Plumbing

Git commands are categorized into two levels:
*   **Porcelain Commands**: High-level, user-friendly commands for daily interaction (e.g., `git add`, `git commit`, `git status`). You'll use these 99% of the time.
*   **Plumbing Commands**: Low-level commands that Git uses internally (e.g., `git apply`, `git cat-file`, `git hash-object`). Useful for understanding Git's internals but rarely used directly by developers.

#### 1.3 Configuring Git (`git config`)

Before using Git, you need to configure your user information.
*   **Configuration Scope**:
    *   **Global**: Applied to all your Git repositories. Stored in `~/.gitconfig` (your home directory).
    *   **Local**: Specific to a single repository. Stored in `.git/config` within the repository.
    *   **System/Worktree**: Less common, used for system-wide defaults or specific worktree configurations.
*   **Configuration Order**: Worktree > Local > Global > System (most specific overrides less specific).
*   **Essential Settings**:
    *   `git config --global user.name "Your Name"`: Sets your name for commits.
    *   `git config --global user.email "your.email@example.com"`: Sets your email for commits.
    *   `git config --global init.defaultBranch main`: Sets the default branch name for new repositories (GitHub's standard).
*   **Viewing Config**:
    *   `git config --list`: Lists all configurations.
    *   `git config --list --local`: Lists local configurations.
    *   `git config --list --global`: Lists global configurations.
    *   `git config <key>`: Gets the value of a specific key (e.g., `git config user.name`).
*   **Modifying Config**:
    *   `git config --local <key> <value>`: Sets a local configuration.
    *   `git config --unset <key>`: Removes a single configuration entry (requires section.key).
    *   `git config --unset-all <key>`: Removes all entries for a key (if duplicates exist).
    *   `git config --remove-section <section>`: Removes an entire section (e.g., `webflix`).
*   **Visual Description**: Git config files are simple key-value pairs, often grouped into sections (e.g., `[user]`, `[init]`).

### Chapter 2: Your First Repository & Basic Workflow

#### 2.1 Initializing a Repository (`git init`)

*   **Repository (Repo)**: Represents a single project. Typically, one project = one repo.
*   **`.git` Directory**: The hidden directory created by `git init`. It stores the *entire state* of your Git project, including all history, branches, and configurations. Deleting this folder means losing your entire Git history for that project.
*   **Command**:
    ```bash
    mkdir webflix
    cd webflix
    git init
    ```
    (This creates the `.git` directory and initializes the repo.)

#### 2.2 File States in Git

Files in a Git repository can be in several states:
*   **Untracked**: Git knows nothing about this file; it's new and not added to version control.
*   **Staged (Index)**: Changes to the file are marked for inclusion in the next commit. This acts as a "waiting area."
*   **Committed**: The changes are permanently recorded in the repository's history as a snapshot.

**Visual Description**: Imagine three buckets: "Working Directory" (where you edit files), "Staging Area" (files ready for commit), and "Git Directory" (where committed snapshots live). Untracked files are outside these buckets, in your working directory but not yet known to Git.

#### 2.3 Basic Workflow Commands

1.  **Check Status (`git status`)**:
    *   Shows the current state of your repository: modified files, staged files, untracked files.
    *   *Example*: After creating `contents.md`, `git status` would show it as "Untracked files."

2.  **Stage Changes (`git add`)**:
    *   Moves changes from the working directory to the staging area (index).
    *   `git add <file>`: Stages a specific file.
    *   `git add .`: Stages all changes in the current directory and its subdirectories.
    *   *Example*: `git add contents.md` stages the `contents.md` file.

3.  **Commit Changes (`git commit`)**:
    *   Creates a permanent snapshot of the staged changes in your repository's history.
    *   `git commit -m "Your commit message"`: Creates a commit with a short, descriptive message.
    *   `git commit`: Opens an editor for a more detailed commit message.
    *   **Commit Message Convention**: Often start with a type (e.g., "feat:", "fix:", "docs:").
    *   **Crucial Insight**: Git stores *entire snapshots* of files per commit, not just diffs (deltas). This is a common misconception. Git optimizes storage by de-duplicating identical files across commits and compressing them.
    *   *Example*: `git commit -m "add: Initial project contents"`

### Chapter 3: Deep Dive into Git Internals

#### 3.1 Git Objects: Files All the Way Down

The `.git` directory is where everything is stored. Git fundamentally operates on **objects**:
*   **Blobs**: Store file contents.
*   **Trees**: Store directory structures, containing pointers to blobs (files) and other trees (subdirectories).
*   **Commits**: Store metadata about a change (author, message, timestamp) and a pointer to a root tree object (representing the entire project state at that commit) and parent commits.

**Visual Description**:
*   A **commit** (e.g., `A`) points to a **root tree** (e.g., `T1`).
*   `T1` (a directory) contains pointers to **blobs** (files, e.g., `B1` for `contents.md`) and other **trees** (subdirectories).
*   `B1` contains the actual content of `contents.md`.

#### 3.2 Commit Hashes (SHA-1)

*   Every Git object (commit, tree, blob) is identified by a unique **SHA-1 hash** (a 40-character hexadecimal string).
*   The hash is calculated based on the object's content, metadata, and parent(s). If any of these change, the hash changes.
*   **Consistency**: A specific commit, if recreated with identical content, author, timestamp, and parent history, would generate the same hash.
*   **Location**: You can find commit objects by navigating the `.git/objects` directory. Git uses the first two characters of the SHA-1 hash as a subdirectory name to prevent inode busting (too many files in one directory).

#### 3.3 Inspecting Git Objects (`git cat-file`)

*   **`git cat-file -p <hash>`**: A plumbing command to pretty-print the content of any Git object.
*   **Workflow**:
    1.  Use `git log` to get a commit hash.
    2.  Use `git cat-file -p <commit_hash>` to view the commit object (showing author, message, and the root tree hash).
    3.  Use `git cat-file -p <tree_hash>` to view the tree object (showing files and subdirectories, with their respective blob/tree hashes).
    4.  Use `git cat-file -p <blob_hash>` to view the content of a file.

**Example**:
```bash
# Assuming 7805172 is a commit hash
git cat-file -p 7805172
# This shows:
# tree 5b21da...
# author ThePrimeagen <theprimeagen@example.com> 1678886400 -0700
# committer ThePrimeagen <theprimeagen@example.com> 1678886400 -0700
#
# add: Initial project contents

# Now inspect the tree object
git cat-file -p 5b21da
# This shows:
# 100644 blob 1234abcd contents.md

# Finally, inspect the blob object for the file content
git cat-file -p 1234abcd
# This shows:
# # Contents
# - Item 1
# - Item 2
```

**Key Takeaway**: When a commit stores the "entire snapshot," it means it stores the root tree object. If files within that tree are identical to those in a previous commit, Git efficiently stores pointers to the *same blob object*, de-duplicating data. Only modified files get new blob objects. This makes Git efficient while still providing full historical snapshots.

### Chapter 4: Inspecting Git History (`git log`)

#### 4.1 Basic `git log`

*   `git log`: Shows a detailed history of commits (hash, author, date, message) in reverse chronological order.
*   `git log -n <number>`: Shows the last `<number>` of commits.

#### 4.2 Useful `git log` Flags

*   `git log --oneline`: Shows a condensed view: shortened hash and commit message on one line. (Highly recommended for quick overviews).
*   `git log --graph`: Draws an ASCII graph showing branches and merges.
*   `git log --decorate`: Shows where branches and tags (like `HEAD`, `main`, `origin/main`, `v1.0.0`) point in the commit history.
*   `git log --parents`: Shows the parent commit(s) for each commit. Crucial for understanding merge commits (which have two parents).
*   `git log -p`: Shows the patch (diff) introduced by each commit.
*   `git log --all`: Shows all branches (local and remote).

**Visual Description**: The `git log --graph --oneline --decorate --all` combination is powerful. It displays commits as asterisks, lines indicating branches and merges, and `HEAD`, branch names, and tag names annotating specific commits.

### Chapter 5: Branching for Solo Work

#### 5.1 What is a Branch?

*   **Concept**: A Git branch allows you to keep track of different lines of development separately. Imagine it as a lightweight, mutable pointer to a commit.
*   **Use Case**: Experiment with new features or bug fixes without affecting the main (production-ready) codebase.
*   **Lightweight**: Branches are very cheap to create and delete because they are just pointers.
*   **`HEAD`**: A special pointer that indicates your current working commit. When you switch branches, `HEAD` moves to point to the tip of that branch.

**Visual Description**: A branch is an arrow pointing to a commit. When you make new commits, the branch pointer moves forward.

#### 5.2 Branch Commands

*   `git branch`: Lists all local branches, with an asterisk indicating the current branch.
*   `git branch <new-branch-name>`: Creates a new branch pointing to the current `HEAD` commit.
*   `git switch <branch-name>`: Switches to an existing branch. (Recommended modern command)
*   `git checkout <branch-name>`: Older command, also switches branches (but `checkout` has many other uses, making `switch` more intuitive for just switching).
*   `git switch -c <new-branch-name>`: Creates and immediately switches to a new branch. (Recommended modern command for creating and switching).
*   `git branch -m <old-name> <new-name>`: Renames a branch.
*   `git branch -d <branch-name>`: Deletes a local branch (only if it has been merged).
*   `git branch -D <branch-name>`: Force-deletes a local branch (even if unmerged, use with caution).

#### 5.3 Default Branch Naming

*   Historically, `master` was the default branch name.
*   GitHub (and modern Git versions) now use `main` as the default.
*   It's recommended to use `main` if you work primarily with GitHub to avoid configuration conflicts.

### Chapter 6: Merging Your Changes

#### 6.1 The Purpose of Merging

*   Once changes on a feature branch are complete and stable, you'll want to integrate them back into the main line of development.
*   **Typical Workflow**:
    1.  `git fetch` or `git pull` (update local repo).
    2.  `git switch -c <feature-branch>` (create and switch to a new branch).
    3.  Make and commit changes on `<feature-branch>`.
    4.  `git switch main` (switch back to main).
    5.  `git merge <feature-branch>` (merge changes into main).

#### 6.2 Types of Merges

1.  **Fast-Forward Merge**:
    *   Occurs when the tip of the branch you're merging *into* (e.g., `main`) is an ancestor of the branch you're merging *from* (e.g., `feature`).
    *   Git simply moves the pointer of the base branch (`main`) forward to the tip of the feature branch (`feature`). No new merge commit is created.
    *   **Visual Description**: `A -- B (main, feature)` -> `A -- B -- C (main, feature)`
        *   If `feature` branches from `B` and adds `C`, and `main` is still at `B`.
        *   `git merge feature` on `main` moves `main` to `C`.
    *   *Analogy*: Like rewinding a VCR tape to the point where the new content was recorded and then fast-forwarding to the end of that new content.

2.  **Three-Way Merge (Merge Commit)**:
    *   Occurs when branches have **diverged** (both `main` and `feature` have new, separate commits since their common ancestor).
    *   Git finds the **merge base** (best common ancestor).
    *   It then combines the changes from both branches into a new, special **merge commit**.
    *   A merge commit has *two parents* (one from each merged branch).
    *   **Visual Description**: `A -- B (main)` and `A -- D (feature)` -> `A -- B -- F (main)` where `F` is the merge commit with parents `B` and `D`.
    *   *Example*: `git merge <feature-branch>` on `main` when `main` has new commits `B, C` and `feature` has new commits `D, E` since common ancestor `A`. A new merge commit `F` is created on `main`.

#### 6.3 Understanding `git log --graph --decorate --parents --oneline`

This powerful combination of flags helps visualize merge commits:
*   `--parents`: Shows the parent hash(es) for each commit. A merge commit will show two parent hashes.
*   `--graph`: Draws the branching lines, clearly showing where branches diverged and converged.
*   `--decorate`: Labels the commits with branch names, `HEAD`, and tags.
*   `--oneline`: Keeps output concise.

### Chapter 7: Undoing Changes Locally

#### 7.1 `git reset --soft` (Undo Commit, Keep Changes Staged)

*   **Purpose**: Moves the current branch's `HEAD` pointer back to a previous commit, but keeps all changes from the undone commits in your staging area (index) and working directory.
*   **Use Case**: You made a commit, but realize the message was wrong or you need to add more changes to it before committing.
*   **Command**: `git reset --soft <commit-hash>` or `git reset --soft HEAD~<n>` (where `n` is the number of commits back).
*   **Result**: The commit disappears from history, but your files retain their state and are staged, ready for a new commit.
*   **Visual Description**: `A -- B -- C (HEAD)` -> `A -- B (HEAD)` with `C`'s changes now staged.

#### 7.2 `git reset --hard` (Undo Commit, Discard All Changes)

*   **DANGER!**: This command is destructive and can lead to permanent data loss if not used carefully.
*   **Purpose**: Moves the current branch's `HEAD` pointer back to a previous commit, and **discards all changes** from the undone commits in both the staging area and the working directory.
*   **Use Case**: You committed something terrible, and you want to completely erase it from your local branch and discard all associated file changes.
*   **Command**: `git reset --hard <commit-hash>` or `git reset --hard HEAD~<n>`.
*   **Result**: The commit disappears from history, and all file changes are permanently lost (unless you recover them via `git reflog`).
*   **Important**: `git reset --hard` does *not* remove untracked files. It only affects tracked files.
*   **Visual Description**: `A -- B -- C (HEAD)` -> `A -- B (HEAD)` with `C`'s changes completely gone from your files.

#### 7.3 Recovering with `git reflog`

*   **`git reflog` (Reference Log)**: Tracks every movement of `HEAD` (and other refs) in your local repository.
*   **Purpose**: Your ultimate safety net. It records all operations that change where your branches point, including `commit`, `reset`, `merge`, `rebase`, `checkout`, etc.
*   **Usage**: If you `git reset --hard` and accidentally lose commits, `git reflog` will show you the SHA-1 hash of the commit *before* the reset. You can then `git checkout <hash>` or `git cherry-pick <hash>` to recover the lost work.
*   **Key Distinction vs. `git log`**: `git log` shows commit history (parent-child relationships). `git reflog` shows your *local command history* (where `HEAD` has been).
*   **Visual Description**: `git reflog` lists entries like `HEAD@{0}: commit: ...`, `HEAD@{1}: reset --hard: ...`, `HEAD@{2}: checkout: ...`

### Chapter 8: Introduction to Remotes & GitHub

#### 8.1 What is a Remote?

*   **Concept**: An external Git repository that your local repository can interact with. Git is a **distributed** VCS, meaning there's no inherent "central" repo. Any repo can be a remote for another.
*   **Convention**: When treating a remote as the authoritative source of truth (e.g., GitHub), it's typically named **`origin`**.
*   **`Upstream`**: In a forking workflow (common in open source), `origin` usually refers to your personal fork, while `upstream` refers to the original, authoritative repository.

#### 8.2 Managing Remotes (`git remote`)

*   `git remote add <name> <url>`: Adds a new remote.
    *   *Example*: `git remote add origin https://github.com/user/repo.git`
*   `git remote -v`: Lists existing remotes and their URLs.
*   `git ls-remote <remote-name>`: Shows references (branches, tags) on a remote.

#### 8.3 Interacting with Remotes

1.  **`git fetch <remote-name>`**:
    *   Downloads new data (commits, branches) from the remote repository to your local repository.
    *   **Crucially**: `git fetch` does *not* integrate those changes into your current working branch. It updates the remote-tracking branches (e.g., `origin/main`).
    *   Your local branches (`main`) remain unchanged.
    *   **Visual Description**: New commits appear in your local `.git/objects` directory, and `origin/main` pointer advances, but `main` does not.

2.  **`git merge <remote-tracking-branch>`**:
    *   Integrates changes from a remote-tracking branch (e.g., `origin/main`) into your current local branch (e.g., `main`).
    *   Often done after `git fetch` to apply the downloaded changes.

3.  **`git pull <remote-name> <branch-name>`**:
    *   A convenience command that is equivalent to `git fetch` followed by `git merge`.
    *   Downloads changes and immediately integrates them into your current local branch.
    *   **Recommendation**: Be aware that `git pull` can perform a merge or a rebase depending on your configuration. It's often safer to `git fetch` first, then inspect changes, then `git merge` or `git rebase`.
    *   **Configuring `git pull`**: `git config --global pull.rebase true` makes `git pull` perform a rebase instead of a merge, maintaining a linear history.

4.  **`git push <remote-name> <branch-name>`**:
    *   Uploads your local commits to the specified remote repository.
    *   **`git push -f` or `--force`**: Overwrites the remote branch's history with your local history. **DANGEROUS** on shared branches as it rewrites public history, causing issues for collaborators. Only use if you know exactly what you're doing and have communicated with your team.

#### 8.4 GitHub as a Remote

*   GitHub (owned by Microsoft) is a popular hosting service for Git repositories.
*   It provides a web interface, issue tracking, pull requests, and other collaboration features on top of Git.
*   **Authentication**: You'll typically use GitHub CLI (`gh auth login`) or SSH keys for authentication.

### Chapter 9: Ignoring Files (`.gitignore`)

*   **Purpose**: Tells Git to ignore specified files and directories, preventing them from being tracked or shown as untracked.
*   **Use Cases**: Generated files (e.g., `build/`, `*.log`), dependency directories (`node_modules/`), sensitive information (`.env`), IDE configuration files (`.vscode/`).
*   **Placement**: `.gitignore` files can be placed in any directory. Patterns are recursive from that directory down.
*   **Specificity**: Patterns closer to the file in the directory hierarchy take precedence.
*   **Syntax**:
    *   `file.txt`: Ignores `file.txt` in the `.gitignore`'s directory and its subdirectories.
    *   `folder/`: Ignores the `folder` directory and all its contents.
    *   `/file.txt`: Ignores `file.txt` only in the same directory as the `.gitignore` (anchored to the root of the `.gitignore` file's location).
    *   `*.log`: Ignores all `.log` files.
    *   `!important.log`: Negates a pattern, re-including `important.log` even if `*.log` is ignored.
    *   `# comment`: Comments.
*   **Nested `.gitignore`**: Useful in monorepos or projects with distinct sub-modules, where each sub-directory might have its own `.gitignore` for local ignores.
*   **`.git/info/exclude`**: A local-only ignore file (not committed to the repo), useful for personal ignore patterns that shouldn't be shared with others (e.g., temporary editor files).
*   **Global `.gitignore`**: Can be configured (`git config --global core.excludesFile ~/.gitignore_global`) to ignore patterns across all your local repos.

---

## Course 2: Git for Team Collaboration & Advanced Techniques

### Chapter 1: Forking & Contributing to Open Source

#### 1.1 What is a Fork?

*   **Concept**: A server-side copy of an existing repository into your own GitHub (or GitLab, Bitbucket) account. It's *not* a Git operation; it's a feature provided by Git hosting services.
*   **Purpose**: Allows you to freely experiment and modify a project without affecting the original. Essential for contributing to open-source projects.
*   **`git clone` vs. Forking**:
    *   `git clone`: Creates a local copy of a repository. Good for simply viewing or using the code.
    *   Forking (then cloning your fork): Creates a copy on the hosting service *first*, then you clone *your copy*. Required if you intend to contribute changes back to the original project.

#### 1.2 Open Source Contribution Workflow

1.  **Fork** the original repository to your GitHub account.
2.  **Clone** your forked repository to your local machine (`git clone <your-fork-url>`).
3.  Add the **original repository as an `upstream` remote**: `git remote add upstream <original-repo-url>`.
4.  **Create a new feature branch** on your local clone.
5.  Make and commit your changes.
6.  **Push your feature branch to your `origin`** (your fork).
7.  **Open a Pull Request (PR)** from your feature branch on your fork to the `main` branch of the *original* repository.
8.  (Optional but recommended) Review your own code on GitHub's PR interface.
9.  Address feedback, update your branch (pulling from `upstream` if necessary), and push again.
10. Get your changes merged! (Or rejected, in which case, iterate and learn).

#### 1.3 Tips for Successful Open Source Contributions

*   **Review your own code on GitHub**: Editor blindness is real; a different interface can reveal overlooked issues.
*   **Communicate with maintainers**: Before starting work, check existing issues or open a new one to confirm if your proposed changes are wanted and align with the project's direction. Be polite and clear.
*   **Keep your fork updated**: Regularly `git fetch upstream` and `git merge upstream/main` (or `git rebase upstream/main`) into your `main` branch to avoid conflicts when creating PRs.

### Chapter 2: Amending Commits & Soft Reset for Quick Fixes

These are two essential techniques for modifying your *most recent* local commit.

#### 2.1 `git commit --amend`

*   **Purpose**: Allows you to change the message or content of the *last* commit.
*   **Usage**:
    *   To change only the commit message: `git commit --amend -m "New message"`
    *   To add more changes to the last commit: Stage the new changes (`git add ...`), then `git commit --amend --no-edit` (to keep the original message) or `git commit --amend` (to edit the message again).
*   **Caution**: `--amend` rewrites commit history (it creates a *new* commit with a new SHA-1 hash). **Never use `--amend` on commits that have already been pushed to a public/shared branch.**

#### 2.2 `git reset --soft HEAD~1`

*   **Purpose**: Undoes the last commit but keeps its changes staged (in the index).
*   **Usage**: Ideal if you immediately realize you need to modify the *content* of the last commit (e.g., forgot a file, made a typo).
    1.  `git reset --soft HEAD~1` (undoes the last commit).
    2.  Make necessary file edits.
    3.  `git add ...` (stage changes).
    4.  `git commit -m "New (or same) message"` (create a new commit with the combined changes).
*   **Application during Rebase Conflicts**: If you accidentally `git commit` during a rebase conflict instead of `git rebase --continue`, `git reset --soft HEAD~1` can undo that accidental commit, allowing you to then run `git rebase --continue`.

### Chapter 3: Recovering Lost Work with Git Reflog

*   **Re-emphasis**: `git reflog` is your ultimate safety net for recovering "lost" commits.
*   **How it works**: It tracks the history of `HEAD` (and other references) in your local repository. Every time `HEAD` moves (due to commit, reset, checkout, rebase, merge), an entry is added to `reflog`.
*   **Recovery Example**:
    1.  You create commits A -> B -> C.
    2.  You `git reset --hard HEAD~1` (removing C). `git log` now only shows A -> B.
    3.  You realize C was important.
    4.  `git reflog` will show an entry like `HEAD@{1}: reset --hard: moving to HEAD~1`, and before it, `HEAD@{2}: commit: C`.
    5.  You can then `git cherry-pick <hash_of_C>` or `git merge <hash_of_C>` (or even `git branch recover-C <hash_of_C>`) to bring C's changes back into your current branch.
*   **Key Insight**: Even if a branch is deleted, its commits are not immediately removed from the repository. As long as `reflog` still references them, they can be recovered. Git's "garbage collection" eventually prunes unreferenced objects, but `reflog` entries usually persist for 30-90 days by default.

### Chapter 4: Resolving Merge Conflicts

#### 4.1 When Conflicts Occur

*   A **merge conflict** happens when two commits (that are not direct ancestors of each other) modify the *same lines* in the *same file*, or when one commit deletes a file that another commit modified.
*   Git cannot automatically decide which change to keep, so it pauses the merge process and requires manual intervention.
*   **Example**: Both `main` and `feature` branches independently change `line 5` of `file.txt`.

#### 4.2 Conflict Markers

When a conflict occurs, Git modifies the conflicted file with special markers:
```
<<<<<<< HEAD
// Your changes (from the current branch, 'ours')
=======
// Their changes (from the branch being merged, 'theirs')
>>>>>>> <branch-name-of-theirs>
```
*   `<<<<<<< HEAD`: Marks the beginning of "your" changes (from your current branch).
*   `=======`: Separates "your" changes from "their" changes.
*   `>>>>>>> <branch-name>`: Marks the end of "their" changes (from the branch you're merging).

#### 4.3 Resolving Conflicts

1.  **Identify Conflicts**: `git status` will show "Unmerged paths."
2.  **Open the File**: Edit the conflicted file(s) in your text editor.
3.  **Manual Resolution**:
    *   Remove all `<<<<<<<`, `=======`, `>>>>>>>` markers.
    *   Combine, keep, or discard changes as desired (e.g., keep both, keep only yours, keep only theirs).
4.  **Mark as Resolved**: `git add <conflicted-file>` (after editing).
5.  **Commit the Resolution**: `git commit -m "Resolved merge conflict by..."` (Git provides a default message, but customizing it is good practice).
6.  **Abort Merge**: If you want to abandon the merge altogether, `git merge --abort` will revert to the state before the merge attempt.

#### 4.4 Using `git checkout --ours`/`--theirs` for Resolution

During a merge conflict, `git checkout` can be used to select entire versions of a conflicted file:
*   `git checkout --ours <file>`: Keeps only your current branch's version of the file, discarding all changes from the incoming branch.
*   `git checkout --theirs <file>`: Keeps only the incoming branch's version of the file, discarding all changes from your current branch.
*   *Note*: In a `git merge` context, `ours` refers to the branch you are *on*, and `theirs` refers to the branch you are *merging from*.
*   *Caveat*: These commands select the entire file. You still need to `git add` and `git commit` to finalize the resolution.

### Chapter 5: Understanding & Using Git Rebase

#### 5.1 Rebase vs. Merge

*   **`git merge`**: Integrates changes from one branch into another by creating a new **merge commit** (if histories diverged). Preserves the exact historical timeline of when branches diverged and merged.
*   **`git rebase`**: Integrates changes by moving (replaying) a series of commits from one branch onto the tip of another. It **rewrites history** by creating new commits with new SHA-1 hashes. The result is a linear history, as if all work happened sequentially.

#### 5.2 How `git rebase` Works (Visual Description)

*   **Scenario**: `Main: A -- B -- C` and `Feature: A -- D -- E` (Feature branched from A).
*   **Goal**: Rebase `Feature` onto `Main`.
*   **Steps**:
    1.  `git rebase main` (while on `Feature` branch).
    2.  Git finds the common ancestor (A).
    3.  Git "detaches" commits D and E from their original parent (A).
    4.  Git moves the `Feature` branch pointer to the tip of `Main` (C).
    5.  Git then *replays* commits D and E (now D' and E' with new SHA-1s) sequentially *on top* of C.
*   **Result**: `Main: A -- B -- C -- D' -- E' (Feature)`. The history is linear, and `Feature` can now be fast-forward merged into `Main`.

**Visual Description**:
```
# Before Rebase:
A -- B -- C (main)
 \
  D -- E (feature)

# After Rebase (on feature branch, `git rebase main`):
A -- B -- C (main) -- D' -- E' (feature)
```

#### 5.3 Advantages of Rebase

*   **Clean, Linear History**: Easier to read and understand, as it avoids "merge commit" clutter.
*   **Easier Reverts**: Reverting a feature becomes simpler when it's a single, squashed commit in a linear history.
*   **Fewer Conflicts (in some cases)**: By frequently rebasing your feature branch onto `main`, you integrate `main`'s changes earlier and resolve conflicts incrementally, rather than having a large merge conflict at the end.

#### 5.4 Dangers of Rebase

*   **Rewrites History**: Because `rebase` creates new commits, it changes the SHA-1 hashes of the replayed commits.
*   **NEVER Rebase a Public/Shared Branch**: If you rebase a branch that others have already pulled and based their work on, it will cause huge conflict problems for them when they try to pull your rewritten history (`git pull` will complain, requiring a `git pull --rebase` or `git pull --force` for them, which is very disruptive).
*   **Recommendation**:
    *   Rebase your *private, local* feature branches onto an *unchanged, public* `main` branch.
    *   Do *not* rebase `main` itself (or any other public branch) if others are using it.
    *   If you *must* push a rebased local branch to a remote, you will need `git push --force-with-lease` (safer than `--force`) or `git push -f`, which still requires coordination.

### Chapter 6: Resolving Rebase Conflicts

#### 6.1 Conflict Behavior during Rebase

*   If a conflict occurs while Git is replaying commits during a rebase, Git pauses, just like a merge.
*   **Key Difference (Ours vs. Theirs)**: During a rebase of `feature` onto `main`:
    *   Git first checks out `main` (the target branch).
    *   Then it attempts to apply `feature`'s commits one by one.
    *   Therefore, in a rebase conflict:
        *   `HEAD` (or `ours`) refers to the state of the *target branch* (`main`).
        *   `theirs` refers to the state of the *commit being replayed* from your `feature` branch.
    *   This is often counter-intuitive because your actual work is in "theirs."
*   **Resolution Process**:
    1.  Git pauses, shows conflict markers in files.
    2.  `git status` indicates you're "in the middle of a rebase."
    3.  Manually edit files to resolve conflicts, just like a merge.
    4.  `git add <conflicted-file>` to mark them as resolved.
    5.  `git rebase --continue`: Tells Git to resume replaying the next commit.
    6.  `git rebase --abort`: Abandons the rebase entirely, returning to the state before `git rebase` was initiated.
    7.  `git rebase --skip`: Skips the current conflicting commit entirely (use with caution if you don't want to lose changes).

#### 6.2 Dropping Commits during Rebase Conflicts

*   If, during a rebase conflict, you fully resolve a conflict by keeping *only* the changes from the target branch (e.g., `main`), and the replayed commit from your feature branch effectively becomes empty (introduces no new differences), Git might automatically **drop that commit** from the rebased history. This results in a cleaner history by removing "pointless" commits.

### Chapter 7: Reusing Conflict Resolutions (`git rerere`)

*   **`git rerere` (Reuse Recorded Resolution)**: A hidden but powerful Git feature.
*   **Purpose**: Tells Git to remember how you resolved a specific hunk conflict so that if the exact same conflict reappears later (e.g., in subsequent rebases or merges), Git can automatically apply the same resolution without prompting you.
*   **Enabling `rerere`**: `git config --global rerere.enabled true` (or `--local`).
*   **Benefits**: Saves a lot of time and frustration, especially for long-running feature branches or when working with complex merging patterns that frequently introduce the same conflicts.
*   **Caution**: It's disabled by default to prevent confusion. If you resolve a conflict one way and `rerere` remembers it, but later you *want* to resolve the *same* conflict differently, it will automatically apply the old resolution. You need to be aware of its behavior.

### Chapter 8: Squashing Commits for Clean History

#### 8.1 What is Squashing?

*   **Concept**: Combining multiple commits into a single new commit. The changes from all squashed commits are preserved, but the individual commit history is condensed.
*   **Purpose**:
    *   **Clean History**: Presents a single, coherent commit for a feature or bug fix, rather than a series of small, iterative commits (e.g., "fix typo", "oops", "another fix").
    *   **Easier Reverts**: If a feature needs to be reverted, it's a single commit to undo, simplifying the process.
    *   **Team Standards**: Many teams prefer PRs to be squashed into one logical commit before merging into `main`.

#### 8.2 How to Squash (`git rebase -i`)

*   Squashing is performed using **interactive rebase**: `git rebase -i HEAD~<n>` (where `n` is the number of commits you want to squash, counting from `HEAD` backwards).
*   **Workflow**:
    1.  `git log --oneline` to identify the commits to squash.
    2.  `git rebase -i HEAD~<n>`
    3.  Git opens your editor with a list of commits. The oldest commit is at the top.
    4.  For the commits you want to squash:
        *   Leave the **oldest commit** as `pick`.
        *   Change `pick` to `squash` (or `s`) for all subsequent commits you want to combine into the `pick` commit.
    5.  Save and close the editor.
    6.  Git will then open another editor to allow you to combine and edit the commit messages for the new, squashed commit.
    7.  Save and close this editor.
*   **Result**: The specified commits are replaced by a single new commit (with a new SHA-1) that contains all their changes.
*   **Caution**: Squashing rewrites history. **Never squash commits that have been pushed to a public/shared branch** unless you are prepared to `git push --force` and coordinate with your team. This is typically done on a private feature branch *before* creating a pull request or pushing to the shared remote.

### Chapter 9: Stashing Work-in-Progress

#### 9.1 The Need for Stash

*   **Scenario**: You're in the middle of working on a feature (have unstaged or staged changes), but an urgent task (e.g., critical bug fix, pulling latest `main` changes) requires you to switch branches or clean your working directory. You don't want to commit incomplete work.
*   **Solution**: `git stash`.

#### 9.2 What `git stash` Does

*   **Concept**: Records the current state of your working directory (modified, untracked files) and staging area (index) in a "stash" (a stack-like data structure).
*   **Effect**: Reverts your working directory and index to match the `HEAD` commit of your current branch, leaving you with a clean working state. Untracked files are *not* stashed by default (use `git stash -u` or `git stash -a` for that).
*   **Analogy**: Like a clipboard for your code changes, allowing you to temporarily set aside work.
*   **Data Structure**: Stash operates as a **LIFO (Last In, First Out) stack**. The most recently stashed item is the first one retrieved.

#### 9.3 Stash Commands

*   `git stash save "Message"` or `git stash push -m "Message"`: Stashes your current changes with an optional message.
*   `git stash list`: Lists all stashes, showing them as `stash@{0}`, `stash@{1}`, etc. (`stash@{0}` is the most recent).
*   `git stash pop`: Applies the most recent stash (`stash@{0}`) to your working directory and removes it from the stash list.
*   `git stash apply`: Applies a specific stash (e.g., `git stash apply stash@{1}`) to your working directory but *leaves it in the stash list*.
*   `git stash drop <stash-ref>`: Removes a specific stash from the stash list without applying its changes.
*   `git stash clear`: Removes all stashes.

#### 9.4 Stash Workflow

1.  You have uncommitted changes.
2.  An urgent task arises.
3.  `git stash push -m "WIP on feature X"`
4.  Switch branches (`git switch bug-fix`), fix the bug, commit.
5.  Switch back (`git switch feature-X`).
6.  `git stash pop` to reapply your previous changes and continue working.
*   **Best Practice**: Use `stash` for short-term, temporary storage. For longer-term work-in-progress, create a dedicated branch.

### Chapter 10: Reverting Changes Safely

#### 10.1 `git revert` vs. `git reset`

*   **`git reset`**: Rewrites history (moves `HEAD` and optionally discards changes). Used for *local, private* branches.
*   **`git revert`**: Does *not* rewrite history. Instead, it creates a **new commit** that *undoes the changes* introduced by a previous commit.

#### 10.2 How `git revert` Works

*   **Concept**: An "anti-commit." If commit `A` added lines to a file, `git revert A` creates a new commit `A'` that removes those lines. If `A` removed lines, `A'` adds them back.
*   **Usage**: `git revert <commit-hash>`
*   **Result**: The original commit remains in history, and the revert commit explicitly documents the undo action.
*   **Visual Description**: `A -- B -- C (HEAD)` -> `A -- B -- C -- C' (HEAD)` where `C'` is the revert commit that undoes `C`.

#### 10.3 When to Use `git revert`

*   **Public/Shared Branches**: Crucial for undoing changes on branches that have already been pushed and shared with others. It's safe because it doesn't rewrite history, so no one else's history is disrupted.
*   **Bug Fixes in Production**: If a bug is found in a release that's in production, you can revert the problematic commit from the release branch to quickly fix the production issue, then later fix the bug properly and reintroduce the correct code.
*   **Preserving History**: Keeps a complete, accurate record of all changes, including those that were undone.

### Chapter 11: Cherry-Picking Specific Commits

#### 11.1 What is Cherry-Picking?

*   **Concept**: Selecting one or more specific commits from one branch and applying them to another branch.
*   **Purpose**: To transfer individual changes without merging or rebasing an entire branch's history.
*   **Use Case**:
    *   **Hotfixes**: A critical bug fix is developed on a `dev` branch. You can `cherry-pick` that single fix commit to a `release` branch without bringing over all other (potentially unstable) `dev` changes.
    *   **Porting Features**: Moving a small, self-contained feature from one branch to another without affecting the rest of the diverging histories.

#### 11.2 How to Cherry-Pick

1.  Ensure your working directory is clean (`git status`).
2.  Identify the commit(s) you want to cherry-pick (using `git log`).
3.  Switch to the branch where you want to apply the commit(s).
4.  `git cherry-pick <commit-hash-1> [<commit-hash-2> ...]`.
*   **Result**: Git attempts to apply the changes introduced by the selected commit(s) as new commits on your current branch. If conflicts occur, you resolve them like a merge or rebase conflict, then `git cherry-pick --continue`.
*   **Caution**: Cherry-picking creates new commits with new SHA-1 hashes. It can lead to duplicate commits in your history if not managed carefully.

### Chapter 12: Finding Bugs with Git Bisect

#### 12.1 What is `git bisect`?

*   **Concept**: A powerful debugging tool that uses a **binary search algorithm** to efficiently find the commit that introduced a bug (or any specific change) within a range of commits.
*   **Efficiency**: Instead of linearly checking every commit (O(n)), `git bisect` checks commits logarithmically (O(log n)). For 1000 commits, it takes ~10 checks instead of up to 1000.
*   **Prerequisites**:
    *   A **"bad" commit**: A known commit that contains the bug (e.g., `HEAD`).
    *   A **"good" commit**: A known commit that does *not* contain the bug (an older commit).

#### 12.2 How `git bisect` Works

1.  **Start**: `git bisect start`
2.  **Mark Bad**: `git bisect bad` (marks the current `HEAD` as bad).
3.  **Mark Good**: `git bisect good <good-commit-hash>` (marks a known good commit).
4.  **Iterate**: Git automatically checks out a commit roughly halfway between the good and bad commits.
    *   You (or an automated script) test the code at this commit.
    *   If the bug is present: `git bisect bad` (narrows the search to the earlier half).
    *   If the bug is *not* present: `git bisect good` (narrows the search to the later half).
5.  **Finish**: Repeat step 4 until `git bisect` identifies the single commit that introduced the bug.
6.  **Reset**: `git bisect reset` (returns you to your original `HEAD` commit and cleans up the bisect state).

#### 12.3 Automated Bisect (`git bisect run`)

*   **Purpose**: Allows you to automate the testing process, especially when tests take a long time or are repetitive.
*   **Requirement**: A script that exits with a specific status code:
    *   `0`: The commit is "good."
    *   `1-127` (excluding `125`): The commit is "bad."
    *   `125`: Skip this commit (e.g., if it can't be built or tested).
*   **Command**: `git bisect run <script-name>` (e.g., `git bisect run ./scripts/bisect.sh`).

**Visual Description**: Imagine a sorted array of commits. Bisect repeatedly halves the search space until the exact commit boundary between "good" and "bad" is found.

### Chapter 13: Multiple Working Trees (`git worktree`)

#### 13.1 What is a Worktree?

*   **Core Concept**: Your working directory (where code lives) and the `.git` directory (where history lives) form a "main worktree."
*   **`git worktree`**: Allows you to create **multiple, linked working directories** from a *single Git repository*. Each worktree can be on a different branch.
*   **Purpose**:
    *   Work on multiple branches simultaneously without constantly switching branches in a single working directory.
    *   Avoids needing to `git clone` the entire repo multiple times.
    *   Eliminates the need for `git stash` when switching between urgent tasks on different branches.

#### 13.2 Main Worktree vs. Linked Worktree

*   **Main Worktree**: Contains the full `.git` directory. This is your primary working directory.
*   **Linked Worktree**: A separate directory that contains only a `.git` *file* (not a directory) that points back to the main worktree's `.git` directory. It's very lightweight.

#### 13.3 Worktree Commands

*   `git worktree list`: Lists all working trees (main and linked).
*   `git worktree add <path> [<branch-name>]`: Creates a new linked worktree at `<path>`.
    *   If no branch is specified, it creates a new branch named after the last component of `<path>`.
    *   If a branch is specified, it checks out that branch in the new worktree.
*   **Constraint**: A branch can only be checked out in *one* worktree at a time.
*   **Deletion**:
    *   `git worktree remove <path>`: Removes a linked worktree cleanly.
    *   `rm -rf <path>` (deletes the directory directly): This will mark the worktree as `prunable` in `git worktree list`.
    *   `git worktree prune`: Cleans up orphaned or removed worktree references.

**Visual Description**: You have your main `mega-corp/` directory. You can create another `mega-corp-bugfix/` directory. Both are distinct file systems, but `mega-corp-bugfix/.git` points to `mega-corp/.git`, sharing the same repository history. Each can be on a different branch (e.g., `main` in `mega-corp/` and `bugfix` in `mega-corp-bugfix/`).

### Chapter 14: Tagging Releases (`git tag`)

#### 14.1 What is a Tag?

*   **Concept**: An **immutable pointer** to a specific commit. Unlike branches (which move), tags are static and do not change.
*   **Purpose**: To mark significant points in a project's history, most commonly releases.
*   **Analogy**: A permanent bookmark on a specific commit.

#### 14.2 Tag Commands

*   `git tag`: Lists all tags in the repository.
*   `git tag -a <tag-name> -m "Message"`: Creates an **annotated tag**. These are full Git objects (like commits) and contain a message, author, and date. Recommended for releases.
    *   *Example*: `git tag -a v1.0.0 -m "Release version 1.0.0"`
*   `git tag <tag-name>`: Creates a **lightweight tag**. Just a pointer to a commit, no extra metadata. (Less common for releases).
*   `git show <tag-name>`: Displays information about a tag (for annotated tags).
*   `git checkout <tag-name>`: Checks out the commit pointed to by the tag. This puts you in a **detached HEAD state** (you can view and inspect but not directly make new commits on the tag itself).
*   `git push <remote> <tag-name>`: Pushes a specific tag to a remote.
*   `git push --tags`: Pushes all local tags to the remote.
*   `git tag -d <tag-name>`: Deletes a local tag. (You'd also need to delete it remotely if pushed).

#### 14.3 Semantic Versioning (SemVer)

*   **Convention**: `MAJOR.MINOR.PATCH` (e.g., `v1.2.3`).
    *   **MAJOR**: Incremented for incompatible API changes (breaks existing code).
    *   **MINOR**: Incremented for new, backward-compatible features (safe to upgrade).
    *   **PATCH**: Incremented for backward-compatible bug fixes (safe to upgrade).
*   **Use with Tags**: Releases are typically tagged using SemVer (e.g., `git tag v2.0.0`).
*   **Sorting**: Tags can be sorted based on SemVer rules (major > minor > patch).
*   **Caution**: The "safely upgrade" aspect depends on diligent adherence to SemVer principles. Changes to default parameters, even if not breaking API directly, can sometimes cause unexpected behavior upon minor version upgrades.

---

## Conclusion & Summary

Git is a complex yet powerful tool. The journey from solo development to team collaboration involves understanding its core mechanics (commits, trees, blobs), mastering essential commands (`add`, `commit`, `status`, `log`), and then learning advanced techniques (`rebase`, `stash`, `revert`, `bisect`, `worktree`, `tag`) crucial for effective teamwork. While some operations (like force pushing a rebased public branch) are dangerous, understanding *why* they are dangerous and *when* to use safer alternatives (like `revert` on public branches) is key to becoming a proficient Git user.

### Quick Reference Checklist

| Category         | Command / Concept                                       | Description                                                               |
| :--------------- | :------------------------------------------------------ | :------------------------------------------------------------------------ |
| **Setup**        | `git config --global user.name`                         | Set author name for commits                                               |
|                  | `git config --global user.email`                        | Set author email for commits                                              |
|                  | `.gitignore`                                            | File to specify untracked files/directories to ignore                     |
|                  | `.git/info/exclude`                                     | Local-only Git ignore patterns                                            |
| **Basics**       | `git init`                                              | Initialize a new Git repository                                           |
|                  | `.git` directory                                        | Contains all Git history & configurations for a repo                      |
|                  | `git status`                                            | Show current state of working directory & staging area                    |
|                  | `git add <file>` / `.`                                  | Stage changes (add to index)                                              |
|                  | `git commit -m "msg"`                                   | Record staged changes as a new snapshot                                   |
|                  | `git log` / `--oneline` / `--graph` / `--decorate`      | View commit history                                                       |
|                  | `git cat-file -p <hash>`                                | Plumbing: view raw content of Git objects                                 |
| **Branches**     | `git branch`                                            | List local branches                                                       |
|                  | `git switch -c <branch>`                                | Create & switch to a new branch                                           |
|                  | `git switch <branch>`                                   | Switch to an existing branch                                              |
|                  | `git branch -d <branch>` / `-D`                         | Delete a merged / unmerged branch                                         |
| **Collaboration**| `git remote add origin <url>`                           | Add a remote repository                                                   |
|                  | `git fetch origin`                                      | Download changes from remote, without integrating                         |
|                  | `git merge origin/main`                                 | Integrate remote changes into current local branch                        |
|                  | `git pull origin main`                                  | Fetch & merge (or rebase) remote changes                                  |
|                  | `git push origin main`                                  | Upload local commits to remote                                            |
|                  | `git push -f`                                           | Force push (DANGEROUS on shared branches)                                 |
|                  | `git fork` (GitHub feature)                             | Create a server-side copy of a repo                                       |
| **Undoing/Rewriting** | `git reset --soft HEAD~1`                        | Undo last commit, keep changes staged                                     |
|                  | `git reset --hard HEAD~1`                               | Undo last commit, discard all changes (DANGEROUS)                         |
|                  | `git reflog`                                            | View local HEAD movements (for recovery)                                  |
|                  | `git commit --amend`                                    | Change last commit message/content (DANGEROUS if pushed)                  |
|                  | `git revert <hash>`                                     | Create new commit to undo previous commit (safe for public branches)      |
| **Advanced**     | `git rebase main`                                       | Replay commits on top of another branch (rewrites history)                |
|                  | `git rebase -i HEAD~<n>`                                | Interactive rebase (squash, reorder commits)                              |
|                  | `git rerere.enabled true`                               | Automate re-resolving recurring conflicts                                 |
|                  | `git stash` / `git stash pop`                           | Temporarily save / restore work-in-progress                               |
|                  | `git cherry-pick <hash>`                                | Apply specific commit(s) to another branch                                |
|                  | `git bisect start/good/bad/run/reset`                   | Binary search for commit that introduced a bug                            |
|                  | `git worktree add <path>`                               | Create linked working directories for multiple branches                   |
|                  | `git tag -a v1.0.0 -m "Release"`                        | Create an annotated, immutable tag for a commit                           |

---

## Study Questions

1.  Explain the difference between Git's "porcelain" and "plumbing" commands. Give an example of each.
2.  Describe Git's internal object model (blobs, trees, commits). How does Git store "snapshots" efficiently without storing full copies of every file?
3.  You've made several changes to a file, staged some, and left others unstaged. What commands would you use to check the status of your working directory and staging area, respectively?
4.  Compare and contrast `git reset --soft` and `git reset --hard`. When would you choose one over the other, and what are the primary risks associated with `git reset --hard`?
5.  What is the purpose of `git reflog`, and how can it be used to recover "lost" commits after a `git reset --hard` operation?
6.  Explain the concept of a "fast-forward merge." When does it occur, and how does it differ from a regular three-way merge that creates a merge commit?
7.  Describe the core functionality of `git rebase`. Why is it considered a "history rewriting" operation, and what is the cardinal rule about rebasing?
8.  You're working on a feature branch and get an urgent request to fix a bug on `main`. You have uncommitted changes on your feature branch. What Git command would you use to temporarily set aside your changes, switch to `main`, fix the bug, and then return to your feature branch to resume work?
9.  When would you choose `git revert` over `git reset` to undo changes, particularly in a team environment?
10. How does `git bisect` use binary search to find a bug-introducing commit? Describe the basic steps involved.

---

## Resources & References

*   **Boot.dev Courses**:
    *   Learn Git (Part 1 & 2): The official courses from which these notes are derived.
    *   Access via `boot.dev` website.
    *   **Discount Code**: `PrimeYT` for 25% off `boot.dev` membership.
*   **Git Documentation**: `man git <command>` (e.g., `man git commit`). The official Git SCM documentation is comprehensive.
*   **GitHub CLI**: `gh` command-line tool for interacting with GitHub repositories.
*   **Discord Community**: For help and discussions related to the `boot.dev` courses.

---

## Practice Exercises

1.  **Solo Workflow Simulation**:
    *   Initialize a new Git repository for a mock "blog" project.
    *   Configure your global `user.name` and `user.email`.
    *   Create a `README.md` file, add content, and make your first commit.
    *   Create a `.gitignore` file to ignore a `build/` directory and any `*.log` files.
    *   Create a `src/` directory, add a `main.py` file, stage and commit.
    *   Modify `main.py`, then use `git reset --soft HEAD~1` to undo the commit, add more changes, and recommit.
    *   Accidentally `git reset --hard HEAD~1`. Use `git reflog` to recover your "lost" commit.

2.  **Branching & Merging Practice**:
    *   From your "blog" project's `main` branch, create a new branch called `feature/new-post`.
    *   On `feature/new-post`, create a new file `posts/first-post.md` and commit it.
    *   Switch back to `main`. Make a small change to `README.md` and commit it.
    *   Merge `feature/new-post` into `main`. Observe if it's a fast-forward or merge commit using `git log --graph --oneline`.
    *   Create another branch `feature/styling`. Make changes to `README.md` that conflict with `main`.
    *   Switch to `main` and make a different conflicting change to `README.md`.
    *   Attempt to merge `feature/styling` into `main`. Resolve the merge conflict, keeping both changes.

3.  **Rebase & Squash Challenge**:
    *   Create a new branch `feature/user-auth`.
    *   Make 3-5 small, incremental commits on this branch (e.g., "add user model", "add signup route", "fix typo in signup").
    *   Switch back to `main` and make a commit (e.g., "update dependencies").
    *   Rebase `feature/user-auth` onto `main`. If conflicts occur, resolve them.
    *   Once rebased, use `git rebase -i` to squash all your `feature/user-auth` commits into a single commit with a clear message like "feat: Implement user authentication system".

4.  **Stash & Recover**:
    *   While on `main`, start making changes to a file (`main.py`) but don't commit them.
    *   Receive an urgent bug report. Use `git stash` to save your work.
    *   Create a new branch `bugfix/critical-error`, switch to it, fix a bug (make a commit), and then delete the branch.
    *   Switch back to `main`. Use `git stash pop` to reapply your previous changes.

5.  **Bisect for the Win**:
    *   Create a repository with 5-7 commits. At some point in the middle, introduce a bug (e.g., a function that always returns an incorrect value).
    *   Create a simple test script (e.g., a shell script that runs your code and exits `0` for good, `1` for bad).
    *   Use `git bisect` with your test script (`git bisect run <script>`) to identify the exact commit where the bug was introduced.

6.  **Worktree Exploration**:
    *   From your current main project, use `git worktree add ../alt-project new-feature-branch` to create a new linked working tree in a sibling directory.
    *   Navigate into `alt-project`, verify you're on `new-feature-branch`. Make and commit changes.
    *   Switch back to your main project and use `git branch` to see the status of `new-feature-branch` (it should show it as checked out in another worktree).
    *   Delete the `alt-project` directory and then use `git worktree prune`.