**Previous steps:** [Intro to Git](https://github.com/ViMaSter/p400-thebarbershop/wiki/Intro-to-git)

# Preparation
So now that we know, that git and SVN require **active** contributing, how do we do that?  

Because I don't want you to do [this](http://i.vimaster.de/2015-04-15_15-07-49.png), I'd recommend downloading and installing TortoiseGit ([32-bit](http://download.tortoisegit.org/tgit/1.8.14.0/TortoiseGit-1.8.14.0-32bit.msi) | [64-bit](http://download.tortoisegit.org/tgit/1.8.14.0/TortoiseGit-1.8.14.0-64bit.msi) - it'll tell you, if you downloaded the wrong version don't worry.)  
([Video](http://i.vimaster.de/2015-04-15_15-12-32.mp4))  
TortoiseGit requires [Git for Windows](https://msysgit.github.io/) to be installed. Simply download and install this, **after** you've successfully installed TortoiseGit.  
([Video](http://i.vimaster.de/2015-04-17_12-56-18.mp4))

# Difference between GitHub and git
This one's important: **GitHub** is a service, that provides storage, a wiki and an issue-tracker. **git** itself, is the tool you'll install with (i.e.) TortoiseGit and you use to sync the project. Just like GMX is not Outlook. Your mail-server is your mail-server and the GMX WebMail-interface the one using it.

# One-time setup (Cloning the repository)
Just like Google Drive and other services, you'll have your own, local copy of every repository. So now we'll tell TortoiseGit, where on our machine to copy our project to.
 > **Repository (short: Repo)**: A "place" your changes and files will be stored. Git allows to save code at different repos at the same time (not relevant for us) and no two projects should ever share one repo.

 1. Since you can have an infinite amount of repos, **navigate to an empty folder** where you'd like to have the clone of this projects repository.  
 2. **Right-click somewhere** in this folder, you should see 3 new options available, after you've installed TortoiseGit.  
 3. Select **Git Clone...**  
 4. A new window will show up. The only thing relevant for us, are the text-input for **URL:** and **Directory:**.  
(URL might already have a value. Completely remove that.)  
 5. Copy the **checkout URL** from our [project page](https://github.com/ViMaSter/p400-thebarbershop). (You can find it in the lower right corner.)  
As stated in the repo-explanation before: Code can be stored at different places at the same time, so he's basically asking, where to copy the stuff from and we point TortoiseGit to our project.  
(After you pasted the URL, he'll add **p400-thebarbershop** to the **Directory**. Since we're in an empty folder, you can safely remove that.)  
 6. Now simply **click OK**.  
 7. Another window will pop up and - after a while - ask you for login credentials. Just enter your **GitHub**-login credentials. (Skipped in the video, as you can automate that. See [automating the git login-process]() (W.I.P.).)  
 8. TortoiseGit is now copying the current state of the project to your folder. The copying is done, when the progressbar is full and the Tortoise stops flying (Never thought, I'd write that in my life...).
 9. Click **close**.  
([Video](http://i.vimaster.de/2015-04-15_15-44-05.mp4))  

# Uploading changes (Commiting and pushing)
Updating the project is a two-step process: First you commit your changes, then you push these to the remote.
 > **Commit:** A commit is a delta ([small but noticeable effect/change](http://en.wiktionary.org/wiki/delta#English)) from one state to another. This is the big difference from Google Drive/Dropbox and other passive version control-software: We group and comment changes, before we actually send them.  
**Example:** Say, someone puts a "_something.mp3_" into (i.e.) Dropbox. All of a sudden, everyone would see a new MP3, but not actually know why there's a"_something.mp3_" file in the Repo. With git, the uploader had to consciously add this file to the project and comment why he did so and we can access that data and look it up.  

<!-- -->
 
> **Push:** If we made a lot of changes or worked offline for a while, we can **still** commit (reminder: group and comment) changes. **Commits always stay local** unless we (once agin) **explicitly** say otherwise. Technically we can commit changes, without being connected to the internet once. If we want our changes to not stay "local only" any longer and everyone to access them, we **push** them to our remote server (i.e. GitHub). **First** we commit (group and comment) all our changes and **then** push these to the remote server.  
 **Important:** It's possible to create multiple commits and push all of them at the same time. (See [Commit guidelines](https://github.com/ViMaSter/p400-thebarbershop/wiki/Commit-guidelines) for more info on that.)

## Examples using TortoiseGit
## Commiting
 1. Do your changes (Move/Edit all files)
 2. Go to the project root
 3. Right-click somwhere
 4. Click **"Git commit -> "master"..."**
 5. First, look at the changes tracked and select the ones, you want to commit
 6. Comment your actions in the **"Message:"** textbox.
 7. Click OK  
([Video](http://i.vimaster.de/2015-04-15_16-32-20.mp4))  

If you only want to make a single change, you can now click **"Push"**, to immediately push these changes to the remote server (see [#Pushing](#Pushing) point 5 and counting.)  
If you want to make additional changes, click "Close" and repeat this process for every commit you'd like to make.

## Pushing
 1. Go to the project root
 2. Right-click somwhere
 3. Click **"TortoiseGit"** -> **"Push..."**
 4. Click OK
 5. Another window will pop up and - after a while - ask you for login credentials. Just enter your **GitHub**-login credentials. (Skipped in the video, as you can automate that. See [automating the git login-process]() (W.I.P.).)  
 6. TortoiseGit is now copying the current state of your project to the server. The copying is done, when the progressbar is full and the Tortoise stops flying (Never thought, I'd write that twice in my life...).
 7. **If the pop-up-text ends with a line that starts with _Success_**, these changes got uploaded without problems.  
    **If you receive an error** and the error message sounds a lot [like this](http://i.vimaster.de/2015-04-15_16-54-40.png), click the **"Pull"** button. in the lower left corner and simply perform a [pull](#pull) (see [#Pulling](#Pulling) point 5 and counting.). Between the time you last pulled the newest data from the server and now, someone else already pushed changes to the server.  
([Video](http://i.vimaster.de/2015-04-15_16-32-20.mp4))  

## Uploading multiple changes
Simply perform multiple commits and push them. Further information on why this might be relevant can be found on the [Commit guidelines](https://github.com/ViMaSter/p400-thebarbershop/wiki/Commit-guidelines)-page of this Wiki.

## Pulling
 1. Go to the project root
 2. Right-click somwhere
 3. Click **"TortoiseGit"** -> **"Pull..."**
 4. Click OK
 5. Another window will pop up and - after a while - ask you for login credentials. Just enter your **GitHub**-login credentials. (Skipped in the video, as you can automate that. See [automating the git login-process]() (W.I.P.).)  
 6. TortoiseGit is now copying the current state of your project to the server. The copying is done, when the progressbar is full and the Tortoise stops flying (Never thought, I'd write that twice in my life...).
 7. **If the pop-up-text ends with a line that starts with _Success_**, these changes got uploaded without problems. (8a)  
    **If you receive an error** and the error message sounds a lot [like this](http://i.vimaster.de/2015-04-15_17-08-09.png), click the **"Close"** button. (8b)  
 8.  
  a. Click **"Close"**.  
  b. Another window will open, click **Yes**.  
 9.  
  b. You'll see a list of files, being "conflicted". (See [Conflicts](#conflicts))  

## Conflicts
OH GAWD RED FONT EVERYTHING IS BAD!

Conflicts are the most normal things and far different from regular "crashes" or even "bugs". Don't panic, it is supposed happen and it will happen often.  
Just to bring it back to memory: **Git is local for every user. Changes happen locally and are uploaded after that.**  
So what happened? Most likely, you're starring at something [like this](http://i.vimaster.de/2015-04-15_17-08-09.png) after trying to push changes. To break it down, someone changed files you wanted to upload, before your changes were uploaded:  
*(y = You, o = Other)*  
 * 1y: You started working on version 10.
 * 1o: Now someone else started working on version 10 too.
 * 2o: They finished before you. And commited+pushed their changes. The document on the server is version 11o now.
 * 2y: You are trying to upload your changed version of 10, 11y. Commiting works fine, you see [this message](http://i.vimaster.de/2015-04-15_16-54-40.png) when pushing, then you try to pull, and [this happens](http://i.vimaster.de/2015-04-15_17-08-09.png).
 * 3y: Click **"Close"**.
 * 4y: Another window will open asking, if you want to view the changes - click **Yes**.
 * 5y: You'll see a list of files, being "conflicted".

Git always tries to recognise changes that happened in the background and fix them for you. Most of the time, you don't even notice it, but sometimes, Git is not able to.  

> Example: Git can spot differences in texts, but if you added something in a sentence, the other user deleted, Git does not know, which version to use. The one with the fixed sentence or erase the complete sentence?

Git now throws its hands in the air, yells at you to fix it yourself and then come back, when you have a version you're happy with.  
The process of fixing a conflict can vary heavily.  
### Sometimes you know "oh, right, we need to take his/mine version".  
1. Simply right-click the file, and select **"Resolve using 'mine/theirs'"**.

### Sometimes you want to look at the changes.  
 * 1a: Try right-clicking the file and click "**Edit conflicts**".  
 * 2a: If it's a simple textfile, you can see both versions and a merged verion at the bottom. Check both files at the top, merge the changes and add them to the file at the bottom. After that hit **save** at the top left and **mark as resolved**.  
 * 2b: If *TortoiseGitMerge* closes immediately, telling you, it can't read this file, you should now have three versions of the file next to it. ([Example using .PSDs](http://i.vimaster.de/2015-04-15_17-36-17.png))  
    * **BASE** is the basis both versions originate from. (Version 10 in our example)  
    * **LOCAL** are your changes you've made to the file. (Version 11y in our example)  
    * **REMOTE** are the changes made by the other user while you were still editing the file. (Version 11o in our example)  
 * 3b: Now start working with these files. Open them in the software used when creating them (Microsoft Office Word, Adobe Photoshop, Autodesk 3ds Max), compare them, and change them, until you've successfully merged both files. Save it as the original file (**Untitled-1.psd** in our example).  
 * 4b: Commit and push the merged files.  
  **Notice:** [TortoiseGit might still mark the file as confliced and already provides a message, when trying to commit](http://i.vimaster.de/Hprojects2015_28_thebarbershoptmp_-_Commit_-_T_2015-04-15_17-54-29.png). Simply [resolve](http://i.vimaster.de/2015-04-15_17-49-48.png) the file, since you've fixed it by hand and use the commit-message provided. Also: Remove and don't commit the .BASE-, .LOCAL- and .REMOTE-files.  

([Video example using a Photoshop-document](http://i.vimaster.de/2015-04-15_18-21-57.mp4))

### And if something else breaks...
...you might want to take a look at [this site](http://ricardofilipe.com/projects/firstaidgit/).