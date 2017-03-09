This is where we turn you into a GitHub Octocat!

We know from personal experience that the idea of using GitHub can be unappealing and scary if you've never touched code, or maybe even if you have. The platform has a funny name and requires unfamiliar vocabulary too. Pushing and pulling. Committing and syncing. Clones and repositories. Yipes! And if you had the impression from internet whisperings that you needed to be a terminal command-line jockey too... Well, that's just _alternative facts_! 

Neither is it true that GitHub is only for people who work with code. There are tens of thousands of writing projects on GitHub, from software documentation to government policies to people writing collaborative books. The versioning and issue-tracking features that GitHub provides (or any versioning system, for that matter) are ideal for collaborative writing/editing initiatives like our glossary. 

Sooner or later you'll run into a job-related project that requires using GitHub. You might even start one yourself once you learn how logical it is. So learn it now and be ahead of the game. We can't change the name or vocabulary, but we can unravel the mystery and help you see that GitHub is not as scary and hard as the unfamiliar terms might make it sound.

Bottom line, in order to participate in the glossary project beyond discussing it in the [discussion boards](https://discussion.csf.community/t/glossary), you'll need a GitHub account to do anything. 

In this document we're going to:

1. Overview the big picture of how GitHub works.
1. Unravel the (not so) mysterious vocabulary.
1. Orient you to the [Github client for Mac and Windows](https://desktop.github.com).
1. Create your first local repository — the glossary repo.
1. Explain how to make your first useful change in relation to the glossary project.
1. Show you how to commit your local changes back to the master repository depending on your access rights.

It will take you longer to read this document than it will to actually do the last 3 things in that list. But lecture before diploma.

# The mile-high look at GitHub ecology

If you understand the concept of twin directories synced between a cloud server and your local machine (e.g. Google Drive, Dropbox, and so on), then feel free to drop to the next section on vocabulary. But there are a couple of differences in GitHub's case regarding the syncing process, which are helpful to know...

The glossary repository is basically a directory in the cloud where we keep the individual draft definition files. A classic folder-file situation. GitHub provides some controlled methods for adding and changing the files inside the master directory depending on access rights to it. One way to access and work with content, if you have high enough rights, is directly on the files via the GitHub web interface. Another way is to make a copy of the directory on your local machine, syncing the two directories, so when a change is made at one directory it can be made equally at the other. Again, this is all fairly standard routine that allows a person to work on content when not connected to the internet. If you have ever used Google Drive and synced a copy of your files to your local hard drive to work when offline, it's the same idea.

One difference between Drive and GitHub, however, is that Drive syncs changes between the two directories automatically (and regularly) whenever you're connected to the internet. With GitHub, the syncing process isn't made until you're ready to make it happen — a manual process. This is rather nice for writers in collaborative situations because your copy revisions won't appear to anyone until you've made it lovely and are ready to share. As you can imagine, this is nice for developers too, who work on code, because if their code was automatically uploaded before they were ready, it would break the software it was intended for. 

Another difference between Drive and GitHub is that Drive's sync is a bidirectional sync between both directories (assuming it's a shared directory and people are working at both ends). With GitHub, the sync is one way, either to local or to cloud, depending how you initiate it. Because the cloud directory is the "master" repository for content, the first sync should always be from cloud to local. Again, you have to manually do this, it doesn't happen automatically. This ensures whatever version of files you have in local first reflect all the changes your collaborators might have made since you last visited the project. You would then push your local changes back up to the master directory. Your collaborators repeat the same process wherever they are -- sync down, edit locally, push up.

That's pretty much it. Not so foreign, right? Of course, there are more sophisticated concepts, and you can [read up on them until you choke](https://help.github.com), but they are irrelevant here and we don't burden ourselves or you with them.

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
