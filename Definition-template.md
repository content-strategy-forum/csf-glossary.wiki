Use this template to start new glossary definition files. Technical structure will likely change (improve) as we get closer to setting up the production resources, but don't wait. Use what is available here now. Technical editors will fix the files you create later.

**On this page:**

* [Template code](#template-code)
* [Change explanations](#change-explanations)
    * [Top matter](#top-matter)
    * [Human-readable title](#human-readable-title)
    * [Summary](#summary)
    * [Contributing authors and affiliations](#contributing-author-affiliations)
        * [Author names](#author-names)
        * [Author affiliations](#author-affilations)
    * [Main definition](#main-defintion)
        * [Primary explanation](#primary-explanation)
        * [Examples](#examples)
        * [Figure](#figure)
        * [Synonymous terms](#synonymous terms)
        * [Footnotes](#footnotes)
* [Collaboration labels](#collaboration-labels)

# Template code

All of the HTML and most of the Markdown is already in place. You only have to fill in the content areas, and use whatever little bit of Markdown you need in your own paragraphs, which will probably be nothing more than _italic_, **bold**, and links. (See [[Glossary Markdown cheatsheet]], if needed.)

To use the template, do the following: 

1. Copy everything in the following code block.
2. Paste it into your new draft definition file.
3. Save file in your clone repository (as explained in [[Routine contributions]]).
4. See [Template change explanations](#template-change-explanations) after the code block for where to focus.
5. See the [Collaboration labels] section at bottom of page about updating the term's issue. 

```
---
layout: definition
category: ignore
published: false
title: Term name
description: A short meta-description here (255 characters max).
---

# Term name

<section class="summary">

## Summary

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

<!-- primary explanation -->

First para for primary term explanation. Expand as needed.[^1] Create new paras as needed. Key sentence for adding the first footnote reference number.

<!-- examples -->

First para for term examples.[^2] 

<!-- figure -->

<figure>

![Alt text](/images/file-name.png)

<figcaption>Caption for figure. (Source: xxx)</figcaption>
</figure>

<!-- synonymous terms -->

First para for first synonymous term explanation. Key sentence for adding the second footnote reference number.[^3]

<!-- FOOTNOTES -->

***

[^1]: First Last, _Title of Work_, Source, Publisher, Issue, Date of publication. Access on DD Month YYYY.

[^2]: Et cetera

[^3]: Et cetera
```

# Change explanations

## Top matter

At the top of the template is the YAML "top matter". This is short notation for things that are necessary at the production end. 

What they all mean:

1. `layout:` = The design layout used for the given page, as determined by design team. For definition articles, this will _always_ be "definition". (The main index will use "index".)
1. `category:` = The name for whatever category the term belongs to. But we may not actually use this, so editors should ignore it for now. If we ever think to structure glossary terms by different category types of whatever nature, this is where that would be relevant.
1. `published:` = A `true` or `false` switch (not a date value), used as follows:
    * `true` when the file's associated issue has the **production ready** label. (See [[Using issues and labels]].)
    * `false` anytime before being production ready, which is not a writer's determination to make. 
1. `title:` = The value for the `<title>` tag.
1. `description:` = The value for the `content=""` attribute in the  <meta name="description"> tag.

Writers (and/or copy editors) only need to edit the **title** and **description** pieces, as follows:

* For `title:`, replace `Term name` with the actual term name you're starting the draft for.
* For `description:`, add short meta-description as indicated.
  
## Human-readable title

Right after top matter is the web page's human-readable title, which provides the web file's `<h1>` header. Replace `Term name` with the term you're starting:

```
# Term name
```

Notes:

* Use sentence-case only! If we ever want to use capital-case, we'll force the appearance using CSS.
* The term name used here should exactly match the value added in the `title:` of top matter above.

## Summary

For the actual summary, simply change the temporary text as indicated (leave the surrounding Markdown syntax):

```
**_A one-paragraph summery of the definition. Keep it short and high-level._**
```

## Contributing authors and affiliations

You will add your name and affiliation only. The name order is dictated by the order contributions are made to the draft. If you're starting the draft and the definition, your name is first in the contributions list. The next contributor is second, and so on. 

Do not add your name and affiliation if you do not contribute any copy to the definition. Just creating a blank draft file does not count for getting author credit.

### Author names

In the following line, replace `First Last` with your own name:

```
Contributing authors: First Last<sup id="#affil-1">1</sup>
```

### Author affiliation

In the associated affiliation line, edit the `Entity Name` and `url` parts of the Markdown link:

```
* <sup id="affil-1">1</sup> [Entity Name](url)
```

Notes:

* Change the entity name to whatever the most prestigious entity is you have (company, university, personal website...). NO EMAILS OR SOCIAL MEDIA PROFILE LINKS. 
* If you don't have an affiliation (a dubious sign of your credentials), skip this part and remove the superscript markup, `<sup id="#affil-1">1</sup>`, from next to your name in the contributing authors list.

## Main definition

The body of the definition should be written a particular linear structure in mind. Not every definition has to have every element in the structure, but elements should be in this described order when available and appropriate. 

The structure is noted in the template by HTML comment lines (e.g. `<!-- primary explanation -->). Remove all of these comment lines from your draft **if/when** you provide initial definition copy, as they are not needed or desired in the file in order to be **production ready**.

The structure is:

1. Primary term explanation.
2. One or two real-world examples of term topic exhibited (references should be provided).
3. [optional] A figure (diagram, chart, model...) that corresponds with the general definition or one of the examples. A figure should only be added if appropriate for the given definition. Some definitions won't need one.
4. Explanation of synonymous terms (i.e. the related terms in the index that redirect to the current primary definition); subtle distinctions or conditions of use versus primary term, their histories/contexts of use, and/or whatever else might be relevant and educational.

### Primary explanation

Replace the following paragraph with your own copy. Note the the footnote number shown is arbitrary, as well in the other regions of the template definition body. You would change footnotes as copywriting requires. (See Footnotes section at bottom for more about required sources and using footnotes.)

```
First para for primary term explanation. Expand as needed.[^1] Create new paras as needed. Key sentence for adding the first footnote reference number.
```

### Examples

Replace the following with your own copy. One paragraph my be enough for multiple examples, depending on how much you elaborate. Feel free to use a para per example if you like. (Again, the footnote number is arbitrary here.) 

```
First para for term examples.[^2] 
```

Examples will definitely require a source reference in the footnotes; one per each different real-world example you mention. Please don't add examples but not an associated source of reference.

### Figure

Managers have the responsibility to create custom figures for all definitions that are suited to using a figure at all. There are several reasons we choose this direction on this project:

1. It eliminates having to find figures that are public domain, or that we must get rights of use for; and they would have to be one or the other otherwise. By creating our own, we remove that task, and the figures adopt the licensing rights of the glossary (see [README](https://github.com/content-strategy-forum/csf-glossary/blob/master/README.md)).
2. It give a more unbiased impression to readers, as opposed to images sourced by a given brand or individual. The glossary is not meant to be a promotional vehicle for brands.
3. It enables normalizing the design pattern across all figures in the glossary. This removes the visual hodge-podge affect that otherwise comes from plucking figures from many different sources.
4. It reduces the collaborative steps needed to otherwise make decisions about figures and keep issues updated in the process.

This means you need to make an initial call about whether the definition could benefit from a figure or not. Some can benefit, and figure ideas are easily imagined. Others don't really need figures at all.

If you think no figure is needed, simply remove the entire block of figure markup from the file, from opening to closing `<figure>` tags. The markup can always be added back later if ever needed.

On the other hand, if you think the definition could benefit from a figure of some sort, then leave the figure markup in place and make the additional status changes on the term's issue, as explained in the last section below about committing your new file.

### Synonymous terms

This part would obviously require expertise in the area or some effort spent researching and reading online, in which case you should provide a footnote reference for each synonymous term you talk about. But if there are none of these, simply ignore this section. If there are only one or two and there's not much to say about them, say what you can in a single paragraph. If there are 3 or more and/or a bit more can be said about each one, use a separate paragraph for each one. It doesn't have to be a lot. Don't force it if you don't know. This is what collaboration is for.

## Footnotes

Remember that every definition must have at least 2 references to be production ready. You don't have to provide them if you don't edit the draft file, but you do need to provide references for whatever you may say. See more on this in the Footnotes section at bottom.

Add the footnote reference numbers to the most applicable sentences in your copy for which the references apply.


<!-- SYNONYMOUS TERMS REGION: What they are, subtle distinctions or conditions of use versus primary term, their histories...) -->

First para for first synonymous term explanation. Key sentence for adding the second footnote reference number.[^3]

# Collaboration labels



