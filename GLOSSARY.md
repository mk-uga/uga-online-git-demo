# Command Line and Git Glossary

This page is a quick reference for the terms and commands used in this project. If you are setting things up for the first time, start with the step-by-step guide in the [README](README.md), then come back here when you need a reminder.

## Contents
- [How to read this page](#how-to-read-this-page)
- [Key terms](#key-terms)
- [Command line basics](#command-line-basics)
  - [Getting help](#getting-help)
  - [Finding your way around](#finding-your-way-around)
  - [Working with files and folders](#working-with-files-and-folders)
  - [Handy terminal tips](#handy-terminal-tips)
- [Git setup](#git-setup)
- [Starting a repository](#starting-a-repository)
- [Everyday Git](#everyday-git)
- [Undoing things](#undoing-things)
- [Branches](#branches)
- [Working with GitHub (remotes)](#working-with-github-remotes)
- [Additional resources](#additional-resources)

## How to read this page

Commands are Unix commands. They work in the Mac Terminal and in the Ubuntu (WSL) window on Windows. If you are on Windows, type them into Ubuntu, not PowerShell or Command Prompt. See [Opening the terminal](README.md#opening-the-terminal) (_in the README_) if you are not sure how to get there.
- Anything in square brackets, like `[file_name]`, is a placeholder. Replace the whole thing, brackets included, with your own information. For example, `cat [file_name]` becomes `cat notes.txt`.
- Commands are case-sensitive. `ls` works, but `LS` does not.
- Many commands print nothing when they work. No message usually means no problem.

## Key terms
| Term | What it means |
| ---- | ------------- |
| Terminal | An app where you type commands using a text-based interface instead of clicking through a graphical UI. Also called the command line or the shell. |
| Command | An instruction you type into the terminal, such as `ls` or `git status`. Press `Return` (Mac) or `Enter` (Windows) to run it. |
| Directory | Another word for a folder. |
| Path | The address of a file or folder, such as `~/projects/my-first-repo/README.md`. Each `/` separates one folder from the next. |
| Home directory | Your personal folder on the computer. The terminal uses `~` as a shortcut for it. |
| Root directory | The top-level folder that holds everything else on the computer. It is written as a single `/`. |
| Current (working) directory | The folder the terminal is "in" right now. Commands act on this folder unless you give a different path. `.` is a shortcut for it, and `..` means the folder one level up. |
| Hidden file | A file whose name starts with a dot, such as `.gitignore`. It does not show up with a plain `ls`. |
| Git | A program on your computer that records the history of changes to your files. |
| GitHub | A website that stores copies of Git projects online so you can back them up and share them with others. |
| Repository (repo) | A project folder that Git is tracking. Git keeps its records in a hidden `.git` folder inside it. |
| Working directory | The files in your project folder as they are right now, including changes you have not saved to Git yet. |
| Staging area (index) | A holding area for changes you plan to include in your next commit. You add changes to it with `git add`. Think of it as packing a box before you ship it. |
| Commit | A saved snapshot of your staged changes, with a short message describing what changed. Commits make up your project's history. |
| Tracked file | A file Git is watching for changes because it has been added and committed at least once. New files are untracked until you `git add` them. |
| Branch | A separate line of work. You can make changes on a branch without affecting `main`, then merge them in when they are ready. |
| `main` | The name of the default branch in a new repository. Most teams treat it as the finished, working version of the project. Office considered the production version of a project, website, or app. |
| Merge | Combining the changes from one branch into another. |
| Merge conflict | What happens when two branches change the same lines in different ways. Git stops and asks you to choose which version to keep. |
| Remote | A copy of your repository stored somewhere else, usually on GitHub. Your local repository can send changes to it and get changes from it. |
| `origin` | The usual nickname for the remote (_version on GitHub_) your repository was cloned from or first connected to. |
| Clone | To download a full copy of a repository from GitHub to your computer. |
| Push | To send your commits from your computer up to the remote (GitHub). |
| Pull | To bring new commits from the remote down to your computer and merge them into your current branch. |
| Pull request (PR) | A request on GitHub to merge one branch into another. Teammates can review and comment on the changes before they are merged. |
| Personal access token | A long, password-like code that lets Git sign in to GitHub on your behalf. See [Set up access so you can push and pull code](README.md#step-2-set-up-access-so-you-can-push-and-pull-code). (_in the README_) |


## Command line basics

### Getting help

#### Show the manual for a command

```
man [command_name]
```

For example, `man ls` shows the manual for the `ls` command. Press the space bar to scroll down a page, and press `q` to quit.

#### Clear the terminal screen

```
clear
```

This only tidies up the screen. It does not delete anything. On a Mac you can also press `Command` + `K`.

### Finding your way around

#### Show which folder you are in (print working directory)

```
pwd
```

#### List the contents of the current folder

```
ls
```

#### List all contents, including hidden files

```
ls -a
```

#### List contents in long format

```
ls -l
```

Long format shows extra details on each line, such as permissions, owner, size, and the date the item was last changed.

#### List contents sorted by most recently changed

```
ls -t
```

The newest items appear first.

#### Combine options

You can combine options after a single dash. For example, this lists everything, including hidden files, in long format:

```
ls -la
```

#### Move into a folder

```
cd [folder_name]
```

For example, `cd projects`. You can also give a full path, such as `cd ~/projects/my-first-repo`.

#### Go to your home folder

```
cd ~
```

Typing `cd` on its own does the same thing.

#### Go to the root folder

```
cd /
```

#### Go up one level

```
cd ..
```

For example, if you are in `~/projects/my-first-repo`, this takes you to `~/projects`.

#### Go back to the previous folder (_whatever directory you were in before the current one_)

```
cd -
```

### Working with files and folders

#### Create a new folder

```
mkdir [folder_name]
```

#### Create a new, empty file

```
touch [file_name]
```

If the file already exists, `touch` leaves its contents alone and only updates its "last changed" date.

#### Show the contents of a text file

```
cat [file_name]
```

#### Print text in the terminal

```
echo "Hello World!"
```

On its own, `echo` just repeats your text back to you. It becomes more useful with the redirect symbols below, which send its output into a file.

#### Write text to a file, replacing what was there (`>`)

```
echo "This is now the only line in this file." > message.txt
```

A single `>` sends a command's output into a file. If the file does not exist, it is created. If it does exist, everything already in it is replaced.

> Warning: `>` erases the file's existing contents without asking. Use `>>` if you want to keep what is already there.

#### Append (add) text to the end of a file (`>>`)

```
echo "This line is added to the end." >> message.txt
```

A double `>>` appends the output to the end of a file and keeps everything already in it. If the file does not exist yet, it is created.

#### Copy a file

```
cp [file_name] [destination]
```

For example, `cp notes.txt ~/projects` puts a copy of `notes.txt` in your projects folder. To copy a folder and everything in it, add `-r`: `cp -r [folder_name] [destination]`.

#### Move or rename a file

```
mv [file_name] [destination]
```

For example, `mv notes.txt ~/projects` moves the file into your projects folder. If the destination is a new name instead of a folder, `mv` renames the file: `mv notes.txt old-notes.txt`.

> Tip: `./` means "in the current folder", so `./notes.txt` and `notes.txt` point to the same file. The `./` states the absolute pathname, but you will see both styles.

#### Delete a file

```
rm [file_name]
```

#### Delete a folder and everything in it

```
rm -r [folder_name]
```

> Warning: `rm` and `rm -r` delete permanently. Files do not go to the Trash or Recycle Bin, and there is no undo. Run `pwd` and `ls` first to make sure you are in the right place and deleting the right thing. If you're in doubt, it is safer not to run the `rm` command.

### Handy terminal tips

- Press `Tab` to finish typing a file or folder name for you. If nothing happens, press `Tab` twice to see the options.
- Press the up arrow to bring back the last command you ran. Keep pressing it to go further back.
- Press `Control` + `C` to stop a command that is running or stuck.
- If you see a `:` at the bottom of the screen (for example, in `man`, `git log`, or `git diff`), press `q` to get back to the prompt.
- If a file or folder name does have spaces, put it in quotation marks: `cd "My Documents"`.

## Git Setup

To install Git, follow [Setting up Git on your local system](README.md#setting-up-git-on-your-local-system) in the README. It has steps for Mac and for Windows (WSL).

#### Check that Git is installed

```
git --version
```

#### Set your name

```
git config --global user.name "[Your Name]"
```

Git attaches this name to every commit you make. Keep the quotation marks.

#### Set your email

```
git config --global user.email "[you@example.com]"
```

Use the same email address as your GitHub account so GitHub can link your commits to your profile.

#### Set your default branch name to `main`

```
git config --global init.defaultBranch main
```

#### Check your name, email, or all settings

```
git config user.name
```

```
git config user.email
```

```
git config --list
```

#### What `--global` means

The `--global` flag saves a setting for every repository on your computer. If you leave it off and run the command inside a project folder, the setting applies only to that one repository and overrides the global one there. See [Global settings compared with per-repository settings](README.md#global-settings-compared-with-per-repository-settings) (_in the README_) for an example.

> Note: To push code or work with private repositories on GitHub, you also need a personal access token (or an SSH key). See [Set up access so you can push and pull code](README.md#step-2-set-up-access-so-you-can-push-and-pull-code) (_in the README_).

## Starting a Repository

There are two ways to get a repository on your computer. Most of the time you will clone one that already exists on GitHub.

#### Copy (clone) a repository from GitHub

```
git clone [url]
```

This creates a new folder named after the repository inside the folder you are in. Run `cd [repository_name]` afterward to move into it.

#### Turn the current folder into a new repository

```
git init
```

This works on whatever folder you are in, so use `pwd` to check your location first. To connect the new repository to GitHub afterward, see [Connect a local repository to GitHub](#connect-a-local-repository-to-github).

## Everyday Git
















#### Un-stage one file
```
git reset [filename.filetype]
```

#### Un-stage all files
```
git reset
```

#### Make a commit for any changes currently being tracked in the Index (staging area)
```
git commit -m "This is my commit message tracking my most recent changes."
```

#### Commit all un-staged changes
```
git commit -am "This a commit for all of the changes I have made!"
```

#### List Branches
```
git branch
```

#### Create a new branch based on your current branch
```
git switch -c [new_branch_name]
```
	-- or --
```
git checkout -b [new_branch_name]
```

#### Move to another branch
``` 
git switch [branch_name]
```

#### Delete a branch (switch to an alternate branch before deleting the intended branch)
```
git branch -d [branch_name]
```

#### Update your local branch with any changes from the remote branch ('pull' down any changes)
```
git pull
```
**_*Note:** `git pull` will merge any upstream changes in the remote repository with your local branch_

#### Upload commits from your local repository to the remote repository ('push' up any commits)
```
git push
```
--- 
### Additional Resources
[Git Cheat Sheet](https://git-scm.com/cheat-sheet)