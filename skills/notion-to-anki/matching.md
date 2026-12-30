# Matching a deck's own style

Read this when the user chose **Match the deck**, or when an update run finds matched notes. A matched note is written in the deck's style instead of the skill template. It keeps the skill's content rules (one fact per note, the facts worth remembering, the review step) and copies only the look.

## Infer the style

1. List the deck's own notes, without sub-decks: `"deck:<deck>" -"deck:<deck>::*"`. Note IDs are creation times, so the 20 highest IDs are the 20 newest notes. Read them with notesInfo.
2. Read off the style most of them share:
   - **Note type**: a cloze type, always.
     - If any of the 20 use a cloze type (the built-in Cloze, Notion Cloze or a custom one), take the one used most.
     - If none do (Basic only), take the built-in **Cloze**. Its prompt line is the Basic front, its blanks are the Basic back.
   - **Breadcrumb**: where it sits (its own field, or the first lines of the text), which levels it shows, and how each is written (brackets or not, `<br>` or `<div>`). Example: `[How to read a book]<br>[Chapter 13: How to read Practical Books]<br>` and then the section heading in plain text.
   - **Prompt**: how the question is put before the blanks (a heading-like line, then a blank line, then the answer).
   - **Blanks**: their size (a word, or a whole phrase), whether a list item is one blank with smaller blanks nested inside it, and the **hints**: none, choice hints like `::can / cannot`, or the kind of answer.
   - **Back field** (Back Extra for Cloze): what goes there, if anything.
   - **HTML**: the wrapping the text uses (`<div>`, `<br>`, lists written as `- ` lines).
3. Describe it to the user in 2–3 lines, for example: "Cloze; breadcrumb on the first lines of Text; one blank per phrase, no hints; nested blanks for list items; Back Extra mostly empty."

## Draft and write matched notes

- Use the inferred note type and look for every text note and table. Images still follow the skill's image rules.
- Rebuild the breadcrumb from this page in the deck's format, with the levels the deck shows.
- The back field always ends with `<a href="<page URL>">Open in Notion ↗</a>` as its last line, below anything else in it.
- Tag every note with the page's path tag and `notion::id::<page-id>`.
- A matched note has no Origin.
- Show the drafts for review as in step 6, in the deck's style.

## Update matched notes

Matched notes are found by `tag:notion::id::<page-id>`, then by the path tag (notes made before the ID tag existed). Without an Origin, compare each note's **fact** with the current page:

| On the page now | Proposal |
|---|---|
| the fact stated the same, or unsure | unchanged |
| the fact stated differently | **edit** in place, in the same style, keeping each deletion's number |
| the fact no longer stated | **suspend** its cards |
| page content no note covers | **new** matched notes, in the same style |

Treat a reworded sentence that still teaches the same answer as unchanged. A note with no `notion::id::<page-id>` tag or no Notion link gets them added (addTags, updateNoteFields on the back field); this changes no card.
