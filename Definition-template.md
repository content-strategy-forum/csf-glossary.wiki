Use this template to start new glossary definition files. It will be updated whenever adjustment are made in relation to production objectives. Using the template assumes you've already [cloned the master repository](https://github.com/content-strategy-forum/csf-glossary/wiki/Clone-the-master-repository), [found your text editor](https://github.com/content-strategy-forum/csf-glossary/wiki/Find-a-good-text-editor), have read about [[routine contributions]], know what is meant by [[Using issues]] and [[Using issue labels]], and have made sure that an term issue exists for the definition file you're starting (if not create the issue first).

**On this page:**

* [Template code](#template-code)
* [Change explanations](#change-explanations)
    * [Top matter](#top-matter)
        * [Category](#category)
        * [Title](#title)
        * [Description](#description)
    * [Summary](#summary)
    * [Contributing authors and affiliations](#contributing-author-affiliations)
        * [Names](#names)
        * [Affiliations](#affiliations)
    * [Main definition](#main-definition)
        * [Primary explanation](#primary-explanation)
        * [Examples](#examples)
        * [Figure](#figure)
        * [Synonymous terms](#synonymous-terms)
        * [Footnote references](#footnote-references)
            * [References per region](#references-per-definition-region)
            * [Choosing references](#)
            * [Applying references](#)
            * [Reference system and format](#reference-system-and-format)
* [Issue label updates](#issue-label-updates)

# Template code

To use the template, do the following: 

1. Copy everything in the following code block.
2. Paste it into your new draft definition file.
3. Save the file in your clone repository.
4. Make necessary file edits as explained after the code block.
5. Make the necessary [issue label updates](#issue-label-updates) described at bottom of page. 

```
---
layout: definition
category: 
title: 
description:
published: false 
---

<!-- SUMMARY -->

<section class="summary">

A one-paragraph summery of the definition. Keep it short and high-level.

<!-- CONTRIBUTING AUTHORS -->
<span class="authors">

Contributing authors: First Last<sup id="#affil-1">1</sup>, First Last<sup id="#affil-2">1</sup>, etc.

</span>

<!-- CONTRIBUTING AUTHOR AFFILIATIONS -->
<span class="affiliations">

* <sup id="affil-1">1</sup> Entity Name
* <sup id="affil-2">2</sup> Entity Name
* etc

</span>
</section>

<!-- PRIMARY PARAGRAPH(S) OF DEFINITION -->

First para for primary term explanation. Expand as needed.[^1] Create new paras as needed. Key sentence for adding the first footnote reference number.

<!-- EXAMPLE PARAGRAPH(S) -->

First para for term examples.[^2] 

<!-- FIGURE -->

<figure>

![Alt text](/assets/images/placeholder.png)

<figcaption>
A placeholder diagram having a mysterious nature. (Source: CSF, for use with UX Content Glossary project.)
</figcaption>
</figure>

<!-- SYSNONYMOUS TERMS PARAGRAPH(S), IF ANY -->

First para for first synonymous term explanation. Key sentence for adding the second footnote reference number.[^3]

<!-- FOOTNOTES -->

***

[^1]: F. Last, _[Title of article](url)_, Name of site, Blog, DD Month YYYY, (accessed Month DD, YYYY).

[^2]: Et cetera

[^3]: Et cetera
```

# Change explanations

Everywhere you need to edit something in your file is describe in the following sections, from top to bottom of file. You only have to edit the content areas as decribed, and use whatever little bit of Markdown you want in your own paragraphs, which is probably not much, if anything. (Refer to the [[Glossary Markdown cheatsheet]], if needed.)

The template structure demarcated with HTML comments in all-caps to guide you along (`<!-- SUMMARY -->`, `<!-- CONTRIBUTING AUTHORS -->`, etc.). Remove all of these comment lines from your draft _after_ (and only if) you provide initial definition copy, as they are not needed or desired in the file in order to be **production ready**. If you do not add your own copy right away, leave them in place to help guide the next person.

## YAML Front Matter

At the top of the template is the [YAML](http://yaml.org/) Front Matter. YAML is "a human friendly data serialization standard for all programming languages." In our case, it's part of templating system of GitHub Pages and Jekyll to make the repository function as a flat-file backend to the production frontend.

You don't have to know YAML, you just have to fill in the blanks for the **category**, **title**, and **description** lines.

### Category

Refer to the [[Glossary taxonomy]] for the available category options, and add the most appropriate one. 

For example:

```
category: backend strategy
```

If you're not sure on this one, just leave the category blank. A technical editor will get it later when the `published` value is changed.

### Title

The title is the name of the term your staring the definition file for. The  value is used in various output locations, including the page `<title>` for machine reasons, the `<h1>` header for human reasons, and so forth. 

Use sentence-case, and no punctuation. For example:

```
title: Pair writing
``` 

### Description

The description should be 1–3 sentences, but not more than a 160 characters in total length ([155 characters is recommended](https://moz.com/learn/seo/meta-description) to avoid any truncation of text). The description is used in various output locations, including the `meta` description tag, the title attribute value of linked terms in the glossary index, and search engine results.

For example, the following description has 130 characters, so it's well within an ideal size:

```
description: A collaborative writing process that matches a knowledge expert with a copywriter or editor to produce a piece of written content. 
```

And here's another example with 156 characters, also ideal:

```
description: Short strings of text (1-5 words) used in digital interfaces to guide exploration, text input, personalization, and the like. Not the same as microcopy.
```

## Summary

The summary is a short (single paragraph) version of the full definition, without examples, figures, or mention of synonymous terms. Nor should there be any footnote references or numbers added here. Generic and concise. It should be slightly more explanatory than the meta-description above, but not more than 3-5 sentences.

Replace the placeholder text with your own copy:

```
A one-paragraph summery of the definition. Keep it short and high-level.
```

## Contributing authors and affiliations

You will add your name and affiliation only. The name order is dictated by the order contributions are made to the draft. If you're starting the draft and the definition, your name is first in the contributions list. The next contributor is second, and so on. 

Do not add your name and affiliation if you do not contribute any copy to the definition. Just creating a blank draft file does not count for getting author credit.

### Names

For the following line, replace _only_ the `First Last` piece with your own name. Be careful not to remove any of the HTML markup that follows it, including the first `<`:

```
Contributing authors: First Last<sup id="#affil-1">1</sup>
```

### Affiliations

In the associated affiliation line, edit the `Entity Name` and `url` parts of the Markdown link:

```
* <sup id="affil-1">1</sup> [Entity Name](url)
```

Notes:

* Change the entity name to whatever the most prestigious entity is you have (company, university, personal website...). NO EMAILS OR SOCIAL MEDIA PROFILE LINKS. 
* If you don't have an affiliation (a dubious sign of your credentials), skip this part and remove the superscript markup, `<sup id="#affil-1">1</sup>`, from next to your name in the contributing authors list.

## Main definition

The body of the definition should be written with a particular linear order, as follows:

1. Primary term explanation.
2. One or two real-world examples of term topic exhibited (references should be provided).
3. [optional] A figure (diagram, chart, model...) that corresponds with the general definition or one of the examples. A figure should only be added if appropriate for the given definition. Some definitions won't need one.
4. Explanation of synonymous terms (i.e. the related terms in the index that redirect to the current primary definition); subtle distinctions or conditions of use versus primary term, their histories/contexts of use, and/or whatever else might be relevant and educational.

Not every definition has to have every element in the structure, but elements should be in this order when available and appropriate.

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

1. It eliminates having to find figures that are public domain, or that we must get rights of use for; and they would have to be one or the other otherwise. We skip that seek-and-ask step by creating our own, and thus all figures adopt the licensing rights of the glossary automatically. (See [README](https://github.com/content-strategy-forum/csf-glossary/blob/master/README.md).)
2. It gives a more unbiased impression to readers, as opposed to images sourced by a given brand or individual. The glossary is not meant to be a promotional vehicle for brands.
3. It enables normalizing the design pattern across all figures in the glossary. This removes the visual hodge-podge affect that otherwise comes from plucking figures from many different sources.
4. It simplifies the collaborative process around figure decisions, and keep issues updated in the process.

This means you need to make an initial call about whether the definition could benefit from a figure or not. Some definitions can benefit, and figure ideas are easily imagined. Others don't really need figures at all.

If you think a figure is NOT needed, simply remove the entire block of figure markup from opening to closing `<figure>` tags:

```
<figure>
...
</figure>
```

But if you think the definition could benefit from a figure of some sort, leave the figure markup in place and skip doing anything else with it for now. Move to the synonymous terms and footnotes areas, then see the important issue label updates as mentioned at bottom.

### Synonymous terms

Synonymous terms refers to the terms that are similar in meaning to the primary term, but which did not win out (via collaborator debate and majority vote) as having the primary spot in the glossary. In this case, the terms are still added in the index, but redirects are provided to the primary term definition.

To give those terms some lip service, without adding redundant definition files in the glossary, we explain them a bit in this final region of the primary term's body, according to the following "ifs":

* If there are no synonymous terms, skip this part of the defintion. 
* If there are only one or two and there's not much to say about them, then say what you can in a single paragraph. 
* If there are 3 or more and/or a bit more can be said about each one, use a separate paragraph for each one.

It doesn't have to be a lot. Don't add what isn't insightful or educational. Others might have their own insights. This is what collaboration is for.

Replace the following text with your own copy (again, footnote number is arbitrary here). 

```
First para for first synonymous term explanation. Key sentence for adding the second footnote reference number.[^3]
```

This part would obviously require some effort spent researching and reading about synonymous terms, in which case you should provide a footnote reference for each synonymous term you talk about. 

### Footnote references

Every definition must have at least 2 footnote references to be production ready. 

#### References per definition region 

The more references the better per definition, and especially for the primary region. But their _minimum_ application to the definition should be gauged as follows:

* 2 references applied to primary region
* 1 reference for each real-world example
* 1 reference for each synonymous term explained

Real-life examples: It's expected you'll have only 1 reference for each real-life example, since such examples are typically unique instances. 

Synonymous terms: It's quite feasible that multiple references exist for a given term. In that case, judge it this way: 2 refs are better than 1, but 4 refs are probably too many.

#### Choosing references 

When selecting references to use, pick the most reputable and recognized sources from what's available. Sources from standards bodies and industry associations are better than something from an ad-laden blog article in the dark web, for example.

Also, regardless of what the source is or how reputable the author, if the source has no publish date on it, it cannot be used. This rule exists because without a publish date, there's no way to gauge the information's temporal relevance.

#### Applying references

References will be handled as footnotes using Markdown syntax. The inline reference numbers follow this notation, `[^n]`, where `n` is the number in sequence. The footnotes themselves begin with this notation, `[n]:`, where `n` matches the inline number, followed by the source reference information.

Add the inline numbers to the most applicable sentences in your copy for which the source information applies. If source information applies the entire paragraph, then add the number to the end of the last sentence.

#### Reference system and format

We use a version of the Oxford Referencing System. We say "version" because unlike a true ORS, which uses both footnotes on a page and a complete bibliography at the end of the work, we're only going to use the footnotes per definition, no glossary-wide bibliography. 

We also have to settle on a given format, because even within Oxford there are different ways to construct a reference. We think this [Oxford Referencing](http://www.essay.uk.com/guides/essay/oxford-referencing.php) resource is easy enough to use. Give your attention to the sections _Part 2 Footnotes_ and _Repeat citations_.

When a resource is available online — the actual source, not just the container (e.g. book site) — put the source URL on the _title of article_ and make it italic instead of wrapped in single-quotes. This is likely common in our case for web articles, as accounted for in the template:

```
[n]: F. Last, _[Title of article](url)_, Name of site, Blog, DD Month YYYY, (accessed Month DD, YYYY).
```

Sometimes a website has a name for its blog column too (e.g. 'The Diviner'). In that case, use:

```
[n]: F. Last, _[Title of article](url)_, Name of site, Name of blog, DD Month YYYY, (accessed Month DD, YYYY).
```

# Issue label updates

When you finally commit your new file to the master repository, make sure you update the term's issue with the appropriate information and status labels. How you need to do that depends on how for you went with the initial draft.

If you feel you completed the definition as described in this page, including the provision of needed references, then update the issue with the **editor review needed** label. And you may need remove previous labels that are no longer relevant, such as the **definition claimed (7 days)** label if you had been added.

Alternatively, if you didn't finish the initial draft, make a comment in the issue about how far you think you got and what still needs done, then add the **definition needs finished** label. Again, removing any previous labels that would now be irrelevant.

Finally, if you think the definition could benefit from a figure, as described earlier, make a comment about that too and add the **discussion needed** label. This would be in addition to either of the above situations.