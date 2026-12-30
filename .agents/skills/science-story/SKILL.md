---
name: science-story
description: Turning results into a clear story with real-life meaning, in text, figures and maps. Use when outlining or writing a report, manuscript, summary or talk, and when making a figure for a reader.
---

# Science story

Start only from results the maintainer has understood. Afterwards, check the text with `science-review`.

## Find the message

- Write the main message in one sentence without jargon. If that fails, the result is not yet understood.
- Say what it means for a real animal, place or decision, and only as far as the evidence reaches.
- Agree the message and outline with the maintainer before writing.

## Build it in layers

1. **Story:** the question, what we found, how sure we are and what it means.
2. **Steps:** how raw data became that conclusion, and what could go wrong.
3. **Record:** tables, checks, failed attempts and code.

Keep everything, but not everything in the story. A limit that changes the conclusion belongs in the story, never only in the record.

## Sections of an article

For a manuscript, follow `.agents/skills/science-story/references/article-course.md`: the maintainer's
writing course and a few writing-centre handouts, as checks for the title,
Abstract, Methods, figures and tables, Results, Introduction, Discussion,
how they fit together, citing and language. Read the part for a section before drafting or revising it,
also for a small edit. The independent reader in `science-review` gets the
same rules, so writer and reader judge by one standard.

## Fit the reader

| Reader | Lead with |
|---|---|
| Nature manager | What to do differently, where, and when not to rely on it |
| Ecologist | Which data and method suit their question, and why |
| Climate or data scientist | Method, validation and uncertainty |

The evidence and its certainty stay the same for everyone. Only the order, detail and words change.

## Write simply

- One idea per paragraph, its main point first. Short sentences and familiar words.
- Explain a term before using it. Use one name for one thing, even when that repeats a word.
- Give a number something to compare with, such as "3 days, about half the usual difference between years". For a slope or ratio, give the simple reference cases (for example "no response" and "full response") or one worked example.
- Introduce every analysis, test or check in one or two plain sentences, saying what it does and why, before its numbers. Readers do not know in advance what was done.
- Follow one real example, such as a station or an animal, from data to meaning. Say whether it is typical.

## Page format

- A report is an A4 portrait PDF that reads as a document: flowing text, real tables, captions under figures. It is not a set of slides.
- A manuscript follows the journal's format, usually a .docx for submission, with a PDF of each version for reading.
- The technical guide is an A4 PDF too, made from the same source as the online version.
- Make slides only when the maintainer asks for a presentation.

## How a document is built

The same in every science repo. The `project` skill names only the paths and the build command.

- **One source.** Each report, guide or manuscript is Markdown in the repo. Its PDF, and a manuscript's .docx, are built from it by a script in the repo, never edited by hand. The online text and the PDF therefore show the same pages.
- **Figures in the text.** Each results section carries its own figure, next to the text it supports, as an image in the Markdown followed by an italic caption paragraph. A document with only tables, or with its figures gathered at the end, is not finished.
- **Figures from scripts.** A script draws every figure from the result tables, and saves the numbers it plotted beside it as CSV. Change the script, not the picture.
- **Printing.** A report is printed to A4 by headless Chrome or Chromium from the HTML of its Markdown. A manuscript's .docx is built with a library, so that journal styles and tracked changes stay possible.
- **Versions.** Every version the maintainer reads is built anew and kept under its own name, with its own file in the feedback log (`science-review`). Built files stay out of Git when they can be rebuilt and are large.

## Figures and maps

For a manuscript, the figure and table rules of `.agents/skills/science-story/references/article-course.md` apply as well.

- One message per figure, stated in its title. A reader should understand it without the text.
- Label directly, with units. Show the uncertainty and sample size.
- Use colours that colour-blind readers can tell apart.
- Give panels that are compared the same scale. Say so when an axis does not start at zero and that could mislead.
- On a map, mark where data are missing, untested or unreliable. Fine detail must not suggest more accuracy than there is.
- Look at the finished figure at its real size before using it.
