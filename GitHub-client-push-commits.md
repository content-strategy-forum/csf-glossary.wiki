To use these instructions you must have 'Editor' rights to the repository (see [[collaboration levels]]). If you're collaborating at the 'Writers' level and ready to commit some changes, see [[GitHub client pull requests]].

The assumption is you made some clone repository changes (e.g. added one or more [migration files](https://github.com/content-strategy-forum/csf-glossary/wiki/Migrating-initial-drafts)) and you're ready to **push** them to the master repository using your GitHub client.

Proceed as follows:

1. Open your GitHub client application.
1. **Important** — click the **Sync** button in the upper right of the window (it's in the dark region). (This syncs any changes made to the master repo by other collaborators to your local clone, which avoids conflicts when you push back.)
1. Click the **n Uncommitted Changes** button to switch into clone files context.
1. Check the box next to the file(s) you want to push/commit to the master repo. (Unchecked files will be ignored.)
1. In the **Summary** field at bottom of the file list, add a short note; e.g. "{term} draft file added". (If you're pushing more than one file, the summary needs to be generic enough to reflect that; e.g. "new draft file added".) 
1. Skip the Description field.
1. Click the **Commit and Sync master** button.

It may take a moment or two, but if the commit works, the checked file(s) will disappear from your uncommitted files list, meaning they have successfully synced upward (committed) to the master without any conflicts.

If you get a some kind of **conflict** problem (the client will make it perfectly clear), see [[Troubleshooting repository conflicts]].