This is where you come in as a collaborating writer/editor, working on terms and definitions — business as usual. By this point you're familiar with the project objectives and protocols, have your local clone set up and synced, and now you're ready to make a contribution as a collaborator. 

Now let's put it all together by walking through some scenarios you will likely operate by. Making your first commit is like sailing over the equator for the first time... We give you a friendly hazing, pierce your ear, or something, and endearingly call you **Octocat**!

On this page:

* [Propose a new term](#propose-a-new-term)
* [Begin new draft](#begin-new-draft)
* [Commit your changes to master](#commit-your-changes-to-master)
* [Update term issue](#update-the-term)
* [Other collaboration scenarios](#other-collaboration-scenarios)
  * [Progressive contribution](#progressive-contribution)
  * [A challenge](#a-challenge)
* [Commit your changes to the master, again](#commit-your-changes-to-the-master-again)

# Propose a new term

As covered in [[Audience and scope]], there's no specific limit to the glossary, but neither are we aiming to create a dictionary of every conceivable content-related term. There will be a point where proposing new terms becomes very challenging, and especially if you're joining us after this project has a matured a bit. But we'll worry about that bridge when we get to it. In the meantime, it's quite possible a few terms can be proposed yet.
   
Let's say, by whatever source or reason, you find a new term that you think would be a good new entry for the glossary. You would then proceed as follows:

1. Ensure the term hasn't already been considered before by searching [Issues](https://github.com/content-strategy-forum/csf-glossary/issues).
    * If it has been considered, abandon the term or choose to challenge its status.
    * If it has _not_ been considered, continue...
1. Start a new issue, as described in [[Using issues and labels]]. (You then have to wait for collaborator comments to see if the hive mind agrees with the term — friendly debate is sometimes needed.)

Regarding step 1: If the term you want to propose has already been considered before, an issue should exist for it and the comment history will indicate what decision had been made to not include it. You can argue to have the term reconsidered and make a strong case, or you abandon the term.

If the term is favored, labels on the issue should be adjusted to reflect the new status. For example, if you opt to write the initial definition in part or in whole, add the **claimed for 1 week** label. Or if you opt to leave the definition to someone else, add the **definition needs finished** label.

We'll continue with the assumption you want to write the initial definition draft — in part or in whole — and get credit for it in the production glossary.

# Begin new draft

Assuming you decide to work on the initial draft copy for the term's definition (and you do not have to finish it all at once), do the following:

1. Open your text editor and start a new file. 
1. Copy the contents of the [[Definition template]] into your new file. (This saves you a lot of formatting effort and time.)
1. Name the file as `term-name.md`, where `term-name` is the term in question. The hyphen is used in place of blank space between words, if any.
1. Save the file in your clone repository alongside the other glossary definition files. (This stages the file in your clone. You can commit it now and return working on your local version, or just keep working on it and commit all changes when you're ready.)
1. Make any additional changes to the definition draft you have time and desire to make (use the [[style guidelines]]) and save the file again. (Repeat until you're ready to commit your new work back to the master repository.)

# Commit your changes to master

When ready to commit your new file and associated changes, open the GitHub client application and do the following:

1. Sync the master repository down to your clone. (To ensure you update your clone with group changes first.)
1. Switch client's context to your clone files by clicking the **2 Uncommited Changes** button in toolbar. (The button adjusts to the number of uncommitted changed files, in this case your new file and the glossary index you updated.)
1. Ensure the boxes by each file are checked. (Meaning they will be committed to master repo when you pus them up.)
1. At bottom of file list column, add a brief summary for the commit (e.g. "new term and draft file added"), and use the description only if needed to elaborate a detail).
1. Click the **Commit and Sync changes** button. (Give the sync a couple moments to run.)

# Update term issue

To see your contribution all the way through, you need to update the issue for the term. This basically means changing labels to more accurately reflect the definition's new status, and providing a comment to help make it clear what action is needed next.

For example, if you think you finished the initial definition, you would add the **editor review needed** label. Or if you didn't finish and don't have time to keep working on it, you would need to remove the **claimed for 1 week** label and add the **definition needs finished** label.

Adding a clarifying comment to the issue is always a good idea. You can always edit your comment at any time after submitting it.

If you want to bring the comment to a particular collaborators attention, you can at-mention them (i.e. @username) and they will be notified of your comment.

# Other collaboration scenarios

You don't always have to think of a new term in order to work on a definition. This wouldn't last long anyway, because, as mentioned in [[Audience and scope]], we're not trying to define every possible content-related term. Instead, you could opt to work on the draft of an existing definition based on it's active status, which is detailed in [[Using issues and labels]]. The nature of a given status would dictate how you proceed with any changes or not.

Following are just a couple of several possibilities. 

## Progressive contribution

A _progressive contribution_ is where you can proceed with making changes to a draft file without need or discussion or approval from other collaborators. This generally relates draft files not already labelled as **production ready**.

For example, if the issue for any definition is labeled as **definition needs finished**, you are free to start revising it without delay. But you must first replace that label with the **claimed for 1 week** label, and proceed to edit the file accordingly. This lets others know not to touch that file for a full 7 days from when you made the claim. At the end of the 7 days, you commit whatever changes you made, remove the **claimed for 1 week** label, and comment, if necessary. If you need more time, reclaim the definition by adding the label again, which resets the clock.

Keep in mind that managers and editors monitor all issues to keep them accurate and productive.   

## A challenge

Contrary to a progressive contribution, a challenge must be made when you want to improve a definition draft that is labeled as **production ready**. 

For example, maybe you read through a **production ready** definition and think it's too limited in breadth or depth, or it needs better examples, or a better figure. Whatever. If you want to act on fixing it, you would first need challenge the definition before you making any changes. 

Do this by opening the respective term issue and adding the labels, **definition challenged** and **discussion needed**. Leave the **production ready** label in place so it's clear what the challenge context is. Additionally, make a convincing argument about what needs revised and why.

You then have to wait for your fellow collaborators to respond. The more collaborators there are, the sooner conversation will happen and the more robust the decision will be.

# Commit your changes to the master, again

The hypothetical situation above danced over the process of committing (pushing) your file changes back to the master, but we do have a full doc on that if you'd like more detail. See [[GitHub client push commits]].