# Command Line Fundamentals & Git Basics Tutorial

This repository is a beginner-friendly introduction to working in a Unix-based command line environment and using Git for version control. It walks you through installing Git, creating a GitHub account, setting up a project on your computer, tracking changes with Git, and sending those changes to (and getting changes from) a repository on GitHub. Together, these steps give you a practical starting point for keeping a history of your project and working on it with other people.

You do not need any experience with the command line to follow this guide. Every command is shown in full, and you can copy and paste it.

For a quick refresher on command line and Git commands, see the [Glossary](GLOSSARY.md).

## Contents

- [Before you start](#before-you-start)
- [Setting up Git on your local system](#setting-up-git-on-your-local-system)
- [Creating your GitHub account and initial setup](#creating-your-github-account-and-initial-setup)
- [Git navigation and basics](#git-navigation-and-basics)
    - [Create your first repo](#create-your-first-repo)
- [Getting help](#getting-help)

## Before you start

### A few terms

You will see these words throughout the guide.

- The **terminal** (also called the command line or shell) is an app where you type commands instead of clicking buttons.
- **Git** is a program on your computer that records the history of changes to your files.
- **GitHub** is a website that stores copies of Git projects online so you can back them up and share them with others.
- A **repository** (or "repo") is a project folder that Git is tracking.
- A **commit** is a saved snapshot of your files at a point in time, with a short message describing what changed.
- **Pushing** sends your commits from your computer up to GitHub. **Pulling** brings new commits from GitHub down to your computer.

### Opening the terminal

**On a Mac:** press `Command` + `Space` to open Spotlight, type `Terminal`, and press `Return`. You can also navigate to the **Applications** --> **Utilities** folder, and select **Terminal** from there.

**On Windows (WSL):** open the Start menu, type `Ubuntu`, and select the Ubuntu app. If you do not have Ubuntu yet, follow [Install Git for Windows (WSL)](#install-git-for-windows-wsl) first. All the commands in this guide are typed into this Ubuntu window, not into PowerShell or Command Prompt, unless a step says otherwise.

### How to read the commands in this guide

Commands appear in gray boxes like this one:

```
pwd
```
To run a command, type it (or copy and paste it) into the terminal and press `Return` (Mac) or `Enter` (Windows). Some tips:

- Anything in square brackets, like `[your_name]`, is a placeholder. Replace the whole thing, brackets included, with your own information.
- Commands are case-sensitive. `git` and `Git` are not the same.
- Some commands print nothing when they succeed. No message usually means no problem.
- When the terminal asks for a password, nothing appears on screen as you type. That is normal. Type it and press `Return` or `Enter`.
- To paste in the Mac Terminal, press `Command` + `V`. To paste in the Ubuntu (WSL) window, right-click or press `Ctrl` + `Shift` + `V`.

## Setting up Git on your Local System

Follow the section for your computer, then go on to [Check that Git is installed](#check-that-git-is-installed).

_The [Git website](https://git-scm.com/install/) also has installation guides for Windows, Mac, and Linux._

#### Platform Selection:
- [Install Git for Windows](#install-git-for-windows-wsl)
- [Install Git for Mac OS](#install-git-for-mac-os)
- [Install Git for Linux](#install-git-for-linux)

### Install Git for Windows (WSL)

Our Windows users work in the Windows Subsystem for Linux (WSL), which runs a Linux system (Ubuntu) inside Windows. You will install three things: WSL, Git inside WSL, and Git for Windows. Git for Windows includes a tool called Git Credential Manager that saves your GitHub sign-in so you do not have to enter it every time.

#### Step 1: Install WSL (skip if you already have Ubuntu)

1. Open the Start menu and type `PowerShell`.
2. Right-click **Windows PowerShell** and choose **Run as administrator**. Select **Yes** if Windows asks for permission.
3. Run this command:
   ```
   wsl --install
   ```
4. Restart your computer when the install finishes.
5. After the restart, Ubuntu opens on its own (or open it from the Start menu). It asks you to create a **Linux username and password**. These are separate from your Windows or UGA sign-in. Write them down; you will need the password when you install software.

Microsoft's guide, [How to install Linux on Windows with WSL](https://learn.microsoft.com/windows/wsl/install), has more detail if anything goes wrong.

#### Step 2: Install Git inside WSL

Ubuntu often comes with Git already installed, but it is best to update to the latest version. In the Ubuntu window, run these two commands one at a time. Enter your Linux password if asked.

```
sudo apt update
```

```
sudo apt install git
```

If you are asked `Do you want to continue? [Y/n]`, type `y` and press `Enter`.

#### Step 3: Install Git for Windows (for saving your GitHub sign-in)

1. Go to the [Git for Windows download page](https://git-scm.com/install/windows) and download the installer for your computer (most people want the "x64 Setup" version; choose "ARM64 Setup" only if your computer has an ARM processor).
2. Open the downloaded file and click **Next** through the installer. The default choices are fine.
3. Back in the Ubuntu window, connect WSL's Git to the Windows credential manager by running this command exactly as shown:
   ```
   git config --global credential.helper "/mnt/c/Program\ Files/Git/mingw64/bin/git-credential-manager.exe"
   ```

Microsoft's [Get started using Git on WSL](https://learn.microsoft.com/windows/wsl/tutorials/wsl-git) page covers this setup in more depth.

> **Where to keep your projects on Windows:** keep your project folders inside your Linux home folder (for example `~/projects`), not under `/mnt/c/`. Git runs much faster there and you avoid line-ending problems between Windows and Linux. You can still open that folder in Windows File Explorer by running `explorer.exe .` from inside it.

### Install Git for Mac OS

On a Mac there are a few ways to install Git. The easiest is through Apple's Command Line Developer Tools.

1. Open a Terminal window (see [Opening the terminal](#opening-the-terminal)).
2. Run the following command:
   ```
   xcode-select --install
   ```
3. When a window pops up, click **Install** and agree to the license. The download can take several minutes.

If you see a message that says `command line tools are already installed`, Git is probably already on your Mac. Skip ahead to [Check that Git is installed](#check-that-git-is-installed).

#### Other options for Mac

- **Install the full Xcode app.** Open the App Store, search for **Xcode**, and click **Get**. This is a very large download and is only worth it if you also need Xcode for other work.
- **Use Homebrew.** If you already use [Homebrew](https://brew.sh/), you can run `brew install git`. Homebrew tends to have a newer version of Git than Apple's tools.

### Install Git for Linux

If you use WSL on Windows, you already did this in [Step 2: Install Git inside WSL](#step-2-install-git-inside-wsl).

On Ubuntu or Debian Linux, run:

```
sudo apt update
```

```
sudo apt install git
```

For other Linux distributions, see the [Git download page for Linux](https://git-scm.com/install/linux).

### Check that Git is installed

On any system, run:

```
git --version
```

You should see something like `git version 2.x.x`. If you see `command not found`, the install did not finish. Go back over the steps for your computer, then close the terminal, open a new one, and try again.

## Creating your Github Account and Initial Setup

### Step 1: Set up your GitHub account

1. Go to [GitHub's sign-up page](https://github.com/signup).
2. Enter your email address, create a password, and choose a username. Your username is public and shows up on everything you share, so pick something professional.
3. Follow the prompts to verify your email address.
4. We strongly recommend turning on two-factor authentication. GitHub walks you through it under **Settings**, then **Password and authentication**. See [Configuring two-factor authentication](https://docs.github.com/en/authentication/securing-your-account-with-two-factor-authentication-2fa/configuring-two-factor-authentication) for help.

If you already have a personal GitHub account, you can use it. Add your work email under **Settings**, then **Emails**.

### Step 2: Set up access so you can push and pull code

GitHub does not accept your account password on the command line. Instead, you sign in with one of these:

- A **fine-grained personal access token**. GitHub recommends this kind of token whenever possible because you can limit it to specific repositories and permissions. This guide uses this option.
- A **classic personal access token**. This works too, but it gives broader access. GitHub suggests it only when a fine-grained token cannot do what you need.
- An **SSH key**. This is a good choice once you are comfortable with the command line. See [Connecting to GitHub with SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh) if you would like to set it up.

#### Create a fine-grained personal access token

1. On GitHub, click your profile picture in the upper-right corner, then click **Settings**.
2. In the left sidebar, scroll down and click **Developer settings**.
3. Under **Personal access tokens**, click **Fine-grained tokens**.
4. Click **Generate new token**.
5. Give the token a name you will recognize (for example, `work laptop`) and choose an expiration date. GitHub strongly recommends an expiration date. You can create a new token when this one runs out.
6. Under **Repository access**, choose **All repositories** or **Only select repositories**. If you pick only select repositories, you will need to come back and edit the token each time you make a new repo.
7. Under **Permissions**, find **Contents** and set it to **Read and write**. This is the permission that lets you push code.
8. Click **Generate token**.
9. **Copy the token right away and keep it somewhere safe**, such as a password manager. 

>**\*\*Note:** _make sure you do this. GitHub will never show it to you again.\*\*_

Treat your token like a password. Do not paste it into files, chat messages, emails, or commits.

You will use the token the first time you push. When Git asks for a password, paste the token instead. On a Mac, Git saves it in your Keychain. On Windows (WSL), Git Credential Manager saves it (and may open a browser window so you can sign in to GitHub instead). Either way, you should only have to enter it once.

For more detail, see GitHub's [Managing your personal access tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens).

#### If you prefer a classic token

Follow the same first two steps above, then under **Personal access tokens** click **Tokens (classic)**, then **Generate new token**, then **Generate new token (classic)**. Add a note, set an expiration, check the **repo** box, and click **Generate token**. Copy it right away. 

>**\*\*Note:** _make sure you do this. GitHub will never show it to you again.\*\*_

## Git Navigation and Basics

### Local Git config

Before your first commit, tell Git who you are. Git attaches your name and email to every commit you make, so your teammates can see who changed what.

#### Step 1: Set your name

```
git config --global user.name "[Your Name]"
```

For example, `git config --global user.name "Jane Doe"`. Keep the quotation marks.

#### Step 2: Set your email

Use the same email address you used for your GitHub account so GitHub can link your commits to your profile.

```
git config --global user.email "[you@example.com]"
```

#### Step 3: Set your default branch name to `main`

GitHub names the first branch of a new repository `main`. Run this once so Git on your computer does the same:

```
git config --global init.defaultBranch main
```

#### Step 4: Check your settings

```
git config --list
```

Look for `user.name`, `user.email`, and `init.defaultBranch` in the list. If the list is long and you see a `:` at the bottom, press `q` to get back to the prompt.

#### Global settings compared with per-repository settings

The `--global` flag saves a setting for every repository on your computer. Most of the time this is what you want.

Sometimes you might want a different name or email for one project, such as a personal project on a work laptop. To do that, move into that project's folder and run the same command without `--global`:

```
git config user.email "[personal@example.com]"
```

A per-repository setting only applies to that one project and overrides the global setting there. To see which email Git will use in the folder you are in, run `git config user.email`.

### Create your first repo

In this section you will create a repository on GitHub, copy it to your computer, add a file, save your changes with commits, and push them back to GitHub.

#### Step 1: Starting on GitHub

1. On GitHub, click the **+** button in the upper-right corner, then **New repository**.
2. Enter a **Repository name**, such as `my-first-repo`. Use lowercase letters and dashes instead of spaces.
3. Add a short **Description** if you like.
4. Choose **Private** for practice projects. You can make a repository public later.
5. Leave **Add a README file** unchecked. You will create one yourself in Step 3.
6. Click **Create repository**.
7. On the next page, make sure **HTTPS** is selected and click the copy button next to the web address. It looks like `https://github.com/[your_username]/my-first-repo.git`.

#### Step 2: On your local machine

First, make a folder to hold all your projects and move into it. You only need to create this folder once.

>Name this folder as you see fit, e.g. local-dev, code, projects, etc.

```
mkdir ~/projects
```

```
cd ~/projects
```

Next, clone (copy) your new repository from GitHub into this folder. Paste the address you copied in Step 1 in place of the placeholder:

```
git clone [https://github.com/your_username/my-first-repo.git]
```

Git may warn `You appear to have cloned an empty repository.` That is fine because currently the repository has no files.

Move into the new project folder:

```
cd my-first-repo
```

You are now inside a Git repository. Run `git status` at any time to see what Git sees. Right now it should say `No commits yet` and `nothing to commit`.

> **Starting from a folder you already have?** If you have an existing project folder that is not on GitHub yet, you can turn it into a repository instead of cloning. Move into that folder with `cd`, run `git init`, and then connect it to your empty GitHub repository with `git remote add origin [https://github.com/your_username/my-first-repo.git]`. After that, the remaining steps are the same.

#### Step 3: Create a README.md

A README file tells people what your project is. GitHub shows it on the repository's main page. Create one with a heading:

```
echo "# My First Repo" > README.md
```

Add a line of description:

```
echo "This is my practice repository for learning Git." >> README.md
```

Check the contents of the file:

```
cat README.md
```

You can also open and edit the file in any text editor, such as Visual Studio Code or TextEdit. On a Mac, run `open README.md`. In WSL, run `explorer.exe .` to open the folder in File Explorer.

#### Step 4: Make your first commits

Saving changes in Git takes two steps. First you **stage** the changes you want to save with `git add`. This tracks them in the index (staging area). Then you **commit** them with a message.

1. See what has changed. `README.md` should appear in red under `Untracked files`:
   ```
   git status
   ```
2. Stage the file:
   ```
   git add README.md
   ```
3. Run `git status` again. `README.md` is now green under `Changes to be committed`.
4. Commit it with a short message that describes the change:
   ```
   git commit -m "Add README"
   ```

Now make a second commit so you can see the cycle again. Add another line to the file:

```
echo "I am learning how to commit changes." >> README.md
```

```
git add README.md
```

```
git commit -m "Add a line to the README"
```

To see your history (commit logs), run:

```
git log --oneline
```

You should see both commits, newest first. Press `q` if the history fills the screen.

A good commit message finishes the sentence "This commit will...", for example "Add README" or "Fix typo in contact page". Commit often, whenever you finish a small piece of work.

#### Step 5: Push your code

Send your commits to GitHub:

```
git push -u origin main
```

The `-u origin main` part links your local `main` branch to the `main` branch on GitHub. You only need it the first time you push a branch. After that, `git push` on its own is enough.

>**_\* Note:_** the first time you run `git push` you do need to include the `-u origin main` or you will see an error message stating that `the current branch has no upstream branch.` Running `git push -u origin main` will address this.

The first time you push, Git asks you to sign in:

- When asked for a **Username**, enter your GitHub username.
- When asked for a **Password**, paste your **personal access token** (not your GitHub password). Nothing appears on screen while you paste. Press `Return` or `Enter`.
- On Windows, a browser window may open instead. Sign in to GitHub there.

Refresh your repository page on GitHub. You should see your README and your two commits.

> _**Note:** This is the personal access token you created in the_ [Create a fine-grained personal access token](#create-a-fine-grained-personal-access-token) _section._

#### Step 6: Pull changes from GitHub

When someone else (or you, on another computer or on the GitHub website) changes the repository, bring those changes down to your computer with:

```
git pull
```

To try it, edit `README.md` on the GitHub website: navigate the repository page, click the README file, click the pencil icon at the top right, add a line, and click **Commit changes**. Then run `git pull` in your terminal and `cat README.md` to see the new line.

**Make it a habit to run `git pull` before you start working** each day. That way you always start from the latest version and avoid conflicts.

#### Step 7: Set up your project branches

A **branch** is a separate line of work. You can try out changes on a branch without affecting the main version of the project, then combine (merge) them when they are ready. Many teams keep `main` as the finished, working version and do all new work on other branches.

1. See your branches. The one with a `*` listed next to it is the branch you are on:
   ```
   git branch
   ```
2. Create a new branch and switch to it:
   ```
   git switch -c [new_branch_name]
   ```
   For example, `git switch -c update-readme`. Use short names with dashes that describe the work.

3. Make a change, then stage and commit it as before:
   ```
   echo "This line was added on a branch." >> README.md
   ```
   ```
   git add README.md
   ```
   ```
   git commit -m "Add a line from a branch"
   ```
4. Push the new branch to GitHub. Because this is the branch's first push, include `-u origin` and the branch name:
   ```
   git push -u origin [new_branch_name]
   ```
5. On GitHub, you will see a yellow banner offering to **Compare & pull request**. A pull request asks to merge your branch into `main`, and lets teammates review your changes first. Click it, add a description, and click **Create pull request**. When it is ready, click **Merge pull request**.
6. Back in your terminal, switch to `main` and pull the merged changes:
   ```
   git switch main
   ```
   ```
   git pull
   ```
7. Delete the branch on your computer now that its work is merged:
   ```
   git branch -d [new_branch_name]
   ```

## Your everyday workflow

Once your project is set up, most days look like this:

1. `cd` into your project folder.
2. `git pull` to get the latest changes (_if there are any_).
3. `git switch -c [branch_name]` to start new work (or `git switch [branch_name]` to go back to existing work).
4. Edit your files.
5. `git status` to see what changed.
6. `git add [filename]` (or `git add .` for everything) to stage your changes.
7. `git commit -m "[message]"` to save a snapshot.
8. `git push` to send your commits to GitHub.

## Getting help

- Run `git status` whenever you are unsure what is going on. It often tells you what to do next.
- Run `git help [command]` (for example, `git help commit`) to read the manual for any Git command. Press `q` to exit.
- See the [Glossary & Fundamentals Notes](https://github.com/mk-uga/uga-online-git-demo/blob/main/GLOSSARY.md) for a list of common commands.
- The [official Git cheat sheet](https://git-scm.com/cheat-sheet) is a handy one-page reference.
- GitHub's [Hello World tutorial](https://docs.github.com/en/get-started/using-github/hello-world) is another gentle walkthrough of repositories, branches, and pull requests.
