As explained in [[Make a glossary change]] and [[project phases]], the first objective for migrating away from Google Drive is recreating the so-far scoped terms in the glossary terms register as repository issues.

We'll work in the order of **Dropped/pending terms** first, then **Target terms**.

# Dropped/pending terms

We want to start with **Dropped/pending terms** first so the debate history is recorded/established in the right place for future discussion. This should help prevent new collaborators from proposing the same terms again unnecessarily. 

The suggested workflow:

1. Go to the [Glossary terms register](https://docs.google.com/spreadsheets/d/1jHT7VYY7YZ7aPAsXVt-tIOr1kwr_qkCOu02J0m1bT4k), look in the **Dropped/pending terms** sheet, and check if there's a link under the **Issue exists in GitHub?** column.
1. If no link, [create a new issue](https://github.com/content-strategy-forum/csf-glossary/issues) in GitHub using the title convention, `term: Term name`, where `Term name` is the actual term (e.g. [term: Multichannel](https://github.com/content-strategy-forum/csf-glossary/issues/11)).
1. Make a comment in the new issue in relation to any **Reasons for dropping** and **Counter-arguments** that may exist for the term in the terms register columns. Include the names of people from who the reasons and arguments come from, if not yourself. 
1. Click the "Labels" link at right of the issue comment box, and add one or more labels based on what's indicated under the **Status** column of the terms register:
  * If status is "term dropped", add the corresponding label.
  * If status is "term pending", add the corresponding label.
  * If status is "needs debate", add both the "needs debate" and "term pending" labels.
  * If status is blank, add both "term pending" and "needs debate" labels.
1. Save the new issue.

Change labels if you made a mistake with them. No problem.

When issues exist for all **Dropped/pending terms** in the register, that sheet should be deleted from the register and all further workflow for new or existing terms takes place in GitHub [[using issues]].

# Target terms

After the dropped/pending terms, focus should go to the **Target terms**, and particularly for definition draft files that have already been started. 

The suggested workflow:

1. Go to the [Glossary terms register](https://docs.google.com/spreadsheets/d/1jHT7VYY7YZ7aPAsXVt-tIOr1kwr_qkCOu02J0m1bT4k), look in the **Target terms** sheet, and check if there's a link under **Exists in GitHub repository?** > **Issue**. (If yes, skip to the next step.)
1. If no link, look in the **Google Doc status** column for any entry _except_ "Blank". (Admins will take care of "Blank" terms.)
1. For all other entries beside "Blank", [create a new issue](https://github.com/content-strategy-forum/csf-glossary/issues) for the term in GitHub using the titling convention described earlier.
1. For the issue comment, say something like, "Creating initial target term issue."
1. Add these 2 labels: **add to index** and **definition needs finished**.
1. Save the new issue.

Regarding step 2: repo administrators will create the necessary issues for "Blank" doc status terms, and add them in the working [glossary index](https://github.com/content-strategy-forum/csf-glossary/blob/master/index.md).

Regarding step 5: if you are a collaborating editor, you can update the [glossary index](https://github.com/content-strategy-forum/csf-glossary/blob/master/index.md) list yourself using the web interface editor. If you do this, remove the **add to index** label from the associated term issue.  

Once terms migration is mostly wrapped up, then writers and editors can't start working on the real meat and potatoes — the draft definitions. Jump back to [[Make a glossary change]] for more on that direction.
