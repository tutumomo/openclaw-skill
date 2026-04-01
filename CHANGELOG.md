# Changelog

All notable changes to this project will be documented in this file.

## [2026.3.31-final] - 2026-04-01

### 🚀 Added
- **2026.3.31 Comprehensive Compatibility**: Aligned all reference files with the actual behavior of the 2026.3.31 release.
- **Config Schema Truths**: Added mandatory `skills` array to `agents.list` in `config_reference.md`.
- **Pitfall Checklist**: Added a 5-point "Check-before-you-deploy" list to the `README.md`.
- **Directory Hierarchy**: Clarified `OPENCLAW_STATE_DIR` and `OPENCLAW_CONFIG_PATH` priorities in `gateway_ops.md`.
- **Double Manifest Protocol**: Formally documented the `openclaw.plugin.json` requirement in `skills.md`.

### 🔧 Changed
- **Renaming Standardization**: Completed the migration from `OpenClaw-Skill` to `openclaw-skill`.
- **Folder Standardization**: Renamed root folder from `OpenClaw-Skill` to `openclaw-skill`.
- **Skill Identification**: Updated primary skill name to `openclaw-skill`.
- **README Overhaul**: Updated installation and structure documentation to reflect new naming and versioning.

### 🛡️ Security
- **Config Sanitization**: Added warnings about redundant config keys (`instructions`, `folders`) that trigger best-effort mode in version 2026.3.31.
