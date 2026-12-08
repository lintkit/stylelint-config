# 2.0.0

**8th December 2026**

#### Breaking

- Requires Stylelint 17 and Node.js 20.19 or later
- The package is now an ES module. The entry point is `stylelint.config.js`, which replaces `stylelint.config.mjs`, so update any `--config node_modules/@lintkit/stylelint-config/stylelint.config.mjs` references
- `.stylelintignore` has been removed. Ignored files now live in the config's `ignoreFiles`, so drop `--ignore-path` from your scripts
- Many new rules and stricter settings. See the README's "Upgrading to v2" section and the 2.0.0 commits for the full list. Highlights:
  - Logical properties and units are required (`logical-css`, autofix), and physical viewport and container units are no longer allowed
  - `declaration-no-important`, and strict values (`scale-unlimited/declaration-strict-value`) for colours, `z-index` and `font-size`
  - `font-size` only allows `rem`, `%` and the fluid viewport and container units
  - Property ordering through `stylelint-config-clean-order`
  - New `@stylistic`, `stylelint-scss`, `defensive-css` and `a11y` rules
  - `at-rule-disallowed-list` now blocks `@debug` and `@import`
  - `color-function-notation: modern`, `selector-not-notation: complex`
  - `custom-media-pattern` requires `from`/`to` followed by a camelCase name, and container names must be camelCase
  - Needless, descriptionless and invalid-scope `stylelint-disable` comments are reported

#### Feature

- The config can be imported (`@lintkit/stylelint-config/config.js`) and extended locally
- More files are linted, with a restricted rule set where appropriate
- Container query length units are allowed
- Order config defined for `@include`, and media queries reordered
- GitLab Code Quality formatter (`@studiometa/stylelint-formatter-gitlab`) included for CI reports
- `_sprite-wrapper.scss` is ignored as well as `_sprite.scss`

#### Fix

- Custom media pattern updated
- CSS system colours are allowed, and `currentcolor` is matched case-insensitively
- `no-unknown-animations` disabled, as it only looked in the same file
- Class names using `__` are allowed again

#### Dependencies

- Bump `stylelint` to 17, `stylelint-config-standard-scss` to 17, `stylelint-scss` to 7 and `@stylistic/stylelint-plugin` to 5
- Add `stylelint-config-clean-order`, `stylelint-declaration-strict-value`, `stylelint-high-performance-animation`, `stylelint-plugin-defensive-css`, `stylelint-plugin-logical-css` and `@double-great/stylelint-a11y`

# 1.1.0

**5th September 2024**

#### Dependencies

- Bump `stylelint` and `stylistic`

# 1.0.0

**6th August 2024**

#### Feature

- First release
