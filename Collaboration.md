Our collaboration on the glossary is a function of three things: 1) access rights to the repository, 2) the types of contributor roles we need, and 3) your familiarity using GitHub. We assume most collaborators don't have much GitHub experience, if any at all. Thus we design a collaboration routine in relation to GitHub functionality that lowers the bar to contributions as much as possible. 

This means we have to make some compromises to how we divide roles in relation to how GitHub functions. Contrary to logic, people with little GitHub experience will nevertheless have quite a bit of technical power. This is necessary to lower the technical hurdles enough to make it worth getting contributor interest. 

So instead of there being a step-wise workflow between writers, editors, and _publishers_ (repository administrators) regulated by technology (i.e. nobody will have to contribute via _pull requests_), all collaborators will have 'write' access to the repository. This means collaboration between writers and editors (whatever your preferences are) must be self-governed and diplomatic. To that end, we have specific collaboration protocols in place [[using issues]] and issue [labels](https://github.com/content-strategy-forum/csf-glossary/labels). The protocols help ensure collaboration is systematic and productive.

The following sections describe the different collaboration roles and their respective duties. A collaborator can be both a writer and editor, but can not fulfil  both duties on the same document.

**Note to advanced GitHub users:** Though you may work via a clone and push your changes, you may also work from a fork and do pull requests, if you so desire. Likewise, there's nothing stopping you from using `git` and the command-line instead of the GitHub desktop client, which is described in this wiki documentation.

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

The scope of responsibilities as a collaborating writer are:

* Add new draft files for target terms.
* Write the initial draft definition copy, partially or entirely. 
* Edit existing drafts that are not in a 'claimed' status.
* Initially add any figure for a definition, where warranted.

Writers don't have direct _push_ rights to the master repository. They must work independently of the master and make _pull requests_ to have their file changes merged by editors. The following diagram models the writer relationship with the master repository.

![Editors model of GitHub use](https://github.com/content-strategy-forum/csf-glossary/blob/master/_wikiuse/writers-model.png)

The process is not as hard as it may sound. See the [[Quickstart for writers]] for the full picture.

In addition to having their names included on the production glossary index (homepage), writers will also have their names added to the individual definition pages they contribute copy to.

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