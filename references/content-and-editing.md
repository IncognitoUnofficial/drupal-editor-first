# Content architecture and editing

## Choose ownership before widgets

Identify what an editor adds, reorders, publishes and reuses. A content type is appropriate for independent news, staff, courses or other records; a reusable section does not automatically need a node. A visible page can have a route-bearing node and placed blocks, but the editing journey must explain and expose those distinct owners.

Do not require an editor to navigate an unexplained empty page form and then another “edit content” link. Prefer native block contextual links for block content and node editing for node content. If a single page-edit experience is required, discuss a supported reference/inline-editing or Layout Builder approach. Do not silently redirect every node Edit route to a block editor: title, alias, publication and revision controls still need a clear home. Preserve an explicitly accepted separate-editor model.

A View contextual action edits the View configuration. It does not edit each result. Keep content edit actions on rendered entities with appropriate permissions. Do not manually hide “Edit view”, “Configure block” or “Remove block” to disguise a mismatched content model.

## Paragraph collections

Use one item with its own title, image and optional supporting text/link for each hero slide, rather than parallel multi-value fields whose deltas can drift. Use entity-reference-revisions fields and supported Paragraphs widgets.

Select the intended allowed bundles explicitly. In some Paragraphs selection widgets, selecting none allows all types; inspect the installed widget's help and configuration instead of assuming that no checks means no references. Field labels may differ from machine names; templates and configuration depend on machine names.

The author's usual preference is expanded paragraph edit forms. Configure the widget's edit/closed/autocollapse options instead of changing admin CSS. Large nested collections may justify collapsed country groups, but agree that exception. Editor expansion and public accordion defaults are independent.

For country-grouped scholarships, a collection block can own country paragraphs, each owning scholarship paragraphs. Selecting a taxonomy country labels that paragraph; it does not automatically merge it with another country group. Adding a term does not by itself create an accordion. If filters or cross-page queries become necessary, reassess whether independent records plus Views are appropriate.

Do not paginate scholarship records in a way that splits a country's group across pages. Use all groups on one page if requested, or a query/pager whose unit is the group.

## Fields and forms

Use helpful labels, order and short descriptions. Avoid unexplained empty Body/Content fields alongside the fields actually driving output. Confirm stored values and other displays before hiding or deleting fields; never delete data merely to simplify a form.

Use dropdowns for taxonomy references in this author's sites. Do not introduce a “record type” vocabulary solely to compensate for an avoidable model problem. Make categories control list membership explicitly through View filters, not inferred styling.

For straightforward contact information or programme information requested as a rich-text table, use CKEditor's native table controls and supported formatting. Data tables suit comparable rows and columns. Prefer semantic layout components for complex responsive compositions; if the user explicitly chooses editable layout tables, test mobile stacking, CKEditor round trips and accessibility. Do not present layout tables as Drupal's universal default.

## Links and listing cards

Use a real Link field for destinations; do not parse prose to decide which text becomes a card link. An external-only URL field should use a plain URL widget rather than entity autocomplete. Keep title, supporting text and destination independent.

A mixed news model can use an optional external-article Link field:
- A populated external destination sends the card to the source.
- Otherwise the card uses its internal canonical article URL and full article content.
- The external arrow follows actual destination semantics, not a redundant taxonomy or whether the URL begins with `https`.

Resolve entity/internal URLs correctly and compare absolute HTTP(S) hostnames with the site's configured domains. Internal absolute URLs are still internal. Handle mail, telephone and download links deliberately. Keep arrow rules local to components: news/notices may use an external-only marker, while resource/PDF cards may always show a navigation arrow by explicit preference. Avoid gold arrows on components where the user removed them.

Do not add new-tab booleans by habit. Default to same-tab links and inspect stored rich text, formatter settings, menu options, Twig and JavaScript when removing a sitewide new-tab feature.

If the title is already the destination, avoid redundant “Learn more” links. Prevent stretched/overlay anchors from capturing contextual pencil clicks, nested controls or text selection. Place listing “View all” links beside the heading, above results, without absolute positioning over images. Configure a homepage preview limit of three only when requested for that display; leave the full listing available.
