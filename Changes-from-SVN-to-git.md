**Previous steps:** [Intro to Git](https://github.com/ViMaSter/p400-thebarbershop/wiki/Intro-to-git)

Git and SVN serve the same purpose: Actively track the development of a software and work by using a shared remote repository.  
When making changes, users group changes they made, comment them, upload them to a remote server and see if files conflict (for more info on that see [Using git#conflicts](https://github.com/ViMaSter/p400-thebarbershop/wiki/Using-git#conflicts)).  
When someone wants to work on files, they check, if changes have been made first and start working. Changes from other people **don't affect the files on my machine** (other than with tools like Google Drive or Dropbox), until I **explicitly request** it (which mostly only happens when they try to upload their changes or when working on an issue together).

## Lingo
Git and SVN roughly share the same workflow, but unfortunately don't share the same terms and lingo. A short list of important changes, denoting their **SVN origin** and **git counterpart**.  
Every command is prefixed with either **git-** or **SVN-** to prevent confusion, since some terms have different meanings in both softwares.

### SVN: Commit
A **SVN commit** is done, when **changes have been made** and should be commented and **uploaded to the server**.  
Here lies an important difference between SVN and git: Doing the git-equivalent of a SVN-commit, requires two commands:  
A **git-commit** and a **git-push**.  
Why is that? It's simple: Git is decentralised.  
A **git-commit** only **groups changes locally**, without informing the server about any changes, since - from the perspective of the server - nothing happened. I just made changes to my own, local repo.

It's technically possible, to write down (or otherwise remember) tasks I want to do and save those changes locally. This allows for **easier offline-development**.  
**Examples:**
Git allows coders, to work on (and fix) bigger problems step-by-step, without having to modify the codebase currently available to other.  
I can group every change I do on a certain document. Every time I add or modify a certain chapter, I can git-commit (locally save and therefore group) these changes and only git-push all changes to the server when I'm completely done working on this document.

So every time **a change is done, that stands for itself**, (i.e. expanding the description on a design-document, fixing a bug, adding tasks recently discussed in a meeting to a production-document) I **git-commit** these changes.  
Every time I'm done working or simply would like to **make this change(s) available for everyone**, I **git-push** (upload all git-commits made locally to the remote server).  
Pushing after every commit made, is not only **not bad practice**, but even encouraged. The smaller the chunks, in which changes are made, the easier it is, to follow the development and (i.e.) add new members to the team or pinpoint the exact change made, that caused a new bug in the software to arise.

### SVN: Update
The equivalent of a SVN-update is a git-pull. Simply put, it **pulls the latest changes** from the remote repository and tries to **apply them onto the local files**. Git will try to merge files changed by you and another users. If it can't [the user will be informed when trying to pull](http://i.vimaster.de/2015-04-15_17-08-09.png). For more info on conflicts - again - see [Using git#conflicts](https://github.com/ViMaSter/p400-thebarbershop/wiki/Using-git#conflicts)).