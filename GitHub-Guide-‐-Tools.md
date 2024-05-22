# Your IDE
## About
An IDE is a leveled up text editor, made for coding. Examples are Visual Studio, Atom, Vim, Eclipse, and WebStorm. Most feature-heavy IDEs have a VCS, Version Control System, feature. If yours doesn't, it may have a Git plugin you can download and install. Notepad++ is not an IDE and does not have a VCS feature.

Since there are many IDEs in the world, this guide is kept vague. If you need help with yours, feel free to ask in our Discord server!

## Setup
Each IDE has very different setup steps, you should go look at its documentation to set it up. For your first commit, including every file that's currently different from everyone else's files and named "Initial commit", select the `initial-yourusername` branch. After you commit and push, wait until an admin gives you the go-ahead to start committing to main and change the branch to `main`.

## Committing (Computer > GitHub)
This works for most IDEs: open your VCS pane/tab/window, find a Commit button, write the commit title in a text box somewhere nearby, and click Commit. Somewhere in your IDE, there’s a Push button or menu option. Click it and the commit should now be online.

## Pulling (GitHub > Computer)
There’s a "Pull" button or menu option somewhere in your IDE. Click it and your files will be synced with everyone else's!

# GitHub Desktop
## About
[GitHub Desktop](https://desktop.github.com/) is an external program that you have to download, but it makes syncing files a lot easier than the web interface. If you’re already using an IDE with VCS (see above), it isn’t needed. There are also alternatives like GitKraken.

## Setup
1. Download GitHub Desktop
1. If our mod shows up in the Getting Started screen, select it. Otherwise:
   1. In the Getting Started screen, click Clone a repository from the internet…
   1. Paste this URL in the text box: [https://github.com/Hogwarts-Expansion-for-SDV/HogwartsWizardingWorld.git](https://github.com/Hogwarts-Expansion-for-SDV/HogwartsWizardingWorld.git)
1. Before going ahead with the repository cloning, make sure the Local Path is where you want it to be. I leave it inside my Mods folder, so I can test the mod as I edit it.
1. Find the `Current branch` button. It should say main; click it and select your branch (named `initial-yourusername`). 
![Screenshot of the branch button](https://github.com/Hogwarts-Expansion-for-SDV/HogwartsWizardingWorld/assets/20179427/0e69f7ba-5811-4d8b-a1d7-360724835f68)
1. Right-click "Current Repository" and select "Show in Explorer". From now on, the folder you see will be the only copy of Hogwarts Expansion in your computer.
1. You know how you usually update your mod files through a Hogwarts.zip you got in Discord, by cherry-picking the files with changes? Pretend the files already in your computer are that Hogwarts.zip, and the folder you're seeing right now is your version of the mod. "Update" this folder.
1. Delete the files that were in your computer before you downloaded GitHub Desktop (but keep them in the Recycle Bin for a while, just in case)
1. Commit all the changes you've made since last time you sent a Hogwarts.zip file to #updates (see next part). Instead of `Commit to main`, it should say `Commit to initial-yourusername`. Name your commit "Initial commit". Remember you have to publish it after committing.
1. Wait until an admin reviews your initial commit. They may give you clear instructions on what to do about something that went wrong.
1. Once an admin tells you you're allowed to commit to main, go back to the `Current branch` button and select main. From now on, you'll only ever work with the main branch unless an admin tells you to do otherwise.

## Committing (Computer > GitHub)
Any time you make a change (such as the ones in step 9 of Setup), it’ll show up in GitHub Desktop under Changes. There, you can select the files you want to make into a commit and commit the changes.

![Example of commit](https://github.com/Hogwarts-Expansion-for-SDV/HogwartsWizardingWorld/assets/20179427/e7988784-c2e2-41fa-94cb-0ba468f091ff)

In the image, I modified three different files, but, since commits must be atomic, I'm making three different commits, the first being an update to manifest.json's version number. That's why manifest.json is checked and content.json and README.md, which aren't part of this commit, aren't.

After you click the `Commit to main` button, the commit is saved locally. That means you still have time to switch to the History tab, right-click your latest commit and select Undo. To publish all commits to our mod files, you need to click the big `Push origin` button next to `Current Branch`. If it says Pull instead of Push, click Pull (you can pull anytime without publishing any commits), wait until it's done, and then it'll say Push.

![Screenshot of the Push button](https://github.com/Hogwarts-Expansion-for-SDV/HogwartsWizardingWorld/assets/20179427/0a97cc1b-3887-4cdc-a81a-54f88ebdd719)

## Pulling (GitHub > Computer)
If you know the GitHub files were modified by someone else, or the button next to `Current branch` says `Pull origin`, it's time to sync your files with everyone else's. If the button says `Pull` or `Fetch`, click it. If it says `Push`, click the arrow button to the right of the `Push origin` button and select `Fetch origin`.

# GitKraken
## About
[GitKraken](https://www.gitkraken.com/) is an alternative to GitHub Desktop. Some people say it's more beginner-friendly, but I recommend trying both before making a decision.

## Setup
Setup
1. Download and install GitKraken
1. Login with your GitHub account
1. Click "Clone Repo"
1. Click GitHub.com and select this repository on the list
1. Select your Mods folder as a location to clone to
1. GitKraken will force you to start a 7-day trial. Don’t worry, using it is completely free, it’s just trying to push you to buy the premium license.
1. Click the branch button. Change it from main to initial-yourusername.
![The branch button](https://github.com/Hogwarts-Expansion-for-SDV/HogwartsWizardingWorld/assets/20179427/7ab15319-8a1a-448b-8b15-867884599cf5)
1. Go to File > Open in File Manager (or Ctrl+O). From now on, the folder you see will be the only copy of Hogwarts Expansion in your computer.
1. You know how you usually update your mod files through a Hogwarts.zip you got in Discord, by cherry-picking the files with changes? Pretend the files already in your computer are that Hogwarts.zip, and the folder you're seeing right now is your version of the mod. "Update" this folder.
1. Delete the files that were in your computer before you downloaded GitKraken (but keep them in the Recycle Bin for a while, just in case)
1. Go back to GitKraken. Make sure the branch button still says initial-yourusername and commit all the changes you've made since last time you sent a Hogwarts.zip file to #updates. Name your commit "Initial commit". Remember you have to publish it after committing.
1. Wait until an admin reviews your initial commit. They may give you clear instructions on what to do about something that went wrong.
1. Once an admin tells you you're allowed to commit to main, click the branch button and select main. From now on, you'll only ever work with the main branch unless an admin says otherwise.

## Committing (Computer > GitHub)
1. Anytime you make a change, a circle outline with `// WIP` written next to it should show up in the main GitKraken window. Click on the circle. !![The line](https://github.com/Hogwarts-Expansion-for-SDV/HogwartsWizardingWorld/assets/20179427/5310df3a-bc0e-4848-bcac-192923a94bb5)
1. In the right sidebar, there should be a list of all files you've changed under `Unstaged Files`. Click the `Stage File` button next to each file you want to include in your commit.
1. Write a summary in the bottom and click `Commit Changes to _ Files`. In the image, I modified both content.json and manifest.json, but, since commits must be atomic, I'm making two different commits, the first being an update to manifest.json's version number. That's why manifest.json is staged and content.json, which isn't part of this commit, is unstaged.
![Example](https://github.com/Hogwarts-Expansion-for-SDV/HogwartsWizardingWorld/assets/20179427/8c544796-5c38-45b0-ba7c-3b687a9bfb1a)
1. After you click Commit, the commit is saved locally. That means you still have time to undo it. To publish the commits to our mod files, click the `Push` button in the top toolbar.
![Screenshot of the top toolbar](https://github.com/Hogwarts-Expansion-for-SDV/HogwartsWizardingWorld/assets/20179427/6ebc5e28-ec7a-44e0-bcba-3c75006d94a1)

## Pulling (GitHub > Computer)
Right next to the `Push` button, there's a `Pull` button. Click it and your files will be synced with everyone else's.

# GitHub Web
## About
The web interface is a great way to do operations on the repository as a whole, but updating files is best done by using GitHub Desktop or your IDE's Git plugin. Still, the web interface allows you to do the same thing without installing anything, so you might want to use it instead. It's just a lot more work.

## Setup
1. Go to our main page
1. There's a button saying `main`. Click it and select the branch named `initial-yourusername`.
1. For each file in your computer that's different from everyone else's files because of a change you've made, follow the steps in Committing, except the branch button should always say `initial-yourusername` instead of main, the commit button should say `Commit directly to the initial-yourusername branch`, and you may name your commit "Initial commit" if you don't remember what you changed.
1. Wait until an admin reviews what you've done. They may give you clear instructions on what to do about something that went wrong.
1. Once an admin tells you you're allowed to commit to main, go back to the branch button and select `main` again. From now on, you'll only ever work with the main branch unless an admin tells you to do otherwise.

## Committing (Computer > GitHub)
You'll have to update each file you've changed individually.
1. Go to our main page
1. Navigate to the folder your file should be in
1. Click `Add file` and then `Upload files`
1. Drop the file(s) you changed inside that folder
1. Write what you've done in Commit changes (for example, "Added cowbane forage").
1. Make sure `Commit directly to the main branch` is selected
1. Click `Commit changes`

## Pulling (GitHub > Computer)
Click the green `Code` button, then `Download ZIP`. The files within this ZIP are up to date with everyone else's.