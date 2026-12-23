# Release notes

One file per release, named after its tag: `v0.1.0.md`. Its text is the release page, word for word.

## Shape

```markdown
## Client

### Added

- A plain bullet, written for a player.

### Fixed

- Another one.

---

[SurvivalServers.com](https://www.survivalservers.com/services/game_servers/emberville/?utm_source=github&utm_medium=release_notes&utm_campaign=embernet) is adding Emberville servers with EmberNet installed.
```

Rules, checked by `tools/ci/lint-release-notes.sh`:

- No version heading. GitHub already prints the version and date above the body.
- Top-level headings are `## Server` and `## Client` only. A change in the app goes under Client.
- Under a component: `### Added`, `### Changed`, `### Fixed`, `### Removed`, in that order, only the ones that apply.
- Plain bullets. No bold lead-ins except a literal `**Breaking:**`. No emoji, no marketing, no superlatives.
- No internal references: no host paths, addresses, ticket numbers, or panel terminology.
- The last block is a `---` rule, then the hosting line above. The check fails when that link returns a 404.

A big release may open with one short feature headline before the sections.

## When players have to do something

If players must do something themselves, such as downloading the installer again, put that step in the bullet it belongs to and name the exact click or command. Add it to the README's FAQ too.
