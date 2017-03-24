Use this template to start a new glossary definition file. Make sure a term issue exists for the definition before starting. If no issue exists, start one first [[Using issues]] and [[Using issue labels]]. 

You do not have to finish an entire definition. You don't even have to write any copy at first, just starting the draft file, if it's missing, is enough. Or you can start the definition copy and leave some work for others to do. This will likely be necessary for some things, like examples, references, and figures. Remember this is a collaborative project. Others might have their own insights. This is what collaboration is for.

Using the template assumes you've already [cloned the master repository](https://github.com/content-strategy-forum/csf-glossary/wiki/Clone-the-master-repository), [found a trusty text editor](https://github.com/content-strategy-forum/csf-glossary/wiki/Find-a-good-text-editor), and have read about [[routine contributions]]. By wading through that information you're better equipped to dive in.   

This template and explanatory information will be updated whenever improvements are made to it. 

**On this page:**

* [Template markup](#template-markup)
* [Change explanations](#change-explanations)
    * [YAML Front Matter](#yaml-front-matter)
        * [title](#title)
        * [file-name](#file-name)
        * [categories](#categories)
        * [tags](#tags)
        * [description](#description)
        * [summary](#summary)
        * [figname, figalt and figcaption](#figname-figalt-and-figcaption)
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

# Template markup

To use the template, do the following: 

1. Copy everything in the following code block.
2. Paste it into your new draft definition file.
3. Save the file in your clone repository.
4. Make whatever copy contributions you want, as explained further down in [Change explanations](#change-explanations).
5. Make the necessary [Issue label updates](#issue-label-updates), as described at bottom of page. 

```
---
published: true
layout: definition

##The term as title and file slug.
title: 
file-name:

##Can term be categorized? If so, add it. 
categories: 

##Use tags to indicate lateral relationships.
tags:

##Must be 160 characters max (ideally 155). 
description: 

##Should be 50 words max, give or take a few.
summary: 

##Figure elements needed when figure is used (managers use only).
figname: 
figalt:
figcaption: 
---

# {{page.title}}

<p class="summary">{{page.summary}}</p>

<section class="contributors">
	<ul class="authors wrap nomark">
		<li>First Last<sup>1</sup></li>
		<li>First Last<sup>2</sup></li>
		<li>Et Cetera<sup>3</sup></li>
	</ul>
	<ol class="affiliations nomark">
		<li><sup>1</sup> <a href="https://domain.tld">Affiliation Name</a></li>
		<li><sup>2</sup> <a href="https://domain.tld">Affiliation Name</a></li>
		<li><sup>3</sup> <a href="https://domain.tld">Et Cetera</a></li>
	</ol>
</section>

<!-- PRIMARY PARAGRAPH(S) OF DEFINITION -->

First para for primary term's explanation. Add the footnote reference number 
on the most applicable sentence related to referenced source.<sup class="ref">1</sup> 

Or simply use the reference number at the end of a full paragraph, if appropriate.<sup class="ref">2</sup>

Use multiple paragraphs if needed.<sup class="ref">3</sup>

<!-- REAL-WORLD EXAMPLE(S) -->

Use a new paragraph for each real-world example. Each example must reference a source.<sup class="ref">4</sup> 

A given example can have more than one paragraph, of course.  

<!-- FIGURE (REMOVE CODE IF NOT NEEDED) -->
<figure>
	<img alt="{{page.figalt}}" src="https://content-strategy-forum.github.io/csf-glossary/assets/images/{{page.figname}}.png">
	<figcaption>
		{{page.figcaption}} (Source: CSF, specifically for use with UX Content Glossary project.)
	</figcaption>
</figure>

<!-- SYSNONYMOUS TERMS PARAGRAPH(S), IF ANY -->

Use a new paragraph for each mention of a synonymous term. Each synonymous term mentioned must reference a source.<sup class="ref">5</sup> 

A given example can have more than one paragraph, of course.<sup class="ref">6</sup>

<!-- FOOTNOTES REFERENCES -->
<hr class="footnotes">

<ol class="references nomark">
	<li><sup>1</sup>
		F. Last, _[Title of article](url)_, Name of site, Blog, YYYY, (accessed Month DD, YYYY).
	</li>
	<li><sup>2</sup>
		F. Last, _[Title of article](url)_, Name of site, Blog, YYYY, (accessed Month DD, YYYY).
	</li>
	<li><sup>3</sup>
		Et cetera
	</li>
</ol>
```

# Change explanations

Everywhere you need to edit something in your file is describe in the following sections, from top to bottom of file. You only have to edit the content areas as decribed, and use whatever little bit of Markdown you want in your own paragraphs, which is probably not much, if anything. (Refer to the [[Glossary Markdown cheatsheet]], if needed.)

The template structure demarcated with HTML comments in all-caps to guide you along (`<!-- SUMMARY -->`, `<!-- CONTRIBUTING AUTHORS -->`, etc.). Remove all of these comment lines from your draft _after_ (and only if) you provide initial definition copy, as they are not needed or desired in the file in order to be **production ready**. If you do not add your own copy right away, leave them in place to help guide the next person.

## YAML Front Matter

At the top of the template is the [YAML](http://yaml.org/) Front Matter. YAML is "a human friendly data serialization standard for all programming languages." In our case, it's part of the templating system used by GitHub Pages and Jekyll to make the repository function as a flat-file backend to the production frontend. 

You don't have to know YAML, you just have to add content values where Front Matter elements are blank, when appropriate. The values you add are dynamically inserted in templates when pages are built at the production end. This makes it very easy to work on glossary definition files without wading through HTML unnecessarily.

The Front Matter elements you need to provide content for are describe next.

### title

The `title` is the name of the term your starting the definition file for. The value is used in various output locations, including the page `<title>` for machines, the `<h1>` header for humans, and so forth. 

Use sentence-case, and no punctuation. For example:

```
title: Pair writing
```

### file-name

This is also the term name, but written as an hyphenated slug. This is used in the "draft" permlink back to the source file for the definition, which is in the footer of a given definition page.

No capitalization and hyphens in place of spaces. For example:

```
file-name: pair-writing
```

### categories

Skip this one for now. Leave it blank. We'll come back to grouping and tagging terms later after exploring it a bit in [[Term categories and tags]]. This information will update when functionally ready.

### tags

Skip this one for now. Leave it blank. We'll come back to grouping and tagging terms later after exploring it a bit in [[Term categories and tags]]. This information will update when functionally ready.

But, when adding tags, add a single tag like this:

```
tags: tag
```

And add multiple tags like this:

```
tags: [tag1, tag2, tag3, etc]
```

### description

The `description` value is used in various output locations, including the `meta` description tag, the title attribute value of linked terms in the glossary index, and search engine results.

The description should be 1–3 sentences, but not more than a 160 characters in total length. The Mozilla Developer Network [recommends 155 characters(https://moz.com/learn/seo/meta-description) to avoid any truncation of text in search results.

For example, the following description has 130 characters, so it's well within an ideal size:

```
description: A collaborative writing process that matches a knowledge expert with a copywriter or editor to produce a piece of written content. 
```

And here's another example with 156 characters, also ideal (remember, 160 chars max):

```
description: Short strings of text (1-5 words) used in digital interfaces to guide exploration, text input, personalization, and the like. Not the same as microcopy.
```

### summary

The `summary` value is used at the top of the definition pages, and may also be used later when filtering definition articles by categories and/or tags as title/summary lists.

The summary should be a single paragraph not more than about 50 words, give or take. The summary should be slightly more explanatory than the description above, but much less detailed than the full definition. 

Do not mention examples, figures, or synonymous terms in the summary. Nor should there be any footnote references or numbers added here. Do not use Markdown formatting on any of the copy, as formatting is handled in CSS.

For example:

```
summary: Your own summary text goes here.
```

### figname, figalt and figcaption

When a figure is used in a definition, it must be done in conjunction with `figname`, `figalt`, and `figcaption` elements in the Front Matter. However, figures are a special situation in the collaborative workflow. Managers have the responsibility to create custom figures for all glossary definitions, if/when a figure is needed at all. At that time, managers will also add the necessary figure Front Matter values too. 

We follow this process for several reasons:

1. It eliminates having to find figures that are public domain, or that we must get rights of use for; and they would have to be one or the other otherwise. We skip that seek-and-ask step by creating our own, and thus all figures adopt the licensing rights of the glossary automatically. (See [README](https://github.com/content-strategy-forum/csf-glossary/blob/master/README.md).)
2. It gives a more unbiased impression to readers, as opposed to images sourced by a given brand or individual. The glossary is not meant to be a promotional vehicle for brands.
3. It enables normalizing the design pattern across all figures in the glossary. This removes the visual hodge-podge affect that otherwise comes from plucking figures from many different sources.
4. It simplifies the collaborative process around figure decisions, and keep issues updated in the process.

Some definitions can benefit from figures, and figure concept ideas are easily imagined. Others definitions don't need figures at all, or at least they are not critical to understanding (though they could be a nice finishing touch). 

You can help make the initial call about whether the definition could benefit from a figure or not...

If you think a figure _is_ needed, or could benefit from having one, then:

1. Leave the figure markup in place, 
2. move to the synonymous terms and footnotes areas, and 
3. address the figure in the term's issue as explained in the last section of this page.

If you think a figure is _not_ needed, then remove the entire block of figure markup from your file, from the related HTML comment to closing `</figure>` tag, as indicated here:

```
<!-- FIGURE (REMOVE CODE IF NOT NEEDED) -->
<figure>
...
</figure>
```

Either way, leave the 3 YAML Front Matter items blank.

## Contributing authors and affiliations

[See this article in Nature](http://www.nature.com/nature/journal/v453/n7193/abs/nature06937.html), as an example of the author/affiliation structure we're aiming for.

Add your name and affiliation only. The name order is dictated by the order contributions are made to the draft. If you're starting the draft and the definition, your name is first in the contributions list. The next contributor is second, and so on. 

Do not add your name and affiliation if you do not contribute any copy to the definition. Just creating a blank draft file does not count for getting author credit.

### Names

To add your name, replace `First Last` in the following line with your own first and last name. Be careful not to remove any of the surrounding HTML markup:

```
<li>First Last<sup>1</sup></li>
```

### Affiliations

In the associated affiliation line, replace `https://domain.tld` with your affiliation website link, and replace `Affiliation Name` with the name of your affiliation:

```
<li><sup>1</sup> <a href="https://domain.tld">Affiliation Name</a></li>
```

Use the most prestigious affiliation you can: 1) association, 2) company, 3) university, 4) personal website...). NO EMAILS OR SOCIAL MEDIA PROFILE LINKS.

## Main definition

The body of the definition should be written with a particular linear order:

1. Primary term explanation.
2. [If possible] One or two real-world examples of term topic exhibited (references should be provided).
3. [If appropriate] A figure (diagram, chart, model...) that corresponds with the general definition or one of the examples. A figure should only be added if appropriate for the given definition. Some definitions won't need one.
4. [If appropriate] Explanation of synonymous terms (i.e. the related terms in the index that redirect to the current primary definition); subtle distinctions or conditions of use versus primary term, their histories/contexts of use, and/or whatever else might be relevant and educational.

Not every definition has to have every element in the structure, but elements should be in this order when available and appropriate.

The HTML `<sup>...</sup>` are necessary for adding inline reference numbers for footnots, but the numbers you see in the  following examples are arbitrary. You would change footnotes as copywriting requires. See Footnotes section later for full details about required sources and using footnotes.

### Primary explanation

Replace the following paragraphs with your own copy.

```
First para for primary term's explanation. Add the footnote reference number 
on the most applicable sentence related to referenced source.<sup class="ref">1</sup> 

Or simply use the reference number at the end of a full paragraph, if appropriate.<sup class="ref">2</sup>

Use multiple paragraphs if needed.<sup class="ref">3</sup>
```

### Examples

Replace the following paragraphs with your own copy for real-life examples, if you can. One paragraph my be enough for multiple examples, depending on how much you elaborate. Feel free to use a para per example if you like. (Again, the footnote number is arbitrary here.) 

```
Use a new paragraph for each real-world example. Each example must reference a source.<sup class="ref">4</sup> 

A given example can have more than one paragraph, of course.
```

Examples will definitely require a source reference in the footnotes; one per each different real-world example you mention. Please don't add examples but not an associated source of reference.

### Synonymous terms

Synonymous terms refers to the terms that are similar in meaning to the primary term, but which did not win out (via collaborator debate and majority vote) as having the primary spot in the glossary. In this case, the terms are still added in the index, but redirects are provided to the primary term definition.

To give those terms some lip service, without adding redundant definition files in the glossary, we explain them a bit in this final region of the primary term's body. This part would obviously require some effort spent researching and reading about synonymous terms, in which case you should provide a footnote reference for each synonymous term you talk about.

Develop this section according to the following "ifs":

* If there are no synonymous terms, skip this part of the defintion. 
* If there are only one or two and there's not much to say about them, then say what you can in a single paragraph, and be sure to add source numbers for footnote references. 
* If there are 3 or more and/or a bit more can be said about each one, use a separate paragraph for each one, again using references as expected.

Replace the following text with your own copy: 

```
Use a new paragraph for each mention of a synonymous term. Each synonymous term mentioned must reference a source.<sup class="ref">5</sup> 

A given example can have more than one paragraph, of course.<sup class="ref">6</sup>
```

### Footnote references

Every definition must have at least 2 footnote references to be production ready. 

#### References per definition region 

The more references the better per definition, and especially for the primary region. But their _minimum_ application to the definition should be gauged as follows:

* 2 references applied to primary region
* 1 reference for each real-world example
* 1 reference for each synonymous term explained

Real-life examples: It's expected you'll have only 1 reference for each real-life example, since such examples are typically unique instances. 

Synonymous terms: It's quite feasible that multiple references exist for a given term. In that case, judge it this way: 2 refs are better than 1, but 4 refs are probably too many. Pick the best sources.

#### Choosing references 

When selecting references to use, pick the most reputable and recognized sources from what's available. Sources from standards bodies and industry associations are better than something from an ad-laden blog article in the dark web, for example.

Also, regardless of what the source is or how reputable the author, if the source has no publish date on it, it cannot be used. This rule exists because without a publish date, there's no way to gauge the information's temporal relevance.

#### Applying references

References will be handled using regular HTML, which is necessary for adding semantic attributes. The inline reference numbers follow this notation, `<sup class="ref">n</sup>`. You only have to change `n`, which is the number in sequence as you add sources. 

The footnotes themselves begin with this notation, `<sup>n</sup>`, where `n` matches the inline number, followed by the source reference information.

Add the inline numbers to the most applicable sentences in your copy for which the source information applies. If source information applies the entire paragraph, then add the number to the end of the last sentence.

#### Reference system and format

We use a version of the Oxford Referencing System. We say "version" because unlike a true ORS, which uses both footnotes on a page and a complete bibliography at the end of the work, we're only going to use the footnotes per definition, no glossary-wide bibliography. 

We also have to settle on a given format, because even within Oxford there are different ways to construct a reference. We think this [Oxford Referencing](http://www.essay.uk.com/guides/essay/oxford-referencing.php) resource is easy enough to use. Give your attention to the sections _Part 2 Footnotes_ and _Repeat citations_.

When a resource is available online — the actual source, not just the container (e.g. book site) — put the source URL on the _title of article_ and make it italic instead of wrapped in single-quotes. This is likely common in our case for web articles, as accounted for in the template:

```
<li><sup>1</sup>
	F. Last, _[Title of article](url)_, Name of site, Blog, YYYY, (accessed Month DD, YYYY).
</li>
```

Sometimes a website has a name for its blog column too (e.g. 'The Diviner'). In that case, use:

```
<li><sup>1</sup>
	F. Last, _[Title of article](url)_, Name of site, Name of blog, DD Month YYYY, (accessed Month DD, YYYY).
</li>
```

# Issue label updates

When you finally commit your new file to the master repository, make sure you update the term's issue with the appropriate information and status labels. How you need to do that depends on how for you went with the initial draft.

If you feel you completed the definition as described in this page, including the provision of needed references, then update the issue with the **editor review needed** label. And you may need remove previous labels that are no longer relevant, such as the **definition claimed (7 days)** label if you had been added.

Alternatively, if you didn't finish the initial draft, make a comment in the issue about how far you think you got and what still needs done, then add the **definition needs finished** label. Again, removing any previous labels that would now be irrelevant.

Finally, if you think the definition could benefit from a figure, as described earlier, make a comment about that too and add the **discussion needed** label. This would be in addition to either of the above situations.