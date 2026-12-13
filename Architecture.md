## Architecture

### Luna ecosystem

![Luna ecosystem architecture](https://github.com/pranjallk1995/Luna_Visia/raw/main/docs/assets/luna-ecosystem.svg)

<!-- luna-models:start -->
**Which app uses which model.** All of them run on Luna Sentia, which keeps Socia's chat model on the GPU and lets the others visit; see its [Models](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#models) and [Changing a model](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#changing-a-model).

| Model | Served by | Used by | Before changing it |
| --- | --- | --- | --- |
| `huihui_ai/qwen3-vl-abliterated:8b-instruct` (Qwen3-VL 8B, uncensored) | Ollama, at 16k context for every app; in Socia's chat model's place while Luna looks at a photo | Lexia (`DOCUMENT_MODEL`), Visia (`VISION_MODEL`), Vibia (`CAPTION_MODEL`), Fiora (`OLLAMA_MODEL`), Socia's photo replies (`LUNASOCIA_VISION_MODEL`) | `model_checks/check_model.py`, then Lexia's, Visia's and Vibia's `model_evaluations/` and Socia's cat game |
| `huihui_ai/qwen3-abliterated:8b` (Qwen3 8B, uncensored) | Ollama, resident at `SENTIA_RESIDENT_CONTEXT` | Socia's chat (`LUNASOCIA_CHAT_MODEL`) | `model_checks/check_model.py --context 8192`, then Socia's `model_evaluations/` |
| `qwen3-embedding:0.6b` (Qwen3-Embedding 0.6B) | Ollama, resident beside Socia's chat model (1 GB, at 4k) | Lexia's semantic search and Scientia's search (`EMBEDDING_MODEL` in each); what Socia remembers by herself, and the lines of her memory a message is about (`LUNASOCIA_EMBED_MODEL`) | Re-embed with Lexia's `reindex_semantic_search`; train Socia's neurons again (her notebook 03, Part B) |
| Qwen-Image 2.1 Turbo (4-bit text encoder, int8 diffusion model) | Sentia's imagegen (diffusers), GPU, one picture at a time | Socia's pictures of Luna; pictures drawn on request in Vita (food), Vibia (covers), Visia (new images) and Scientia (entries) | A few pictures by hand |
| SigLIP 2 (`google/siglip2-base-patch16-224`) | Visia itself, GPU only | Visia's meaning search | Pinned in Visia's image; `backfill_metadata` re-embeds |
| CLAP (`laion/clap-htsat-unfused`) | Vibia itself, GPU or CPU | Vibia's listening and search | Pinned in Vibia's image; every track is heard again |
| Docling (layout, tables, OCR) | Lexia itself, GPU or CPU | Lexia's page reading | Pinned in Lexia's image |
| Whisper `large-v3-turbo`, Kokoro 82M | Socia itself, GPU (about 1.5 GB, and 0.2 GB for CUDA, loaded at start) or CPU | Socia's voice messages and Luna's voice (`LUNASOCIA_STT_MODEL`, `LUNASOCIA_TTS_VOICE`, `LUNASOCIA_VOICE_DEVICE`) | Listen to a few replies; downloaded on first use |
| InsightFace `buffalo_l` (SCRFD, ArcFace) | Socia itself, GPU (about 0.4 GB, loaded with the vision model for a photo) or CPU | Whose faces are in a photo, Luna's or the owner's, told to her vision model | Socia's `model_evaluations/self_recognition.py`; non-commercial licence |
<!-- luna-models:end -->

Every Luna app but Luna Socia is a React UI plus a FastMCP service on Luna Sentia's
`luna_sentia_network`; Socia, the owner's chat with Luna, is one service with no MCP
server of its own. Each app's data lives in Sentia's PostgreSQL (Lexia's documents and their extracted details in
Sentia's Neo4j graph), people sign in through Sentia's
`auth`, and model calls go through Sentia's model monitor, which times each one, samples
the GPU and keeps Socia's chat model resident, to its Ollama. Socia's pictures come from
Sentia's image service (Qwen-Image 2.1 with diffusers), which takes turns with Ollama on the GPU. Visia's SigLIP 2, Vibia's CLAP
and Lexia's Docling run inside those apps instead, each in a process that exits when idle.
Orange lines are Visia image URLs that other apps use: food images for Vita, room images
for Lumia, and cover art for Vibia. The rose line is lab reports: Vita reads the health reports Lexia stores,
with their results and PDFs, for its Health reports page. Grey dashed lines are planned: links into Fiora (tax
details from Lexia, transaction image and icon URLs from Visia). Luna Unia is the one home
for the other apps, on port 42069: it checks which Luna stacks are running and opens each
one with the shared sign-in. Luna Scientia keeps
chapters of AI conversations: a LangGraph workflow asks the assistant for each part over MCP, and
Sentia's embedding model makes them searchable by meaning. The purple line is the mood and beats of the track Vibia
plays, which Lumia's lights follow. The green line is Socia using the other apps' MCP tools
and Sentia's, as the owner: it signs in to them with OAuth like any MCP client, so Luna can
play music, dim the lights or find a photo from the chat.

| Component | Technology | Purpose |
| --- | --- | --- |
| UI | React + TypeScript (Vite), served by a Starlette gateway | Upload, search, galleries, Favorites, downloads, bulk actions, and authenticated hidden-image workflows |
| HTTP and MCP | FastMCP + Starlette routes | Assistant tools plus UI-facing image, metadata, Favorites, and hidden-vault endpoints |
| Image service | Python + Pillow | Validated ingestion, previews, ZIP delivery, safe file operations, and metadata coordination |
| Vision | Ollama in Luna Sentia | Local caption and tag generation with `huihui_ai/qwen3-vl-abliterated:8b-instruct` by default |
| Image embeddings | SigLIP 2 (`google/siglip2-base-patch16-224`) in the MCP container, GPU only | 768-number embeddings for similarity ordering, other apps, and future search; not served by Ollama |
| Database | PostgreSQL 17 in Luna Sentia (`luna-sentia-db`) | Metadata, SigLIP embeddings (pgvector), full-text search indexes, Favorites, hidden state, configuration, and credential hashes |
| Storage | Docker volumes | Original images; the database and Ollama models live in Luna Sentia's volumes |
| Database UI | Adminer in Luna Sentia | Local inspection of every Luna app's database on `luna-sentia-db` |
| Network | `luna_sentia_network` (external) | Shared private network created by Luna Sentia; services use project-specific aliases |

The main service flow is:

```text
React UI (through its gateway) or MCP client
        -> Luna Visia MCP/API
        -> image volume + PostgreSQL metadata
        -> Luna Sentia Ollama (luna-sentia-ollama) when image content changes
        -> SigLIP 2 in the MCP container (GPU) when image content changes
```

The UI reads original images from `image_data` as read-only. All mutations go through the MCP/API service so file and database changes remain coordinated.

## Vision model

The default model is `huihui_ai/qwen3-vl-abliterated:8b-instruct`, an uncensored Qwen3-VL 8B and the
model Lexia, Vibia, Fiora and Luna Socia's photos also use, so Ollama keeps one model loaded
for all of them. Use the `-instruct` tag: plain
`qwen3-vl:8b` is the thinking variant, which reasons at length before every reply
and ignores the JSON format Visia asks for. Each image records the model that
analyzed it (`analysis_model`, shown as "Analyzed by" in the preview); after
changing the model, `backfill_metadata` re-analyzes every image made by another one.
To use a different Ollama vision model,
add it to `SENTIA_MODELS` in Luna Sentia's `.env`, restart Sentia so it pulls
the model, then set `VISION_MODEL` in Visia's `.env`. For example, use Llama 3.2
Vision 11B:

```dotenv
# Luna_Sentia/.env
SENTIA_MODELS=qwen3-embedding:0.6b huihui_ai/qwen3-abliterated:8b huihui_ai/qwen3-vl-abliterated:8b-instruct llama3.2-vision:11b

# Luna_Visia/.env
VISION_MODEL=llama3.2-vision:11b
```

Visia reaches Ollama at `http://luna-sentia-ollama:11434` on the shared
`luna_sentia_network`; override it with `OLLAMA_URL` if needed. Ollama is never
published on a host port, and no API key or external image service is used.
Visia does not wait for the model at startup: uploads made before Sentia has
finished pulling it fail until the model is available.

### Before changing the model

Compare the new model with the current one on the whole gallery first:
[`model_evaluations/`](https://github.com/pranjallk1995/Luna_Visia/blob/main/model_evaluations/README.md) captions every stored image with
both, without writing to the database, and scores how well each caption matches its
image in SigLIP 2's space, plus failures, tag counts, language and time. Run Luna
Sentia's `model_checks/check_model.py` on the model before that; the full list of
checks is in Sentia's [Changing a model](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#changing-a-model).

## Metadata and search

Every add, upload, or replacement is analyzed before it is committed. The generated caption, normalized tags, content hash, model name, and timestamps are stored in PostgreSQL. Deletion removes the file and its metadata consistently.

The MCP tool:

```text
search_images(
  query: str = "",
  tags: list[str] | None = None,
  match_all_tags: bool = False,
  limit: int = 50,
  offset: int = 0
)
```

returns `{query, normalized_query, count, results[]}`, where each result contains `name`, `caption`, `tags`, and `updated_at`. Search reads the metadata index and never opens original images. PostgreSQL uses a generated weighted `tsvector` with a GIN index for English caption/tag full-text search and a second GIN index for tag array queries.

Run or resume an idempotent metadata backfill through the MCP `backfill_metadata` tool after importing images outside the normal ingestion flow.

## Telling copies apart

Each image keeps a 256-bit pixel hash (`pixel_hash`): a 16x16 difference hash of its greyscale, which says
for each pixel whether the next one is brighter. The same picture resized, re-compressed, brightened or
refitted to 3:2 keeps nearly the same hash. Measured on the owner's library on 29 November 2026:

| Pair | SigLIP 2 cosine | Pixel-hash bits that differ (of 256) |
| --- | --- | --- |
| A copy: JPEG quality 50, half or quarter size, 25% brighter, 3:2 fit | 0.935 to 0.999 | at most 8 |
| A copy cropped by 10% | 0.905 to 0.99 | about 127 |
| The closest different images (31,878 pairs) | up to 0.974 | 18 or more |

So the hash decides the same picture (12 bits or fewer), and the embedding only lists look-alikes (0.93 or
more), such as a crop, for a person or an assistant to judge. A flat image (a plain colour, a blank page)
has a hash of almost all zeros that other flat images share, so it counts only when its bytes are identical.
Images stored before the hash existed get it the first time a check needs it (`core/copies.py`).

## Data model

### Database diagram

Each person's schema (`u_<id>` in the `lunavisia` database) holds these tables, drawn from the live database. Lines are foreign keys; a table without one is joined by value (a name, a date, an ID kept as text). `PK` marks primary keys, `FK` foreign keys, `UK` unique columns.

```mermaid
erDiagram
    image_metadata {
        text name PK
        uuid image_id
        int8 size_bytes
        bpchar content_sha256
        text caption
        text_array tags
        text analysis_model
        timestamptz created_at
        timestamptz updated_at
        tsvector search_vector
        bool hidden
        bool favorite
        text public_url
        int4 showcase_rank
        vector embedding
        text embedding_model
        bool starter
        bytea pixel_hash
    }
    starter_pack {
        bool singleton PK
        text state
        text source
        timestamptz decided_at
        timestamptz loaded_at
    }
    starter_received {
        uuid source_image_id PK
        timestamptz received_at
    }
    vault_config {
        bool singleton PK
        text public_base_url
        timestamptz updated_at
    }
    vault_security {
        bool singleton PK
        bytea password_salt
        bytea password_hash
        bytea reset_pin_salt
        bytea reset_pin_hash
        int4 iterations
        timestamptz updated_at
    }
```

### `image_metadata`

Stores one row per image: immutable UUID, filename, byte size, SHA-256 content hash, a 256-bit difference hash of its pixels (`pixel_hash`, to tell a re-saved copy of a stored image), AI caption, normalized tag array, analysis model, creation and update timestamps, hidden state, favorite state, and optional public URL. A weighted PostgreSQL `tsvector` indexes filenames, captions, and tags, with additional indexes for the immutable ID, tags, hashes, hidden images, and Favorites.

The filename remains the storage key matching the image in the persistent `image_data` volume, while external references use the immutable UUID. Public URLs therefore survive filename changes. Legacy filename URLs remain readable for compatibility while that filename still exists. File mutations and metadata updates are coordinated by `ImageVaultService` so a failed operation does not intentionally leave half-applied state.

### `vault_security`

Legacy hidden-vault credential data may remain in upgraded databases for
compatibility, but the sign-in-gated Hidden Images UI no longer reads or updates it.

### `vault_config`

Stores the singleton optional public base URL used to generate immutable-ID image URLs. Updating the origin refreshes each URL without changing its image ID or filename.

The idempotent schema in `mcp/app/data/database.py` runs when the MCP service starts and applies additive upgrades for existing installations.

## Models

| Part | Model | Where it runs | Before changing it |
| --- | --- | --- | --- |
| Captions and tags | `VISION_MODEL` (default `huihui_ai/qwen3-vl-abliterated:8b-instruct`), 16k context | Sentia's Ollama, on the GPU | Compare it on every stored image with [`model_evaluations/`](https://github.com/pranjallk1995/Luna_Visia/blob/main/model_evaluations/README.md); afterwards `backfill_metadata` re-analyzes images made by another model |
| Meaning search | SigLIP 2 (`google/siglip2-base-patch16-224`, `EMBEDDING_MODEL` in `mcp/app/core/config.py`) | Here, on the GPU only, in its own process | Pinned in the image; after a change `backfill_metadata` re-embeds every image made by another model |

`VISION_MODEL` must be in Sentia's `SENTIA_MODELS`; Sentia's
[Changing a model](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#changing-a-model) lists every check to run first.

## The model outside Ollama

Besides the models it calls through Ollama, Luna Visia runs one of its own, inside its
backend: SigLIP 2 (`google/siglip2-base-patch16-224`), which turns every image and every search into an embedding for meaning search. It runs on the GPU only, in its own process, which loads on the first image or search and exits after `GPU_MODEL_IDLE_SECONDS` (120) unused, so the GPU is fully free again for Luna Sentia's resident chat model.

Its calls never pass through [Luna Sentia's model monitor](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#model-monitor), so the app counts them itself: whether the model is
loaded and on which device, its calls, failures, and busy time since the app started,
and the GPU memory this process holds (from torch, since WSL cannot split VRAM by
process). `GET /api/models` reports them, for the owner only, and the monitor's **Inside
the apps** card asks every ten seconds.

## Users and separate storage

Each person signs in with Google and has their own space in Luna Visia: the schema `u_<id>` in the `lunavisia` database, and the folder `u_<id>` in the `luna_visia_image_data` volume. It is created the first time they use the app. The owner adds, disables, and deletes people at Luna Sentia's `/admin`, and can hide this app from everyone else there; see [Users and separate storage](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#users-and-separate-storage).

### Connecting an MCP client

Add `https://<your visia MCP host>/mcp` to your client, such as Claude or ChatGPT, as a custom connector using OAuth. The client signs you in with Google and shows an approval page; check the return address, then allow it. Its tools then act only on your data. A request without a valid token gets 401.

### Starter library

Everyone starts with the images the owner has chosen, as their own copy in their own gallery. They can rename or delete a copy without touching anyone else's. Copies take no extra disk space, because the files are hard links on one volume and every change to a stored image replaces its file rather than writing into it. Each copy has its own ID and public link.

- Hidden images and favorites are never included.
- New uploads are not included unless the owner chooses them, so they stay private.
- Each image is given once: a copy someone deleted does not come back, and a name they already use keeps their own image.
- Later changes to the owner's original do not reach existing copies, and taking an image out of the library does not remove copies people already have.

The owner chooses with the `set_starter_images` MCP tool. Everyone gets chosen images straight away, including people who joined earlier.

In the code, `mcp/app/core/tenancy.py` holds who the current request or job acts for, `mcp/app/data/tenants.py` creates and removes each person's schema, and `mcp/app/transport/luna_mcp.py` checks connector tokens and the private token on `/api/` routes. Code that does not say who it acts for raises `NoUserError` rather than reading anyone's data.

### Starter pack

A fresh install begins with 191 AI-generated images: dishes, drinks, rooms, city skylines and the Luna app icons; Luna Vibia's starter pack brings its cover art. On its first start, Visia downloads them from this repository's [`starter-pack-v2` release](https://github.com/pranjallk1995/Luna_Visia/releases/tag/starter-pack-v2) (about 440 MB) and adds them to the owner's gallery as starter images, so everyone who signs in gets them too. They arrive with their captions, tags and SigLIP 2 embeddings, so search and meaning search work at once, without the vision model looking at each one. The gallery is usable meanwhile.

- It loads once. An install that already had images when it first started with this version never loads it, and neither does one that has loaded it before, even after the images are deleted.
- A download that fails is tried again, up to ten times a minute apart, then on the next start.
- Set `LUNAVISIA_STARTER_PACK_URL` blank in `.env` to start with an empty gallery, or point it at a pack of your own.

The pack holds the owner's starter images that Visia found AI-made (tagged `ai info`) or that are cover art; any other starter image, such as a photo of a person, stays out, because the pack is public. To make one from your own starter images:

```bash
docker compose exec mcp python -m app.services.starter_pack export /data/downloads/luna-visia-starter-pack.zip
docker compose cp mcp:/data/downloads/luna-visia-starter-pack.zip .
```

The code is in `mcp/app/services/starter_pack.py`.

In the code, `mcp/app/core/tenancy.py` holds who the current request or job acts for, `mcp/app/data/tenants.py` creates and removes each person's schema, and `mcp/app/transport/luna_mcp.py` checks connector tokens and the private token on `/api/` routes. Code that does not say who it acts for raises `NoUserError` rather than reading anyone's data.

