# notion-to-anki

A Claude Code skill that turns a Notion page into Anki cards, and keeps them
in step when the page changes.

- **Cloze cards for every fact**, one note per fact with a deletion per
  sub-part, each with a hint (`{{c1::443::number}}`).
- **Tables** become one cloze note whose cells are hidden one at a time,
  with the header row and first column left visible.
- **Diagrams** become Anki's built-in image occlusion cards (hide one,
  guess one), always with a title.
- **Context on the card, not in the deck tree**: the card shows where the
  fact lives (`[AWS]` `[S3]` `[S3 Table]` `[Storage type]`), the deck is just
  the top level (`AWS`), and a nested tag (`notion::AWS::S3::S3_Table`)
  lets you search any level.
- **A link back to Notion** on every card.
- **You review every draft** before anything is added.
- **Run it again after editing the page**: edited facts are rewritten in
  place (review history kept), removed ones are suspended, new ones added.

## Requirements

- [Claude Code](https://claude.com/claude-code) with the **Notion**
  connector.
- **Anki** 23.10 or newer (for image occlusion) with the
  [AnkiConnect](https://ankiweb.net/shared/info/2055492159) add-on, running
  while you use the skill.
- An **Anki MCP server** that talks to AnkiConnect, for example
  [`@ankimcp/anki-mcp-server`](https://www.npmjs.com/package/@ankimcp/anki-mcp-server):

  ```bash
  claude mcp add anki -s user -- npx -y @ankimcp/anki-mcp-server --stdio
  ```

No Notion token is needed: the skill reads pages through the connector.

## Install

```bash
claude plugin marketplace add Rayleigh0328/notion-to-anki
```

```bash
claude plugin install notion-to-anki@notion-to-anki
```

## Use

```
/notion-to-anki https://www.notion.so/your-page
/notion-to-anki "S3 Table" deck:Cloud
/notion-to-anki https://www.notion.so/your-page with child pages
```

Or just ask: "make Anki cards from my S3 Table page".

On first use the skill creates a **Notion Cloze** note type (fields
Text, Context, Extra, Source, Origin). *Origin* holds the page text a note
was made from; it is never shown, and is how a later run spots what changed.
Restyle the note type in Anki as you like; the skill leaves an existing one
alone.

## Matching an existing deck

When the target deck already holds cards you made yourself, the skill
describes their style (note type, where the breadcrumb sits, blank size,
hints) and asks whether to use its own template or match the deck.
Matched cards copy the look of the deck's 20 newest notes, are always cloze,
end with an "Open in Notion ↗" link, and carry a `notion::id::<page-id>` tag
so a later run can still update them after the page is renamed. They have
no *Origin* field, so a later run compares each card's fact with the page
and leaves it alone when unsure.

## Limits

- Links point to the page, not to the exact paragraph: the Notion connector
  does not expose block IDs.
- Image masks are placed by Claude looking at the image; the skill opens each
  new image card in Anki's editor so you can nudge a mask that is off.
- Databases and child pages are read only when you ask.

## License

MIT
