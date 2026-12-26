# İzlek 5.7

[Web capture, phone shortcut and version history](YENILIKLER-5.7.md)

[Phone analysis and test results](YENILIKLER-5.6.md)

[New tools and a comparison of four projects](YENILIKLER-5.5.md)

## Local model and tracking

On Windows, if Node.js and Ollama are installed, open `scripts/Izlek-Yerel-Y2.cmd` to work with the downloaded Qwen model. The model runs on your computer. If prompted, allow İzlek access to the local network. Select the local model in the research assistant or Z01 and check the server and source numbers. If the model does not respond, the application separately indicates the local text selection. Restart the launcher when the computer restarts.

In Y06, monitor the last server run and the source status separately. Delayed checks performed while the page is open do not show that the scheduler is running. Web tracking within the site is independent of the local model.

M06 evaluates signatures, file matches and certificate trust separately. It does not perform online certificate revocation checks. The anonymous control file for K03 is `examples/anonim-kalite.csv`.

[Web tracking, sources and checks](YENILIKLER-5.3.md)

[Workshop user guide and 72 checks](YENILIKLER-5.2.md)

[Try the İzlek 5.1 tools with sample data](YENILIKLER-5.1.md). The guide covers the ten projects examined and the limits of each adaptation.
A personal application for open-source research files, evidence review and reporting. The static site root is the `dist` directory. Run it over HTTPS or localhost. Opening files by double-clicking may prevent ES modules and browser security features from working.

## Installation

Follow the steps below with Node.js 24. The compiled version is also included in `dist`.

```sh
npm ci --ignore-scripts
npm run build
npm test
python3 -m http.server 8080 --directory dist
```

The interface, styles, file management and extensions are developed under `src/`. For a new tool or reader, see the [developer guide](GELISTIRME.md). `dist/` contains both generated output and static assets. Do not delete the entire directory.

## Basic use

On first launch, the Terminal view is selected. Previous color and mode preferences are retained. Use Ctrl+K or ⌘K to find tools, pages and notes. The / key opens the research area. File search works only on visible headings. Delete the open file from the Settings menu. The OSINT guide and Excel template are in the Help and Privacy window. The text counter is in the File and Text category under Tools.

## First research

1. Use "Inspect example" to open a completely fictional workspace. Each click creates a separate local example. Use New file to open a file for your own question.
2. Select a source in the Research tab. Compare open profiles one by one with official links and publications. A lack of search results cannot prove that an account does not exist. Navigating to another page closes the encrypted workspace.
3. Use the same wording for a shared claim. Enter the reported value, event date and first publisher separately. An explicit link or name similarity is not proof of identity.
4. Drag in a PDF, plain text or image. Text and a SHA-256 digest are extracted; keep the original file separately. The limit is 24 MB per file, 100 MB for video, and 200 findings per workspace. PDF text extraction is limited to the first 70 pages and 60,000 characters. For scanned documents, apply OCR to a page image.
5. In Analysis, inspect source matches and date differences. Fingerprint groups similar titles. Mismatches can occur when combining different spellings. The common-source check uses the publisher, address, and word overlap in the first 3,500 characters. TextRank quotes selected sentences. Types are suggested using keywords. Local generative assessment is available only in browsers supporting the Turkish Prompt API.
6. Under Reports, download PDF, Word, Excel or JSON. Select a Vault backup for encrypted storage. Restore JSON files as copies from the home screen.

## Storage and access

New work files are stored in the browser using Dexie and IndexedDB. If a password is set, AES-256-GCM is used with PBKDF2 SHA-256, 600,000 iterations, a random 16-byte salt, and a new 12-byte IV for each save. The file ID and last modified time remain visible. The password cannot be recovered. Legacy notebooks and previous exports are not encrypted. Lock and exit closes the open file. Back up your data before clearing browser data. Downloaded standard reports and CSV / JSON outputs are unencrypted.

In Connections, you can use a restricted API key or a Google OAuth web client for YouTube Data API v3. Register the exact redirect URI and authorized origin shown in Google Cloud. The consent screen may require the youtube.readonly scope. No client secret or account password is entered for a Google account connection. The key and access token are kept only in memory. Restrict the key to the site origin and the YouTube API. For other social services, sign in directly on the relevant platform. External searches and API requests send the query to the selected service. Reading web pages depends on CORS permission. Pasting HTML runs on the device.

## Open-source components

Cytoscape.js provides connections, D3 the timeline, Apache ECharts the status chart, Motion transitions, Lucide icons, and Dexie local storage. Tesseract.js handles Turkish and English OCR, PDF.js text extraction, exifr metadata, and FFmpeg.wasm frame extraction. EXIF and C2PA marker scanning does not perform cryptographic verification. A Content Credentials link is provided for signatures.

The OpenRefine FingerprintKeyer source file was taken from revision 40ebddc06712faff027b038cc23c932c3445e068. The build extracts character transformations from this source. The browser adaptation of the algorithm is in src/core.js. The full desktop application runs separately. Download the CSV and operation JSON from Analysis and import them into an OpenRefine project. Apply the operation JSON via Apply in Undo / Redo. You can then add the edited CSV to İzlek.

Dependency versions are pinned in package-lock.json. Licenses are in dist/mod/licenses.txt and dist/lib. The FFmpeg core is the single-threaded distribution of @ffmpeg/core 0.12.10. Core source and build scripts are in https://github.com/ffmpegwasm/ffmpeg.wasm and https://github.com/FFmpeg/FFmpeg. FFmpeg files are assembled in the browser on the first frame request.


## Integrations

Access these from the left menu, the home screen, or the Integrations tab of an open file. Add #integrations to the end of the address for a direct link. Reading creates a preview. Your research file does not change until you select and save a row. Original files are not sent to external services. External websites opened by the user and downloaded plain-text files are subject to their own privacy terms.

| Project | Function in İzlek |
| --- | --- |
| Source tracking | Collects RSS, Atom and Crossref records, deduplicates links, and summarizes them while the panel is open. |
| Transaction flow | Shows directed transactions in a CSV and net movements by currency. |
| STIX relationships | Turns entities and their directed relationships in the same JSON package into findings. |
| ArchiveBox | Reads a JSON index through Auto Archiver and exports addresses to archive as TXT. |
| SRT subtitles | Previews text from a local subtitle file alongside timecodes. |
| [ExifTool](https://github.com/exiftool/exiftool) | Read-only metadata extraction and ExifTool JSON on the device. GPS is off by default. |
| [Bellingcat OSM Search](https://github.com/bellingcat/osm-search) | Access to the hosted map tool and inspection of a CSV containing name, lat and lng columns. |
| [Overpass Turbo](https://github.com/tyrasd/overpass-turbo) | Prepares a map query by public place type. The user selects the map and area. Reads GeoJSON and Overpass JSON results. Map data © OpenStreetMap contributors, [ODbL](https://www.openstreetmap.org/copyright). |
| [ArchiveWeb.page](https://github.com/webrecorder/archiveweb.page) | Reads the pages/pages.jsonl and pages/extraPages.jsonl indexes in a WACZ file. External tools are used for recording and replay. |
| [Auto Archiver](https://github.com/bellingcat/auto-archiver) | Exports selected addresses to CSV with a webpages column. Reads source, date and status fields from result CSV or JSON records. Archiving is run separately. |
| [OpenSanctions](https://github.com/opensanctions/opensanctions) | Searches the official site and inspects FollowTheMoney JSON, NDJSON or CSV results. The database is not distributed. [Data license and source restrictions](https://www.opensanctions.org/licensing/) also apply. |
| [OpenAleph](https://github.com/openaleph/openaleph) | Searches an XLSX index in a ZIP, XLSX, JSON, CSV and local DOCX, PDF or text. No server is installed; search is limited to selected indexes and documents. |
| [Sherlock](https://github.com/sherlock-project/sherlock) and [Maigret](https://github.com/soxoj/maigret) | Shows candidates from existing CSV, TXT, JSON or NDJSON output in the profile reports panel. No identity matching is performed. |
| Subfinder | Local quality summary of an authorized organization's prepared TXT or JSONL inventory. Addresses are not stored. |

ExifTool 13.69 is loaded with WebAssembly via @colorhythm/exiftool-wasm 1.0.14. Version and source information is in dist/mod/exif-build.json. See dist/lib/ExifTool-Artistic.txt for Phil Harvey's ExifTool code and dist/mod/licenses.txt for the WebAssembly binding. Other projects use İzlek's own modules, open data formats, or external web interfaces.

ZIP and WACZ files are limited to 120 MB each; other files to 24 MB each. For OpenAleph, up to 25 files and 120 MB total can be selected at once. At most 5,000 records are read per preview. Indexes read from an archive are limited to 18 MB total, 12 MB per index, and 30 components. Formulas, macros, WARC, and web code in archives are not executed.


## Themes and research notebook

On the Appearance page, choose one of nine color palettes. Light, dark and system modes, text size, motion and transparency preferences are stored in the browser. Add #themes or #notes to the site address for direct access to themes or the notebook.

In the research notebook, you can use card and list views, projects, tags, note colors, filters, and pinning. The note window has four templates. Writing tools add Markdown headings, bold, italics, lists, quotes and task markers. İzlek also highlights text between double equals signs. The toolbar includes preview and focus modes. Ctrl or ⌘ with B, I or S is the shortcut for bold, italics or save. Press Esc to exit focus mode.

Edits are stored as separate drafts when you pause. Deleting a draft preserves the last saved note. Deleting the note also removes its draft. Drafts are not exported. Save open drafts and clear filters before backing up. A JSON backup preserves projects, pins, colors, tags and ratings. Markdown, CSV, RIS and print outputs also follow the active filters.

The notebook and drafts are unencrypted local browser data. Prefer password-protected research files for sensitive findings. Observations formatted with the same tools in a research file do not create drafts in the general notebook. Save these observations before closing the file.
