# Changelog

All notable changes to this project will be documented in this file.

## [2026.3.31] - 2026-04-01

### 🚀 Added
- **2026.3.31 Security Standard Support**: Aligned the skill with the new mandatory manifest requirement.
- **Manifest Documentation**: Added instructions for `openclaw.plugin.json` in `references/skills.md`.
- **YAML Frontmatter Enforcement**: Updated `SKILL.md` to use standard metadata headers.

### 🔧 Changed
- **Folder Standardization**: Renamed root folder from `OpenClaw-Skill` to `openclaw-skill`.
- **Skill Identification**: Updated primary skill name to `openclaw-skill`.
- **README Overhaul**: Updated installation and structure documentation to reflect new naming and versioning.

### 🛡️ Security
- **Config Sanitization**: Added warnings about redundant config keys (`instructions`, `folders`) that trigger best-effort mode in version 2026.3.31.
