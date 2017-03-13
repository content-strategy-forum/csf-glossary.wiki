To use these instructions you must have "outside collaborator" rights to the repository.

The assumption at this point is you made some clone repository changes (e.g. added one or more [migration files](https://github.com/content-strategy-forum/csf-glossary/wiki/Migrating-initial-drafts)) and you're ready to **push** them to the master repository using your GitHub client.

![Editors model of GitHub use](https://github.com/content-strategy-forum/csf-glossary/blob/master/_wikiuse/editors-model.png) 

Proceed as follows:

1. Open your GitHub client application.
1. **Important** — click the **Sync** button in the upper right of the window (it's in the dark region).
1. Click the **n Uncommitted Changes** button to switch into clone files context.
1. Check the box next to the file(s) you want to push/commit to the master repo. (Unchecked files will be ignored.)
1. In the **Summary** field at bottom of the file list, add a short note; e.g. "{term} draft file added". (If you're pushing more than one file, the summary needs to be generic enough to reflect that; e.g. "new draft file added".) 
1. Skip the Description field.
1. Click the **Commit and Sync master** button.

It may take a moment or two, but if the commit works, the checked file(s) will disappear from your uncommitted files list, meaning they have successfully synced upward (committed) to the master without any conflicts. If you get a some kind of **conflict** problem (the client will make it perfectly clear), see [[Troubleshooting repository conflicts]].

**Notes:**

In respect to step 2: This syncs the master repo down to your clone. This ensures any changes made to the master by other collaborators since you were away are updated to your clone first, as they should be. This avoids conflicts when you push your own changes back to the master.