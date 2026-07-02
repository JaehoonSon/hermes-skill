# `hermes templates`

Manage designed email templates — the reusable branded shell (header, footer, theme, and an AI content slot) that campaign emails render inside. Triggers pick a template via `email_template_id`, or fall back to the org's default template.

## Email modes — the FIRST decision

Before designing anything, decide **how emails should render at all**. The org has one of three modes (`hermes templates mode <mode>`; shown by `templates list`), and each trigger can override it (`hermes triggers update <id> --template-mode <mode>`):

| Mode | What recipients get | Template involved? |
|---|---|---|
| `plain_text` | Text only — **no HTML at all** | No |
| `simple_html` | The AI-drafted body in a minimal clean HTML wrapper | No |
| `designed_template` | The body rendered inside a designed template's AI slot | Yes — the trigger's template or the org default (must be published) |

**When the user asks for "plain text", "no HTML", "simple", or "minimal" emails — that is a mode switch, not a design task.** Don't reach for `templates design`; run `hermes templates mode plain_text` (org-wide) or `triggers update <id> --template-mode plain_text` (one campaign). The designer only matters in `designed_template` mode.

Two gotchas:
- Creating the org's **first** template (including via `design`) automatically makes it the default and flips the org to `designed_template` mode. If that's not what the user wants, switch the mode back — the template keeps existing, unused.
- Switching **to** `designed_template` requires at least one published template (CONFLICT otherwise).

## Mental model

- **Draft-then-publish.** Every write (create, update, AI design) lands on the `draft_*` columns. Live sends keep using the last published version until a publish promotes the draft. Nothing you do to a template affects real email until you publish.
- **`design_json` is a strict IR, not HTML.** Templates are stored as an `EmailDesignDocument` (version `"1.0"`) — a validated node tree with theme/settings. Hand-authoring a whole document is error-prone and rejected on any structural issue.
- **Two edit paths — pick by intent.** For creation and aesthetic work ("make it feel premium"), use `templates design`: the AI designer produces a valid document with the org's brand context applied server-side. For mechanical changes you can name precisely ("change this button's text", "set the accent color"), use **edit operations** — surgical, deterministic, instant, no LLM: read the node outline (`draft_structure` in `show`), then send `update_text` / `update_style` / `update_theme` / … ops targeting node ids.
- **One default per org.** The default template is the fallback for triggers without an explicit template. The org's **first** template automatically becomes the default; archiving down to a single remaining template promotes it.
- **Publish has a quality gate.** Publish-time validation is stricter than save: the document must contain the AI content slot and unsubscribe element. A draft can be saved in any valid state; it just won't publish until it passes.

## Fields

A template maps 1:1 to a row in the `email_templates` table.

| Column | Type | Settable | Notes |
|---|---|---|---|
| `id` | uuid | ✗ | Primary key. |
| `org_id` | uuid | ✗ | Resolved from the linked org / `--org`. |
| `name` | text | `create` / `update --name` | Display name. |
| `design_json` | jsonb | via `publish` only | The **published** EmailDesignDocument. |
| `preview_html` / `preview_text` | text | ✗ (rendered server-side) | Rendered from the published document. |
| `draft_design_json` | jsonb | `create` / `update --file` / `design` | The editable draft document. |
| `draft_preview_html` / `draft_preview_text` | text | ✗ (rendered server-side) | Rendered from the draft on every save. |
| `is_default` | boolean | via `set-default` | Org-wide fallback template. At most one per org. |
| `published_at` | timestamptz | via `publish` | `null` = never published (draft-only template). |
| `archived_at` | timestamptz | via `archive` | Soft delete; archived templates disappear from every list. |
| `created_at` / `updated_at` | timestamptz | ✗ | |

### Canonical JSON shapes

List item (from `templates list`):

```json
{
  "id": "tpl_...-uuid",
  "name": "Product update",
  "is_default": true,
  "published_at": "2026-07-01T20:00:00.000Z",
  "has_unpublished_changes": false,
  "created_at": "2026-07-01T19:00:00.000Z",
  "updated_at": "2026-07-01T20:00:00.000Z"
}
```

Detail (from `templates show`) adds `design_json`, `draft_design_json`, the four preview fields, `draft_structure` — a compact node outline for targeting edit operations:

```json
"draft_structure": [
  { "id": "node-hero", "type": "section", "children": [
    { "id": "node-h1", "type": "heading", "text": "{{ai_content}}" },
    { "id": "node-cta", "type": "button", "text": "Open dashboard" }
  ]},
  { "id": "node-footer", "type": "footer", "locked": true }
]
```

— and usage:

```json
"usage": {
  "is_default": true,
  "trigger_count": 2,
  "trigger_names": ["Churn risk", "Power users"],
  "draft_email_count": 3,
  "sent_email_count": 41
}
```

`has_unpublished_changes` is the tell that a publish is pending — true whenever the draft differs from the published version (or the template was never published).

## Subcommands

### `hermes templates list`

All active (non-archived) templates, default first.

### `hermes templates show <id>`

Full detail including both documents, previews, and usage.

### `hermes templates design "<prompt>" [--template <id>] [--no-save]`

**The preferred way to create or restyle a template.** Describe what you want; the AI designer produces a valid document with brand context applied.

```
hermes templates design "Dark, minimal product-update shell with one AI body slot"
hermes templates design "Make the header banner slimmer" --template tpl_…   # iterate on its draft
```

- Without `--template`: designs from scratch and **creates a new unpublished template**.
- With `--template <id>`: iterates on that template's current draft and saves the result back to its draft.
- `--no-save`: returns the document + preview without persisting anything.
- This is an LLM generation — expect ~30–90 s.

### `hermes templates create --name <name> --file <design.json>`

Expert path: create from a complete `EmailDesignDocument` you already have (e.g. exported via `show` from another org's template). Validated strictly; any structural issue is a `VALIDATION_FAILED` with the specific problem. `--file -` reads from stdin.

### `hermes templates update <id> [--name] [--operations <ops.json>] [--file <design.json>] [--publish] [--default]`

**The single mutation command** (wire: `PATCH /templates/<id>`). All parts optional and composable; they run in order: rename → edit draft → publish → set-default.

`--operations` is the primary edit path — a JSON array of surgical operations applied to the draft:

```json
[
  { "type": "update_text",  "targetId": "node-cta", "text": "See what's new" },
  { "type": "update_style", "targetId": "node-cta", "style": { "backgroundColor": "#16a34a" } },
  { "type": "update_theme", "themePatch": { "colors": { "primary": "#16a34a" } } },
  { "type": "delete_node",  "targetId": "node-promo" },
  { "type": "insert_node",  "parentId": "node-hero", "afterId": "node-h1", "node": { … } }
]
```

Types: `update_text` · `update_attrs` · `update_style` · `update_theme` · `update_settings` · `insert_node` · `delete_node` · `move_node` · `duplicate_node` · `decompose_node` · `convert_node`. Target ids come from `show` → `draft_structure`. Operations apply in order; a bad target fails the whole call with a specific `VALIDATION_FAILED` (nothing is half-applied). Deterministic and instant — no LLM involved.

`--file` replaces the entire draft document (exclusive with `--operations`; prefer operations — full documents fetched through truncating transports can be silently incomplete).

Combine with `--publish` to edit and go live in one call.

### `hermes templates publish <id>`

Sugar for `update <id> --publish`: promote the draft to the live published version. If this template is the org default (or a trigger references it), subsequent campaign emails render with it immediately. **This is the only operation that affects real sends.**

### `hermes templates set-default <id>`

Sugar for `update <id> --default`: make a **published** template the org-wide default (unsets the previous default in the same transaction) and switch the org's email mode to `designed_template`.

### `hermes templates archive <id> [--clear-default] [--replacement <id|none>] --confirm`

Soft-delete. The server refuses (CONFLICT) until you decide the fallout:

- Archiving the **default** template requires `--clear-default`.
- Archiving a template that **triggers still use** requires `--replacement <template-id>` (re-point them) or `--replacement none` (detach them — they fall back to the org default).

## Notes for agents

- **Pick the edit path by intent.** Mechanical change you can name (`update_text`, a color, a swap)? Use `update --operations` — instant and precise. Aesthetic or structural redesign? Use `design` — the inner designer owns brand fit and email-client-safe layout. You never need to author the document IR from scratch; reserve `create`/`update --file` for copying an existing valid document.
- **Nothing goes live without `publish`.** Design/create/update are always safe to run — they produce unpublished drafts. Confirm with the user before `publish` or `set-default` on an org that is actively sending.
- Check `usage` before archiving — `trigger_names` tells you exactly which campaigns are affected.
- The template shell is brand chrome around a per-recipient AI body: the personalization lives in the trigger's `email_prompt`; the template controls layout, colors, header/footer. Don't put campaign copy in the template.
- Quality bar and editor constraints for generated shells: [template-design.md](../template-design.md) and [email-design-patterns.md](../email-design-patterns.md).

## Common errors

| Code | Meaning | Hint |
|---|---|---|
| `VALIDATION_FAILED` | `design_json` isn't a valid EmailDesignDocument | Use `templates design` instead of hand-building the IR |
| `VALIDATION_FAILED` (operation message) | An edit operation's target id doesn't exist / payload invalid | Re-read `show` → `draft_structure`; ops apply in order, so an earlier delete can invalidate a later target |
| `CONFLICT` "…legacy format that operations can't edit" | Draft predates the current document format | Regenerate via `templates design --template <id>` |
| `CONFLICT` "Choose how to replace the default template first" | Archiving the org default | Add `--clear-default` |
| `CONFLICT` "Choose how to update triggers that use this template" | Triggers reference it | Add `--replacement <id>` or `--replacement none` |
| `CONFLICT` "Template draft is empty" | Publish with no draft saved | Save a draft first (`design` / `update --file`) |
| `NOT_FOUND` "Published template not found" | `set-default` on a never-published template | `templates publish <id>` first |
