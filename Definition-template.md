Use this template to start new glossary definition files. Technical structure will likely change (improve) as we get closer to setting up the production resources, but don't wait. Use what is available here now. Technical editors will fix the files you create later.

All of the HTML and most of the Markdown is already in place. You only have to fill in the content areas, and use whatever little bit of Markdown you need in your own paragraphs, which will probably be nothing more than _italic_, **bold**, and links. (See [[Glossary Markdown cheatsheet]], if needed.)

To use the template (as explained in [[Routine contributions]]): 

1. Copy everything in the following code block.
2. Paste it into your new draft definition file.
3. Save file in your clone repository. 

```
---
layout: definition
category: ignore
published: false
title: Term name
description: A short meta-description here (255 characters max).
---

# Term name

<!-- SUMMARY REGION: summary, contributors, and contributor affiliations -->
<section class="summary">

**_A one-paragraph summery of the definition. Keep it short and high-level._**

<span class="authors">
Contributing authors: First Last<sup id="#affil-1">1</sup>, First Last<sup id="#affil-2">1</sup>, etc.
</span>

<span class="affiliations">

* <sup id="affil-1">1</sup> Entity Name
* <sup id="affil-2">2</sup> Entity Name
* etc

</span>
</section>

<!-- MAIN DEFINITION REGION: explanation of primary term) -->

First para for primary term explanation. Expand as needed.[^1] Create new paras as needed. Key sentence for adding the first footnote reference number.

<!-- EXAMPLES REGION: One or two examples of real-world application. -->

First para for term examples.[^2] 

<!-- FIGURE: Optional, but encouraged, we can make them custom. Add only if suitable to the primary definition. -->

<figure>

![Alt text](/images/file-name.png)

<figcaption>Caption for figure. (Source: xxx)</figcaption>
</figure>

<!-- SYNONYMOUS TERMS REGION: What they are, subtle distinctions or conditions of use versus primary term, their histories...) -->

First para for first synonymous term explanation. Key sentence for adding the second footnote reference number.[^3]

<!-- FOOTNOTES -->

***

[^1]: First Last, _Title of Work_, Source, Publisher, Issue, Date of publication. Access on DD Month YYYY.

[^2]: Et cetera

[^3]: Et cetera
```

Each region of the template is explained in the following sections.

# YAML top matter

At the top of the template is the YAML "top matter". This is short notation for things that are necessary at the production end. 

```
---
layout: definition
category: ignore
published: false
title: Term name
description: A short meta-description here (255 characters max).
---
```

Writers must only worry about the `title` and `description` parts. Glossary technical editors will take care of the rest according to development.

What they all mean:

1. `layout:` = The design layout used for the given page, as determined by design team. For definition articles, this will _always_ be "definition". (The main index will use "index".)
1. `category:` = The name for whatever category the term belongs to. But we may not actually use this, so editors should ignore it for now. If we ever think to structure glossary terms by different category types of whatever nature, this is where that would be relevant.
1. `published:` = A `true` or `false` switch (not a date value), used as follows:
    * `true` when the file's associated issue has the **production ready** label. (See [[Using issues and labels]].)
    * `false` anytime before being production ready, which is not a writer's determination to make. 
1. `title:` = The value for the `<title>` tag.
1. `description:` = The value for the `content=""` attribute in the  <meta name="description"> tag.

Writers and copy editors should add the **title** and **description** pieces, as follows:

* For `title:`, replace `Term name` with the actual term name you're starting the draft for.
* For `description:`, add short meta-description as indicated.
  