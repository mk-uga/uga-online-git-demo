# Command Line Fundamentals & Git Basics Demo

This repository is a beginner-friendly introduction to working in a Unix-based command line environment and using Git for version control. It walks you through installing Git, creating a GitHub account, setting up a project on your computer, tracking changes with Git, and sending those changes to (and getting changes from) a repository on GitHub. Together, these steps give you a practical starting point for keeping a history of your project and working on it with other people.

You do not need any experience with the command line to follow this guide. Every command is shown in full, and you can copy and paste it.

For a quick refresher on command line and Git commands, see the [Command Line and Git Demo Notes](https://github.com/mk-uga/uga-online-git-demo/blob/main/demo-notes.md).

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

**On a Mac:** press `Command` + `Space` to open Spotlight, type `Terminal`, and press `Return`.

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

#### Install Git for Windows

#### Install Git for Mac OS

On a mac there are a number opf ways to install Git, but the easiest is probably though Apples Developer's Tools
1. Open a terminal window
2. Run the following command
```
xcode-select --install
```
3. When prompted, click `Install`

Alternatively, you can install Xcode from App Store on you mac as well.
1. Open the App Store and search for Xcode

#### Install Git for Linux

_[The Git Website](https://git-scm.com/install/mac) also has installation guides for Windows, Mac & Linux._

## Creating your Github Account and Initial Setup
1. Set up your github account
2. Create a (Classic) Token in developer settings to set up access to push & pull code to your repos

## Git Navigation & Basics

### Local Git config
1. Set up git user.name
2. Set up git user.email
3. Understanding the difference between the --global flag for user name & email vs. setting config on a per repo basis

### Create your first Repo
1. Starting on Github…
2. On your Local machine…
3. Create a README.md
4. Make your first commits
5. Push your code
3. Set up your project branches
