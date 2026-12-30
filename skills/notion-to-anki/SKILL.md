---
name: notion-to-anki
description: Turn a Notion page into Anki cards (cloze and image occlusion), or update the cards made from it after the page changed. Use when the user asks for Anki cards, flashcards or a deck from a Notion page, link or title.
argument-hint: <Notion page link or title> [deck:<name>] [with child pages] [with databases]
---

Turn one Notion page into Anki notes the user reviews before anything is added. Read the page with the Notion connector and write with the Anki connector (AnkiConnect); this skill uses no script and no token.

The goal is **zero manual work** for the user beyond approving drafts: Claude decides what is worth learning and writes every card.

## 1. Read the page

1. Find the page: fetch the link, or search Notion for the title and confirm the match if several pages fit.
2. Fetch it. Take from the result:
   - **page URL** (`https://app.notion.com/p/<page-id>`) and **page ID** (32 hex characters, no dashes);
   - **ancestor path** (the parent pages, top first) and the **page title**;
   - the content. If `truncated` or `unknown_block_ids` appear, fetch those blocks too, so the whole page is covered.
3. Include child pages (`<page>` tags) and databases (`<database>` tags) only when the user asked for them. Each child page is its own run of this skill, with its own breadcrumb, tag and Source.
4. Check Anki is reachable (list decks). If it is not, ask the user to start Anki with the AnkiConnect add-on, and stop.

## 2. Work out where the notes go

- **Breadcrumb**: the ancestor titles, then the page title, then the heading the content sits under. Written one level per line, each in brackets: `[AWS]<br>[S3]<br>[S3 Table]<br>[Storage type]`.
- **Deck**: the top level of the breadcrumb only (`AWS`); the page title when the page has no parent. A `deck:<name>` the user gives wins.
- **Tag**: one nested tag down to the page, headings left out: `notion::AWS::S3::S3_Table`. Replace spaces with `_`, drop characters other than letters, digits, `_`, `-`, then collapse repeated `_` into one and trim it from the ends (`Karpathy · karpathy-guidelines` → `Karpathy_karpathy-guidelines`).
- **Source**: the page URL. Every note has it.

## 3. Find what exists already

Search Anki for notes made from this page before drafting, and merge the results by note ID:

- `"note:Notion Cloze" "Source:*<page-id>*"`
- `"note:Image Occlusion" "Back Extra:*<page-id>*"`
- `tag:notion::id::<page-id>`, then the page's path tag (`tag:notion::AWS::S3::S3_Table`). Those found here that are not Notion Cloze or Image Occlusion are **matched notes**: notes written in a deck's own style (step 4), with no Source or Origin field.

None found → **first run**: draft everything (step 5).
Some found → **update run**: read them (notesInfo). For matched notes, follow the update section of [matching.md](matching.md). For the others, compare each note's **Origin** (the hidden source excerpt, see below) with the current page. Several notes can share one Origin, so judge each note by the **fact it tests**:

| On the page now | Proposal |
|---|---|
| Origin present word for word | unchanged: leave it, list it as a count only |
| Origin changed, the note's fact still stated the same | refresh Origin only; the cards stay as they are |
| Origin changed, the note's fact stated differently | **edit**: rewrite the note in place (keeps review history) |
| the note's fact no longer stated | **suspend** its cards (never delete) |
| page content no note covers | **new** notes, drafted as in step 5 |

When editing a note, keep each existing deletion's number (`c1`, `c2`, …) on the same fact or cell, and give added parts the next free numbers: a number is a card, so renumbering moves review history onto the wrong card.

## 4. Pick the style

The style decides the note type and the look of text cards; images always follow step 5.

- **Update run**: keep the style of the page's existing notes, for new notes too. Matched notes → [matching.md](matching.md). No question.
- **First run into a missing deck, or a deck holding only this skill's notes** (`"deck:<deck>" -"deck:<deck>::*" -tag:notion::*` finds nothing): the **skill template** (step 5). No question.
- **First run into a deck with other notes**: infer the deck's style from its 20 newest notes, as [matching.md](matching.md) says, and describe it in 2–3 lines. Then ask the user to choose **Skill template** (recommended: Notion Cloze, breadcrumb in its own field, a hint on every blank, a Notion link) or **Match the deck**. Ask on every such run; the choice is not stored. With **Match the deck**, draft and write as [matching.md](matching.md) says.

## 5. Draft the notes

Every text card is a **cloze**: one note per fact, a cloze deletion for each sub-part, so one note yields several cards. Aim for the facts worth remembering; leave out examples, asides and anything another note already tests. Before showing drafts, state the rough count ("~18 notes, ~40 cards").

### Text facts → "Notion Cloze"

Fields: Text, Context (breadcrumb), Extra, Source, Origin.

- Every deletion carries a **hint** naming the kind of answer, never part of it (no letters, length or synonym): `{{c1::443::number}}`, `{{c2::TCP::protocol}}`.
- Extra: a short line of background only when it helps the answer make sense; otherwise empty.
- Origin: the exact source text from the page that the note was made from, copied verbatim (markdown as fetched). It is stored, never shown, and is how a later run detects edits.

### Tables → one "Notion Cloze" note per table

- Text: the table as an HTML `<table>`. Keep the header row and the first column visible; wrap every other cell in its own deletion `{{cN::value}}`, numbered left to right, top to bottom. Cells get **no hint**: the visible headers already say what is asked.
- Context: the breadcrumb, ending with the heading above the table.
- Origin: the table as fetched.
- Skip a table that only lays out a page (no facts in it).

### Images → "Image Occlusion" (Anki's built-in note type)

Only images that are the thing to learn (diagrams, labelled charts). Skip decorative ones.

1. Get the image: an `https://` source is used as is; a `notion-file-block://` source needs a signed URL from the Notion file tools first (it expires within the hour). Download it to a temporary folder and view it.
2. Store the downloaded file in Anki with storeMediaFile (by path), named `notion-<page-id>-<n>.<ext>`.
3. Place one rectangle over each label worth learning, as fractions of the image's width and height (0 to 1, four decimals). Mode is **hide one, guess one**: no `oi` attribute. Number left to right, top to bottom:
   `{{c1::image-occlusion:rect:left=.0449:top=.3142:width=.2812:height=.1355}}<br>{{c2::image-occlusion:rect:...}}`
4. Fields:
   - Image: `<img src="notion-<page-id>-<n>.png">`
   - Header: the breadcrumb, plus the image's caption as a last line when it has one. **Never empty**: with no heading and no caption, write a short title from the image and the text around it.
   - Occlusion: the rectangles.
   - Back Extra: `<a href="<page URL>">Open in Notion ↗</a>` (this note type has no Source field).
   - Comments: the Origin: the image source URL and its caption, verbatim. Not shown on the card.

## 6. Review with the user

Show the drafts as a numbered list, grouped by heading: the cloze text with hints, tables in short form, images as their header plus the list of labels to be masked. For an update run, show only edits (old → new), suspensions and new notes, plus the unchanged count.

The user approves, drops or rewords by number. Apply their changes and show the changed items again; nothing is written to Anki until the user approves the whole list.

## 7. Write to Anki

1. If the run uses "Notion Cloze" and it is missing, create it exactly as in [note-type.md](note-type.md).
2. Create the deck if missing.
3. Add the notes (addNotes, at most 100 per call), each with the tag. Report any skipped as duplicates.
4. Update run: rewrite edited notes in place (updateNoteFields, all changed fields including Origin), and suspend the cards of removed ones.
5. Open each new image occlusion note in Anki's editor (guiEditNote), one at a time, so the user can nudge any mask that is off.

Finish with a short report: notes and cards added, edited and suspended, the deck, and the tag to search for them (`tag:notion::AWS::S3::S3_Table`).
