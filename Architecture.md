## Architecture

### Luna ecosystem

![Luna ecosystem architecture](https://github.com/pranjallk1995/Luna_Visia/raw/main/docs/assets/luna-ecosystem.svg)

Luna Visia is a React UI plus a FastMCP service on Luna Sentia's
`luna_sentia_network`: its data lives in Sentia's PostgreSQL, people sign in
through Sentia's `auth`, and model calls go to Sentia's Ollama. Orange lines are
Visia image URLs that other apps use: food images for Vita, room images for
Lumia, and cover art for Vibia. Grey dashed lines are planned: links into Fiora
(tax details from Lexia, transaction image and icon URLs from Visia). Luna Unia
is the one home for all of them, on port 42069: it checks which Luna stacks are
running and opens each one with the shared sign-in. The purple line is the mood and
beats of the track Vibia plays, which Lumia's lights follow.

| Component | Technology | Purpose |
| --- | --- | --- |
| UI | React + TypeScript (Vite), served by a Starlette gateway | Upload, search, galleries, Favorites, downloads, and authenticated hidden-image workflows |
| HTTP and MCP | FastMCP + Starlette routes | Assistant tools plus UI-facing image, metadata, Favorites, and hidden-vault endpoints |
| Image service | Python + Pillow | Validated ingestion, previews, ZIP delivery, safe file operations, and metadata coordination |
| Vision | Ollama in Luna Sentia | Local caption and tag generation with `qwen3-vl:8b-instruct` by default |
| Database | PostgreSQL 17 in Luna Sentia (`luna-sentia-db`) | Metadata, full-text search indexes, Favorites, hidden state, configuration, and credential hashes |
| Storage | Docker volumes | Original images; the database and Ollama models live in Luna Sentia's volumes |
| Database UI | Adminer in Luna Sentia | Local inspection of every Luna app's database on `luna-sentia-db` |
| Network | `luna_sentia_network` (external) | Shared private network created by Luna Sentia; services use project-specific aliases |

The main service flow is:

```text
React UI (through its gateway) or MCP client
        -> Luna Visia MCP/API
        -> image volume + PostgreSQL metadata
        -> Luna Sentia Ollama (luna-sentia-ollama) when image content changes
```

The UI reads original images from `image_data` as read-only. All mutations go through the MCP/API service so file and database changes remain coordinated.

## Vision model

The default model is `qwen3-vl:8b-instruct`, the model Lexia and Fiora also use, so
Ollama keeps one model loaded for all of them. Use the `-instruct` tag: plain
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
SENTIA_MODELS=qwen3-vl:8b-instruct qwen3-embedding:0.6b llama3.2-vision:11b

# Luna_Visia/.env
VISION_MODEL=llama3.2-vision:11b
```

Visia reaches Ollama at `http://luna-sentia-ollama:11434` on the shared
`luna_sentia_network`; override it with `OLLAMA_URL` if needed. Ollama is never
published on a host port, and no API key or external image service is used.
Visia does not wait for the model at startup: uploads made before Sentia has
finished pulling it fail until the model is available.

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

## Data model

### `image_metadata`

Stores one row per image: immutable UUID, filename, byte size, SHA-256 content hash, AI caption, normalized tag array, analysis model, creation and update timestamps, hidden state, favorite state, and optional public URL. A weighted PostgreSQL `tsvector` indexes filenames, captions, and tags, with additional indexes for the immutable ID, tags, hashes, hidden images, and Favorites.

The filename remains the storage key matching the image in the persistent `image_data` volume, while external references use the immutable UUID. Public URLs therefore survive filename changes. Legacy filename URLs remain readable for compatibility while that filename still exists. File mutations and metadata updates are coordinated by `ImageVaultService` so a failed operation does not intentionally leave half-applied state.

### `vault_security`

Legacy hidden-vault credential data may remain in upgraded databases for
compatibility, but the sign-in-gated Hidden Images UI no longer reads or updates it.

### `vault_config`

Stores the singleton optional public base URL used to generate immutable-ID image URLs. Updating the origin refreshes each URL without changing its image ID or filename.

The idempotent schema in `mcp/app/data/database.py` runs when the MCP service starts and applies additive upgrades for existing installations.
