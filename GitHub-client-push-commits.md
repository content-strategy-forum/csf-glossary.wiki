To use these instructions you must have _Outside Collaborator_ rights to the repository, as explained in [[Project collaboration]]).

The assumption at this point is you have:

* the GitHub client installed, 
* a clone of the master repository created on your local machine, and 
* changes made to one or more files in the clone directory, which are ready to be _pushed_ back to the master.

Thus your conceptual setup is represented by the following diagram.

![Editors model of GitHub use](https://github.com/content-strategy-forum/csf-glossary/blob/master/_wikiuse/push-rights-diagram.png) 

Now proceed as follows to push your changes:

1. Open your GitHub client application.
1. (Important!) Click the **Sync** button in the upper right of the window (it's in the dark region).
1. Click the **History** button to switch into master repo context. This will reveal what files other collaborators may have changed since you last looked, which in turn might influence your decision to push your own changes. (See note below.)
1. If collaborator changes don't conflict with your own expected merge, click the **Uncommitted Changes** button (left of **History** button) to switch into clone files context.
1. Check the box next to the file(s) you want to push/commit to the master repo. (Unchecked files will be ignored.)
1. In the **Summary** field at bottom of the file list, add a short note. 
1. (Skip the description field unless you need more elaboration about the change(s) you made, then go ahead and use it.)
1. Click the **Commit and Sync changes** button.

**Notes:**

Regarding step 2: This syncs the master repo down to your clone. This ensures any changes made to the master by other collaborators since you were away are updated to your clone first, as they should be. This avoids conflicts when you push your own changes back to the master.

Regarding step 3: Generally there's no stepping on toes here if everyone is [[using issues]] and following collaboration protocols. If you don't see any changes in relation to files you were working on, continue to commit your changes. Otherwise, you can check with the terms associated issue history for any additional communication that may help you decide what to do if you and another person are stepping on each other.

Regarding step 4: Your changed files will appear in the files list.

Regarding steps 5 and 6: You can break up your commit into multiple commit instances if it means adding more appropriate summaries to a given instance. For example, if you had 3 files to commit, and one was changed with a new figure, one with a new footnote reference, and the third with a modified paragraph in the definition, you wouldn't want to commit all 3 files at once with a long summary describing each change because the files were not changed equally. So you might check one file box at a time, give is a short summary reflecting the actual change, and make that commit. Repeating with each file accordingly.

It may take a moment or two when you click the **Commit and Sync changes** button, but if the commit works, the checked file(s) will disappear from uncommitted files list, meaning the files have successfully synced upward (committed) to the master without any conflicts. 

If you get a some kind of **conflict** problem (the client will make it perfectly clear), see [[Troubleshooting repository conflicts]].