# CUE Validator

Catch configuration mistakes before they reach production.

A VS Code extension. Search for "cue-validator".

![](./resources/vscode.png)

CUE Validator helps you validate the currently open YAML, JSON, or TOML file against the nearest local `.cue` schema in your workspace. It gives you instant feedback while you edit, so schema drift, missing fields, and invalid values are caught early instead of during deployment.

![](./resources/logo.png)

Validate against a local .cue schema with support for:
- YAML
- JSON
- TOML
- as well as other related data files 
- Lightweight inline error messages on offending lines out of the box (configurable via `cueValidator.inlineErrors`)

## Screenshots

![](./resources/screenshot1.png)

![](./resources/screenshot2.png)


## Settings

- `cueValidator.inlineErrors` (default: `true`): Show CUE validation errors inline at the end of the offending line. Set to `false` if you prefer Problems-panel-only diagnostics or already use Error Lens.

## Feature requests

If you encounter an issue or want to see a feature, simply open an issue here on github. We'd love to hear from you.
