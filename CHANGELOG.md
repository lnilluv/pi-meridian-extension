# Changelog

## [0.2.6] - 2026-12-09

### Added
- Add Claude Sonnet 5.5, Haiku 5.5, and Fable 5.2 to the Meridian provider with Anthropic pricing and always-on adaptive thinking.

### Fixed
- Keep Meridian's account-aware context windows after `/reload` instead of falling back to 200k until the next refresh.

### Compatibility
- Raise the supported Meridian minimum to 1.90.0, the first release that serves all three models.

### Security
- Update the Pi development dependency to 1.8.0 and pin its `minimatch` to 11.0.12 so `npm audit` passes before publication.

## [0.2.5] - 2026-09-23

### Security
- Update development dependencies to resolve the reported npm audit advisories.
- Run `npm audit` before npm publication.

## [0.2.4] - 2026-09-23

### Added
- Add Claude Opus 5.5 to the Meridian provider with Anthropic pricing and request compatibility.

### Fixed
- Preserve Pi's XML `<project_context>` instructions in rewritten Meridian prompts.

### Compatibility
- Raise the supported Meridian minimum to 1.75.0 for Opus 5.5 support.
