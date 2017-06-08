This document contains a style guide for guidelines (i.e. FAQs and exemplars).


# Overall

- The document should contain a *teaser figure*: an annotated plot that explains the concept in the title of the guide. The first figure should be as self-contained and self-explanatory as much as possible.
    - *Should we say this should be generated from a hidden chunk of R code? That would make it easier to edit, but also a little more annoying to develop depending on the complexity of the figure. ---Matt*

- The document should include an auto-generated floating table of contents for navigation.

- Internal links should be created by adding a concise id to a heading (by appending `{#some_id_name}` to it) and linking to that id. Do not use auto-generated ids, as they will break if the heading text changes.


# FAQs

- **Should be addressed to both authors and reviewers.** Thus "you" is avoided since it's ambiguous.

- **Should focus on the "what"** (what are the accepted practices?) **rather than the "how"** (how to do things?).
    - The "what" often admits multiples possible approaches: there's rarely a single way to do things. "How" can be too specific / prescriptive; defer such details to exemplars, which show *one* way to do things rather than *the* way to do things.
    - This also keeps the FAQ brief and high-level.
    - Nevertheless some approaches are better than others, and there is room to point this out.

- **Should use external references as much as possible.** 
    - Avoid original content. Cite (almost) every claim.
    - Use quotes as backup, set in blockquotes (a new line starting with `>` in markdown).
    - Citations should try to be specific where possible: cite page numbers for papers and chapters for books (book page numbers can change from edition to edition).

- **Should briefly define terms when it helps.**

- **Should be as compact as possible.** Avoid repetitions, redundancies, and lengthy explanations (use refs instead).

- **Should support random access.** Some readers may read only a specific section, instead of reading the entire FAQ. Therefore, **include links to relevant exemplars in each FAQ section.**

- **Should support sequential access.** Some readers may wish to read the FAQ in sequence, so order questions logically.


# Exemplars

- Should start by giving a **concrete context of a study with research question**.

- **Exemplars should be exemplars.** Do not include two ways of doing things if one is clearly more applicable to the given data or research question. However, sometimes there is a partial ordering on what is an exemplar; e.g. approach A and B are equally okay. In this case you may include both in an exemplar, with explanation.

- **Some guidelines may need anti-exemplars.** This may be example analyses that embody some common mistake. Anti-exemplars **must** have some corresponding exemplar with a link indicating the correct way to analyze the same dataset.

- **Should include blockquotes for text to include in the paper.**

- **Should put graphical presentation before textual presentation.** Or at least, the preferred presentation first. 

- **Should be designed for random access *of* exemplars, but not *within* exemplars.** We should not encourage people to cherry pick single code chunks, but rather to understand the context in which the analyses are conducted. This implies:
    - Exemplars should be informative but concise, so they are more likely to be read completely.
    - We should cut down on boilerplate code where possible.
    - Exemplars should not use localized library loading beyond their setup chunk. Rather, they should include a single chunk where someone can see all the libraries they would need to ensure are installed to run the entire code, so they can install them all at once.


## Basic outline of an exemplar

This basic structure will not always apply exactly, but should be close:

1. Setup chunk
1. Main Scenario: when to use analysis, a study design + research question, the data
1. Analysis
1. How to report
1. [optional] Alternative scenarios


## Code style

### Setup chunk

- Setup chunk should have warnings and messages disabled for concise output, and should be named "setup_n" for exemplar *n* in a document.

- If only a single function or two is needed from a package (or if the package has the bad behavior of clobbering the namespace), use import::from() instead of library() to load the functions needed. Otherwise, with exception for common packages with a large set of functions (e.g., tidyverse), include a comment indicating the functions the library loads in the setup chunk.

- Boilerplate not necessary for the gist of the code should be put after the setup chunk in a hidden "boilerplate_n" chunk.

### All code

- All code chunks should be named

- Prefer multiple lines with piping over compact but more difficult to read one-liners when it comes to function composition.

- Output of code should generally have some explanation of it.
