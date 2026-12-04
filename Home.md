![Docker required](https://img.shields.io/badge/Docker-required-2496ED?logo=docker&logoColor=white)
![Docker Compose v2](https://img.shields.io/badge/Docker_Compose-v2-2496ED?logo=docker&logoColor=white)
![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Luna Sentia required](https://img.shields.io/badge/Luna_Sentia-required-111111?logo=ollama&logoColor=white)
![PostgreSQL in Luna Sentia](https://img.shields.io/badge/PostgreSQL-in_Luna_Sentia-4169E1?logo=postgresql&logoColor=white)
![NVIDIA GPU optional](https://img.shields.io/badge/NVIDIA_GPU-optional-76B900?logo=nvidia&logoColor=white)
![Status: v1.6](https://img.shields.io/badge/Status-v1.6-2EA043)
## Generate, Manipulate, Search and Store images of your choice using LLMs

> Luna Visia is a local-first and desktop-first image store and search.

Luna Visia is an AI-powered, private image library that runs locally. A local
Ollama vision model, served by [Luna Sentia](https://github.com/pranjallk1995/Luna_Sentia), analyzes every upload automatically, creates a concise caption and
searchable tags, and stores that metadata in PostgreSQL. FastMCP makes the indexed
collection available to AI assistants of your choice (ChatGPT here) for fast search and safe image-management
operations without repeatedly opening every original image.

> **Requires Luna Sentia, running and healthy:** Luna Visia keeps its data in Luna Sentia's PostgreSQL (`luna-sentia-db`) and joins Sentia's `luna_sentia_network`; it has no database of its own. Start [Luna Sentia](https://github.com/pranjallk1995/Luna_Sentia) first and wait until its `postgres` and `ollama` services report healthy, as described under [Start](https://github.com/pranjallk1995/Luna_Visia/wiki/Getting-Started#start). Sentia also serves the model: Visia uses `huihui_ai/qwen3-vl-abliterated:8b-instruct` by default, a download larger than 6 GB that needs an NVIDIA GPU with at least 8 GB of VRAM in Sentia's default configuration; see [Vision model](https://github.com/pranjallk1995/Luna_Visia/wiki/Architecture#vision-model) to choose another model.

<p align="center">
  <img src="https://github.com/pranjallk1995/Luna_Visia/raw/main/docs/assets/luna-visia-ai-assistant.png" alt="AI assistant querying Luna Visia alongside its image gallery" width="900">
</p>

The web interface lets you upload, search, view, favorite, download, hide,
restore, and delete images, one at a time or as a selection. Image data, metadata, and AI models persist in Docker volumes,
while sign-in-gated hidden images stay separate from normal galleries and searches.

<p align="center">
  <img src="https://github.com/pranjallk1995/Luna_Visia/raw/main/docs/assets/luna-visia-image-view.png" alt="Luna Visia's full-size image view with the image's description, tags, and details" width="900">
</p>

An MCP-connected AI assistant can query Luna Visia's filenames, generated captions, and tags,
answer collection-level questions, and return matching filenames without visually
reprocessing every original image.

Luna Visia is also well suited to bulk image manipulation and editing workflows.
Its MCP tools let an AI assistant find and act on groups of images while keeping
the stored files and their searchable metadata synchronized.

The main gallery provides filename search, sorting (similarity, date, name, size), pagination, AI-generated captions and
tags, full-size viewing, downloads, and deletion controls. Persisted Favorites
provide a focused collection for images you return to often.

Hidden Images asks for your [hidden-items PIN](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#hidden-items-pin) on top of the Google sign-in
and supports adding, viewing, downloading, restoring, searching, and deleting
images separately.

Connect Luna Visia's `/mcp` endpoint to the ChatGPT app as a custom MCP server.
Once connected, you can ask ChatGPT to search the vault, inspect image metadata,
display previews, download selected images, and manage the visible collection
through natural-language requests.

## Current features

### AI-assisted image ingestion

- Upload images through the web UI or MCP tools.
- Draw new ones: the **Draw** button beside Upload takes a description and a shape (landscape 3:2, square or portrait 2:3); Luna Sentia's image model draws it on this machine's GPU, in one to four minutes, in the background, and the picture joins the library like an upload. `draw_image` does it in chat; it needs Luna Sentia 2.3.0 or later.
- Generate a concise caption and normalized searchable tags with the local Ollama vision model.
- Run the vision model, the embedded-provenance check and the SigLIP 2 embedding as parallel branches of a LangGraph graph (`mcp/app/services/analysis_graph.py`) that then adds the `ai modified` and `ai info` system tags.
- Preserve the content hash, source size, analysis model, timestamps, and optional public URL in PostgreSQL.
- Replace image content and refresh its metadata as one coordinated operation.
- Backfill missing or stale metadata for files imported outside the normal upload flow.

### Visible image library

- Search filenames, AI captions, and tags without reopening original image files.
- Browse 3:2 thumbnails with twelve images per page and full-size viewing.
- Download individual images, or have an LLM package selected originals into a ZIP and return a short-lived download link.
- Rename images safely while keeping filenames, metadata, and generated URLs synchronized.
- Edit captions and tags without rerunning vision analysis.
- Select many images in the web UI (**Select**, then click, shift-click a range, or **Select all**, across pages and searches) to favorite, unfavorite, hide, restore, download, or delete them together, or to correct them together: add and remove tags, find and replace text in descriptions, or give them all one description. Images that could not be changed are reported and stay selected. **Download** saves the selection as one ZIP (`Luna-Visia-<n>-images.zip`, up to 1,000 images, each under its own name); hidden images go into it only while the hidden items are unlocked.
- Delete image files and their metadata together.

### Favorites and hidden images

- Maintain a persisted Favorites collection for visible images.
- Protect Hidden Images with the signed-in UI session and your [hidden-items PIN](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#hidden-items-pin), which unlocks them until you leave the tab or stay idle for 10 minutes. While locked, hidden images' files and thumbnails are refused too.
- Authenticate the UI's Hidden Images backend requests with a private service credential.
- View, edit, download, restore, or permanently delete hidden images through authenticated routes.
- Exclude hidden images from public galleries, searches, previews, URLs, and MCP tools.
- Take pictures in from Luna Socia's chat straight into Hidden Images (the lock beside a picture there), tagged
  `luna socia`. That route only adds: it never returns a link or reads hidden images back.

### Local AI and assistant access

- Run MCP/API and the web UI as one local Docker Compose stack, using the PostgreSQL, Ollama, and Adminer services from Luna Sentia.
- Expose searchable image operations to compatible assistants through Streamable HTTP MCP.
- Keep Ollama and PostgreSQL private to the shared Docker network while binding UI and MCP ports to localhost.
- Use an optional NVIDIA GPU for vision analysis (configured in Luna Sentia), with a slower CPU fallback. SigLIP 2 image embeddings run on the GPU only; without one, `backfill_metadata` adds them later.

## In this wiki

- [Getting Started](https://github.com/pranjallk1995/Luna_Visia/wiki/Getting-Started)
- [Architecture](https://github.com/pranjallk1995/Luna_Visia/wiki/Architecture)
- [MCP tools](https://github.com/pranjallk1995/Luna_Visia/wiki/MCP-Tools)
- [Operations](https://github.com/pranjallk1995/Luna_Visia/wiki/Operations)
- [Development](https://github.com/pranjallk1995/Luna_Visia/wiki/Development)
