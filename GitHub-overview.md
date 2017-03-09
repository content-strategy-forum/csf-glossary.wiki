This is where we turn you into a GitHub Octocat!

We know from personal experience that the idea of using GitHub can be unappealing and scary if you've never touched code, or maybe even if you have. The platform has a funny name and requires unfamiliar vocabulary too. Pushing and pulling. Committing and syncing. Clones and repositories. Yipes! And if you had the impression from internet whisperings that you needed to be a terminal command-line jockey too... Well, that's just _alternative facts_! 

Neither is it true that GitHub is only for people who work with code. There are tens of thousands of writing projects on GitHub, from software documentation to government policies to people writing collaborative books. The versioning and issue-tracking features that GitHub provides (or any versioning system, for that matter) are ideal for collaborative writing/editing initiatives like our glossary. 

Sooner or later you'll run into a job-related project that requires using GitHub. You might even start one yourself once you learn how logical it is. So learn it now and be ahead of the game. We can't change the name or vocabulary, but we can unravel the mystery and help you see that GitHub is not as scary and hard as the unfamiliar terms might make it sound.

# The mile-high look at GitHub ecology

If you understand the concept of twin directories synced between a cloud server and your local machine (e.g. Google Drive, Dropbox, and so on), then feel free to drop to the next section on vocabulary. But there are a couple of differences in GitHub's case regarding the syncing process, which are helpful to know...

The glossary repository is basically a directory in the cloud where we keep the individual draft definition files. A classic folder-file situation. GitHub provides some controlled methods for adding and changing the files inside the master directory depending on access rights to it. One way to access and work with content, if you have high enough rights, is directly on the files via the GitHub web interface. Another way is to make a copy of the directory on your local machine, syncing the two directories, so when a change is made at one directory it can be made equally at the other. Again, this is all fairly standard routine that allows a person to work on content when not connected to the internet. If you have ever used Google Drive and synced a copy of your files to your local hard drive to work when offline, it's the same idea.

One difference between Drive and GitHub, however, is that Drive syncs changes between the two directories automatically (and regularly) whenever you're connected to the internet. With GitHub, the syncing process isn't made until you're ready to make it happen — a manual process. This is rather nice for writers in collaborative situations because your copy revisions won't appear to anyone until you've made it lovely and are ready to share. As you can imagine, this is nice for developers too, who work on code, because if their code was automatically uploaded before they were ready, it would break the software it was intended for. 

Another difference between Drive and GitHub is that Drive's sync is a bidirectional sync between both directories (assuming it's a shared directory and people are working at both ends). With GitHub, the sync is one way, either to local or to cloud, depending how you initiate it. Because the cloud directory is the "master" repository for content, the first sync should always be from cloud to local. Again, you have to manually do this, it doesn't happen automatically. This ensures whatever version of files you have in local first reflect all the changes your collaborators might have made since you last visited the project. You would then push your local changes back up to the master directory. Your collaborators repeat the same process wherever they are -- sync down, edit locally, push up.

That's pretty much it. Not so foreign, right? Of course, there are more sophisticated concepts, and you can [read up on them until you choke](https://help.github.com), but they are irrelevant here and we don't burden ourselves or you with them.

# Vocabulary 

Now that you have the big picture understanding, let's match that weird GitHub vocabulary with the concepts you already know:

* **repository** (a.k.a "repo") = cloud directory = the 'master'
* **clone** = (noun) a copy of the master repo on your local machine; the 2 repos are synced at time the clone is created; the process of creating the clone is also known as 'cloning', or it can be used as a verb, "clone the master repo"
* **sync** = a manual action on your part to update your clone with any changes at the master's end (i.e. a sync downward)
* **push** = commit = a manual action on your part to transfer changes you made in your clone repo back to the master (effectively a sync upward, but you must _always_ sync down _before_ you commit up)

The next two GitHub terms make more sense if we distinguish another level of access rights to a master repository. When we talk about pushing and committing changes, the assumption is you have direct push rights to the master. But this isn't always the case. More commonly, you are a contributor to a project (like this glossary) and can clone the master to  your local machine, but you can't directly push your changes back to the master repo. Instead you must make a _request_ to the repository owners to consider adding your changes, which they generally do if your changes were made with good intention and according to project protocols. So, the additional terms are:

* **pull request** = a request you initiate to owners of the master repo to merge your local changes into the master files
* **merge** = what happens when your pull request is granted

The term 'merge' is a little nuanced, in fact. It can mean other scenarios of data merging, such as between branches of the master repository, but that's out of scope for this project. The glossary represents one of the simplest kinds of GitHub projects you can work on. There's no code (outside of a little Markdown syntax), and there are no complex branches, milestones, and other advanced scenarios to worry about.
