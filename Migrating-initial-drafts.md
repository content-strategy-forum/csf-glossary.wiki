As explained in [[Make a glossary change]], the aim of this third stage of phase I migration is to port existing definition content from Google Drive to the repository. 

To succeed with helping here, you will need to:

* Collaborate at the 'Writers' level (see [[collaboration levels]]),
* have the [GitHub desktop client installed and setup](), and
* know how to do [pull requests](https://github.com/content-strategy-forum/csf-glossary/wiki/GitHub-client-pull-requests) (writers) or [push commits](https://github.com/content-strategy-forum/csf-glossary/wiki/GitHub-client-push-commits) (editors).

With a text editor ready proceed as follows: 
 
1. Go to the [Glossary terms register](https://docs.google.com/spreadsheets/d/1jHT7VYY7YZ7aPAsXVt-tIOr1kwr_qkCOu02J0m1bT4k).
1. Move into the **Target terms** sheet (the default).
1. For each term (one at a time), look in the **LoCS term?** column. If the entry is "Yes", skip to the next term.
1. When the term is not an LoCS term, look in the **Google Doc Status** column. If the entry is "Blank" or "Ready to delete from Drive", skip to the next term. (You only want to focus on files for "Started".)
1. When you find a term that's not an LoCS term, but has been "Started", click the doc draft link under the **Google Doc (old file)** column to open it.  
1. Copy the content of the G-doc file from title to footnotes, and paste it into a new text file.
1. Save the file in your cloned repository directory using the term as the file name (all lowercase and spaces hyphenated), and changing the extension to `.md`. (Examples: `microcopy.md`, `pair-writing.md`.)

Regarding steps 3 and 4: Administrators and editors will take care of migrating LoCS terms, and terms that do not have a Google doc status of "Started". Just ignore all of those situations.

At this point you've added a raw (unstructured and unfinished) text file in Markdown file format to your locally cloned repository. You're going to commit the file to the master repository before worrying about making any more changes to it (or if you bother at all). How you commit the file will depend on what your access rights to the master repository are (see [[collaboration levels]]). Proceed to committing your changes by the appropriate collaboration level:

* [[GitHub client pull requests]] (for Writers)
* [[GitHub client push commits]] (for Editors) 
