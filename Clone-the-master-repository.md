It helps to have a repository cloned before talking about the UI features of the GitHub Desktop Client, so let's get right to cloning the glossary, which should take you less than 5 minutes:

1. On your computer, create a new folder called 'GitHub'. You can put the folder wherever you want, but in your system's user directory is often a good place. (This folder will be the parent folder into which the the glossary directory will be cloned. You can use it for other repos too when you become a Master Octocat Chief.) 
1. Jump to a web browser and go to the [glossary repo main page](https://github.com/content-strategy-forum/csf-glossary). Look for the green **Clone or download** button on the right side. Click it! 
1. A pop-up will appear with two button options at bottom. Click the one that reads, **Open in Desktop**. If you get some notice about opening a "null" page, just click 'yes' or 'okay' or whatever is needed to proceed with the action. 
1. Your GitHub client will jump to front and show you a file manager window for saving your repo clone. Navigate to the 'GitHub' folder you created in step 3. (If you skipped step 3, like a naughty, you can use the file manager window to create the folder now. Just make sure you get in context of the 'GitHub' folder.)
1. Click the **Clone** button.

After a few seconds or less, the cloned repo will add to your GitHub client. You'll see the repo name — csf-glossary — appear in the left column, which is called the **Repositories list**. 

Congrats! You just cloned the glossary repo to your local machine. Easy eh? At this very moment, your local repo is exactly the same as the master, and there's a kind of symbolic connection between the two that is made possible by the GitHub client you installed and used. 

As explained earlier, your clone doesn't automatically sync with the master whenever changes are made -- whether at the master end or your local end. You'll have to manually do the syncing when you're ready to do it. In the meantime you don't have to worry about it. You could even make some local changes and go on vacation without committing them. 

But, when you're ready to commit your changes, you _must_ sync the master repo to your local repo first, because other collaborators were probably busy while you were sipping piña coladas. If you don't do that sync down before pushing up, you could run into versioning 'conflicts'. Don't be scared by that. We all sometimes forget the sync downward and get a conflict. We'll cover handling conflicts in the last section.