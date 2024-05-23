# Introduction
Using GitHub, we can keep our files in sync easily, without having to download huge Hogwarts.zip files and try to guess which files we need to update, which ones haven't changed at all, and what to do about files both you and someone else worked on at the same time.

We've tried using it before and it didn't work, but there's something different this time: You don't need to use it if you don't want to! (You'll still need to download files from GitHub instead of the channel, but that only takes two clicks) GitHub has a learning curve, but you can opt out of it and post your updates on the #updates channel; an admin will update the GitHub repository for you.

# If You're Already Familiar With GitHub
This page contains detailed guides on each aspect of GitHub members may have to work with. If you're already familiar with GitHub, you may skip the rest of this guide. All information you need is in the README.md file, under Contribution Guidelines. Your first commit should be done in the initial-yourusername branch. Once you do it, an admin will merge it with main and give you permission to start committing to main.

# Glossary
- **Repository**: A project's page. Our main repository is the one you're looking at right now, including files, issues, wikis, etc.
- **Commit**: A little entry in the history of your changes. Can include changes in more than one file, but should only ever include a single change. 
  - For example, adding a new data.json file and adding a line to content.json including that file are the same change (creating data.json), so they can be part of the same commit, even if it includes edits to two different files. But editing Wands.json and Forage.json should probably be two different commits.
- **Push**: Commits are initially offline and local. When you push a commit, you're saving it online, so everyone in the world can see it, and everyone's files are modified.
- **Clone**: Copy the contents of a repository into your computer. If you download the .zip file and extract it somewhere, you're cloning the repository.
- **Fork**: You won't need to do this, but forking means you're copying the repository into a different repository, in your own account, that only you have permission to edit. It'll still be public (anyone can see it), and there'll be a button to sync files with our repository.
- **Branch**: Imagine you have a Hogwarts folder in your computer. You're planning to make a change that isn't easily reversible, so instead of relying on Ctrl+Z, you make a copy of Hogwarts, called Hogwarts - Copy, and make the changes there. A branch is a bit like that, a copy of all files inside the same repository that you can modify without affecting the main files.
- **main**: Our main branch, the most important, and the one we usually work on.

# Using GitHub if you won’t use GitHub
- Instead of downloading Hogwarts.zip files from the #update channel:
  - Go to our GitHub repo, click the big green Code button, and select the last option there, Download ZIP.
  - Below that green Code button, there’s something like "19c822d - 2 hours ago". Write down that strange alphanumeric code.
![Location of the code](https://i.imgur.com/802dnvf.png)
- Before uploading your Hogwarts.zip file to the #update channel:
  - Add that strange code you wrote down to your message. If you forgot, try telling us when you last downloaded the mod files.
  - If it’s not too much work, only include the files you’ve changed in Hogwarts.zip. If the only thing you’ve changed is Wands.json, upload a Hogwarts.zip with almost-empty folders so the path is still [CP] Hogwarts/Data/Wands.json.
  - ![Example of an empty Hogwarts.zip](https://i.imgur.com/IebdW58.gif)
  - The files on your computer might be outdated by now, so as soon as your update is added to this repository, download the latest files from GitHub!

# Using GitHub to contribute

If you do want to use GitHub, that's a huge help! The first thing you should do is ping a @GitHubAdmin in our Discord server saying you want access to the repository and including your GitHub username.

The second thing you want to do is set up your workspace. There are lots of ways to sync the files in your computer with GitHub. If you plan on using the git cli, you’re tech-savvy enough to not need a guide here. Other than that, there are basically three options: doing everything in github.com, downloading a program to help you sync files, or letting your code editor (IDE) do it for you, if it has that feature.

We have step-by-step guides on syncing files and contributing with each of the three options in the [Tools guide](https://github.com/Hogwarts-Expansion-for-SDV/HogwartsWizardingWorld/wiki/GitHub-Guide-%E2%80%90-Tools).

## Your Workflow
Explanations on how to sync files, commit, or push commits are in the [Tools guide](https://github.com/Hogwarts-Expansion-for-SDV/HogwartsWizardingWorld/wiki/GitHub-Guide-%E2%80%90-Tools).
1. Edit files to make changes
1. Test these changes and make adjustments if necessary
1. Sync your local files with this repository's
1. Test the mod once again
1. If you didn't get a single SMAPI error and your changes work as expected, you may commit your changes
1. Push your commits to the main branch
1. Sync your files again

## About Commits
* Commits must be atomic. That means one change = one commit.
  * No commit should have two changes ("Add cowbane to Honeydukes and create a new wand")
  * A single change shouldn’t have multiple commits ("Add Distiller to Data/BigCraftables" and "Add Distiller to Data/Machines" are the same change: Add Distiller).
  * A single commit can include edits in multiple files as long as one edit doesn't work without the other (You need to both create file.json and edit content.json to include it; doing only one or the other won't do anything)
* Commit messages/summaries should be informative and succinct.
  * Informative: "Add cowbane to Honeydukes" as opposed to "Update shops.json"
  * Succinct: "Add four new items to Honeydukes" as opposed to "Add cowbane, honey, sugar, and pumpkin juice to Honeydukes' stock". Summaries shouldn't have more than 50 characters.
* Commit descriptions are optional, but that's where the above list of items would go instead of the summary. If you add a description, start it with a blank line.
* (Optional) Summaries should be in imperative mood (present tense, active voice, and lead verb), with proper capitalization, without a sentence-ending period.