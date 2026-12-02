# JBC Speech IPA Library: deployment request

**What it is:** a Word task-pane add-in for inserting International Phonetic Alphabet symbols into documents, from a searchable side pane. It's a static web page (HTML, JavaScript, CSS, MP3 recordings of IPA sounds) hosted on GitHub Pages at `jbc-ipa.canterburycloud.com`. Nothing is installed on the PC.

**Manifest URL:** `https://jbc-ipa.canterburycloud.com/manifest.xml`
**Add-in ID:** `885e4b1b-0d0d-4b62-8473-24ea9c56dd56`
**Source code:** https://github.com/tcanterbury/jbc_speech
**Update 2026-12-02:** the site moved to the custom domain above (previously `tcanterbury.github.io/jbc_speech`). If you already deployed the older manifest, please redeploy from the URL above: the add-in ID is unchanged, but the older manifest's page URLs point at the old address, which now only redirects. Otherwise ignore this line.

## Deploy (Microsoft 365 admin center)

1. **Settings → Integrated apps → Upload custom apps**.
2. App type: **Office Add-in**. Provide the manifest URL above, or upload the downloaded `manifest.xml`.
3. Assign it to the user who requested it, and accept the permissions.

The add-in appears as a **JBC Speech** tab in Word, with an **IPA Library** button. Deployment can take up to 24 hours to reach the client.

## Requirements

- Word for Windows, Microsoft 365 version 2205 or later, or Word 2024. Word on the web also works. The add-in uses the SharedRuntime 1.1 requirement set.
- Network access over HTTPS to `jbc-ipa.canterburycloud.com` (a CNAME to GitHub Pages: IPs 185.199.108.153 to 185.199.111.153) and Microsoft's Office.js CDN (`appsforoffice.microsoft.com`). If the old `tcanterbury.github.io` address is already allowed, it redirects to the new domain, so allow the new one too.

## Security and data

| Item | Detail |
|---|---|
| Permission requested | `ReadWriteDocument`: it inserts the chosen symbol at the cursor. It doesn't read document content. |
| Network | It loads its own static files and Office.js from the domains above. It makes no other requests: no analytics, no back end, and document content is never sent anywhere. Audio plays only when the user asks (Shift-click on a symbol) and comes from the same site. |
| Storage | The browser's `localStorage` keeps two preferences: the chosen voice and the List/Chart layout. |
| Code | Plain JavaScript and static files, with no third-party runtime libraries. GitHub Actions runs the tests and publishes the site on every change to the `main` branch; the source is public at the link above. |

## Audio license

The recordings are by John Esling and Jill House, from the International Phonetic Association's interactive IPA chart. They're licensed CC BY-NC-ND 4.0 (non-commercial) and credited in the add-in. If the add-in would be used for commercial work, check whether the recordings may be used. The symbol library works without them.
