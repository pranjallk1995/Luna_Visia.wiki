## MCP tools

Luna Visia exposes these tools to connected MCP clients:

### Web UI

- `get_ui_link` - the link to open this app's web UI, to give the user; they sign in with their Luna account.

### Browse and retrieve

- `list_images` - list visible images newest first, one page at a time (`limit`, default 50; follow `next_offset`), as compact summaries with each image's `public_url`. `include_preview=true` adds a numbered contact sheet of the first 20 images on the page.
- `view_image` - show a preview of one visible image plus its caption and `public_url`.
- `fetch_images` - display up to 20 visible images in chat as one preview or a numbered contact sheet (a near-square grid at most 1536 px wide, labeled with original filenames, transparency shown on a checkerboard), plus a text key with each tile's number, exact name, caption, and `public_url`; names that are no longer available are listed under `unavailable` instead of failing the request. Or with `delivery="zip"` package up to 200 originals (2 GiB) and return a `download_url` on the public base URL that expires after 24 hours and survives service restarts (archives live on the `luna_visia_download_data` volume, capped at 10 GiB with oldest evicted first). The ZIP is never embedded in the tool result, which keeps large downloads within MCP message limits.
- `get_image_url` - return the stored public URL for one visible image when a base URL is configured.

### Add and modify images

- `upload_image` - add an image from exactly one source: `file` (a chat attachment; declared through ChatGPT's `openai/fileParams`), `image_url` (public HTTPS or data URL), or `content_base64` (small images only; wrapped, unpadded, URL-safe, and data-URL Base64 are accepted). `name` is optional: the extension is corrected to the detected format, taken names get a `_2` suffix, and an exact duplicate of a visible image returns `status: "duplicate"` instead of a second copy.
- `check_image_exists` - whether an image is already stored, from the same one source as `upload_image`. `same`
  lists stored images that are this picture: `identical bytes`, or the `same picture, saved differently` (resized,
  re-compressed, brightened), found by a pixel hash; `exists` is true when there is any. `alike` lists up to five
  others that only look like it (a crop, another shot of the same scene) by SigLIP 2 similarity of 0.93 or more,
  to judge from their captions. Only visible images are checked.
- `create_upload_link` - return a single-use HTTPS link (15 minutes) that accepts a raw or multipart (`file`) POST. Use it from agents with a shell or code sandbox, since LLMs cannot emit megabytes of Base64.
- `draw_image` - have Luna Sentia's image model draw a new image on this machine from a detailed `prompt`, in a `shape` (`landscape` 3:2, `square`, `portrait` 2:3), stored under `name` or words from the prompt, then captioned and tagged like an upload. `get_image_drawing` says how it is going and gives the stored image.
- `add_image` - add a small image from Base64 (same handling as `upload_image`).
- `modify_image` - replace a visible image from `file`, `image_url`, or `content_base64` and refresh its metadata.
- `rename_image` - safely rename a visible image file and its metadata without re-running vision analysis; its immutable image ID and public URL remain unchanged.
- `rename_images` - rename up to 100 visible images in one call, applied in order so chained renames work. Each rename follows the `rename_image` rules and succeeds or fails on its own; results list `renamed` and `failed` (with each image's error).
- `remove_image` - delete a visible image and its metadata.
- `remove_images` - delete up to 100 visible images at once; per-image errors are reported under `failed` instead of stopping the batch.

### Metadata, search, and collections

- `get_image_metadata` - return everything known about one visible image: the stored record (caption, tags, favorite flag, size, SHA-256, analysis model, timestamps, `public_url`) plus what the file embeds: format, dimensions, readable EXIF (camera, lens, exposure, software, dates, GPS in decimal degrees), PNG text chunks, XMP `DigitalSourceType`/`CreatorTool`, and a summary of its C2PA content-credentials manifest (claim generator, actions, software agent, IPTC digital source type). `ai_generated` and `ai_signals` explain whether embedded provenance marks the image as made by generative AI. C2PA signatures are reported, not verified, and missing provenance does not prove an image is not AI-generated, since re-saving or screenshots strip it.
- `get_gallery_stats` - library statistics computed from stored metadata without opening files: `total_images`, `favorite_count`, `ai_generated_count` (images tagged `ai info`), `ai_modified_count` (images tagged `ai modified`), total and average size (bytes and human-readable), the largest image, a count per file format, `unique_tag_count`, the `top_tags` most used tags (default 10), and the oldest and newest `updated_at`. Hidden images are not counted.
- `list_image_metadata` - bulk metadata for searching and classifying many images with an LLM. It pages newest first like `list_images` (`limit`, default 50; follow `next_offset`) or takes an exact `names` batch, listing missing or hidden names under `unavailable`. `detail="summary"` (up to 100 per call) returns each image's name, caption, tags, favorite flag, size, `updated_at`, and `public_url` plus an `embedded` object with format, dimensions, `ai_generated`, `ai_signals`, generator, camera, lens, capture time, software, and GPS when present. `detail="full"` (up to 20 per call) returns the complete `get_image_metadata` output for each image.
- `update_image_metadata` - update a visible image's caption and/or add or remove tags without replacing the image or re-running vision analysis. Tags must be lowercase: a tag with capital letters is rejected and nothing is changed.
- `update_images_metadata` - apply caption and tag changes to up to 100 visible images in one call, for example LLM classification results from `list_image_metadata`. Each entry (`name`, optional `caption`, `add_tags`, `remove_tags`) is applied independently and reported under `updated` or `failed`; a capitalized tag anywhere rejects the whole batch with nothing changed.
- App tags - every image another Luna app uses carries that app's tag: `luna vibia` (track covers, with `cover art`), `luna vita` (food images, with `food`), and `luna lumia` (room and light pictures). The apps add them through `POST /api/companion/images/tags` with `LUNAVISIA_COMPANION_TOKEN`; an image at the tag limit drops its last ordinary tags, never `ai info`, `ai modified`, or an app tag. Find them with `search_images(tags=[...])` and edit many with `update_images_metadata`.
- `set_starter_images` - owner only: choose the images everyone starts with; hidden images and favorites are never included.
- `set_favorite_images` - add or remove visible images from Favorites using exact filenames.
- `search_images` - search filenames, captions, and tags without opening original images; results include `public_url` and `next_offset`, and `include_preview=true` adds a contact sheet of the first 20 results. `exclude_tags` leaves out images carrying those tags and can be the only filter (`exclude_tags=["ai info"]` finds every image not marked as AI-generated). Tag filters must be lowercase too.
- `semantic_search_images` - find images by meaning: embeds the query with SigLIP 2 and ranks visible images by the cosine similarity of their image embeddings, so "italian food" also finds garlic bread, which no filename, caption, or tag calls Italian. Results are best first with a `similarity` score and no cutoff, so the LLM reads the captions and keeps the real matches, then can pass them to `fetch_images` with `delivery="zip"`. Images without an embedding are skipped until `backfill_metadata` adds one, and it needs the GPU.
- **Web gallery:** the **Sort** menu beside the search box orders the gallery by similarity (the default, as `sort_images` saved it), newest or oldest, name, file size, or pixels; the browser remembers the choice.
- `sort_images` - arrange the visible gallery for showcasing: `order="similarity"` saves an order where neighbors look alike, by the cosine similarity of their SigLIP image embeddings, starting from `start` or the newest image. The web gallery, Favorites, and `list_images` follow it. Images added or restored afterwards are slotted in between their most similar neighbors; an occasional full sort tidies the drift. `order="newest"` clears it.
- `backfill_metadata` - generate missing or stale metadata for imported files, add the `ai info` tag to already-indexed AI-generated images, and embed images that lack a SigLIP embedding.

Every image also gets a SigLIP 2 image embedding (`google/siglip2-base-patch16-224`, 768 numbers) when it is analyzed, stored in the pgvector `embedding` column with an HNSW index for other apps. `semantic_search_images` compares query embeddings against them. Embeddings are made on the GPU only (fp16, about 0.75 GB): without a CUDA device, or if the GPU stays out of memory, the image is stored without one and `backfill_metadata` adds it later. The model is baked into the image, so nothing is downloaded at runtime.

Images whose embedded metadata says generative AI made them get the `ai info` tag automatically on upload or replacement. The signals are a C2PA or XMP IPTC digital source type of `trainedAlgorithmicMedia` or `compositeWithTrainedAlgorithmicMedia` (as in ChatGPT/gpt-image output), a known generator in EXIF `Software` or XMP `CreatorTool`, or diffusion parameters in PNG text chunks. Search for them with `search_images(tags=["ai info"])`. The tag is enforced on every edit path (MCP tools, batch updates, and the web UI, for visible and hidden images): removing `ai info` from an image whose metadata marks it as AI-generated is rejected, and editing such an image that lacks the tag adds it back. On other images the tag can be added or removed freely.

### URL configuration

- `set_public_base_url` - update the optional persisted public base URL and regenerate stored image URLs.

Hidden Images routes are UI-only. Like every `/api/` route except public, download,
and upload links, they need the private `LUNAVISIA_API_TOKEN` and name the person in
`X-Luna-User`. Hidden images are not exposed as MCP tools. The one way in from another app is
write-only: Luna Socia adds a chat picture with `POST /api/companion/hidden-images` and the companion
token, and gets back no link (see [Getting started](Getting-Started)).

The web UI's bulk actions send at most 100 images per request to `POST /api/images/delete`, `/api/images/metadata`, `/api/hidden/delete`, and `/api/hidden/images/metadata`. Each image is applied on its own: results come back under `removed` or `updated`, and per-image errors under `failed`. Favorites, hiding, and restoring reuse `POST /api/favorites` and `/api/hidden/hide` and `/restore`. Downloading a selection is the gateway's own `POST /app/download` (a form field `names`, a JSON list), which reads the files from the vault and answers with a ZIP.

