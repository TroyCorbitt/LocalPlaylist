# LocalPlaylist 3.5

Local-first YouTube playlist management with rule-based and optional AI-assisted classification.

**Release status:** Source recovered from the v3.5 updater; application files are pending upload.

## Features
- Import and synchronize YouTube playlists.
- Filter by artist, genre and video type; bulk edit tags and export CSV.
- Review Gemini smart-scan proposals, compare playlists and run targeted classification.
- Create playlists from selected videos.

## Getting started (after source upload)
Requires Python 3.9+ and a modern browser. Run `python3 app.py` and open http://127.0.0.1:8772. Stop with Ctrl+C. Set LOCALPLAYLIST_PORT to override the port.

Enable YouTube Data API v3 in Google Cloud Console, configure OAuth consent, create a Desktop app OAuth client and import its JSON in the application settings. Connect your YouTube account and select playlists to scan.

For optional AI tagging, configure your own Gemini API key. Check model availability, quota and costs before scanning; review AI proposals before applying them.

## Architecture
| File | Purpose |
|---|---|
| app.py | Local HTTP server, OAuth, API integrations, classification and persistence |
| index.html | Library and filters |
| smart.html | Smart scanning and review |
| compare.html | Playlist comparison |
| targeted.html | Targeted classification |

## Privacy and limitations
The server binds to loopback. Local JSON data lives under data/ and is excluded from version control. Never publish credentials, tokens or personal library data. AI scans may send video URLs and metadata to the configured provider. YouTube quotas and access restrictions apply. Live integrations and original tests have not been verified for the recovered release.

## Contributing
Report reproducible issues with expected and actual behavior. Remove private data and secrets from reports. Keep changes focused and document configuration changes.
