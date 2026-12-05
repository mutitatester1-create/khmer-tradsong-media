# Server backup of the song media

The app streams every song from GitHub
(`mutitatester1-create/khmer-tradsong-media`, via raw.githubusercontent.com) and
falls back to these copies on `https://tradsong.kode4u.tech/` (this folder, served by
Apache from the repo; see `deploy/SETUP.md`) when GitHub fails.
The app does not bundle any of these files.

The server gets these files with `git pull` (`deploy/update.sh`): nothing to upload by hand.

Rebuild: `tool/catalog/stage_media.py` → `titles_agy.py` → `build_catalog.py`,
then publish with `tool/catalog/publish_github.sh`.
