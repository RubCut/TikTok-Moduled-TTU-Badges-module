# TikTok-Moduled-TTU-Badges-module

TikTok You community badges inside TikTok Moduled, with custom images and an
offline cache. This module cannot purchase badges or grant TikTok verification.

Download the [module ZIP](https://github.com/RubCut/TikTok-Moduled-TTU-Badges-module/releases/download/1.0/tiktok-you-badges-module.zip)
and import it through the manager. The existing release tag is `1.0`; the manifest
inside its ZIP identifies module version `1.0.6`, `versionCode: 7`.

## Catalog descriptor

The stable descriptor URL for the official OFRepo catalog is:

```text
https://raw.githubusercontent.com/RubCut/TikTok-Moduled-TTU-Badges-module/main/module.json
```

The root [`module.json`](module.json) adds the download URL, SHA-256, catalog card,
license, and testing information to the archive's eight manifest fields. Keep the
manifest inside the ZIP limited to those eight fields. The descriptor migration
uses the exact existing ZIP; its ID, version, configuration, and code are unchanged.

OFRepo checks an approved source every hour. To publish an update:

1. Build a new ZIP with a strictly larger `versionCode` and upload it to a new
   GitHub Release asset URL.
2. Copy the ZIP's eight manifest fields into the root `module.json`, then update
   `downloadUrl` and `archiveSha256` (`sha256sum tiktok-you-badges-module.zip`).
3. Update the card, testing information, and compatibility to describe that release,
   and merge the descriptor change into `main`.

After OFRepo approves this stable URL, later valid versions appear automatically.
Do not replace ZIP bytes without increasing `versionCode` or move the descriptor
URL without review. See the [OFRepo descriptor format](https://github.com/RubCut/TModuled-OFRepo/blob/main/docs/EXTERNAL_MODULE_DESCRIPTOR.md).

Installation through this descriptor requires [manager 1.0.4 or later](https://github.com/RubCut/TIkTok-Moduled/releases/tag/v1.0.4).
Manager `1.0.3` rejects the new card fields; importing the ZIP directly still uses
the existing module format.
