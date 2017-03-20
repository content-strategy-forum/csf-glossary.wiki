[Issues](https://github.com/content-strategy-forum/csf-glossary/issues) are one of two main ways people communicate around GitHub projects. (The other being the summaries and descriptions that you make when committing changes to a repository.) In application development projects, issues are where collaborators report bugs, make feature request, assign tasks, and so on. We rely on issues (and associated [Labels]) too, _heavily_, but we use them differently than developers do. We mostly use them to track decision histories and current statuses for _every_ term (and associated definition) that comes up in the course of our collaboration.

**On this page:**

* [Using issues in this project](#using-issues-in-this-project)
  * [Term issues](#term-issues)
  * [Creating issues](#creating-issues)
  * [Updating issues](#updating-issues)
* [Labels](#labels)
  * [Using labels](#using-labels)
  * [Term labels](#term-labels)
  * [Definition labels](#definition-labels)
  * [Collaborator support labels](#collaborator-support-labels)
  * [Manager labels](#manager-labels)

# Using issues in this project

There are four different types of issues currently recognized in this project:

1. Term issues (the most important)
2. Requests to collaborate issues
3. General question issues
4. Design/development issues

You will only be concerned with term issues, so that's what we'll bother describing here.

## Term issues

Each term considered in our project (favorably or unfavorably) should have one — **and only one** — issue associated with it to talk about the term and/or its associated definition. This 1:1 situation between glossary terms and GitHub issues ensures we keep the decision history and status changes for a given term centralized in one place and in chronological order. We can use these term issues and their running histories to avoid having the same conversations over and over again as new collaborators arrive to the project.

Since our project is rolling (continually evolving), we never "close" term issues. They're like perpetually open case files. Even if a term is dropped or a definition is production ready, they can be challenged and discussed at any point in time, which might lead to a different status on them, thus a change to the glossary. Change situations depend on a number of factors, of course, and we'll let time and trial of our protocols work that out. But we keep term issues open and use status labels to communicate their current states.

## Creating issues

Create term issues as follows:   

1. **Title:** Use `term: Term name`, where "Term name" is the primary term you're proposing. This makes term-related issues easy to scan and search for.
1. **Comment:** Provide a brief explanation or argument for proposing the new term; whatever is need for collaborators to respond better.
1. **Labels**: Add one or more of the existing labels that best relates with the status of the issues and the action(s) needing taken. (Labels and their contexts of use are detailed further down.)
1. **Assign:** Ignore this, unless you _really_ know who should take action on the issue.

And ignore the other two options for 'projects' and 'milestones', we don't use them for the glossary.  

## Updating issues

More often than not you will update an existing term issue more than you will create a new one. Updating means changing the labels to reflect current term or definition status against repository changes you made (or want to make), adding a new comment, or both (usually).

Reasons for updating an issue include challenging a definition to argue some kind of change, claiming a definition to work on it without collaborator conflict, requesting editor review, and so forth. The various kinds of scenarios will become more clear when you read the Labels sections below. 

When comments are made to an issue, it bumps the issue back to the top of the issues list. If an issue hasn't been touched in a while (sinking down out of site) you can find it quickly by using filters or a direct keyword search on the title term, which you'll probably have in mind.

# Labels

[Labels](https://github.com/content-strategy-forum/csf-glossary/labels) are colored flags that can be customized for use on issues. They help communicate the status of terms and definitions at any given time, as well make it easy to see what those statuses are when looking at issues in list form.

Also, we name labels a bit funny in order to group them alphabetically by relatedness — mainly "term" and "definition" labels — which makes it easier to find them when selecting labels in context of an issue thread.

## Using labels  

Some labels can be used alone, while other require being used in combination with other labels to more clearly indicate what the situation is, or what action is needed.

The status of a given term must be made through reasonable discussion, sometimes even friendly debate. But typically it's majority vote that wins out. Thus, the more collaborators taking interest in term issues having the **needs discussion** label, the better.

## Term labels 

A given term is either primary, synonymous, or dropped from the glossary entirely, and will have a corresponding label to make that clear in the issues lists:

* **term primary** = A main glossary entry (favored by discussion against synonymous terms).
* **term synonymous** = Similar to primary but not favored as main entry term (is added to glossary index but redirects to main entry definition).
* **term dropped** = Term was proposed and discussed, but decision went against adding it to glossary for whatever recorded reason.

The other term-related labels are:

* **term challenged** = Means a collaborator didn't agree with the current status in some way and is awaiting discussion about their proposed change(s). This label must be used in combination with the **discussion needed** label. 
* **term pending** = Could be in relation to 'term challenged', or for a different reason. Either way, recent comments in the issue would indicate what the situation was.
* **term added** = Means the term has been proposed and favorably discussed (with second and third motions) for inclusion in the glossary. This label must be combined with the **term primary** or **term synonymous** label to indicate specific status. When term has been added to glossary, this label should be removed from issue to reflect new status, leaving the primary or synonymous term in place. 
* **term LoCS** = A special label that flags any term that is also a term used in the book, _Language of Content Strategy_. We keep track of these to avoid duplicating them agains the book effort. These terms are a low priority until it's decided how best to treat them in relation to the book's terms. For some background on this situation, see [this discussion](https://discussion.csf.community/d/20), notably the section "An historical detail" in the head post.

## Definition labels

There are 3 definition labels:

* **defintion blank** = This means a primary term has a draft definition file started from a template but no further writing development has been started. It's an open invitation for a writer to work on it. The **term primary** label should appear on this issue too.
* **definition challenged** = Means a collaborator has challenged the current state of the definition for some reason and is awaiting discussion about their proposed change(s). This label must be used in combination with the **discussion needed** label.
* **definition claimed (7 days)** = This means a writer has made a claim to work on the draft definition file without anyone else doing so. This prevents stepping on toes, while also limiting the writers ownership over a given draft. The writer has 7 days from the time of claim to make whatever changes they want. After 7 days, they must commit their changes and remove the label, whether finished or not. The writer can repeat the process, renewing for 7 more days, if desired. 
* **definition needs finished** = Different from the **definition blank** label. This one means the definition copy was started but not completed, or it lacks anything else (figure, references, metadata...) that would otherwise warrant the draft for editor review or be production ready. 

## Collaborator support labels

These labels are for use on term issues only, but can be in relation to either the term or it's associated definition.

* **motion proposed** = Indicates that someone has a proposed a new action on a given term (e.g. a new term), or in relation to a term's definition. Before the proposed action can be taken on the motion, it must get a 'second' and 'third' from two additional collaborators, both of whom should way on the arguments in favor of the proposed motion.
* **discussion needed** = Indicates there's a problem or gripe of some sort and the person wants to discuss it for a specific change. This could be used alone for some unforeseen reason, but it's usually used in combination with one or more other labels (e.g. **term challenged** and/or **definition challenged**).
* **editor review needed** = Indicates that a writer has committed changes and is awaiting editorial review by a second collaborator. The writer should make a comment in the issue to help editor understand the scope of what needs reviewed.
* **production ready** = This means the definition draft is sufficiently ready in all respects for live site use. This does not mean the definition is thereafter untouchable. The glossary is rolling and always subject to improvement.  

## Manager labels

These labels are for use in all other situations that do _not_ concern term issues (whether the term or associated definition). These typically involve managers for some reason.
 
* **general question** = Should be used when any collaborator is asking managers a general question about the project that's not already detailed somewhere else (such as this wiki).