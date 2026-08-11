# Becker Hub — Release Artifacts

Public download host for **Becker Hub** desktop builds.

> This repository contains only **compiled binaries and checksums**. It is not the
> source repository. For the app itself, the marketing site, and docs, see the
> [Becker Hub web app](https://becker-hub-web.vercel.app).

## Latest release

### v0.1.1 — Windows (x64)

| Asset | Size | SHA-256 |
|-------|------|---------|
| [Becker.Hub-0.1.1-win.zip](https://github.com/rorshopping/becker-hub-releases/releases/download/v0.1.1/Becker.Hub-0.1.1-win.zip) | 1.34 GB | `3fb77a7f3f96cc3e7472f2b77d4c2c1561fabf5f1a3eabf1fc08128ffa39f61a` |
| [checksums-windows.txt](https://github.com/rorshopping/becker-hub-releases/releases/download/v0.1.1/checksums-windows.txt) | 91 B | — |

A list of every release with its assets is available on the
[Releases page](https://github.com/rorshopping/becker-hub-releases/releases).

## Verify your download

Always verify the downloaded archive against its SHA-256 checksum before running it.

**Windows (PowerShell):**

```powershell
curl -O https://github.com/rorshopping/becker-hub-releases/releases/download/v0.1.1/Becker.Hub-0.1.1-win.zip
certutil -hashfile Becker.Hub-0.1.1-win.zip SHA256
```

The output must equal `3fb77a7f3f96cc3e7472f2b77d4c2c1561fabf5f1a3eabf1fc08128ffa39f61a`.

**macOS / Linux:**

```bash
shasum -a 256 Becker.Hub-0.1.1-win.zip
```

## Notes

- **Asset names**: GitHub normalizes release-asset filenames, replacing spaces with dots
  (e.g. `Becker Hub-0.1.1-win.zip` on disk → `Becker.Hub-0.1.1-win.zip` here). Use the
  canonical dot-names above or your links will 404.
- **The LLM model is NOT bundled**: the ~5.3 GB Gemma model is downloaded automatically by
  the app on first use; it is intentionally kept out of the archive.
- **macOS / Linux**: not yet built for this release.
- **Source**: the source repo is private, so its GitHub Releases cannot serve anonymous
  downloads — this artifacts repo exists specifically to host public binaries.