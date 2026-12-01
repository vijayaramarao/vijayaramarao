# Vijaya Ramarao Bandla

### Building Roomtrail — a free, privacy-first browser

Roomtrail is an open-source Electron/Chromium browser prototype focused on simple workspaces, user control, and privacy-respecting maintenance. It is licensed under GPL-3.0-or-later.

**Current status:** early development. It has named workspaces, tabs, local data separation, and best-effort ad/tracker filtering from bundled rules. There is no app analytics, account, or sync service. Search queries go directly to DuckDuckGo when entered; websites still receive normal connection information. This is not anonymous browsing and Roomtrail is not ready for sensitive use.

The latest Windows CI package passed a local-fixture check for tracker blocking, per-site pause/resume, and workspace isolation ([run](https://github.com/vijayaramarao/roomtrail-browser/actions/runs/46727464799)). This does not yet verify compatibility with real websites. There is no stable release or signed installer yet; Windows builds are unsigned development previews, not supported releases. License and third-party attributions are documented in the repository; its legal review is a maintainer audit, not a legal clearance.

## Help build Roomtrail

Contributions are welcome—especially Windows install/upgrade testing, in-browser filter and site-exception verification, accessibility, documentation, and security review. Start with the official [contributor call](https://github.com/vijayaramarao/roomtrail-browser/issues/1), the [contribution guide](https://github.com/vijayaramarao/roomtrail-browser/blob/main/CONTRIBUTING.md), or the open [privacy-filtering issue](https://github.com/vijayaramarao/roomtrail-browser/issues/2). Please use dummy data and don’t post private browsing or client information.

- [Roomtrail source](https://github.com/vijayaramarao/roomtrail-browser)
- [Copyright, third-party attributions, and repository legal review](https://github.com/vijayaramarao/roomtrail-browser/blob/main/LEGAL_REVIEW.md)
- [Security policy and private vulnerability reporting](https://github.com/vijayaramarao/roomtrail-browser/blob/main/SECURITY.md)
- [Windows build workflow](https://github.com/vijayaramarao/roomtrail-browser/actions/workflows/windows-build.yml)

---

I’ll update this page as the project’s release and support status changes.
