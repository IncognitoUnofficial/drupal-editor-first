# IPO project profile: optional example

Use this reference only for the University of Ghana IPO rebuild or when the user explicitly chooses its conventions. These are project decisions, not universal Drupal defaults.

- Drupal 10, Bootstrap 5 subtheme; retain the requested major version and verify compatible dependencies.
- Primary public blue: `#153D6F`; Inter; 16px body; 1.6 line-height; antialiased WebKit font smoothing.
- Named theme regions and native placed blocks. Hero spans the viewport; ordinary homepage sections share container edges.
- Hero is a custom block with repeatable slide paragraphs. Each slide has an image, optional large title/supporting text and optional link. Eight slides were migrated; eight is existing content, not a permanent schema limit. Requested interval: five seconds.
- University ranking statistics are an ordinary placed homepage block below the hero, with statistic paragraphs and optional source links. Optional introductory/source text may be empty.
- News supports both external source links and internal full articles. News/notices arrows indicate external destinations; resource/PDF links can show an arrow regardless of destination. All links open in the current tab.
- Homepage Notices preview uses a Views block with a CMS-controlled limit of three; the full listing retains the remaining notices.
- Staff and past deans reuse the staff model and presentation, separated by category/View display.
- Scholarships use a collection block with country paragraphs containing scholarship paragraphs. No filter; all countries on one page; Argentina initially expanded on the public page, other countries closed.
- Country dropdown choices and paragraph instances are different concepts. Selecting a country does not merge items into an existing group.
- Ordinary narrative pages favour one Body; Visiting Students is an explicit exception preserving its original eight accordion groups. Reuse the existing accordion variation.
- Keep dates and original copy for the editor to update. Partial population of large datasets was allowed for previews; identify it rather than claiming completeness.
- Preserve familiar main-menu relationships. URL prefixes and actual menu parents can differ. Galleries disabled by the owner remain disabled.

Check the target site's live entities and current instructions before relying on any of these details. Do not hardcode entity IDs, database names, local filesystem paths or historical migration scripts from the example into a new site.
