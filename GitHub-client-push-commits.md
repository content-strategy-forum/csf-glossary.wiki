To use these instructions you must have _Outside Collaborator_ rights to the repository (as explained in [[Project collaboration]]) and [[Clone the master repository]] on your local machine. The assumption is you now have file changes ready to commit (push) back to the master repository. 

Proceed as follows to push your changes:

1. Open your GitHub client application.
1. **Important!** Click the **Sync** button in the right of the commit timeline bar (the dark region). Wait a few seconds as the sync process finishes. (If you now click the **History** button, switching to master repo context, you'll see what files other collaborators may have changed since you last looked. See note below in relation to this.) 
1. If collaborator changes don't conflict with your own expected merge, click the **Uncommitted Changes** button (left of **History** button) to switch into clone files context.
1. Check the box next to the file(s) you want to push/commit to the master repo. (Unchecked files will be ignored.)
1. In the **Summary** field at bottom of the file list, add a short note. 
1. (Skip the description field unless you need more elaboration about the change(s) you made, then go ahead and use it.)
1. Click the **Commit and Sync changes** button.

**Notes:**

**Regarding step 2:** This syncs the master repo down to your clone. This ensures any changes made to the master by other collaborators since you were away are updated to your clone first, as they should be. This avoids syncing conflicts when you push your own changes back to the master.

With regard to monitor collaborator contributions.. We work in relation to the collaboration protocols described in [[using issues]] and [[using issue labels]], so no collaborator should be working on the same drafts simultaneously. If you don't see any changes in relation to files you were working on, continue to commit your changes. Otherwise, check the discussion history and status labels in the issue for the term you're working on to see if there's confusion with a collaborator and clear that up before making any more file changes. The important thing here is we don't overwrite the progress others have made, rather we build on it and communicate that progress using issues.  

**Regarding step 3:** Your changed files will appear in the files list.

**Regarding steps 5–7:** You can break up your commit into multiple commit instances if it means adding more appropriate summaries to a given instance. For example, if you had 3 files to commit, and one was changed with a new figure, one with a new footnote reference, and the third with a modified paragraph in the definition, you wouldn't want to commit all 3 files at once with a long summary describing each change because the files were not changed equally. So you might check one file box at a time, give is a short summary reflecting the actual change, and make that commit. Repeating with each file accordingly.

It may take a moment or two when you click the **Commit and Sync changes** button, but if the commit works, the checked file(s) will disappear from uncommitted files list, meaning the files have successfully synced upward (committed) to the master without any conflicts. 

If you get a some kind of **conflict** problem (the client will make it perfectly clear), see [[Troubleshooting repository conflicts]].