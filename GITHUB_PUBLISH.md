# Publishing DC-Showroom to GitHub

This folder is a **GitHub-ready copy** of your laboratory project. Your original files in `E:\DC-Showroom\` are unchanged.

## What was prepared

| Included | Excluded (stay on lab machine) |
|----------|-------------------------------|
| Application source (`src/`, `src-tauri/`) | `node_modules/`, `dist/`, `src-tauri/target/` |
| `pnpm-lock.yaml`, configs | `DC-Showroom-Portable/`, built `.exe` / `.msi` |
| Documentation in `docs/` | Large videos, Word docs, installers (VLC, DB Browser zip) |
| Lab tools in `tools/` (sanitized IPs) | Private broker/PLC IPs from original `Mqtt.py` |
| Sample images in `assets/images/` | Full `Documentation/` folder (~200 MB+ media) |

## Steps to publish

### 1. Create a GitHub repository

1. Go to [github.com/new](https://github.com/new)
2. Name: `dc-showroom` (or your preference)
3. **Do not** initialize with README (this folder already has one)
4. Create the repository

### 2. Initialize git in this folder

```powershell
cd E:\DC-Showroom\GitHub-DC-Showroom

git init
git add .
git commit -m "Initial release: DC-Showroom IoT control center"
git branch -M main
git remote add origin https://github.com/haseeb-engr/dc-showroom.git
git push -u origin main
```

### 3. Before pushing — checklist

- [x] Repository URL set to `haseeb-engr/dc-showroom`
- [ ] Confirm no `.env` with real credentials is present
- [ ] Review `tools/` — only example bridge with env vars is included
- [ ] Decide on license (MIT included; change in `LICENSE` if needed)
- [ ] Optional: add a GitHub Release with `pnpm tauri build` MSI artifact

### 4. Large files

If you need to add videos or large binaries later, use [Git LFS](https://git-lfs.github.com/) or host them on Releases — do not commit multi‑MB executables to the main branch.

## Syncing future changes

When you update the lab copy under `E:\DC-Showroom\dc-showroom\`:

1. Copy changed source files into `GitHub-DC-Showroom\`
2. Or re-run the preparation script (contact maintainer / re-run agent task)
3. Commit and push from `GitHub-DC-Showroom`

## Repository size

After cleanup, the repository is ~20 MB (mostly documentation SVG/images). Clones build dependencies via `pnpm install` (~300–800 MB locally).
