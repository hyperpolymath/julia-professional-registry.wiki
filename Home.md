# julia-professional-registry

A self-hosted Julia package registry that aggregates the [hyperpolymath](https://github.com/hyperpolymath) ecosystem's Julia packages behind a single `Pkg.Registry.add` entry. The registry is the canonical index; the packages themselves live in their own repositories.

> The registry exists to make the hyperpolymath Julia surface installable without ad-hoc URL juggling, while keeping each package independently versioned and reviewable.

## Quick links

- **Using the registry** → [[Registry-Usage]]
- **Currently registered packages** → [[Packages]]
- **Registering a new package or version** → [[Registering-a-Package]]
- **Repository architecture** → [[Architecture]]
- **Testing & quality** → [[Testing]]
- **Project governance** → [[Governance]]
- **Roadmap** → [[Roadmap]]
- **Security policy** → [[Security]]

## At a glance

| Item | Value |
|------|-------|
| Default branch | `main` |
| License | [PMPL-1.0-or-later](https://github.com/hyperpolymath/palimpsest-license) |
| OpenSSF Best Practices | Tracked |
| CRG test grade | [C — achieved 2026-04-04](https://github.com/hyperpolymath/julia-professional-registry/blob/main/TEST-NEEDS.md) |
| Currently registered | 37 packages (see [[Packages]]) |
| Governance model | BDFL (see [[Governance]]) |

## How this wiki is structured

This wiki mirrors the repository's top-level documentation, expanded with usage examples and cross-links between pages. The repo itself remains the source of truth — every wiki page links back to the canonical file it summarises.

If a wiki page disagrees with the corresponding file in `main`, the file wins. Open an issue (or fix it).
