# Migration, review and safe cleanup

## Establish the source

Capture the original menu hierarchy, parent-click destinations, page content, sidebars, documents and interactive grouping. Keep the raw source when a text extractor loses tabs, images or sidebars. Record inaccessible assets and approved sampling separately from confirmed migrated content.

A menu comparison must distinguish renamed entries, moved entries, new entries, disabled entries and URL changes without a menu move. Respect user-disabled galleries. A parent menu link may intentionally open a useful listing rather than a new overview page. Do not duplicate that destination as a submenu item without a reason.

An exported URL mapping does not prove the current alias, redirect or sidebar. Check active aliases, canonical routes and enabled menu entities. Retain old routes/redirects as appropriate. Explain duplicate links to the same destination and different pages with the same menu label.

## Convert content without losing it

Before restructuring, save a recoverable before-state and create revisions through native entity APIs. Compare text, link destinations, managed Media references, documents and ordering before and after. Normalise whitespace only as needed for comparison; preserve meaningful content. Convert old headings into accordion titles or Body headings without duplicating or dropping them.

For Paragraphs, preserve the host's target revision references and check published/default revisions. Do not create new paragraph revisions without updating the host appropriately. Do not make a non-idempotent migration re-run over subsequent editor changes. Use guards, explicit scope and a record of what ran.

Keep supplied dates/content unchanged when requested. Do not present old requirements or fee amounts as current advice merely because they were migrated.

## Verify what matters

For a page change, inspect rendered content and responsive behaviour at representative desktop/tablet/mobile widths, including sidebar constraints. For a new editor structure, test it with the intended editor role, not only administrator or CLI context. An anonymous CLI validation error can reflect text-format permissions rather than corrupt content; investigate the actual violation.

Check the real homepage limit and full listing; disabled records; empty optional fields; internal/external destinations; card pencils; all carousel slides; accordion open and close; filter behaviour; and Media discoverability as relevant to the change. Do not rerun unrelated historical assertions after architecture changes without updating their assumptions.

Await animation completion and the next rendering frame in browser checks. Lazy images should be loaded before judging missing imagery. Record when a browser test uses locally inlined assets instead of the browser's own live-network session.

Use native cache invalidation and rebuilds appropriately. Preserve cache tags, contexts and max-age when adding render/preprocess logic. A disappeared ranking block requires tracing placement, visibility, publication, access and template output—not forced HTML injection or rendering it on every page.

Export only the intended configuration changes and inspect diffs; do not overwrite unrelated active configuration. Configuration exports do not back up content or files.

## Delete only proven-unused items

Distinguish saved block instances from block types listed under Add content block. Inspect enabled/disabled placements, entity references, nested paragraph ownership, View queries/displays, revisions, translations and intentionally archived sources. A disabled placement alone does not prove its content is unused. A legacy reference may keep an item in an audit even when its public route redirects; investigate before claiming active public use.

For authorised deletion, create and verify a restorable backup outside the project directory before deleting. Include database and relevant files/config/code for the actual operation. Report the absolute backup location. Use native entity/config deletion APIs and inspect dependencies; do not manually delete database rows or field tables. Avoid assuming schema operations can be rolled back in a database transaction.

After cleanup, verify retained content and affected routes. Do not remove intentionally retained assets or user-disabled pages as collateral cleanup. Report what remains as a candidate separately from what was deleted.
