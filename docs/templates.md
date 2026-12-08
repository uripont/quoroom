# Report templates

A template describes a kind of report: its sections and items, numbering, cover and page text, the roles on a report, and how approval is reached. Templates are data, so nothing about a particular template is built into the code. The schema lives in [`packages/domain/src/template.ts`](../packages/domain/src/template.ts) and the validation rules in `packages/domain/src/template-validation.ts`. Those files are the source of truth for exact field names.

## How to build a template

### In the app

Template editors (a capability given in **People**) open **Templates**. Built-in templates cannot be edited, only copied.

- Start a new blank template, or copy an existing one into a draft.
- Fill in the draft's panels: about the template, roles and approval, numbering, sections and items, conclusion, early ending (branching), cover, and contents, page numbers and header and footer.
- Problems appear under the field they concern. **Save draft** keeps a draft with problems. **Preview** makes a sample report with invented content.
- **Publish** shows what changed since the previous version, then publishes it. A published version never changes. New reports use the latest published version, and existing reports keep the one they started with. Further changes go into a new draft.
- **Retire** hides a template from new reports and **Restore** brings it back. Nothing is deleted.

### Concepts

- **Roles.** One drafting role can edit and publish. Reviewing roles can comment and vote. At least one role votes, and each voting role has an approval rule: all voters, a minimum number, or a majority.
- **Sections.** Sections nest. Numbered sections need a numbering level for each depth. Only subsections can repeat. Front matter (such as a cover or contents) comes first and is unnumbered.
- **Items.** Each item is required, optional, or optional with a reason, and has a type: text, date, select, people, rich text, case-file value, signature, or a repeated entry. A select option can be an end answer that stops the report early.
- **Header and footer text** can use the tokens `{page}`, `{pages}`, `{case}` and `{title}`.

### The JSON shape, for built-in templates

A built-in template is a `Template` value in `packages/domain/src/builtin-templates.ts`, written with the helpers in `template-builders.ts`. The example below is trimmed for illustration. It leaves out the schema and template version fields, which `template.ts` defines.

```json
{
  "id": "example-review",
  "name": "Example review",
  "shortName": "example",
  "caseReferenceLabel": "Case reference",
  "numbering": [
    { "style": "arabic", "suffix": "." },
    { "style": "letters", "letterCase": "lower", "suffix": ")" }
  ],
  "roles": [
    { "id": "authors", "name": "Authors", "kind": "drafting", "view": "full",
      "permissions": ["edit", "share", "publish", "manage_people", "comment_drafts", "reply"] },
    { "id": "committee", "name": "Committee", "kind": "reviewing", "view": "redacted",
      "permissions": ["comment", "vote"], "approval": { "kind": "all" } }
  ],
  "sections": [
    { "id": "findings", "title": "Findings", "requirement": "required",
      "frontMatter": false, "numbered": true, "items": [],
      "sections": [
        { "id": "finding", "title": "Finding", "requirement": "required",
          "frontMatter": false, "numbered": true, "repeat": { "min": 1 },
          "sections": [],
          "items": [{ "id": "facts", "label": "Facts", "requirement": "required", "type": "rich_text" }] }
      ] }
  ],
  "pageNumbering": "continuous",
  "furniture": { "footer": "Confidential, {case}, page {page} of {pages}" }
}
```

Two built-in templates ship, for the intake (initial assessment) and the investigation report. They are defined in `builtin-templates.ts`.

### Shipping a new or changed built-in template

1. Add it to `BUILT_IN_TEMPLATES` in `builtin-templates.ts`. Environments import built-in templates only when absent, by ID and version, so a change to a published template must come with a new version.
2. Regenerate the import file with `pnpm --filter @quoroom/api templates:sql`, then run `pnpm check`. The tests validate every built-in template and fail if the seed file is out of date.
3. Deploy. See [hosting.md](hosting.md).

## See also

[architecture.md](architecture.md), [development.md](development.md) and [operating.md](operating.md).
