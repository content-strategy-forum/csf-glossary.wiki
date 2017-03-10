The GitHub client is basically a repository file viewer with some functions for moving files between repositories. We won't cover every feature and function, but we do cover what you need.

We assume you've installed the client application, bridged it with GitHub using your GitHub account credentials, and [cloned the master repository](https://github.com/content-strategy-forum/csf-glossary/wiki/Clone-the-master-repository). 

With that in mind, let's open the app.

**Note:** Images on this page were created with the client window as small as you can make it, but you can expand the client window full-screen in your own computer if you want to.

# Default view

This is what the client looks like when you first open it. 

![GitHub desktop client default view](https://github.com/content-strategy-forum/csf-glossary/blob/master/_wikiuse/client-history-1.png)

The obvious grid regions are:

* A gray button bar across the top. 
* A repositories list column on the left with the "csf-glossary" selected (which is presumably the only repo in your list so far). 
* A near-black box with a 'commits' timeline in it under the button bar. 
* And two file viewing columns under the timeline box:
  * the left column is a files list
  * the right column is a file viewer that displays the file contents of whatever file is selected in the left list.

# Button bar

![GitHub desktop client default view](https://github.com/content-strategy-forum/csf-glossary/blob/master/_wikiuse/button-bar.png)

There are 4 buttons in the button bar that are noteworthy (noted above in hot pink), the first three particularly so:

* At left is the toggle icon for the repositories list column.
* At center are the 2 buttons for switching the file-viewing context between clone and master repositories:
  * **Uncommitted Changes** = clone repository files.
  * **History** = master repository files (this is the default context, as shown here).
* At right is a **Pull Request** button.

The first 3 buttons we'll come back to shortly. 

The last button, **Pull Request**, we don't describe using. The only reason we point the button out is to emphasize the fact that it's not necessary, in case you think we overlooked it. Glossary editors will never use that button because they will [push their changes](https://github.com/content-strategy-forum/csf-glossary/wiki/GitHub-client-push-commits), which is a different process. And for glossary writers, who do need to [make pull requests](https://github.com/content-strategy-forum/csf-glossary/wiki/Web-UI-pull-requests), we describe the process using the GitHub web UI, not the desktop client.      

## Repositories list

The repositories list in the left side of the client window (as shown in the default screenshot at top) reflects the parent-child directories in your local file system where you [cloned the master repository](https://github.com/content-strategy-forum/csf-glossary/wiki/Clone-the-master-repository). 

What looks like a "GitHub" header is actually the parent _GitHub_ folder you created in the early steps of cloning the master repo, and _csf-glossary_ is the cloned directory under the _GitHub_ folder. If you clone more repositories into the _GitHub_ folder in the future, they would appear in the list (as depicted in the default image at top). You could then switch between repository contexts by clicking on the desired clone repository in the list.

However, there's no need to keep the repositories list open while working in a given repository, and especially if you only have one cloned repository at all. By clicking the repositories list toggle icon in the button bar, you can hide the column list.

![GitHub desktop client default view](https://github.com/content-strategy-forum/csf-glossary/blob/master/_wikiuse/client-history-2.png)

Now the client is focused on being a file changes viewer for the two repo contexts.

## Commits timeline

Under the toolbar is a near-black region containing **Compare** and **Sync** buttons and a kind of commit timeline (for lack of a better name) to visually monitor when commits happen to the master repo. The timeline thing is not very interesting, and you won't ever need to use the Compare feature. But the **Sync** button is _extremely important_!

Whenever we talk about syncing the master changes down to your local clone, the **Sync** button is what you click to do that. When clicked, it syncs any and all changes made by your collaborators since you last opened the client application. You should always click this button and sync down before ever trying to push/commit changes up to the master repo.

Yes, we'll keep repeating that message.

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

***

Now jump back to your Github client. The text on the clone files context button should now read **1 Uncommitted Change**. The 1 is referring to the file you just added into your cloned glossary repo. It means your clone is working correctly. You now have a change ready to commit by either push or pull request.

Switch into clone files content, if not already there, by clicking the **1 Uncommitted Change** button in the toolbar. The `.md` file you added will appear in the file list (the only file listed) and be active by default, you'll see the contents of the file in the file display. 

The display shows your file content highlighted in green only at this point, because you've added a new file, so the entire file is a "new" change. If this had been a file previously committed to the repo and you edited it afterward, unchanged regions would be in white, changed-from regions would be in red (i.e. the stuff you edited), and change-to regions would be in green (i.e. the stuff you changed the red regions to).

At this point you could add another file or more using the steps above. Each file would appear in the file list, and the context button would adjust to reflect the uncommitted file count. You could then uncheck the boxes by these files as you wish so that only checked files will be committed to the master repo.

Now we divide by access rights. Contributing writers should move to the following section for pull requests, and editors should move to the section after about push commits.