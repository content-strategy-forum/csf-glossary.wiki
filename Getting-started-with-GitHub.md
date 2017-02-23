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

Before worrying about editing files and committing changes back to the master repo, let's get familiar with the GitHub client features you'll use most of the time.

## Client interface layout

The GitHub client interface is basically a repository file viewer with many built-in functions for managing repositories and syncing changes between the master and clone repos. 

### Toolbar

At the top of the client window is a toolbar with various buttons and icons. We don't need to cover all of them, but we will talk about these in following sections in context of their use:

* The toggle icon for the repositories list.
* The **No Uncommitted Changes** and **History** buttons for switching display context between clone and master repo files.
* The **Pull Request** button.

### Commits timeline (for lack of better name)

This near-black region under the toolbar is a commit timeline for the master repo. It provides you with some visual information about your commit activity. That by itself is not very interesting. 

Within this dark region are two buttons: a **Compare** button on the far left, and a **Sync** button on the far right. You can ignore the Compare button; it's not relevant to the glossary repo. But the **Sync** button is extremely important. 

The **Sync** button is used to sync all your collaborators committed changes in the master repo down to your cloned version. You should always click this button and sync down before ever trying to push/commit changes up to the master repo. Not syncing before pushing can lead to conflicts between the master and your clone. We talk about this more in the last section, _Troubleshooting conflicts_.

### Repositories list

The repositories list is the gray column in the left side of the window. It's a reflection of your local file tree, but it only shows repos you clone from GitHub. 

You can toggle the repositories list open and closed using the toggle icon mentioned earlier in the toolbar. If you only ever work with one repo — the glossary — you might as well close the repositories list, which gives more room for the 2 file panels.

### File panels

When you toggle the repositories list closed, the GitHub client window divides into two panels for viewing repo files. The left panel is a file list, and the right panel displays the contents of a given file you click in the file list. 

The panels work in relation to one another and have two contexts: clone files and master files. You switch between the two contexts using the **Uncommitted Changes** and **History** buttons in the middle of the toolbar. The **Uncommitted Changes** context is on files in your local clone repo. The **History** context is on files in the master repo.

#### Uncommitted changes context

This context is the most important, because it's where you'll need to be when committing changes back to the master repo. We'll talk more about this context and associated functions later.

Note the text on the **Uncommitted Changes** button is actually dynamic. When you first clone a repo, the button text will read as "No Uncommitted Changes". It will keep adjusting like that to reflect how many changed files are uncommitted in your local repo ("1 Uncommitted Change", "2 Uncommitted Changes", etc).

### History context

The **History** context is on the master repo files. In this context the file list shows the latest files updated in the master across all collaborators on the project. You don't do anything in this context other than monitor the global collaborative activity.

# Commit changes to master repo by _push_ or _pull request_  

Earlier we talked about access rights, where some collaborators can commit changes directly to the master repo, while others must do a pull request. Either situation requires having something ready to commit, so first let's walk through a contribution scenario that leads to something to commit.

At time of writing this doc, we are in the process of porting our draft files from Google Drive to the new glossary repository. Just adding a new file to the clone repo is a kind of uncommitted change. We don't have to write or edit anything yet to contribute. We can just start adding the initial draft files, even if blank, which can be expanded on later by any collaborator.

So, with your Markdown-compatible text editor ready, do this: 
 
1. Go to the [Glossary terms register](https://docs.google.com/spreadsheets/d/1jHT7VYY7YZ7aPAsXVt-tIOr1kwr_qkCOu02J0m1bT4k), pick a term from the list in the _Target terms_ tab, and follow the associated draft link. (This will open the old G-doc draft file.)
1. Copy the content of the G-doc file, if there is anything to copy, and paste it into a new file created with the Markdown editor. 
1. Save the file in `.md` format to your clone directory, naming it using the term the draft file is for. Use hyphens (not underscores) in place of any blank spaces (e.g., "pair-writing.md").

Now jump back to your Github client. The clone context button should read **1 Uncommitted Change**. The 1 is referring to the file you just added into your cloned glossary repo. It means your clone is working correctly. You now have a change ready to commit by either push or pull request.

## A push commit

Again, this is for collaborators with rights to commit file changes directory to the repo.

1. Click the **Sync** button in the top right of the client window to sync any new master changes to your local clone and avoid conflicts.
1. Click the **1 Uncommitted Change** button in the toolbar so your in context of your uncommitted files.
1. Make sure the check box next to the file in the files list is ticked.
1. In the **Summary** field at bottom of the file list panel, add a short note (e.g. "{term} file added"). Skip the Description field
1. Click the **Commit and Sync master** button.

It may take a moment or two, but if the commit works, the one uncommitted file in the file list will go away. You just did a successful push to a repo. Easy eh?

## A pull-request commit

files, which are now in context of the cloned repo and still uncommitted. There's no rush to _commit_ them. They'll sit there until you get around to it. You could turn your machine off and come back in a week and they'd still be there waiting, no problem. 

Note the check boxes next to the files in the uncommitted changes list. You can check and uncheck these as you want or need, so when you're ready to commit changes to the master repo, only the checked items will be pushed. If you're not ready to commit a given file, simply uncheck it and your GitHub client will ignore it when a push action is made.

Before I explain the push process using your client, let me emphasize something important...


Now, let's pretend you're ready to push a file to the master repo. (We still haven't cleaned up the definition copy with any needed Markdown fixes, but that doesn't matter. You can always do that later and re-push again. No penalty.) At the bottom of the uncommitted files list column, you'll see your headshot icon next to a **Summary** field. And under that is a **Description** box, followed by a **Commit and Sync master** button. 

Every time you commit changes to the master repo, you'll need to provide a couple of words in the **Summary** field. This is more to indicate _why_ you made a change than what it was you changed. Collaborators can easily see what was changed from the **History** view, but they won't know why. So your summary could provide that angle. But keep it brief. For example, "fixed broken link"; "momma said so", etc. Don't worry about it too much. The description is optional and 99.9% of the time you don't need it. Maybe coders do, but we don't. When you summary is tapped, and the files you want to commit are ticked, you hit the **Commit and Sync master** button and cross your fingers. ;)


Finally, this doesn't concern you, but most collaborators won't have the direct push capabilities you have. Anyone can still contribute, but they'll need to do a "pull request" (basically ask to have their changes merged) instead of being able to commit them directly. People who are keen to contribute on a regular or ongoing basis can be given rights like you have, but otherwise the pull-request process will be the routine.  This will, no doubt, be a barrier to entry for those who are scared of anything but MS Word, so we'll need to lower the barrier through education as much as possible. That's what the wiki will be for; writing simple docs to take the mystery out of things.

# Troubleshooting conflicts

The terms, _commit_ and _push_, are synonymous in GitHub world. They both mean the action of transferring local changes to the master repo branch in the GitHub cloud. By contrast, _sync_ means a transfer from the master repo back to your local machine. To do a sync, you would click the **Sync** button in the top-right corner of the GitHub client window (Not the "Pull request" button. That's something different and won't concern you on this project because you're Glossary Octocat Chieftans.)

Understanding the difference  between committing/pushing vs. syncing is critical, because you always want your local repo to be synced with master _BEFORE_ you try and push new changes back to to it. If you try and push changes without syncing first, there can be confusing and scary conflicts between your repo and master. 

Conflicts will happen if someone else committed changes to the master repo since you last synced your local clone, and you then try to  commit your own changes without syncing first. If this happens, and you'll know when it does because the GitHub client will make it clear, don't panic. You won't have broken anything at the master end. 

The first thing to try in cases of conflicts is undo whatever local changes you made to your files, to get back to the state where you can sync with the master repo. Fortunately, you don't have to remember what those changes were, only the files on which they happened. You make sure their check boxes are ticked, then use the **Discard Changes to Select Files...** option under **Repository** in the GitHub client menu. I've never tried that, but theoretically it will get you back to a state where you can click the **Sync** button again without conflict. Once synced, redo your changes again and then commit them.

Worst case scenario is you go to your computer's regular file manager and delete the entire cloned repo directory. Then, using a web browser, go back to the master repo site and re-clone the repo again as described earlier. This will setup the clone again with the current state of the master branch. A fresh start. That's kind of the brute force way of fixing it, and you'll lose whatever changes you originally wanted to push, but at least you'll be in operation again. 

Such conflicts are easily avoided by remembering to always sync your local repo BEFORE trying to commit new changes you've made. You just get in the habit of doing that like breathing air... You open the GitHub client and first thing  you do is hit the **Sync** button. This ensures any commits from other collaborators are 'shoved' (my word) down to your local clone. If you then make some local changes after syncing, click the **Sync** button _again_ just before you're ready to push your changes. The time interval between first syncing then pushing should be short. Then commit your own changes back without problem.

Don't be worried about that elaboration. Once you've done it a couple of times it's gravy. Just remember: sync first, then commit.