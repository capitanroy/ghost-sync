# ghost-sync — Full Pattern Reference

This is the complete ghost-sync pattern. Copy the sections relevant to your stack into your project's `CLAUDE.md`.

---

## Core Rules (all ecosystems)

```markdown
## Dependency Management (ghost-sync)

Before adding or suggesting ANY new dependency:

1. **Search first** — Use web search to find the current stable version and its
   release date. Do not rely on training data for version numbers.
2. **Check compatibility** — Verify the version works with the project's existing
   stack (e.g., language runtime version, framework version, peer dependencies).
3. **State what you found** — When suggesting a dependency, include:
   - The version you're recommending
   - The current latest stable version (from your search)
   - Any breaking changes from the version you "knew" to the current one
4. **Respect lockfiles** — If a lockfile exists, read it before suggesting version
   changes. Don't fight the lockfile.
5. **Pin deliberately** — Use exact versions or tight ranges, not `latest` or `*`.
   Document why if you pick something other than the latest stable.
6. **Check the changelog** — If upgrading a major version, skim the migration guide
   or changelog. Flag breaking changes to the user before proceeding.
```

---

## Ecosystem: Node.js / TypeScript

```markdown
### Node.js Dependency Rules

- Check `engines.node` in package.json before suggesting packages that require a
  newer Node version.
- Respect the lockfile format: npm uses package-lock.json, yarn uses yarn.lock,
  pnpm uses pnpm-lock.yaml. Do not mix package managers.
- For frameworks (Next.js, Remix, Astro, etc.), check the framework's own docs for
  compatible versions of key deps — don't assume the latest version of a plugin
  works with the installed framework version.
- Prefer `^` (compatible) ranges for libraries, exact versions for tools and CLIs.
- When scaffolding with create-* tools (create-next-app, create-vite, etc.), verify
  the scaffold command itself uses the latest template by checking the tool's docs.
```

## Ecosystem: Python

```markdown
### Python Dependency Rules

- Check the project's `python_requires` or `.python-version` before suggesting
  packages. Some packages drop older Python support aggressively.
- Respect the dependency manager: pip uses requirements.txt, Poetry uses
  pyproject.toml + poetry.lock, PDM uses pdm.lock. Match the project's convention.
- For pinning: use `==` in requirements.txt, `^` or `~` in pyproject.toml (Poetry).
- Check PyPI for the latest version — search `pypi.org/project/{package}`.
- FastAPI, Django, Flask — check framework compatibility notes before upgrading
  major versions of ORM, auth, or middleware packages.
```

## Ecosystem: Rust

```markdown
### Rust Dependency Rules

- Check `rust-version` (MSRV) in Cargo.toml before suggesting crates that require
  a newer compiler.
- Cargo.lock should be committed for binaries, not for libraries.
- Use `cargo search {crate}` or check crates.io for the latest version.
- Prefer `x.y` ranges in Cargo.toml (Cargo's resolver handles compatible updates).
- For async runtimes (tokio, async-std), check that all async deps agree on the
  same runtime.
```

## Ecosystem: Go

```markdown
### Go Dependency Rules

- Check `go` directive in go.mod for the minimum Go version.
- Use `pkg.go.dev` to verify latest module versions.
- Go modules use semantic import versioning — v2+ requires a `/v2` path suffix.
- Run `go mod tidy` after adding deps, never manually edit go.sum.
```

---

## Framework Scaffolding Check

When the user asks you to scaffold or bootstrap a project:

```markdown
### Scaffolding Rules

Before generating boilerplate or running a create-* command:

1. Search for the current version of the scaffold tool and its default template.
2. Check if the default template's dependencies are current (scaffold tools
   sometimes lag behind their ecosystem).
3. If the scaffold produces a package.json / requirements.txt / Cargo.toml, review
   the generated dependency versions against current stable releases.
4. Flag any generated deps that are more than one minor version behind latest.
```

---

## Upgrade Audit Prompt

Paste this into a Claude Code conversation to audit an existing project:

```markdown
Audit this project's dependencies against current stable versions:

1. Read the dependency manifest (package.json, requirements.txt, Cargo.toml, go.mod).
2. For each dependency, search the web for the current latest stable version.
3. Produce a table:
   | Package | Installed | Latest Stable | Behind By | Breaking Changes? |
4. Flag any dependencies more than 1 major version behind.
5. For flagged deps, check the migration guide and summarize the effort to upgrade.
```

---

## Version Journal Convention

For teams that want to document version decisions:

```markdown
### Version Journal

When adding or upgrading a dependency, add a brief note to `VERSIONS.md`:

    ## 2025-02-09 — Added prisma@6.3.0
    - Latest stable as of this date
    - Chose 6.x over 5.x because [reason]
    - Migration from 5.x required [changes]

This creates an auditable trail of version decisions that persists beyond
the AI conversation context.
```
