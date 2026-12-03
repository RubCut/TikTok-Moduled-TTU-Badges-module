# TikTok-Moduled-TTU-Badges-module

TikTok You community badges inside TikTok Moduled, with custom images and an
offline cache. This module cannot purchase badges or grant TikTok verification.

Install the module from the [official catalog](https://rubcut.github.io/TModuled-OFRepo/),
or download the ZIP referenced by `downloadUrl` in [`module.json`](module.json)
and import it through the manager. The descriptor provides the module version
and the SHA-256 of that archive.

## Catalog descriptor

The stable descriptor URL for the official OFRepo catalog is:

```text
https://raw.githubusercontent.com/RubCut/TikTok-Moduled-TTU-Badges-module/main/module.json
```

The root [`module.json`](module.json) adds the download URL, SHA-256, catalog card,
license, and testing information to the archive's eight manifest fields. Keep the
manifest inside the ZIP limited to those eight fields and ensure they match the
descriptor. Keep the module ID stable across updates.

OFRepo checks an approved source every hour. To publish an update:

1. Build a new ZIP with a strictly larger `versionCode` and upload it to a new
   GitHub Release asset URL.
2. Copy the ZIP's eight manifest fields into the root `module.json`, then update
   `downloadUrl` and `archiveSha256` (`sha256sum tiktok-you-badges-module.zip`).
3. Update the card, testing information, and compatibility to describe that release,
   and publish the descriptor change to `main`.

After OFRepo approves this stable URL, later valid versions appear automatically.
Do not replace ZIP bytes without increasing `versionCode` or move the descriptor
URL without review. See the [OFRepo descriptor format](https://github.com/RubCut/TModuled-OFRepo/blob/main/docs/EXTERNAL_MODULE_DESCRIPTOR.md).

Use the [latest manager release](https://github.com/RubCut/TIkTok-Moduled/releases/latest)
for catalog installation. Direct ZIP import uses the archive's internal manifest.
