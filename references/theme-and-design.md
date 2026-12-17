# Theme, design and interaction

## Files and template discovery

Determine the document root from Composer and the environment; do not assume every Drupal project uses `web/`. Typical Composer locations are `web/themes/custom/<theme>` and `web/modules/custom/<module>`. Managed public uploads normally resolve through `public://`; honour the configured private-file path. Configuration sync belongs at the project's configured sync directory, often outside the public root.

Organise custom templates into readable folders such as blocks, fields, paragraphs, views and components. These are organisational conventions, not mandatory core folder names. Keep Twig, CSS and JavaScript moderately spaced and readable.

Use Twig debug suggestions or the installed theme hooks to verify names. Underscores in suggestions commonly become hyphens in filenames, but available suggestions depend on the entity, module and view mode. For example:
- `paragraph--statistic-item.html.twig` depends on the Paragraphs bundle `statistic_item`.
- `field--block-content--field-statistic-items.html.twig` depends on the entity type and field machine name.
- `block--block-content--type--statistics.html.twig` must not be assumed to be a core suggestion; verify whether a contributed module or custom suggestion hook supplies it.

When transferring a component, inventory its fields, bundles, view modes, template includes, preprocess variables, suggestion hooks, libraries and dependencies. Copying three Twig files is insufficient if they depend on missing configuration or preprocessing.

Render fields through Drupal render arrays when possible. Preserve attributes, title prefix/suffix, contextual metadata, cacheability and access checks. Avoid raw entity reads that bypass formatters, text filtering, translation or cache metadata. Never use Twig to silently truncate collections or fabricate CMS content.

## Visual defaults

For this author's public themes, start with Inter, 16px body text, 1.6 line-height and antialiased WebKit font smoothing. Load the actual font assets. Keep heading hierarchy readable; allow explicit size/line-height exceptions. Scope editor content styles to the editing canvas, preserving admin UI appearance.

Use consistent container edges for headings, cards and section actions. Check both authenticated and anonymous layouts because the toolbar and contextual controls can expose positioning problems. Keep a full-width hero separate from contained body sections when that is the approved design.

For menus, treat text and its dropdown indicator as one aligned hit area. Hover backgrounds must stay within the item; dropdowns need their own usable width and viewport-safe alignment. Check the last item, long translated labels, touch controls and keyboard navigation. Do not derive the active sidebar only from URL prefixes: use the intended menu trail and inspect duplicate destinations.

Respect useful legacy arrangements: programme/director relationships, college and level navigation, country flags/counts and alphabetical jumps. A cleaner design should preserve orientation and character. Assess available content width after sidebars; four narrow columns may be worse than stacked image/text pairs.

Avoid decorative gold top borders and hover underlines as a habitual highlight. Prefer restrained blue/light-background states. Do not centre long prose by default. Separate a testimonial from an unrelated programme promotion rather than treating all adjacent source images as testimonial logos.

## Motion and media

Keep text-heavy pages mostly static. Use short accordion transitions and modest one-time reveals only where useful; avoid cascading delays on every paragraph. Support keyboard toggles, reduced motion, rapid reversals, natural height after animation, Drupal behaviour attach/detach and usable no-JavaScript content.

Use a shared disclosure component where semantics match. Do not invent another accordion skin for each page. Retain necessary nested grouping and preserve focus/summary semantics.

Hero settings are project-specific. If a five-second autoplay is requested, implement it with hover/focus pause and reduced-motion handling. Respect requested control changes, while explaining any accessibility tradeoff instead of pretending hover-only pausing serves all users. Keep text overlays conditional on actual overlay content when requested. Choose image fitting intentionally: cover can crop words embedded in posters, so inspect each slide and mobile crop.

For continuous partner carousels, keep cloned items out of the accessibility and tab order, prevent duplicate IDs, respect reduced motion and maintain meaningful alternative text even when visible country names are removed.
