## Quickstart

On one machine you need no `.env`. Clone Visia beside [Luna Sentia](https://github.com/pranjallk1995/Luna_Sentia),
which runs its database, models, and sign-in, then start both:

```sh
git clone https://github.com/pranjallk1995/Luna_Sentia.git
git clone https://github.com/pranjallk1995/Luna_Visia.git
./Luna_Sentia/luna.sh start visia
```

`start` pulls the release images, starts Sentia and waits until it is healthy, then starts
Visia. Once both are up, it deletes the images their new ones replaced. Open
<http://localhost:18505> and sign in as Sentia's owner with one click. To run your
local code instead, use `./Luna_Sentia/luna.sh start --build visia`. Before giving Visia a
public address, set your own secrets as described in [Start](#start). Every option of
`luna.sh` is in [Start everything](https://github.com/pranjallk1995/Luna_Sentia#start-everything).

<p align="center">
  <a href="https://github.com/pranjallk1995/Luna_Sentia/blob/main/assets/luna-sh-demo.mp4"><img src="https://raw.githubusercontent.com/pranjallk1995/Luna_Sentia/main/assets/luna-sh-demo.webp" alt="A terminal running luna.sh: starting Sentia and every app, showing one app's containers, stopping and starting Lumia alone, listing every app's containers, then watching Lumia while a saved file syncs and restarts its UI" width="900"></a>
</p>

<p align="center"><em>Start everything, check one app, stop and start it alone, list every app, then
develop with <code>--watch</code>. Select it for the sharper video.</em></p>

## Releases

Each release is on the [Releases page](https://github.com/pranjallk1995/Luna_Visia/releases), with what changed and how to
upgrade. The `docker-compose.yaml` on `main` names the images of the latest release, so
`git pull`, then `./Luna_Sentia/luna.sh start`, updates to it. When a release needs a newer
Luna Sentia, its notes say so: upgrade Sentia first. The release of every Luna app is
listed in [Luna Sentia's Releases](https://github.com/pranjallk1995/Luna_Sentia#releases).

## Start

Start [Luna Sentia](https://github.com/pranjallk1995/Luna_Sentia) first and wait until it is healthy. Sentia runs
the PostgreSQL server that holds Visia's `lunavisia` database, serves the models,
and creates the shared `luna_sentia_network` every Luna app joins. Visia has no
database of its own: started before Sentia is healthy, it cannot reach its
data and keeps restarting until it can.

```sh
cd ../Luna_Sentia
docker compose up -d --wait postgres ollama adminer
docker compose run --rm postgres-init   # creates the lunavisia role and database
docker compose ps                       # postgres and ollama must show (healthy)
```

See [Is Sentia healthy?](https://github.com/pranjallk1995/Luna_Sentia#is-sentia-healthy) if they do not.

To start Sentia and every Luna app together, with or without Compose Watch, use
`../luna.sh start [--watch]`; see the
[Sentia README](https://github.com/pranjallk1995/Luna_Sentia#start-everything).

> **On one machine, no `.env` is needed.** Every password and token has a localhost default
> (`lunavisia-dev`, `lunavisia-dev-token-for-localhost-only`), and with no allowlist only Sentia's
> owner may sign in. Clone this repository beside `Luna_Sentia` and run `./Luna_Sentia/luna.sh start`.
> Set your own values, as below, before reaching Visia through a tunnel: `luna.sh` refuses a
> public address that still uses a default.

For a tunnel, create a private `.env`:

```dotenv
# Must equal LUNAVISIA_DB_PASSWORD in Luna_Sentia/.env
POSTGRES_PASSWORD=replace-with-a-private-database-password
VISION_MODEL=huihui_ai/qwen3-vl-abliterated:8b-instruct
LUNAVISIA_PUBLIC_BASE_URL=
LUNAVISIA_API_TOKEN=replace-with-a-random-value-of-at-least-32-characters
LUNAVISIA_ALLOWED_EMAILS=*
```

`LUNAVISIA_API_TOKEN` is a shared secret between the UI and the MCP server, not a key issued by any service. Generate your own random value of at least 32 characters:

```sh
openssl rand -hex 32
```

`LUNAVISIA_COMPANION_TOKEN` is optional. When it is set, Luna Vita and Luna Vibia can store generated images here, such as food images and cover art. They send it as a bearer token to `POST /api/companion/images`, with one source (`image_url`, `content_base64`, or a chat `file`) plus an optional `name` and `tags`. Visia stores and captions the image, or returns the copy it already has for identical bytes, and answers with its stable `public_url`. Use one random value, set the same in all three apps' `.env` files. Leave it empty to turn the route off.

`*` allows everyone with a Luna account; otherwise separate accounts with commas. `LUNAVISIA_PUBLIC_BASE_URL` is optional;
`MCP_PUBLIC_URL` is optional and defaults to `http://localhost:18005`; set it to your public HTTPS origin when the server is exposed (plain HTTP is accepted only for localhost).
leave it blank when stable public image URLs are not needed.

### Sign-in

Visia signs people in through Luna Sentia's single sign-on: one Google sign-in at
Sentia opens every Luna app, and **Sign out** in any app signs out of all of them.
Visia needs no Google client of its own. Set in `.env`:

- `LUNA_SSO_URL`: Sentia's public sign-on address (`SENTIA_AUTH_PUBLIC_URL` in
  Sentia's `.env`), for example `https://auth.lunaapps.fyi`.
- `LUNA_SSO_INTERNAL_URL`: `http://luna-sentia-auth:8000`, where Visia checks
  sessions over `luna_sentia_network`.
- `LUNAVISIA_ALLOWED_EMAILS`: who may use Visia among the people with a Luna account: `*`
  for everyone, or a comma-separated list. Checked after Sentia confirms who is signed in.

Sentia's auth service must be healthy before Visia can sign anyone in; see
[Single sign-on](https://github.com/pranjallk1995/Luna_Sentia#single-sign-on) for its setup.

Start Luna Visia:

```sh
docker compose up --build
```

Open:

- UI: <http://127.0.0.1:18505>
- Service health: <http://127.0.0.1:18005/health>
- Favicon and icons: <http://127.0.0.1:18005/favicon.ico> and `/icons/icon-{48,96,192,512}.png`; the 48 and 96 px icons are also embedded in the MCP `initialize` server info so connector clients such as Claude can show them.
- MCP endpoint: <http://127.0.0.1:18005/mcp> (clients sign in; see Connecting an MCP client)

The example keeps these development defaults:

| Setting | Default |
| --- | --- |
| Database | `lunavisia` |
| Username | `lunavisia` |
| Password | `lunavisia-dev` |
| Database host inside Docker | `luna-sentia-db` |

The API token and Google-account allowlist default to localhost-only values (a dev token, and Sentia's owner alone); set your own before going public.

Docker is not started automatically by repository setup or validation.

Luna Sentia pulls the vision model; make sure `VISION_MODEL` is listed in
Sentia's `SENTIA_MODELS`. Open Luna Visia at
<http://127.0.0.1:18505>. After signing in,
the Hidden Images tab asks for your hidden-items PIN, which you set once in Luna Sentia
at `/pin` for Visia, Lexia, and Vibia.

Check GPU use while analysis is active:

```sh
docker compose -f ../Luna_Sentia/docker-compose.yaml exec ollama ollama ps
nvidia-smi
```

If NVIDIA passthrough is unavailable, remove `gpus: all` from the Ollama service in Luna Sentia to use the CPU fallback. Captioning will still work but will be slower.

## Codex MCP configuration (optional)

Add the following to the Codex `config.toml` in `.codex` directory in root:

```toml
[mcp_servers.lunavisia]
url = "https://visia-mcp.example.com/mcp"
enabled = true
required = false
startup_timeout_sec = 20
tool_timeout_sec = 60
```

A task that was already open before a new tool was added may need to be reloaded or reopened for tool discovery.
