The GitHub client is basically a repository file viewer with built-in functions for managing repositories and syncing changes between the master and clone repos. We're not going to cover every feature and function, only what's needed for you to work with the glossary as a contributor.

# Toolbar

At the top of the client window is a toolbar with various buttons and icons. The 3 we are mostly concerned with are:

* The toggle icon for the **Repositories list**.
* The **No Uncommitted Changes** and **History** buttons for switching display context between clone and master repo files.
* The **Pull Request** button.

We'll come back to these as we explain their use in context.

# Commits timeline

Under the toolbar is a near-black region containing **Compare** and **Sync** buttons and a kind of commit timeline (for lack of a better name) to visually monitor when commits happen to the master repo. The timeline thing is not very interesting, and you won't ever need to use the Compare feature. But the **Sync** button is _extremely important_!

Whenever we talk about syncing the master changes down to your local clone, the **Sync** button is what you click to do that. When clicked, it syncs any and all changes made by your collaborators since you last opened the client application. You should always click this button and sync down before ever trying to push/commit changes up to the master repo.

Yes, we'll keep repeating that message.

# Repositories list

The **Repositories list** is the gray column in the left side of the window. It's a reflection of your local file tree, but it only shows repos you clone from GitHub. 

You can toggle the column open and closed using the **Repositories list** toggle icon, mentioned earlier, in the toolbar. The icon button looks like a square with a vertical black bar on the left side. 

If you only ever work with one repo — the glossary — there's no need to have the **Repositories list** open. You might as well close it, which gives more room for the 2 file panels.

# File panels

When you toggle the repositories list closed, the client window divides into two panels for viewing repo files: the **File list** on the left and the **File display** on the right. The display shows the contents of a given file when clicked in the file list.

The panels have two contexts: your local clone files and the master repo files. You switch between the two contexts using the **Uncommitted Changes** and **History** buttons in the middle of the toolbar. The **Uncommitted Changes** context is on your clone and the **History** context is on the master repo.

## Clone files context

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

## Master files context

When you click the **History** button, your context switches to the master repo files. The file list shows what files were most recently changed, and who changed them, and you can see what the changes were in the file display. Aside from that, you don't do anything in this context, it's just a way to see what's going on at the master repo level since you visited last.