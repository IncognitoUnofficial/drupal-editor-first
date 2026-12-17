# Drupal Editor-First

A reusable Codex skill for Drupal site building, theming, migration and refactoring, distilled from an extensively iterated university-site rebuild.

It focuses on native Drupal configuration, reusable blocks/Paragraphs/Views, managed Media, familiar navigation, simple editorial workflows and evidence-based verification. It distinguishes the author's preferences from general implementation guidance and optional IPO-specific examples.

## Use

Copy this repository's folder to your Codex skills directory as `drupal-editor-first` (normally `~/.codex/skills/drupal-editor-first`, or the skills directory under your configured Codex home). Start a new session if needed for discovery, then invoke:

```text
Use $drupal-editor-first to assess this Drupal page's content model and editing workflow before changing it.
```

The skill can also be selected automatically when applicable. Creating or installing it does not authorise deployment, deletion or external publishing.

## Contents

- `SKILL.md`: entry point and decision criteria.
- `references/content-and-editing.md`: content ownership, fields, Paragraphs and links.
- `references/theme-and-design.md`: Twig discovery, layout, typography and interaction.
- `references/migration-and-verification.md`: source comparison, preservation and cleanup.
- `references/ipo-example.md`: optional project-specific defaults.
- `agents/openai.yaml`: Codex UI metadata.

This repository contains guidance only. It does not include site databases, configuration exports, uploaded assets or credentials. It is not an official Drupal standard or a substitute for checking the installed version's APIs and module behaviour.
