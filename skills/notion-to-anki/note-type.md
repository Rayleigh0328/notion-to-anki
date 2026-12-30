# "Notion Cloze" note type

Create it with createModel, exactly as below, when it is missing. When it exists, use it as it is: the user may have restyled it.

- modelName: `Notion Cloze`
- isCloze: `true`
- inOrderFields: `Text`, `Context`, `Extra`, `Source`, `Origin`. Text comes first because Anki checks duplicates on the first field: with Context first, every second note under the same heading is skipped as a duplicate.
- Source holds the plain page URL; the template turns it into a link. Origin is never shown.
- createModel may warn that `{{#Context}}`, `{{text:Source}}` and similar "are not in inOrderFields". These warnings are harmless: they come from section and filter syntax.

cardTemplates, one template named `Cloze`:

Front:

```html
{{#Context}}<div class="context">{{Context}}</div>{{/Context}}
<div class="text">{{cloze:Text}}</div>
```

Back:

```html
{{#Context}}<div class="context">{{Context}}</div>{{/Context}}
<div class="text">{{cloze:Text}}</div>
{{#Extra}}<div class="extra">{{Extra}}</div>{{/Extra}}
{{#Source}}<div class="source"><a href="{{text:Source}}">Open in Notion ↗</a></div>{{/Source}}
```

css:

```css
.card { font-family: -apple-system, "Segoe UI", sans-serif; font-size: 20px; line-height: 1.5; text-align: left; color: #1f1f1f; background: #fff; max-width: 680px; margin: 0 auto; padding: 0 12px; }
.context { font-size: 14px; color: #787774; margin-bottom: 14px; line-height: 1.4; }
.cloze { font-weight: 600; color: #2e75cc; }
table { border-collapse: collapse; margin: 6px 0; }
th, td { border: 1px solid #d9d9d6; padding: 4px 10px; }
th { background: #f7f7f5; }
.extra { margin-top: 14px; font-size: 16px; color: #555; }
.source { margin-top: 18px; font-size: 13px; }
.source a { color: #787774; }
.nightMode .card, .night_mode .card { color: #e6e6e6; background: #191919; }
.nightMode th, .night_mode th { background: #2a2a2a; }
.nightMode th, .nightMode td, .night_mode th, .night_mode td { border-color: #444; }
```
