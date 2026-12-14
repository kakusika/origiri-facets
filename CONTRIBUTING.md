<!-- Generated from tmtroot/contributing.tmt. Edit that, then `tomet export .`. -->

# Contributing to Origiri Facets

## Documentation Policy

- All Markdown files (`README.md`, `AGENTS.md`, `CONTRIBUTING.md`, etc.) are generated build artifacts.
Never edit `.md` files directly.
- Always edit the source `.tmt` files under `tmtroot/`.
- Run `just docs` (or `tomet export .`) to regenerate Markdown files, and verify with `just docs-check`.

## Commit Convention

All commits must follow the Conventional Commits format: `type(scope): description`.

### Types

- `feat`: New facet, feature, or view.
- `fix`: Bug fix.
- `docs`: Documentation changes (`.tmt` or generated docs).
- `refactor`: Code restructuring without changing behavior.
- `perf`: Performance improvement.
- `test`: Adding or correcting tests.
- `chore`: Build scripts, dependencies, tooling, repo maintenance.

### Scopes

Use the affected facet or subsystem as the scope:

- **Format Facets**: `tomet`, `sqlite`
- **VCS Facets**: `vcs`, `git`, `jj`
- **Service Facets**: `calendar`, `mail`
- **Build & Tooling**: `nix`, `deps`, `docs`

> [!tip]
> If a change spans multiple facets or the whole workspace,
> omit the scope or use a broad category (e.g. `refactor(facets): ...` or `chore: update dependencies`).

## Clean Commits Policy

Do not include AI session metadata or trailers (e.g. `Claude-Session:`, `Co-Authored-By:`) in commit messages.
Keep commit logs clean and focused on technical changes.

## Verification

Before committing or submitting changes, ensure all checks pass:

- `just docs-check`: Ensure documentation artifacts are up to date and valid.
- Once Rust crates are added, also verify with `nix develop . --command cargo check --workspace` and `nix develop . --command cargo test --workspace`.

