We know from personal experience that the idea of using GitHub can be unappealing, if not seem downright intimidating, and especially if you don't work with code at all, or maybe even if you have. But, as content people like you, and not even GitHub experts, we can honestly say it's not as hard as it might seem, especially if you have people to walk you through some basic concepts.

The first thing worth pointing out is that GitHub is not just for developers and code. There are tens of thousands of writing projects on GitHub, from software documentation to government policies to textbooks to web content for entire websites (like our project). The versioning and issue-tracking features that GitHub provides (or any versioning system, for that matter) are ideal for collaborative writing and editing initiatives. 

Chances are good that sooner or later you'll run into a job-related project that requires using GitHub. You might even start one yourself once you learn how logical it is. So learn it now and be ahead of the game. We can't change the name or vocabulary, but we can unravel the mystery and help you see that GitHub is not as scary and hard as the unfamiliar terms might make it sound.

# Synced folders like any other platform

If you understand the concept of twin directories synced between a cloud server and your local machine (e.g. Google Drive, Dropbox, and so on), then feel free to drop to the next section on vocabulary. GitHub is basically the same idea, but there are a couple of differences.

A GitHub repository is basically a directory in the cloud where a given project keeps folders and files for that project — just like our glossary. A classic folder-file tree situation. GitHub provides some controlled methods for adding and changing the files inside a master repository tree depending on access rights to it. If you have write access to a repository, like you will in this glossary project, there are three ways you can change repository files: 

1. Directly via the web interface
2. Using the GitHub desktop client in combination with a text editor
3. Via the `git` command-line program

If you're a command-line jockey and know `git`, go for it. But we don't prescribe that approach for beginners. We describe working with the glossary using the [GitHub desktop client application](https://github.com/content-strategy-forum/csf-glossary/wiki/GitHub-client-UI-explained). You can also use the web UI, but it's better suited to small changes like typos, fixing links, and whatnot that are in the editor's realm of fixing anyway. The web UI is not ideal when you're making a lot of copy changes and/or you're working offline. That's where the desktop client in combination with a plain text editor is better.

A key difference between GitHub and Google Drive, for example, is that Drive syncs changes between the two directories automatically (and regularly) whenever you're connected to the internet. With GitHub, the syncing process isn't made until you're ready to make it happen — a manual process — which is first down from the master to local, then up from local to master. 

Here's a mode of the idea, which you'll see again in context of other wiki pages...

![Collaboration model by cloning the master repository](https://github.com/content-strategy-forum/csf-glossary/raw/master/_wikiuse/push-rights-diagram.png)

This is rather nice for writers in collaborative situations because your copy revisions won't appear to anyone until you've made it lovely and are ready to share.

That's pretty much it. Not so foreign, right? Of course, there are more sophisticated concepts, and you can [read up on them until you turn gray](https://help.github.com), but they are irrelevant here and we don't burden ourselves or you with them.

# GitHub vocabulary 

Now that you have the big picture understanding, let's match that weird GitHub vocabulary with the concepts you already know:

* **repository** (a.k.a "repo") = cloud directory = the 'master' source files
* **clone** (noun) = A duplicate of the master repo on your local machine; the 2 repos are synced at time the clone is created, and are kept manually when ready. The process of creating the clone is also known as 'cloning', or it can be used as a verb, "clone the master repo".
* **sync** (verb) = a manual action on your part to update your clone with any changes at the master's end (i.e. a sync downward)
* **push** = commit = a manual action on your part to transfer changes you made in your clone repo back to the master (effectively a sync upward, but you must _always_ sync down _before_ you commit up)

Other terms you may see include _fork_, _pull request_, and _merge_. These are typically used in relation to one another when you don't have direct 'write' access to a repository. In that case, you can fork the master repository as an unsynced copy (instead of cloning it as a synced twin), make changes to it, then make a pull request to the master repo owner so they may consider merging your changes. 

Forks and pull request are not required in the glossary project, so we do not describe the process or model. Instead, you [request to be a collaborator](https://github.com/content-strategy-forum/csf-glossary/wiki/GitHub-beginner-path-to-collaboration) and get direct 'write' access. You then clone the master and push your changes without barriers.