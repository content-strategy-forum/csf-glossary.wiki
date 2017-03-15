Keep this top-to-bottom structure in mind as we work to production development later. 

# Production glossary site

The production glossary will function as a standalone web product at `glossary.csf.community`. The site will be built as an HTML5 document type, semantically structured with RDFa against [schema.org](https://schema.org), have sufficient metadata for search ranking, and so forth. The production site will be powered by the master repository itself as a flat-file website using GitHub Pages and Jekyll. The concept is shown in the following diagram.

![Editors model of GitHub use](https://github.com/content-strategy-forum/csf-glossary/blob/master/_wikiuse/fig-production-model.png)

As the diagram shows:

1. Collaborators work with master files via local clones of the repository.
2. The master evolves from the collaboration and serves as a kind of flat-file database that live-feeds the website.
3. The glossary is rendered as a fully interactive website at `https:glossary.csf.community`.

The website must be setup using [GitHub Pages](https://pages.github.com/), [Jekyll](http://jekyllrb.com/), and a [subdomain name](https://help.github.com/articles/setting-up-a-custom-subdomain/) with [https setup](https://www.jonathan-petitcolas.com/2017/01/13/using-https-with-custom-domain-name-on-github-pages.html). 

# Glossary index

The homepage will serve as the glossary index. The list will include the principle definition terms, and any associated synonymous terms, which redirect to the principle term's definition page. An example of this concept can be seen in this [glossary for O'Reilly's Web Content Management book](http://flyingsquirrelbook.com/glossary/).

At top of the index will be a brief overview of the collaborative effort. At bottom of the index will be a complete, wrapping list of collaborator names ("First Last", but alphabetical by last).

# Definition page

Aside from the definition type components, a given definition page will include:

* Breadcrumb navigation at top, using pattern: `Home ❯ Glossary ❯ Term`.
* A link to the associated repository draft file to promote more collaboration interest. (Presentation yet to be determined.)
* Pagination navigation at bottom, using pattern: `Previous Term ❮ Current page ❯ Next Term`.
* Contextual content elements

Contextual elements are typically external links — designed as call-to-actions or ad blocks — to information and/or resources related to the given term. One or more of the following could apply (though these are still being discussed at the CSF level): 

* template link (likely)
* partner product (possibly)
* adopt-a-page sponsor (to be determined)
* LoCS bridge to related term (possibly, if we can get some partner link cooperation back)
* other 

# Definition components

The specific components, top-to-bottom, that make up the definition article type:

1. Title (glossary term)
1. Summary (brief, and used at top of definition copy and as hover-title microcopy on index links)
1. Names and affiliations of contributors to the definition (as tracked through repo collaboration and [[using issues]])
1. Keywords
1. Definition body (including any figures as inserted components)  
1. Footnote references

# Definition body structure

The body copy of each definition should be written with a specific structural order too. Something like this:

1. Para 1: Principle definition of glossary term.
1. Para 2: An example of the term in action (can be a model, theoretical scenario, a real use-case demo, or whatever).
1. Full-width figure with caption (if appropriate, to help demonstrate the example).
1. Para 3: Historical context (e.g., when/where/how did the term come into use).
1. Para 4+: Description of synonymous terms; could be single paragraph, or one per additional new para if elaboration is warranted.

Not every definition must have all the descriptive elements. For example, some definitions may not need figures, have no synonymous terms, or what have you. But whatever components _are_ used should be edited in the above order.

# Glossary terms

In addition to drafting/editing definitions, a key aspect of the collaboration process ([[using issues]]) is to hash out:

1. What terms represent the principle glossary entries among potentially synonymous terms.
1. What terms can be left out of the glossary entirely.

**Expect to exclude:** proprietary terms, terms strongly aligned to one specific area of interest, proper nouns, expressions coined and used by one person or agency, and so forth. This determination is a little subjective, of course, which is why all terms (selected for use or not) must have an associated [Issue](https://github.com/content-strategy-forum/csf-glossary/issues) for friendly debate and status tracking.

See the [Glossary terms register](https://docs.google.com/spreadsheets/d/1jHT7VYY7YZ7aPAsXVt-tIOr1kwr_qkCOu02J0m1bT4k) for the current working list of terms. See [Issues](https://github.com/content-strategy-forum/csf-glossary/issues) for decision status of any given term. If a term does not yet have an issue, feel free to create it following the protocols for [[using issues]] in this project.