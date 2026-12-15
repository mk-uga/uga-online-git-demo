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

#### Show the Manual for a given shell/system command
```
man [command_name]
```
- e.g. to show the manual for the list command
```
man ls
```
- press the space bar to advance the manual
- when done, press 'q' to quit

#### List directory contents
```
ls
```

#### List all directory contents (including hidden files)
```
ls -a
```

#### List directory contents in long format
```
ls -l
```

#### list directory contents and sort by most recently modified
```
ls -t
```

#### Print the path of the directory you're currently working in (print working directory)
```
pwd
```

#### Navigate to your home directory
```
cd ~
```
	-- or --
```
cd
```

#### Navigate to the root directory
```
cd /
```

#### Navigate backwards (up one level)
```
cd ..
```

#### Navigate to the previous directory
```
cd -
```

#### Display, or print text in the terminal
```
echo Hello World!
```

#### View the contents of a text file to the terminal
```
cat [filename.filetype]
```

#### Redirect output of a command to a file (e.g. echo [string] to a text file)
- This will create a new file if it does not already exist, or will append the output to the file without overwriting it, if it does already exist
- `>>` = redirect, and will append to an existing file w/out overwriting it
```
echo "This is the first line of text in this text file." >> message.txt
```

#### Redirect output of a command to file (e.g. echo [string] to a text file), and overwrite the contents of that file
- `>` = redirect, and will overwrite an existing file
```
echo "This is now the only line of text in this file." > message.txt
```

#### Create new directory
```
mkdir [directory_name]
```

#### Create new (empty) file
```
touch [filename.filetype]
```

#### Copy a file to a new location
- Note: you can denote the current directory as the start of a pathname using `./` notation e.g. `cp ./filename.filetype new_directory`
```
cp [current_location]/[filename.filetype] [new_location]
```

#### Move a file to a new location
```
mv [current_location]/[filename.filetype] [new_location]
```

#### Delete a file from a directory
```
rm [filename.fileype]
```

#### Delete a directory
```
rm -r [directory_name]
```


## Git Setup

#### Check git username
```
git config user.name
```

#### Check git email
```
git config user.email
```

_***Note:** The following config commands are set with the `--global` tag and will set your git username and git email system-wide_
#### Set git username
```
git config --global user.name "username"
```

#### Set git email
```
git config --global user.email "email"
```

_***Note:** You will need to set up either a password or SSH keys to serve as an access token in order to push code or access private repositories_


### Git Basics
#### Start a new repo (this works in the directory you are currently in, so make sure you navigate to the intended location first)
```
git init
```

#### Clone an existing repo to a local directory
```
git clone [url]
```

#### Display the current state of your Git working directory and staging area (index). This will also show you which changes have been staged and which files are being tracked.
```
git status
```

#### Display any unstaged changes in your working directory when compared with the staging area (index)

```
git diff
```

#### Add a file to your Index (staging area) by filename
```
git add [filename.filetype]
```

#### Add multiple files to your Index by filename
```
git add filename1 filename2 filename3
```

#### Add all files in the current directory to the Index
```
git add .
```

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