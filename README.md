# Vijaya Ramarao Bandla

### Building Roomtrail — a free, privacy-first browser

Roomtrail is an open-source Electron/Chromium browser prototype focused on simple workspaces, user control, and privacy-respecting maintenance. It is licensed under GPL-3.0-or-later.

**Current status:** early development; not ready for sensitive use. The merged feature set includes named workspaces, tabs, local data separation, best-effort bundled ad/tracker filtering, and optional per-workspace tab restoration (off by default). There is no app analytics, account, or sync service. Search queries go directly to DuckDuckGo when entered; websites still receive normal connection information. Roomtrail is not anonymous browsing.

The latest observed Windows CI run passed the packaged build, tab/workspace smoke checks, installer install/upgrade/uninstall checks, and representative network success/failure checks ([run 46937211644](https://github.com/vijayaramarao/roomtrail-browser/actions/runs/46937211644)). This is not broad real-site compatibility or actual existing-profile migration testing. There is no stable release or signed installer; Windows artifacts are unsigned development previews, not supported releases. Repository attribution and legal notes are maintainer materials, not legal clearance.

## Help build Roomtrail

Contributions and honest feedback are welcome. Tell us what is confusing, which sites or workflows fail, and how installation works on your Windows setup. We especially need real install/upgrade testing, site-compatibility reports, accessibility improvements, documentation, and security review. Start with the [contributor call](https://github.com/vijayaramarao/roomtrail-browser/issues/1), [open issues](https://github.com/vijayaramarao/roomtrail-browser/issues), or the [contribution guide](https://github.com/vijayaramarao/roomtrail-browser/blob/main/CONTRIBUTING.md). Please use dummy data; never post credentials, browsing history, or private client information.

Join the [Roomtrail Discord](https://discord.gg/VBMCheh7n) to ask questions and discuss the project. If you find a security vulnerability, [report it privately on GitHub](https://github.com/vijayaramarao/roomtrail-browser/security/advisories/new), not in Discord or a public issue.

- [Roomtrail source](https://github.com/vijayaramarao/roomtrail-browser)
- [Copyright, third-party attributions, and repository legal review](https://github.com/vijayaramarao/roomtrail-browser/blob/main/LEGAL_REVIEW.md)
- [Security policy and private vulnerability reporting](https://github.com/vijayaramarao/roomtrail-browser/blob/main/SECURITY.md)
- [Windows build workflow](https://github.com/vijayaramarao/roomtrail-browser/actions/workflows/windows-build.yml)

---

I’ll update this page as the project’s release and support status changes.
