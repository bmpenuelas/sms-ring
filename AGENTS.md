# AGENTS.md

## npm script conventions

Use npm script names as a predictable, self-documenting API.

### Naming

- App scripts use `development:<target>:<action>[:<variant>]` or `production:<target>:<action>[:<variant>]`.
- All lowercase; `:` separates segments; kebab-case joins words (`start-adb`, `bump-build`).
- The action segment opens with a verb (`serve`, `sync`, `build`, `prepare`, `publish`, `check`, `test`, `clean`). Variants refine the action and follow it (`:open`, `:debug`, `:strict`).
- Compose by extending the full existing name, not by replacing its tail: `development:android:sync` → `development:android:sync:open`, `production:native:version` → `production:native:version:bump`.
- Use one vocabulary across platforms: equivalent actions and variants share names (`sync`, `open`, `prepare`, `build:aab`/`build:apk`, `version:bump-build`). If a capability is platform-only, keep its name descriptive and document the limitation.
- Work unrelated to developing or releasing the app uses standalone top-level groups, `<group>[:<action>[:<variant>]]`, instead of lifecycle prefixes. For example `assets:`, `locales:`, `store:`, `verify:`, and `test:`.

### Ordering

- Group scripts in workflow order, not alphabetically.
- Section order: `development`, `production`, then standalone groups.
- Target order within both lifecycle sections: shared targets (`web`, `native`), then platform targets (`android`, `ios`).
- Within a target or standalone group: prepare → build → package → publish → maintenance (`clean`, `open`, ...). Keep variants immediately after the script they extend, and put the base alias first in standalone groups.
- Reserve unnamespaced top-level aliases for external entry points (such as `prepare`, `build`, `test`, and CI/build hooks); keep them thin wrappers.

### Keeping references in sync

- Every script rename or move updates all references in the same change: other script values calling `npm run`, docs, configuration and help/error messages, dashboards and UIs, and tests asserting script names or command strings.
- Leave no stale old script names in tracked files. Run the relevant checks and tests after changes.
- If a legacy or CI/infrastructure exception is necessary, ask for confirmation and document it; do not normalize it into a new pattern.
