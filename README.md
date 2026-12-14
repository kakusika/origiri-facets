<!-- Generated from tmtroot/readme.tmt. Edit that, then `tomet export .`. -->

# Origiri Facets

Format- and data-source-specific visual editors and views built on Origiri Frameworks.

## Overview

Origiri Facets is a shared collection of views ("facets") that connect Origiri Frameworks UI components to external formats, databases, version control systems, and services.

While `origiri-frameworks` stays strictly format-agnostic (pure UI primitives, layout, theming, and rendering infrastructure), `origiri-facets` owns the glue between external data sources and reusable visual views so multiple applications can share them.

## Planned Facets

- **Tomet**: Visual document and structured-content editor views backed by Tomet AST/CST crates.
- **SQLite**: Schema browser, virtualized table editor, and query views for SQLite databases.
- **VCS**: Repository status, diff, history, and working-copy views for Git and Jujutsu (`jj`).
- **External Services**: Future facets for non-file data sources such as calendars and mail.

## Documentation

All Markdown documentation is generated from `.tmt` sources under `tmtroot/`.

```bash
just docs
just docs-check
```

