New to using GitHub? Good! One of several reasons we use GitHub for this project is to give you a chance to learn the ropes and wear the robes. 

Presumably you've read the project overview information, like [[audience and scope]], [[project phases]], and [[project collaboration]]. Now we're going to get you fast-tracked to _doing_ something.

First, get onboard and setup:

1. Create [free GitHub account](https://github.com/join), create it now. You can't do anything without one.
2. [[Request to contribute]]
3. [[Install the GitHub desktop client]]
4. [[Clone the master repository]]
5. [[Tour the GitHub desktop client]]
6. Global collaboration and workflow

Next, understand collaboration protocols:

1. [[Communication channels]]
2. Issues
3. [[Project collaboration]] change to [[Roles and responsibilities]]

Understand what the [[project collaboration]] roles and hierarchy are. Not all collaborators are equal even though we all have the same access rights to the master repository. When you're making a contribution, it must be done with a particular hat on (writer, editor, manager...), within the scope of recognized responsibilities that role has. 

Again, everything you do in a given role will likely have a communication protocol to follow [[using issues]]. What's important is that we're respectful of each other and the project workflow, so that decisions are harmonious and progress is made.

## Tools

Use the tools we recommend for the purposes intended. 

### GitHub client application (vs. web UI and the command-line)

If you're new to GitHub, we suggest using the GitHub desktop client, as we provide other documentation for. Avoid using the GitHub web interface, which, though convenient for making minor edits, can lead to confusion about keeping your clone repository synced correctly (thus you could run into sync conflicts unnecessarily).

Experienced GitHub users who prefer `git` and the command-line may certainly work that way. Just make sure you understand the other collaboration protocols. 

### Text editor

You should also have a text editor that supports Markdown. You'll use the text editor to add, remove, or edit file names and/or content. Any plain text editor will work for adding simple Markdown syntax, though your operating system's default application is poor choice (and do not think you will use MS Word).

We recommend a text editor that actually supports Markdown too. These generally provide visual feedback (called "live preview") in the editor as you write and edit to show you've applied markup syntax correctly, which is very useful. 

**Windows users** who don't already code may need to install something new. A little research suggests [MarkdownPad](http://markdownpad.com/) is a good one to try. The free version should be sufficient, but if you find you like it, then going pro is usually worth it.

**Mac users** will likely have their preferred text editor at hand, for which there are many good ones. (If you're like this author, you'll have several at hand.)

You won't need to use a lot of Markdown, as made clear in the [[Glossary Markdown cheatsheet]]. But considering how widely used and supported Markdown is in the digital communication arts, our project is a good opportunity to acquire yet another skill.

# 7) Contribute to the glossary

This is where you come in as a collaborating writer/editor of glossary definitions, working in relation to the appropriate [[project phases]] and collaboration protocols — business as usual over time. Let's put it all together with a hypothetical (but feasible) scenario.

## Propose a new term

Let's say, by whatever source or reason, you find a new term that you think would be a good new entry for the glossary. You would then proceed as follows:

1. Check the working glossary index to see if there's an entry for it yet. This doesn't mean the word hasn't been considered before, so you then... 
1. Search [Issues](https://github.com/content-strategy-forum/csf-glossary/issues) to see if the term had been proposed but dis-approved for inclusion. (If so, you can decide to argue it reconsidered again with a strong case, or you abandon the term.) If the term is indeed new to the glossary by evidence of no issue...
1. Start a new issue, as described in [[using issues]]. (You then have to wait for collaborator comments to see if the hive mind agrees with the term — friendly debate is sometimes needed.)

If the term is favored, labels on the issue should be adjusted to reflect the new status. For example, if you opt to write the initial definition in part or in whole, add the **claimed for 1 week** label. Or if you opt to leave the definition to someone else, add the **definition needs finished** label.

We'll continue with the assumption you want to write the initial definition draft — in part or in whole — and get credit for it in the production glossary.

## Begin new draft

Assuming you decide to work on the initial draft copy for the term's definition (and you do not have to finish it all at once), do the following:

1. Open your text editor and start a new file. 
1. Copy the contents of the [[production glossary template]] into your new file. (This saves you a lot of formatting effort and time.)
1. Name the file as `term-name.md`, where `term-name` is the term in question. The hyphen is used in place of blank space between words, if any.
1. Save the file in your clone repository alongside the other glossary definition files. (This stages the file in your clone. You can commit it now and return working on your local version, or just keep working on it and commit all changes when you're ready.)
1. Make any additional changes to the definition draft you have time and desire to make (use the [[style guidelines]]) and save the file again. (Repeat until you're ready to commit your new work back to the master repository.)

## Commit your changes to master

When ready to commit your new file and associated changes, open the GitHub client application and do the following:

1. Sync the master repository down to your clone. (To ensure you update your clone with group changes first.)
1. Switch client's context to your clone files by clicking the **2 Uncommited Changes** button in toolbar. (The button adjusts to the number of uncommitted changed files, in this case your new file and the glossary index you updated.)
1. Ensure the boxes by each file are checked. (Meaning they will be committed to master repo when you pus them up.)
1. At bottom of file list column, add a brief summary for the commit (e.g. "new term and draft file added"), and use the description only if needed to elaborate a detail).
1. Click the **Commit and Sync changes** button. (Give the sync a couple moments to run.)

## Update term issue

To see your contribution all the way through, you need to update the issue for the term. This basically means changing labels to more accurately reflect the definition's new status, and providing a comment to help make it clear what action is needed next.

For example, if you think you finished the initial definition, you would add the **editor review needed** label. Or if you didn't finish and don't have time to keep working on it, you would need to remove the **claimed for 1 week** label and add the **definition needs finished** label.

Adding a clarifying comment to the issue is always a good idea. You can always edit your comment at any time after submitting it.

If you want to bring the comment to a particular collaborators attention, you can at-mention them (e.g. @wion) and they will be notified of your comment.

# 8) Other collaboration scenarios

You should have a good sense of how the collaboration process works now, and how to sync repositories before and after your own changes. But let's briefly consider a couple more situations.

## Definitions 

You don't always have to think of a new term in order to work on a definition. This wouldn't last long anyway, because, as mentioned in [[Audience and scope]], we're not trying to define every possible content-related term. Instead, you could opt to work on the draft of an existing definition based on it's active status. The nature of a given status would dictate how you proceed with any changes or not.  

### Progressive contribution

A progressive contribution is a situation where you can proceed with making changes without having to discuss or approve the changes first. This is generally in relation to any draft this is not already labelled as **production ready**.

For example, if the issue for any definition is labeled as **definition needs finished**, you are free to start revising it without delay. But you must first replace that label with the **claimed for 1 week** label, and proceed to edit the file accordingly. This lets others know not to touch that file for a full 7 days from when you made the claim. At the end of the 7 days, you commit whatever changes you made, remove the **claimed for 1 week** label, and comment, if necessary. If you need more time, reclaim the definition by adding the label again, which resets the clock.

Keep in mind that managers and editors monitor all issues to keep them accurate and productive.   

### A challenge

Contrary to a progressive contribution, a challenge must be made when you want to improve a definition draft that is labeled as **production ready**. 

For example, maybe you read through a **production ready** definition and think it's too limited in breadth or depth, or it needs better examples, or a better figure. Whatever. If you want to act on fixing it, you would first need challenge the definition before you making any changes. 

Do this by opening the respective term issue and adding the labels, **definition challenged** and **discussion needed**. Leave the **production ready** label in place so it's clear what the challenge context is. Additionally, make a convincing argument about what needs revised and why.

You then have to wait for your fellow collaborators to respond. The more collaborators there are, the sooner conversation will happen and the more robust the decision will be.

# 8) Commit your changes to the master repository

The hypothetical situation above danced over the process of committing (pushing) your file changes back to the master, but we do have a full doc on that if you'd like more detail. See [[GitHub client push commits]].

Making your first commit is like sailing over the equator for the first time... We give you a friendly hazing, pierce your ear, or something, and endearingly call you **Octocat**!