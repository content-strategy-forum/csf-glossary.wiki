Glossary project collaboration levels are described below, highest to lowest, in terms of coordination and rights of access to the repository. Whichever level you operate in will have the technical abilities of any lower levels too. The higher the level, the more we expect your interest and commitment to be.

# Administrators (repository "owners")

Administrators are the members of the [GitHub CSF organization](https://github.com/orgs/content-strategy-forum/people) (CSF sometimes refers to them as "crew") who manages the repository. "Organization" is a GitHub term meaning the owners/admins of the repositories under the CSF name. 

People at this level represent CSF steering "crew", which deals with a lot more planning and decision-making than just what concerns the glossary project. If you're interested at this level, have a look around the [CSF website](https://csf.community) and get in touch with @[wion](https://twitter.com/wion).

Administrator duties include:

* Admin the glossary repository (merge pull requests, resolve conflicts, make technical decisions, manage collaborator access rights, etc.).
* Write/edit wiki documentation.
* Design/build the production platform. (See Phase III in [[project phases]].)
* Make decisions about any glossary partnering relationships.
* Serve as peacekeepers among other collaborators should there ever be a need.

Administrators will be credited on the index page of the production glossary.

# Editors

Glossary editors can be found in the list of [Outside Collaborators](https://github.com/orgs/content-strategy-forum/outside-collaborators), which is another GitHub term meaning people who are not members of the "organization", but who nevertheless have special rights to one or more of the CSF's repositories. In this case, the 'csf-glossary' repo.

By GitHub design, not everyone in the outside collaborators list may be associated to the glossary repository (currently they are but that could change), and thus would not be glossary editors. You have to check which repository a given person is associated with by clicking names and seeing what matches up.

People in the outside collaborators list who _are_ associated with the glossary repository are editors, and have 'write' access to it, meaning they can make changes without need for pull requests, though they still need to abide by collaboration protocols [[using issues]]. 

Editors can edit master repo files in 2 ways, and we expect editors will use both methods. They can:

1. Edit files in the repo directly via the GitHub web UI
1. [[Clone the master repository]] and do push commits from the connected clone.

Working from a clone **strongly** recommended: First [[install the GitHub desktop client]], then [[clone the master repository]], and thereafter make repository changes via the local clone. The following diagram is a model of the editor relationship with the master repository.

![Editors model of GitHub use](https://github.com/content-strategy-forum/csf-glossary/blob/master/_wikiuse/editors-model.png)  

Editor collaboration duties include:

* Follow and moderate [glossary Issues](https://github.com/content-strategy-forum/csf-glossary/issues) (discussions, debates, statuses...), mainly to ensure they keep progressing to a working conclusion so glossary progress keeps _rolling_ forward. 
* Fix typos, broken links, and Markdown formatting in draft articles without need for commenting about it in the term's respective Issue history.
* Make near-final to final draft changes based on existing [Issues](https://github.com/content-strategy-forum/csf-glossary/issues) raised from everyone else.
* Port draft files to the production CMS (when the time comes).

If you would like to collaborate at this level, create a new [issue](https://github.com/content-strategy-forum/csf-glossary/issues) and make your interest clear. But, it's generally a good idea to collaborate at the 'Writer' level first, helping to progress 2 or 3 drafts to near completion status.

Editors will be credited on the index page of the production glossary.

# Writers

Contributing writers are anyone else in an associated content field who wants to contribute to drafting and/or revising glossary definitions. 

The scope of responsibilities as a collaborating writer:

* Add new draft files for target terms.
* Write the initial draft definition copy, partially or entirely. 
* Edit existing drafts that are not in a 'claimed' status.
* Initially add any figure for a definition, where warranted.

Writers don't have direct _push_ rights to the master repository. They must work independently of the master and make _pull requests_ to have their file changes merged by editors. The process is not as hard as it may sound. The following diagram models the writer relationship with the master repository.

![Editors model of GitHub use](https://github.com/content-strategy-forum/csf-glossary/blob/master/_wikiuse/writers-model.png)

To get started, writers must:

1. Install the GitHub desktop client and connect it with their GitHub account.
1. Use the client to: 
  * [[Clone the master repository]], and
  * [[Create a local branch from clone]] (name it "my-drafts").

After that the regular routine is:

1. Sync the master state _down_ to local clone.
1. Sync local clone _down_ to the "my-drafts" branch. (By this point your local branch is same as master.)
1. Make file changes as desired in local branch.
1. Make a _pull request_ to the master repo, when ready, to have local branch changes reviewed and merged.
1. Repeat 1–4.

[[Using issues]] is imperative to the collaboration process too, to propose changes, discuss/debate changes, indicate draft status changes, challenge editors (respectfully), and so forth.

In addition to having their names included on the production glossary index (homepage), writers will also have their names added to the individual definition pages they contribute copy to.

* [[Quickstart for writers]]

# Commenters

Commenters are anyone interested in the project and have GitHub accounts, but who do not want to clone the repository and commit changes or make pull requests.

Commenters have the following abilities to help guide the project:

* Propose new glossary terms. (Via a new issue.)
* Challenge an existing term to have it changed or removed as a principle entry. (Via the existing issue for the term).
* Challenge the topic depth and/or scope of an existing draft file, typically written by another writer. (Via the term's issue.)
* Propose and/or challenge any figures for a given draft definition. (Via the term's issue.)

Commenters will be credited on the index page of the glossary if they contribute to at least 5 different term issues in a productive way. However, commenters will not be credited in the individual definition pages for which they comment. Local credit goes to those who contribute at the Writer level or above.

* [[Quickstart for commenters]]

# Inquirers

Inquirers are people who don't have — nor want — a GitHub account, but still have an itch to scratch about the project. If this is you, get it off your chest in the [Glossary category of the CSF Discussion boards](https://discussion.csf.community/t/glossary). We welcome whatever gripe you may have. Please keep it professional.

**Tip:** You can sign up in the discussion boards using a Twitter or GitHub account. Hence, if you do sign up in the discussions boards via a GitHub account, your immediately qualified to collaborate at higher levels.