# Command Line Fundamentals & Git Basics Demo

This repository is a beginner-friendly introduction to working in a Unix-based command line environment and using Git for version control. It walks you through installing Git, creating a GitHub account, setting up a project on your computer, tracking changes with Git, and sending those changes to (and getting changes from) a repository on GitHub. Together, these steps give you a practical starting point for keeping a history of your project and working on it with other people.

You do not need any experience with the command line to follow this guide. Every command is shown in full, and you can copy and paste it.

For a quick refresher on command line and Git commands, see the [Glossary](https://github.com/mk-uga/uga-online-git-demo/blob/main/GLOSSARY.md).

## Contents

- [Before you start](#before-you-start)
- [Setting up Git on your local system](#setting-up-git-on-your-local-system)
- [Creating your GitHub account and initial setup](#creating-your-github-account-and-initial-setup)
- [Git navigation and basics](#git-navigation-and-basics)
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
9. **Copy the token right away and keep it somewhere safe**, such as a password manager. **\*\*Note:** _make sure you do this. GitHub will never show it to you again._

Treat your token like a password. Do not paste it into files, chat messages, emails, or commits.

You will use the token the first time you push. When Git asks for a password, paste the token instead. On a Mac, Git saves it in your Keychain. On Windows (WSL), Git Credential Manager saves it (and may open a browser window so you can sign in to GitHub instead). Either way, you should only have to enter it once.

For more detail, see GitHub's [Managing your personal access tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens).

#### If you prefer a classic token

Follow the same first two steps above, then under **Personal access tokens** click **Tokens (classic)**, then **Generate new token**, then **Generate new token (classic)**. Add a note, set an expiration, check the **repo** box, and click **Generate token**. Copy it right away. **\*\*Note:** _make sure you do this. GitHub will never show it to you again._

## Git Navigation & Basics

### Local Git config
1. Set up git user.name
2. Set up git user.email
3. Set branch defaults
4. Understanding the difference between the --global flag for user name & email vs. setting config on a per repo basis
5. Check git settings

### Create your first Repo
1. Starting on Github…
2. On your Local machine…
3. Create a README.md
4. Make your first commits
5. Push your code
6. Pull changes
7. Set up your project branches
