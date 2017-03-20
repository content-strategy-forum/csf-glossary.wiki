[Labels](https://github.com/content-strategy-forum/csf-glossary/labels) are an essential part of [[Using issues]]. They are colored, text flags that can be customized for whatever action or status indication a project needs to define. In our case, we use them to help communicate the status of terms and definitions at any given time, as well make it easy to see what those statuses are when looking at issues in list form.

**On this page:**

* [Types of labels](#types-of-labels)
* [Primary labels](#primary-labels)
  * [Resting state labels](#resting-state-labels)
      * [term primary](#term-primary)
      * [term synonymous](#term-synonymous)
      * [term dropped](#term-dropped)
  * [Action state labels](#action-state-labels)
    * [Collaborative-action state labels](#collaborative-action-state-labels)
      * [term proposed](#term-proposed)
      * [term challenged](#term-challenged)
      * [defintion challenged](#definition-challenged)
      * [discussion needed](#discussion-needed)
    * [Self-action state labels](#self-action-state-labels)
      * [definition blank](#definition-blank)
      * [definition claimed (7 days)](#definition-claimed-7-days)
      * [definition needs finished](#definition-needs-finished)
      * [editor review needed](#editor-review-needed)
* [Secondary labels](#secondary-labels)
    * [term pending](#term-pending)
    * [seconded](#seconded)
    * [production ready](#production-ready)
* [Special case labels](#special-case-labels)
    * [term LoCS](#term-locs)

# Types of labels

Most of the labels in our project concern glossary terms and definitions, thus they are primarily used on issues concerning terms (see [Using issues]]).

Generally speaking, some labels can be used alone, while others must be used in combination to accurately indicate the status of a given issue, or the action that must be taken on it.

**Note:** We name labels a bit funny in order to group them alphabetically by relatedness — mainly "term" and "definition" labels — which makes it easier to find and pick them when using labels in context of an issue thread. 

All together, labels are classified as followed:

1. Primary labels 
2. Secondary labels
4. Special case labels

# Primary labels

There are 2 types of primary labels: those that indicate an resting status for a term, and those that indicate some kind of action is needed to move that term to a resting state.

## Resting state labels 

The resting state can be thought of as the state that needs achieved before the term can be advanced to **production ready**. There are 3 labels in this category:

* term primary
* term synonymous
* term dropped

All 3 labels reflect a status based on collaborative decision making. 

#### [term primary](https://github.com/content-strategy-forum/csf-glossary/labels/term%20primary)

A main glossary entry. These terms correspond with a definition file.

#### [term synonymous](https://github.com/content-strategy-forum/csf-glossary/labels/term%20synonymous)

Terms that are synonymous with primary terms but chosen to represent the primary entry position. These terms are listed in the glossary index but redirect to their corresponding primary term's definition.

#### [term dropped](https://github.com/content-strategy-forum/csf-glossary/labels/term%20dropped)

Term was proposed and discussed, but decision went against adding it to glossary for whatever recorded reason.

## Action state labels

When a term is not flagged in a resting state, it should have an _active_ state label. There are two types of action state labels:

* Collaborative-action state labels
* Self-action state labels

### Collaborative-action state labels

These labels are meant to attract collaborator attention and get input on the issue so to help move the collaborative situation forward (productively speaking) toward a resting status. Active state labels are:

* term proposed
* term challenged
* defintion challenged
* discussion needed

A given active state label must exist on an issue before any secondary labels can. 

#### [term proposed](https://github.com/content-strategy-forum/csf-glossary/labels/term%20proposed)

Use this label when proposing to add a new primary or synonymous term to the glossary. Before action can be taken on the proposal, it must be favored among collaborators either by majority rule (normally) or by a motioning process, as described in [[Collaborative decision-making]]. Either way, this label must initially be combined with the **discussion needed** and **term pending** labels.

#### [term challenged](https://github.com/content-strategy-forum/csf-glossary/labels/term%20challenged)

Use this label when you feel an existing glossary term (primary or synonymous) needs addressed in one of the following ways:

* You feel the term should be dropped from the glossary entirely.
* You feel the term should not be the primary entry.
* You feel the term name should be revised in some way.

This label must always be used in combination with the **discussion needed** label. It may also be used in combination with the **seconded** label if the decision process is following the _3-motion process_, as described in (Collaborative decision-making.)

#### [definition challenged](https://github.com/content-strategy-forum/csf-glossary/labels/definition%20challenged)

Use this label if you feel a given definition that already bears the **production ready** label needs challenged for any of the following reasons:

* The definition is incomplete. (Make clear what you think needs done.)
* The definition is incorrect. (Explain how it's wrong.)
* The definition could use better examples. (Indicate what examples would be better; provide URL.)
* The definition needs a figure, or a better figure than what exists. (At-mention @andrewn and @wion to get their creative attention on the matter.)
* The definition needs one or more better references. (Give URLs to the sources you think should be used and explain why.)
* The definition is generally okay but you want to tighten up a paragraph here and there. (Explain that you just want to wear the editor's hat on a couple things.)   

This label should be used in combination with the **discussion needed** label.

Typically it will be editors that reply to such challenges, and the challenges generally approved if they do in fact make the definition better. That's the mantra, "_It can always be better._"

**Note:** Regarding the last item in the list about general tighten up of text. Normally you would not have to challenge a draft to make this kind of change. It's only in this case when the issue is already flagged as **production ready**. Anytime a definition is not production ready, you can work on it freely by first adding the **definition claimed (7 days)** label. 

#### [discussion needed](https://github.com/content-strategy-forum/csf-glossary/labels/discussion%20needed)

The discussion needed label indicates there's a problem or gripe of some sort and the person wants to discuss it for a specific change. This could be used alone for some unforeseen reason, but it's usually used in combination with one or more other labels (e.g. **term challenged** and/or **definition challenged**).

### Self-action state labels

These labels are primarily in relation to the development of definitions. They indicate situations that do not require collaborative decision-making. Labels here include:

* definition blank
* definition claimed (7 days)
* defintion needs finished
* editor review needed

#### [definition blank](https://github.com/content-strategy-forum/csf-glossary/labels/definition%20blank)

This label should be on any term issue for which the term has been collaboratively approved for adding to the glossary, but no definition file has been created by anyone yet, or if the definition file exists but is still a blank template. The **term primary** label should appear on this issue too.

Any term having this label is open to a writer claiming it for 7 days to work on the initial content, in part or entirely, without intervention from other collaborators. 

If you decided to work on the initial draft of such a term, you would add the **definition claimed (7 days)** label and begin. 

#### [definition claimed (7 days)](https://github.com/content-strategy-forum/csf-glossary/labels/definition%20claimed%20%287%20days%29)

This means a writer has made a claim to work on the draft definition file without anyone else doing so. This prevents stepping on toes, while also limiting the writers ownership over a given draft. The writer has 7 days from the time of claim to make whatever changes they want. After 7 days, they must commit their changes and remove the label, whether finished or not. The writer can repeat the process, renewing for 7 more days, if desired. 

#### [definition needs finished](https://github.com/content-strategy-forum/csf-glossary/labels/defintion%20needs%20finished)

Different from the **definition blank** label. This one means the definition copy was started but not completed, or it lacks anything else (figure, references, metadata...) that would otherwise warrant the draft for editor review or be production ready.

#### [editor review needed](https://github.com/content-strategy-forum/csf-glossary/labels/editor%20review%20needed)

The editor review needed label indicates that a writer has committed changes and is awaiting editorial review by a second collaborator. The writer should make a comment in the issue to help editor understand the scope of what needs reviewed.

# Secondary labels

Secondary labels are those used in support of primary labels in some way. Secondary labels can not be used alone or they would not make any sense. (This is true for most primary labels too, but you have start with a primary label — appropriate to an objective — to know what additional labels are needed.)

Secondary labels include: term pending, seconded, and production ready. The first two are labels that support collaborative action leading to a resting state decision. The latter specifically supports the resting state label, **term primary**, and indicates the ultimate status desired.

## [term pending](https://github.com/content-strategy-forum/csf-glossary/labels/term%20pending)

This term must be added to an issue whenever the **term proposed** or **term challenged** labels are used.

## [seconded](https://github.com/content-strategy-forum/csf-glossary/labels/seconded)

The seconded label is only used in situations where the collaborative decision-making is done by a 3-motion process. See explanation in [[Collaborative decision-making]]. In that case, this label would be added when a second collaborator favored the proposal of someone making a proposal or challenge.

## [production ready](https://github.com/content-strategy-forum/csf-glossary/labels/production%20ready)

This label indicates the definition draft is sufficiently ready in all respects for live site use. The `publishing` status in the definition file's top matter can be changed from `false` to `true`. 

This does not mean the definition is thereafter untouchable. The glossary is rolling and always subject to improvement. It simply means the file has attained a state of collaborative development to be usable as a real-world reference. 

# Special case labels

We only have one label here, which is what required this category to begin with. We'll treat it conditionally for now.

## [term LoCS](https://github.com/content-strategy-forum/csf-glossary/labels/term%20LoCS)

Use this label to flag any term that is also a term used in the book, _Language of Content Strategy_. These terms are a low priority until it's decided how best to treat them in relation to the book. 

For some background on this situation, see [this discussion](https://discussion.csf.community/d/20), notably the section "An historical detail" in the head post.