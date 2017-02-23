This is where we turn you into a GitHub Octocat!

We know from personal experience that the idea of using GitHub is unappealing and scary if you've never touched code, or maybe even if you have. It's got a funny name and requires unfamiliar vocabulary too. Pushing and pulling. Committing and syncing. Clones and repositories. Yipes! And if you had the impression from internet whisperings that you needed to be a terminal command-line jockey to work with a repository... Well, its not true. 

And neither is it true that GitHub is only for people who work with code. There are hundreds of thousands of writing projects on GitHub, from software documentation to government policies to people writing collaborative books. The versioning and issue-tracking features that GitHub provides (or any versioning system) are ideal for collaborative writing/editing initiatives like our glossary. Sooner or later you'll run into a job-related project that requires using GitHub. You might even start one yourself once you learn how logical it is. So learn it now and be ahead of the game. We can't change the name or vocabulary, but we can unravel the mystery and help you see that GitHub is not as scary and hard as the unfortunate terms would make it sound.

Bottom line, in order to participate in the glossary project beyond discussing it in the [glossary area of the discussion boards](https://discussion.csf.community/t/glossary), you'll need a GitHub account to at least comment in [Issues](Using Issues for collaboration) via GitHub's web interface. But if you want to contribute as an author/editor on glossary articles, you'll need to interact with the repository files, and that requires the GitHub account too, as well as using the GitHub desktop client application. (N.B. you can use your GitHub account to sign up in the [CSF Discussion boards](https://discussion.csf.community) — 2 great systems with 1 account.) 

In this document we're going to:

1. Overview the big picture of how GitHub works.
1. Unravel the (not so) mysterious vocabulary.
1. Orient you to the [Github client for Mac and Windows](https://desktop.github.com).
1. Create your first local repository — the glossary repo.
1. Explain how to make your first useful change in relation to the glossary project.
1. Show you how to commit your local changes back to the master repository depending on your access rights.

It will take you longer to read this document than it will to actually do the last 3 things in that list. But lecture before diploma.

One last heads up before we dive in. 

# Markdown

In addition to using the GitHub client for working with the glossary repo, you'll need a text editor that supports the Markdown file format, `.md`. Mac users will have this covered, no doubt. Linux users too. Windows users may have to look into this. (Hey, any break from MS Word is a good thing.)

You won't have to use a lot of Markdown, but you do need to be able to work with Markdown files, and a little Markdown formatting — very little — is expected in your definition copy. But that's as close as you'll ever get to code. See the [[Style guidelines for definition drafts]] for more idea of how much Markdown we're talking about (not much).

# The mile-high look at GitHub ecology

If you understand the concept of twin directories synced between a cloud server and your local machine (e.g. Google Drive, Dropbox, and so on), then feel free to drop to the next section on vocabulary. But there are a couple of differences in GitHub's case regarding the syncing process, which are helpful to know...

The glossary repository is basically a directory in the cloud where we keep the individual draft definition files. A classic folder-file situation. GitHub provides some controlled methods for adding and changing the files inside the master directory depending on access rights to it. One way to access and work with content, if you have high enough rights, is directly on the files via the GitHub web interface. Another way is to make a copy of the directory on your local machine, syncing the two directories, so when a change is made at one directory it can be made equally at the other. Again, this is all fairly standard routine that allows a person to work on content when not connected to the internet. If you have ever used Google Drive and synced a copy of your files to your local hard drive to work when offline, it's the same idea.

One difference between Drive and GitHub, however, is that Drive syncs changes between the two directories automatically (and regularly) whenever you're connected to the internet. With GitHub, the syncing process isn't made until you're ready to make it happen — a manual process. This is rather nice for writers in collaborative situations because your copy revisions won't appear to anyone until you've made it lovely and are ready to share. As you can imagine, this is nice for developers too, who work on code, because if their code was automatically uploaded before they were ready, it would break the software it was intended for. 

Another difference between Drive and GitHub is that Drive's sync is a bidirectional sync between both directories (assuming it's a shared directory and people are working at both ends). With GitHub, the sync is one way, either to local or to cloud, depending how you initiate it. Because the cloud directory is the "master" repository for content, the first sync should always be from cloud to local. Again, you have to manually do this, it doesn't happen automatically. This ensures whatever version of files you have in local first reflect all the changes your collaborators might have made since you last visited the project. You would then push your local changes back up to the master directory. Your collaborators repeat the same process wherever they are -- sync down, edit locally, push up.

That's pretty much it. Not so foreign, right? Of course, there are more sophisticated concepts about versioning control systems, but they are irrelevant here and we don't burden ourselves or you with them.

# Making sense of the vocabulary 

Now that you have the big picture understanding, let's match that weird GitHub vocabulary with the concepts you already know:

* **repository** (a.k.a "repo") = cloud directory = the 'master'
* **clone** = (noun) a copy of the master repo on your local machine; the 2 repos are synced at time the clone is created; the process of creating the clone is also known as 'cloning', or it can be used as a verb, "clone the master repo"
* **sync** = a manual action on your part to update your clone with any changes at the master's end (i.e. a sync downward)
* **push** = commit = a manual action on your part to transfer changes you made in your clone repo back to the master (effectively a sync upward, but you must _always_ sync down _before_ you commit up)

The next two GitHub terms make more sense if we distinguish another level of access rights to a master repository. When we talk about pushing and committing changes, the assumption is you have direct push rights to the master. But this isn't always the case. More commonly, you are a contributor to a project (like this glossary) and can clone the master to  your local machine, but you can't directly push your changes back to the master repo. Instead you must make a _request_ to the repository owners to consider adding your changes, which they generally do if your changes were made with good intention and according to project protocols. So, the additional terms are:

* **pull request** = a request you initiate to owners of the master repo to merge your local changes into the master files
* **merge** = what happens when your pull request is granted

The term 'merge' is a little nuanced, in fact. It can mean other scenarios of data merging, such as between branches of the master repository, but that's out of scope for this project. The glossary represents one of the simplest kinds of GitHub projects you can work on. There's no code (outside of a little Markdown syntax), and there are no complex branches, milestones, and other advanced scenarios to worry about.

Now let's _do_ something!

# Cloning the glossary repository

It will be easier to explain the GitHub client interface and features (next section) if you first use the client to clone the glossary repo. It takes 5 minutes or less. Here's what you do:

1. [Create a GitHub account](https://github.com), if you don't already have one.
1. [Download the Github client for Mac and Windows](https://desktop.github.com).
1. Create a new folder called 'GitHub' in your local drive. You can put the folder wherever you want, but in your system's user directory is often a good place, but whatever your prefer. (The folder will be a container for the glossary clone. You can use it for other repos too when you become a Master Octocat Chief.)   
1. Open the GitHub client you installed in step 2 and connect with your GitHub user account from step 1. The client will guide you through it. 
1. Jump to a web browser and go to the [glossary repo main page](https://github.com/content-strategy-forum/csf-glossary). Look for the green **Clone or download** button on the right side. Click it! 
1. A pop-up will appear with two button options at bottom. Click the one that reads, **Open in Desktop**. If you get some notice about opening a "null" page, just click 'yes' or 'okay' or whatever is needed to proceed with the action. 
1. Your GitHub client will jump to front and show you a file manager window for saving your repo clone. Navigate to the 'GitHub' folder you created in step 3. (If you skipped step 3, like a naughty, you can use the file manager window to create the folder now. Just make sure you get in context of the 'GitHub' folder.)
1. Click the **Clone** button.

After a few seconds or less, the cloned repo will add to your GitHub client. You'll see the repo name — csf-glossary — appear in the left column, which is called the **Repositories list**. 

Congrats! You just cloned the glossary repo to your local machine. Easy eh? At this very moment, your local repo is exactly the same as the master, and there's a kind of symbolic connection between the two that is made possible by the GitHub client you installed and used. 

As explained earlier, your clone doesn't automatically sync with the master whenever changes are made -- whether at the master end or your local end. You'll have to manually do the syncing when you're ready to do it. In the meantime you don't have to worry about it. You could even make some local changes and go on vacation without committing them. 

But, when you're ready to commit your changes, you _must_ sync the master repo to your local repo first, because other collaborators were probably busy while you were sipping piña coladas. If you don't do that sync down before pushing up, you could run into versioning 'conflicts'. Don't be scared by that. We all sometimes forget the sync downward and get a conflict. We'll cover handling conflicts in the last section.

Next let's look around the GitHub client interface so you know where and how to sync and push things when the time comes. 

# GitHub desktop client display and features

The GitHub client is basically a repository file viewer with built-in functions for managing repositories and syncing changes between the master and clone repos. We're not going to cover every feature and function, only what's needed for you to work with the glossary as a contributor.

## Toolbar

At the top of the client window is a toolbar with various buttons and icons. The 3 we are concerned with here are:

* The toggle icon for the **Repositories list**.
* The **No Uncommitted Changes** and **History** buttons for switching display context between clone and master repo files.
* The **Pull Request** button.

We'll come back to these as we explain how to use them.

## Commits timeline

Under the toolbar is a near-black region containing **Compare** and **Sync** buttons and a kind of commit timeline (for lack of a better name) to visually monitor when commits happen to the master repo. The timeline thing is not very interesting, and you won't ever need to use the Compare feature. But the **Sync** button is _extremely important_!

Whenever we talk about syncing the master changes down to your local clone, the **Sync** button is what you click to do that. When clicked, it syncs any and all changes made by your collaborators since you last opened the client application. You should always click this button and sync down before ever trying to push/commit changes up to the master repo.

Yes, we'll keep repeating that message.

## Repositories list

The **Repositories list** is the gray column in the left side of the window. It's a reflection of your local file tree, but it only shows repos you clone from GitHub. 

You can toggle the column open and closed using the **Repositories list** toggle icon, mentioned earlier, in the toolbar. The icon button looks like a square with a vertical black bar on the left side. 

If you only ever work with one repo — the glossary — there's no need to have the **Repositories list** open. You might as well close it, which gives more room for the 2 file panels.

## File panels

When you toggle the repositories list closed, the client window divides into two panels for viewing repo files: the **File list** on the left and the **File display** on the right. The display shows the contents of a given file when clicked in the file list.

The panels have two contexts: your local clone files and the master repo files. You switch between the two contexts using the **Uncommitted Changes** and **History** buttons in the middle of the toolbar. The **Uncommitted Changes** context is on your clone and the **History** context is on the master repo.

### Clone files context

Note the text on the **Uncommitted Changes** button is actually dynamic. When you first clone a repo, the button text will read as "No Uncommitted Changes". It will keep adjusting like that to reflect how many changed files are uncommitted in your local repo ("1 Uncommitted Change", "2 Uncommitted Changes", etc).

In this context, only the files you changed (added, deleted, edited, renamed...) appear in the file list, meaning they are not in sync with the master. They are the _uncommitted_ changed files. If you click on one in the file list, you can see where changes were made to the content in the files display.

Next to each listed file is a check box, and all uncommitted/changed files are checked by default. A file must be checked when you're ready to commit your changes back to the master repo. You can uncheck boxes for any changed files that you're not ready to commit, and they will be ignored when you commit the others.

Finally, at bottom of the file list, in this context, are the controls you would use to commit your changed files **_if_** you had the necessary rights to commit directly to the master repository. 

The commit controls include:

* **Summary** text field (required)
* **Description** textarea field (optional)
* **Commit and Sync master** button

If you had direct commit rights (e.g. glossary editors) you would add a brief **Summary** indicating what you changed and/or why — a few words max. You could skip the **Description** field unless your summary note is getting too long. If that's the case, use the summary to indicate what you changed and the description to explain why. But don't worry about being too specific. The summary and description are not the primary means by which we communicate about our collaboration. For that we use [Issues](Using Issues for collaboration) in GitHub's web interface.

If you don't have the right to commit changes this way (glossary writers), it won't work if you try. In that case you must do a pull request, which is explained shortly.

### Master files context

When you click the **History** button, your context switches to the master repo files. The file list shows what files were most recently changed, and who changed them, and you can see what the changes were in the file display. Aside from that, you don't do anything in this context, it's just a way to see what's going on at the master repo level since you visited last.

Now let's put all this client interface knowledge to use.

# Commit changes to master repo by _push_ or _pull request_  

Earlier we talked about access rights. Some collaborators can commit changes directly to the master repo (glossary editors), while others must do a pull request (definition writers). Either situation requires having something ready to commit, as you should understand by now. 

But let's walk through the motions and do a real commit as it would be useful for the glossary. At time of writing this doc, we are in the process of porting our draft files from Google Drive to the new GitHub repository. Just adding a new file to the clone repo is a kind of uncommitted change. We don't have to write or edit anything yet to contribute. We can just start adding the initial draft files, even if blank, which can be expanded on later by any collaborator.

## Make a change to your clone files

This will be the same process regardless of rights — both writers and editors will do this. You must make some kind of change before you have anything to commit to the master repo. So, with your Markdown-compatible text editor ready, try this: 
 
1. Go to the [Glossary terms register](https://docs.google.com/spreadsheets/d/1jHT7VYY7YZ7aPAsXVt-tIOr1kwr_qkCOu02J0m1bT4k), pick a term from the list in the _Target terms_ tab, and follow the associated draft link. (This will open the old G-doc draft file in Google Drive.)
1. Copy the content of the G-doc file, if there is anything to copy, and paste it into a new file created with the Markdown editor. 
1. Save the file in `.md` format to your clone directory. Name it using the term the draft file is for, and use hyphens (not underscores) in place of any blank spaces (e.g., "pair-writing.md").

Now jump back to your Github client. The text on the clone files context button should now read **1 Uncommitted Change**. The 1 is referring to the file you just added into your cloned glossary repo. It means your clone is working correctly. You now have a change ready to commit by either push or pull request.

Switch into clone files content, if not already there, by clicking the **1 Uncommitted Change** button in the toolbar. The `.md` file you added will appear in the file list (the only file listed) and be active by default, you'll see the contents of the file in the file display. 

The display shows your file content highlighted in green only at this point, because you've added a new file, so the entire file is a "new" change. If this had been a file previously committed to the repo and you edited it afterward, unchanged regions would be in white, changed-from regions would be in red (i.e. the stuff you edited), and change-to regions would be in green (i.e. the stuff you changed the red regions to).

At this point you could add another file or more using the steps above. Each file would appear in the file list, and the context button would adjust to reflect the uncommitted file count. You could then uncheck the boxes by these files as you wish so that only checked files will be committed to the master repo.

Now we divide by access rights. Contributing writers should move to the following section for pull requests, and editors should move to the section after about push commits.

## Doing a pull request

(forthcoming)

## Doing a push commit

For collaborators with rights to commit changes directory to the master repo, and have changes ready to commit, do the following:

1. Click the **Sync** button in the top right of the client window to sync any new master changes to your local clone. (This avoids conflicts between clone and master.)
1. Switch files view to clone context (uncommitted changes context).
1. Check the box next to the file(s) to be committed.
1. In the **Summary** field at bottom of the file list, add a short note (e.g. "{term} draft file added"). Skip the Description field.
1. Click the **Commit and Sync master** button.

It may take a moment or two, but if the commit works, the uncommitted file(s) will disappear from your files list, meaning they have successfully synced upward (committed) to the master. You just did a successful push to a repo!

# Troubleshooting conflicts

As we've been intentionally redundant about through this document, you must sync the master to your clone each time before committing changes back to master. This ensures your clone has latest master changes from your collaborators, who did their work and committed before you did since last visit. If you don't, sync first, you'll likely experience a 'conflict' when you try to commit changes. If this happens, and you'll know when it does because the GitHub client will make it clear, don't panic. You won't have broken anything at the master end. 

The first thing to try in case of a conflict is undo the changes you made locally so you can sync with the master repo again. Fortunately, you don't have to remember what those changes were, only the files on which they happened. Make sure their check boxes are ticked, then use the **Discard Changes to Select Files...** option under **Repository** in the GitHub client menu. Each time you undo a change, try to sync the master to see if it works. When it does, you're back in business. You will have lost whatever changes you made and need to redo them, but that's the penalty for not having synced first like your were supposed to. ;)

If you struggle to get back to a synced state with the method above, you can delete your local clone directory entirely using your machines file manager, then re-clone the repo again as described originally. This will setup the clone again with the current state of the master branch. A fresh start. That's kind of the brute force way of fixing it, and, again, you'll lose whatever changes you originally wanted to push, but at least you'll be in operation again. 

One last time... Such conflicts are easily avoided by remembering to always sync your local repo BEFORE trying to commit new changes you've made. You just get in the habit of doing that like breathing air: open the GitHub client and first thing  you do is hit the **Sync** button. This ensures any commits from other collaborators are synced down to your local clone. If you then make some local changes after syncing, click the **Sync** button _again_ just before you're ready to commit your changes. The time interval between first syncing then pushing should be short.

Welcome to the club, Octocat!