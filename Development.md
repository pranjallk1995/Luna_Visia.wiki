## Project structure

The backend follows the same layered package layout across all three Luna apps:

- `mcp/app/core/` - configuration, validation models, and domain primitives.
- `mcp/app/data/` - database setup, repositories, and storage adapters.
- `mcp/app/services/` - transport-independent use cases and orchestration.
- `mcp/app/integrations/` - external services, devices, and peer-app clients.
- `mcp/app/transport/` - FastMCP tools, HTTP routes, authentication, and branding.
- `mcp/app/main.py` - the small composition root that wires the layers together.

Luna Vita, Luna Lumia, and Luna Visia share this layout:

```text
.
├── docker-compose.yaml     # services, shared-network membership, and Compose Watch rules
├── README.md
├── UI_STYLE_GUIDE.md       # shared Luna visual reference
├── docs/assets/            # README screenshots
├── mcp/                    # FastMCP server: MCP tools plus UI-facing HTTP routes
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── app/                # main.py composition root, config, database, models,
│   │                       # repositories, services, mcp_tools, http_routes,
│   │                       # and the app's own domain modules
│   ├── scripts/            # one-off maintenance scripts, when needed
│   └── tests/              # python -m unittest discover -s tests
└── ui/                     # Web interface
    ├── Dockerfile          # builds the React app, then the gateway image
    ├── requirements.txt
    ├── gateway.py          # serves the app; checks sign-in; fronts the backend
    ├── images.py           # vault file facts and cached WebP thumbnails
    ├── sso.py              # single sign-on through Luna Sentia
    ├── config.py           # environment-backed settings
    ├── assets/             # source logos
    ├── tests/              # gateway tests: python -m unittest discover -s tests
    └── web/                # the React app (TypeScript, Vite)
        ├── public/         # logo and favicon
        └── src/            # App, api, uploads, lib, styles, components/
```

The browser runs the interface, so a click, a search, or a page change needs no
server round trip. All data goes through the gateway, which checks the shared
Luna session and allowlist first and holds the backend's API token, so the token
never reaches the browser. Only the backend routes the UI uses are forwarded.

## Development workflow

Use Docker Compose Watch to keep the running development stack aligned with local
source changes:

```sh
docker compose up --build --watch
```

Gateway changes are synchronized into `/workspace/ui` and restart the gateway;
changes under `ui/web/` rebuild the image. For hot reload while working on the
browser app, run `npm install && npm run dev` in `ui/web/`. Its tests run with
`npm test`, and `npm run build` type-checks it. MCP source changes are synchronized into `/workspace/mcp`
and restart only the MCP service so newly registered tools become available from
the server. Changes to either service's `requirements.txt` or `Dockerfile`
rebuild that service. Python caches, test caches, and MCP tests are ignored by the
runtime watcher. Named image and database volumes are never watched or
synchronized.

Compose Watch is a foreground process and must remain running for source sync.
If it exits or its terminal closes, restart it with `docker compose watch`.

If the stack is already running, attach the watcher with `docker compose watch`.
An already-open Codex task may still need to be reopened after an MCP tool-schema
change so the client refreshes its discovered tool catalog.

### UI modules

- `ui/gateway.py` - `UIGateway`: serves the built app, reports the session and settings at `/auth/session`, serves thumbnails and files, and forwards an allowlist of backend routes with the private API token.
- `ui/images.py` - `ImageFiles`: pairs backend metadata with vault files (size, dimensions, order) and encodes cached WebP thumbnails.
- `ui/sso.py` - single sign-on through Luna Sentia: checks the shared `luna_sso` cookie with Sentia, and applies the allowlist.
- `ui/config.py` - `UIConfig` and `SSOConfig`: gateway settings, plus the page size, tag limits, and upload types the browser app reads from `/auth/session`.
- `ui/web/src/App.tsx` - sign-in pages, header, and section navigation.
- `ui/web/src/api.ts` - the gateway's routes and the React Query hooks; changes apply on screen first and roll back if the server refuses them.
- `ui/web/src/uploads.ts` - the upload queue, which keeps running when the dialog is closed.
- `ui/web/src/lib.ts` - pure helpers for names, sizes, search, paging, selections, and bulk edits.
- `ui/web/src/components/` - `Gallery`, `ImageCard`, `BulkBar`, `BulkEditDialog`, `PreviewDialog`, `UploadDialog`, `ConfirmDialog`, `Dialog`, `Pager`, `SearchBox`, and `Toasts`.
- `ui/web/src/styles.css` - the Luna visual system.
- `ui/requirements.txt` - Python dependencies used by the UI container.
- `ui/Dockerfile` - builds the UI container image.

### MCP modules

- `mcp/app/main.py` - `LunaVisiaApplication` composition root: builds the database, repositories, services, and server, then runs it.
- `mcp/app/transport/mcp_tools.py` - `VisiaMCPTools`, the public MCP image-management tools (hidden images are never reachable here).
- `mcp/app/transport/http_routes.py` - `VisiaHTTPRoutes`, the REST routes used by the UI and public image links, with uniform error translation and service-token checks for Hidden Images.
- `mcp/app/services/application.py` - use cases: `VisibleImageService` and `HiddenImageService` (sharing `ImageCollectionService`), `ImageIndexer` (analysis and backfill), `SearchService`, `PublicURLService`, and the `VisiaService` facade.
- `mcp/app/data/repositories.py` - PostgreSQL persistence for image metadata, public URLs, and legacy hidden-vault credentials.
- `mcp/app/data/database.py` - `Database` connection handling and the idempotent schema.
- `mcp/app/data/storage.py` - `ImageStorage`, safe vault paths plus write, rename, and delete operations that roll back if metadata persistence fails.
- `mcp/app/services/media.py` - upload byte validation, chat previews and contact sheets, and `ImageArchive` (uncompressed ZIPs with original filenames).
- `mcp/app/services/downloads.py` - `DownloadStore`, short-lived ZIP archives behind unguessable `/api/downloads/{token}` links.
- `mcp/app/integrations/remote.py` - `ImageSourceResolver` for chat file references, Base64, data URLs, and SSRF-guarded HTTPS upload sources.
- `mcp/app/services/uploads.py` - `UploadLinkStore`, single-use upload tickets behind `/api/uploads/{token}`.
- `mcp/app/core/models.py` - `ImageAnalysis`, `ImageRecord`, `MetadataChange`, and `MetadataRules` (caption, tag, and search-text normalization).
- `mcp/app/integrations/vision.py` - `OllamaVisionAnalyzer`, local vision-model requests.
- `mcp/app/transport/branding.py` - `ServerBranding`, the bundled icon set in `mcp/app/assets/` (favicon plus PNG sizes) exposed as MCP server-info icons and HTTP icon routes.
- `mcp/app/transport/auth.py` - constant-time bearer authentication for signed-in UI requests to Hidden Images routes.
- `mcp/app/transport/security.py` - legacy password/PIN authentication retained only for database compatibility and migration history.
- `mcp/app/core/config.py` - reads and validates MCP settings, including database, image, Ollama, and vision-model configuration.
- `mcp/app/__init__.py` - marks the MCP application directory as a Python package.
- `mcp/tests/` - automated tests for the services, MCP tools, HTTP routes, media helpers, and security safeguards, using in-memory fakes from `fakes.py`.
- `mcp/requirements.txt` - Python dependencies used by the MCP container.
- `mcp/Dockerfile` - builds the MCP container image.

The dark theme is in `ui/web/src/styles.css`. Stop the stack with `docker compose down`; named volumes remain.

## Code quality

[Luna Sentia's SonarQube](https://github.com/pranjallk1995/Luna_Sentia/wiki/Operations#sonarqube-code-quality)
analyses this repository as the project `luna-visia`: each night, and through GitHub Actions on every push to `main`
(`.github/workflows/sonar-scan.yml`, which calls Sentia's shared workflow). Each analysis runs the tests under coverage
in the app's own images first, so the dashboard shows test coverage beside bugs, vulnerabilities and code smells. Run
it by hand from the **Actions** tab, or locally with `./Luna_Sentia/luna.sh sonar visia`.

