[Issues](https://github.com/content-strategy-forum/csf-glossary/issues), and their associated [Labels]), are commonly used in application development projects to report bugs, make feature request, assign tasks, and so on. We use them in this project too, but much differently than developers do. We mostly use them to track decision histories and current statuses for _every_ glossary term that comes up in the course of our collaboration. **Issues are the most important communication channel in this project.**

**On this page:**

* [Issues types](#issue-types)
* [Term issues](#term-issues)
  * [Creating term issues](#creating-term-issues)
  * [Updating term issues](#updating-term-issues)
* [Requests to collaborate issues](#requests-to-collaborate-issues)
* [General question issues](#general-question-issues)
* [Design/development issues](#designdevelopment-issues)
# Issue types

Issues are one of two main ways people communicate around GitHub projects. The other being the summaries and descriptions that you make when committing changes to a repository. While issues can be used for any number of reasons, we focus on using them in 4 ways:

1. Term issues
2. Requests to collaborate issues
3. General question issues
4. Design/development issues

We touch on each type in the following 4 sections, but the rest of this page deals primarily with term issues in detail.

# Term issues

Term issues are the most important by far. They're easy to spot in the Issues lists because our convention to titling them is `term: Term name`, where `Term name` is the name of the term.

Each term considered in our project should have one — **and only one** — issue associated with it to talk about the term and/or its associated definition. This 1:1 relationship between glossary terms and GitHub issues ensures we keep the decision history and status changes for a given term centralized and chronological. We can use these term issues and their running histories to avoid having the same conversations over and over again as new collaborators arrive to the project.

Since our project is rolling (continually evolving), we never "close" term issues; they're perpetually open case files. Even if a term is dropped or a definition is production ready, they can be challenged and discussed at any point in the future, which might lead to a different status on them, and thus a change to the glossary. Change situations depend on a number of factors, of course, and we'll let time and trial of our protocols work that out. But we keep term issues open and use labels to communicate a given terms status.

## Creating term issues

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

# Requests to collaborate issues

A [[Request to collaborate]] is one-off types of issue per person you may be aware of already if you requested to collaborate on the project. You create one of these in order to get 'write' access to the master repository. 

These are easily distinguished by their titles, "Request to collaborate", which is convention. When requests to collaborate are granted, these issues are closed. No labels are used with this type of issue.

# General question issues

General question issues are those that anyone can create to ask project managers a question about the glossary project in general. We do not expect to see many of these. Our aim to create self-help reference, like this wiki, to answer such questions, thus keep issues focused on the collaboration side of things.

These are distinguished by their titles, "Q: {Question here}?", which is convention. When questions are answered, these issues are closed. No labels are used with this type of issue. 

# Design/development issues

These kinds of issues will be in relation to glossary production site development and design. We don't expect there will be many of these, but there could be a few early on as the production side of things gets underway.

Titles on these may vary, but will not follow any of the other recognized conventions. There are no labels used with this type of issue. Communicators should address each other using at-mentions and/or assigning issues to appropriate party.