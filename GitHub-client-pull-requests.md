**Attention:** Work-in-progress! Not yet usable. This message will go away when use-safe.

***

Use these instructions if you have 'Writer' rights to the repository (see [[collaboration levels]]). If you have 'Editor' rights or greater, then [[GitHub client push commits]] is your huckleberry.

The assumption is you made some changes to your local clone directory (e.g. added one or more [migration files](https://github.com/content-strategy-forum/csf-glossary/wiki/Migrating-initial-drafts) and/or made some copy changes to them) and you're ready to have them merged with the master repository. You do this by making a **pull request** via your GitHub client and waiting for an administrator to acknowledge and merge your request.

Proceed as follows:

1. Open your GitHub client application.
1. **Important** — click the **Sync** button in the upper right of the window (in the dark region). (This syncs any changes made to the master repo by other collaborators to your local clone, which avoids potential conflicts.)
1. Click the **History** button a top to switch into master repo context. This will reveal what files other collaborators may have changed since your last look. (See note at bottom.)
1. If collaborator changes don't conflict with your own expected merge, click the **n Uncommitted Changes** button (next to the **History**) to switch into clone files context.
1. Check the box(es) next to the file(s) you want to have merged to the master repo. (Unchecked files will be ignored.)
1. Click the white **Pull Request** button in the far right of client tool bar. (A gray column will open in the right side of your client window.

Notes:

**Regarding step 3:** This step is productively beneficial because you want to be aware of what other collaborators have done since you last did anything yourself _before_ making any pull request. For example, if you notice that someone beat you to making a same or similar change to a file, you might want to revise your changes requesting a merge so you're not undoing what someone else did. Differences of opinion about how something should be is handled [[using issues]] following those communication protocols. Then when it's clear what to do and who will do it, the changes can be made in the repository.    

It may take a moment or two, but if the commit works, the checked file(s) will disappear from your uncommitted files list, meaning they have successfully synced upward (committed) to the master without any conflicts.

If you get a some kind of **conflict** problem (the client will make it perfectly clear), see [[Troubleshooting repository conflicts]].