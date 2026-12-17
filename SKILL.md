---
name: drupal-editor-first
description: Build, refactor, migrate and review Drupal sites with native content modelling, reusable components and straightforward editorial workflows. Use for Drupal blocks, Paragraphs, Views, Media, menus, theme templates and redesigns where content preservation and ease of editing matter.
---

# Drupal editor-first

Deliver a Drupal site that editors can maintain through the CMS. This skill encodes lessons from an iterated university-site rebuild, including the author's preferences. Treat those preferences as defaults when this skill is selected; explicit user instructions and the target project's established decisions take precedence.

## Start with evidence

Inspect the installed Drupal version, Composer dependencies, custom theme/modules, active configuration and relevant content before claiming how a page works. Exported configuration can be stale. Identify the actual placed block, entity, field, display and template responsible for the requested output. A page URL or a familiar card design does not prove its content type or ownership.

For a redesign, compare the original page's layout, interactions, menus, images and downloads. Inspect raw markup or the rendered browser when text extraction omits sidebars or collapsible sections. Preserve useful original grouping and familiar navigation, while improving readability. Do not turn every page into cards, accordions, filters or a new landing page.

Work page by page when requested. Honour review checkpoints. For questions such as “confirm”, “why” or “discuss”, inspect and answer before changing the site. Explain a material content-model change when it affects the editor's workflow; ask only when the intended model is genuinely unresolved.

## Choose the smallest reusable model

| Need | Preferred starting point |
| --- | --- |
| Ordinary narrative information | One formatted Body field with headings and managed Media |
| Placeable, reusable page section | Custom content block in a named theme region |
| Repeated editable items owned by a section | Paragraph items nested in that block |
| Independent records with URLs, publishing or filtering | Content entities/content types with appropriate fields |
| Lists, category grouping, sorting and item limits | Views, often with multiple displays of one View |
| Shared categories | Taxonomy reference fields with dropdown widgets |

These are decision criteria, not a mandate to convert everything. Preserve an approved structured model where it helps: hero slides, resources, scholarships grouped by country, galleries and genuine repeated items. If an editor wants prose in one field, do not split every heading into a paragraph item. If they want addable links, use actual Link fields/items rather than asking them to arrange links in prose.

Reuse before creating a bundle or template variation. Staff and past deans can share a staff model, category and card view mode, with different View displays. Reuse a block **type** for separately owned collections; reuse the same block **instance** only when editing it should update every placement. Prefer a common accordion component for compatible content; keep editor structure and public disclosure behaviour separate.

For modelling, editor controls and links, read [content-and-editing.md](references/content-and-editing.md).

## Keep Drupal responsible for Drupal behaviour

- Use entity/configuration APIs and supported modules. Do not patch core, contributed code or vendor CSS to achieve a theme change.
- Keep content and links editable. Configure View limits and pagination in Views; never hide excess results with CSS or a Twig slice as a substitute.
- Use managed files and Media for editorial assets so editors can find, replace and reuse them. Theme-owned decorative assets may live in the theme.
- Place blocks through native Block layout and render regions normally. Diagnose visibility, access, revisions and cache metadata when a block disappears; do not force-render it as a workaround.
- Preserve native contextual links, attributes and render arrays. Verify that the pencil edits the content the user expects and is not covered by a card link.
- Keep public styling scoped. Preserve core/admin messages, local tasks and contextual controls unless explicitly asked to customise them.
- Verify Twig suggestions against the installed system. A plausible filename is not proof that Drupal discovers it.

For files, Twig and rendering, read [theme-and-design.md](references/theme-and-design.md).

## Apply the author's design defaults deliberately

Use Bootstrap when a base theme is being chosen for this author's projects; preserve the chosen major version and existing subtheme when editing. Public body defaults are Inter, 16px, line-height 1.6 and `-webkit-font-smoothing: antialiased`. Headings and compact components may need documented exceptions; never claim every element inherits a setting without checking overrides.

Prioritise consistent content widths, spacing, menu hit areas and readable layouts beside sidebars. Full-width hero regions are an intentional exception. Use blue or light-background hover states rather than decorative gold lines. Keep ordinary reading content still; use brief, restrained motion for disclosures or selected visual elements and respect reduced motion.

Open links in the current tab by default. Link arrows communicate a chosen component convention, not a new-tab instruction. Confirm ambiguous exceptions instead of guessing.

For this project's optional brand values and context, read [ipo-example.md](references/ipo-example.md) only when adapting IPO or using it as an example. Do not apply IPO's colour, routes or content organisation automatically to another site.

## Verify the real result

After an appropriate cache rebuild, verify the requested page as a visitor and, for editorial changes, as an editor with relevant permissions. Check actual rendered content, item counts, links, contextual controls and responsive layout. A successful config import or screenshot alone does not prove the editing workflow works.

Before declaring migration complete, compare text, links, images, documents and grouping against the source. Preserve old dates/content when requested; do not silently editorialise. Never call selected samples a complete migration.

For content conversions, deletion and migration audits, read [migration-and-verification.md](references/migration-and-verification.md).

Report what changed, how editors update it, what was checked and any remaining limitation. Keep an understandable structural-change record and URL/menu mapping in the project's established documentation. Update superseded instructions so editors are not left with conflicting workflows.
