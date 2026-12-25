# Sahl apps — downloads

This public repo holds **only finished installers** of the apps, and the small feed each app reads to update itself.
The source code of every app lives in its own private repo.

| App | Feed | Latest files |
|---|---|---|
| سَهْل (Sahl) | [`apps/sahl/version.json`](apps/sahl/version.json) | [Releases](../../releases) (tags `sahl-v…`) |

## Adding another app
Push a branch `incoming/<app>` containing `incoming/release.json` and the files (in parts under 100 MB if needed):
```json
{ "app": "my-app", "title": "My App", "version": "1.0.0", "notes": { "ar": ["…"], "en": ["…"] },
  "files": { "windows": { "name": "My-App-Setup-1.0.0.exe", "sha256": "…" },
             "android": { "name": "My-App-1.0.0.apk", "sha256": "…" } } }
```
Files go in as `incoming/windows.part00`, `incoming/windows.part01`, … `incoming/android.part00`.
The workflow joins and verifies them, creates the release `my-app-v1.0.0`, then updates `apps/my-app/version.json`.

## Content updates

`apps/<app>/content/` holds an app's published content, separate from its installers:
`content.json` + `content.sig` is the latest version; `history/vN.json` + `.sig` keeps every version for good;
`index.json` lists them. The apps accept content only if its Ed25519 signature matches the key built into them,
so nothing in this public repo can change what users see. Publishing is done from the app's developer edition.
