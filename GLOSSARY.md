# Command Line and Git Glossary

## Command Line Fundamentals

**_*Note:** these are Unix-based commands for use in the terminal on a Mac or Linux machine._
**_**Note:** placeholders are shown as variables in **[ ]** notation e.g. [email] = name@email.com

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