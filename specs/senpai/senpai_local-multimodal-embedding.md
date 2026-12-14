# Technical Specification: SENPAI Local Multimodal Embedding Architecture (`embeddinggemma.c` + EmbeddingGemma 2)

**Component:** `senpai` (SEN Personal AI Module)  
**Inference Engine:** `QuixiAI/embeddinggemma.c` (MIT, standalone C11)  
**Model:** `google/embeddinggemma-2` (Apache 2.0, 740M modular: 270M text + 170M vision + 300M audio)  
**Target Platforms:** SENryu / Haiku OS (x86-64, primary), Hokku / Linux (x86-64 / arm64), macOS (dev Metal-bridge host)

---

## Executive Summary & Design Principles

`senpai` provides local-first semantic classification, cross-modal search, clustering, and relation suggestion for **SEN (Semantic Extensions Native)** without requiring cloud APIs, GPU hardware, or heavy generative LLMs on the desktop. By adopting `embeddinggemma.c` serving **EmbeddingGemma 2**, `senpai` gains a single, unified vector space across text, code, images, audio, and sampled video frames in a tiny C11 binary with zero `llama.cpp` or `ggml` dependencies.

* **Strict Determinism Boundary:** `sen-core`, `sen-oni`, and `sensei` deterministic enrichers remain 100% deterministic. `senpai` operates in user-space as an advisory layer—proposing types or relations with explicit confidence scores and requiring user confirmation (or explicit opt-in thresholds) before mutating `META:TYPE` or writing SEN relations.
* **Single Vector Space Across Phases:** Starting directly with the `embeddinggemma-2` profile (text-only weights in Phase 1, adding the multimodal projector in Phase 2) guarantees coordinate compatibility—BFS embeddings written in Phase 1 do not need to be re-indexed when vision and audio arrive in Phase 2.
* **Data-Local BFS Storage:** Truncated 256-dimensional Matryoshka embeddings (`float32`, 1,024 bytes) live directly on files as BFS extended attributes (`SEN:EMBED_256`), preserving SEN's data-locality across moves and renames while staying safely under Linux `ext4`'s 4 KB xattr ceiling for Hokku portability.
* **Native Desktop Grammar:** `senpai` integrates into Akita and `sen_server` without introducing bespoke AI menus or semantic actions—reusing `SEN:plugin:navigate` for a dynamic `Similarity` relation, overloading **Identify** (`SEN:plugin:identify`), and adding a single new plugin flag (`SEN:plugin:suggest`) for a lazily populated **Suggested…** relations submenu.
* **Transport Portability:** All HTTP client calls from `senpai` to `embeddinggemma` use POSIX sockets or `libcurl` directly—avoiding `BNetworkRoster` so the exact same C++ codebase compiles cleanly on both SENryu/Haiku and Hokku/Linux.

---

## Part 1: Porting Strategy & Metal-Bridge Kickstart

### 1.1 Phase 0 — macOS Metal-Bridge Kickstart (Zero-Wait Development)

Because SEN development runs on macOS targeting an x86-64 Haiku VM, SENPAI integration does not need to wait for the native Haiku C11 port. Build and run `embeddinggemma-metal` natively on the Mac host and bridge it into the Haiku VM over HTTP.

#### Host Setup (macOS)
```bash
git clone https://github.com/QuixiAI/embeddinggemma.c.git
cd embeddinggemma.c
make metal

# Bind to loopback (for SSH reverse tunnel) or VM bridge interface
./build/embeddinggemma-metal --bind 127.0.0.1 --port 42666
```

#### VM Tunnel (macOS -> Haiku VM)
Expose the Mac's Metal server on `localhost:42666` inside Haiku via SSH reverse port forwarding:
```bash
ssh -R 42666:127.0.0.1:42666 user@haiku-vm
```

#### SENPAI Client Configuration (`~/config/settings/SEN/senpai.conf`)
```ini
[embedding]
# Phase 0 (Metal-bridge via SSH tunnel or VM host IP):
endpoint = http://127.0.0.1:42666
# Phase 1+ (Native local daemon on Haiku / Hokku):
# endpoint = http://127.0.0.1:42666
auto_start_local = false
model = embeddinggemma-2
dimensions = 256
encoding_format = base64
timeout_ms = 5000
```

`senpai` communicates with `http://127.0.0.1:42666/api/embed` identically in Phase 0 (Mac Metal) and Phase 1 (native Haiku CPU). Switching to the native Haiku binary is a single config toggle (`auto_start_local = true`).

---

### 1.2 Phase 1A — Native Haiku / SENryu C11 CPU Port

`embeddinggemma.c`'s CPU target is pure C11 (`-std=c11 -O2 -Wall -Wextra -Werror`) linking only `libc`, `libm`, and `pthreads`, with runtime-dispatched x86-64 scalar, SSSE3, AVX2, and AVX-VNNI kernels.

#### Required Haiku Porting Checklist
| Subsystem | Upstream Code / Assumption | Haiku Adaptation | Priority |
| :--- | :--- | :--- | :--- |
| **Network Linker Flag** | `LDLIBS ?= -lm -pthread` | Haiku puts BSD sockets in `libnetwork`. Add `ifeq ($(shell uname -s),Haiku)` -> `LDLIBS += -lnetwork`. | Blocker |
| **POSIX Feature Macros** | Strict `-std=c11 -Werror` | Add `-D_DEFAULT_SOURCE` (or `-D_POSIX_C_SOURCE=200809L`) under Haiku so `posix_spawnp`, `clock_gettime`, `MAP_ANONYMOUS`, and `sysconf` are exposed cleanly. | Blocker |
| **Memory Page Hints** | Releases GGUF source pages after Q8 repack (`madvise`) | Guard any Linux-specific `MADV_*` constants (e.g., `MADV_DONTNEED`, `MADV_WILLNEED`) with `#ifdef` or fall back to `posix_madvise()`. | High |
| **Thread Handles** | `pthread_t` | Verify no code casts `pthread_t` to an integer or compares with `==` (opaque pointer on Haiku; use `pthread_equal()`). | Medium |
| **PNG Inflate (`src/media.c`)** | Links `-lcompression` on `Darwin` | Verify the non-Darwin fallback path compiles on Haiku (either self-contained C inflate or link `-lz` if zlib is used) and does not gate on `#ifdef __linux__`. | High |
| **Cache Directory** | `${XDG_CACHE_HOME:-$HOME/.cache}/embeddinggemma.c/` | Works as-is on Haiku; optionally honor `EI_CACHE_DIR` or default to `~/config/cache/senpai/models/` when packaged for SENryu. | Optional |
| **Auto-Download Helper** | Invokes `curl` or `wget` via `posix_spawnp` | Haiku ships `curl` in base/HaikuPorts; ensure `embeddinggemma.hpkg` declares `cmd:curl` or pre-stages models via `senpai-setup`. | Low |

#### Draft `Makefile` Patch for Haiku
```makefile
ifeq ($(shell uname -s),Haiku)
CFLAGS += -D_DEFAULT_SOURCE
LDLIBS += -lnetwork
# Uncomment if src/media.c non-Darwin fallback uses system zlib:
# LDLIBS += -lz
endif
```

#### Verification Gate (Haiku VM)
1. Compile default CPU binary: `make`
2. Run unit & parity suites: `make test` and `make test-gemma2` (validates tokenizer IDs, text/vision/audio cosine parity $\ge 0.999$ against reference, HTTP contract, and concurrency).
3. Run under Haiku's Guarded Heap (`LD_PRELOAD=/boot/system/lib/libroot_debug.so MALLOC_DEBUG=g`) during a 500-request burst test to verify zero memory leaks or out-of-bounds reads before packaging.
4. Package as `embeddinggemma.hpkg` in the `kiri` depot (installing `/boot/system/bin/embeddinggemma` and optional `launch_daemon` job descriptor).

### 1.3 Phase 1B — Hokku / Linux Target
* `embeddinggemma.c` builds out of the box on Linux (`make`) for both `x86_64` and `aarch64` (NEON/i8mm).
* Bundle the compiled `embeddinggemma` binary inside SEN/Hokku AppImages or install alongside `senpai` in `/usr/local/bin`.

---

## Part 2: Phased Execution — Text-Only (Phase 1) -> Multimodal (Phase 2)

### 2.1 Phase 1 — Text-Only Deployment (270M Backbone)

Start with **text and code only** by loading only the text GGUF weights (`embeddinggemma-2-Q8_0.gguf`, ~308 MB, mean cosine 0.999885 vs. FP32) without the multimodal projector.

* **Memory Footprint:** ~400–600 MB RAM active (vs. ~1.2–1.6 GB with multimodal projector loaded).
* **Context Limit:** 8,192 tokens (~6,000 words — enough for full abstracts, notes, source files, or PDF front-matter + TOC).
* **Vector Output:** **256 dimensions** (`float32`, L2-normalized by server). MRL benchmarks confirm 256d retains near-lossless accuracy across text and code while cutting storage and scan time by 3x.
* **Wire Format:** Always request `"encoding_format": "base64"` so `senpai` decodes $256 \times 4 = 1,024$ raw IEEE-754 little-endian bytes directly into `float[256]`—avoiding JSON float parsing overhead.

#### Mandatory Task Prefixes (Text Only)
`embeddinggemma.c` embeds bytes verbatim without templating; `senpai` must prepend the exact EmbeddingGemma 2 task prefix:

| SENPAI Workflow | Required Input String Format |
| :--- | :--- |
| **Document / File Indexing** | `title: {title_or_none} \| text: {extracted_text}` |
| **Semantic Search Query** | `task: search result \| query: {user_query}` |
| **Code File Search Query** | `task: code retrieval \| query: {user_query}` |
| **Zero-/Few-Shot Classification** | `task: classification \| query: {file_text_or_metadata}` |
| **Topic Clustering / Discovery** | `task: clustering \| query: {file_text_or_metadata}` |
| **Similarity / Near-Duplicate** | `task: sentence similarity \| query: {file_text_or_metadata}` |

*(Do **not** apply task prefixes to image, audio, or video parts in Phase 2.)*

---

### 2.2 Phase 2 — Multimodal Expansion (Images, Audio, Video)

Enable multimodal inference by placing `mmproj-embeddinggemma-2-Q8_0.gguf` (vision 170M + audio 300M) alongside `embeddinggemma-2-Q8_0.gguf` (~800 MB–1.0 GB total disk; ~1.2–1.6 GB active RAM). Existing Phase 1 text embeddings remain valid and directly searchable from images, audio, and video queries.

#### Token Budgeting (Shared 8,192-Token Context)
| Modality | Server Handling | Token Cost | Practical Cap per Request |
| :--- | :--- | :--- | :--- |
| **Image** | Native decode/resize (PNG, JPEG, BMP, PNM; max 16 MP) | 280 tokens default (`vision_tokens`: 70–1120) | ~29 images (or 1 image + rich text) |
| **Audio** | Native log-mel frontend (16 kHz mono PCM16/F32 WAV, $\ge 21$ ms) | 25 tokens / second | ~327 seconds (~5.5 min) |
| **Video** | Sampled frames in temporal order (auto-timestamped by server) | 140 tokens / frame default (`vision_tokens`: 70–1120) | 58 frames at 140t (hard cap: 114 frames at 70t) |

#### Client-Side Media Extraction (`senpai` Preprocessor)
Because `embeddinggemma.c` does **not** decode video containers (MP4/MKV/WebM) or compressed audio (MP3/Opus/FLAC) and enforces a 16 MiB HTTP body limit:
1. **Images:** Pass PNG/JPEG bytes directly (or downscale via Haiku `BTranslationUtils` if >16 MP or >4 MiB).
2. **Audio:** Transcode to 16 kHz mono PCM16 WAV (clipping or chunking at 300s) using Haiku's Media Kit (`BMediaFile` / `BMediaTrack`) on Haiku, or `ffmpeg` CLI fallback (which works uniformly on both Haiku and Hokku).
3. **Video:** Extract keyframes or uniform 1 fps JPEG frames (capped at 30–60 frames for fast CPU latency; optionally extract the companion 16 kHz WAV audio track and send both in one interleaved `content` array) via `ffmpeg`.

#### Example Interleaved Payload (`POST /api/embed`)
```json
{
  "model": "embeddinggemma-2",
  "dimensions": 256,
  "encoding_format": "base64",
  "input": {
    "content": [
      {"type": "text", "text": "title: Graz Talk 2026 | text: "},
      {"type": "video", "frames": ["<BASE64_JPG_0>", "<BASE64_JPG_1>"], "fps": 1, "vision_tokens": 140},
      {"type": "audio", "data": "<BASE64_WAV_16KHZ>"}
    ]
  }
}
```

### 2.3 CPU Resource & Throttling Profiles (Haiku Desktop)
To keep Akita, Shoji, and desktop interactions responsive on bare-metal x86-64 CPUs:
* **Background Indexing Daemon:** Launch `embeddinggemma --threads N` where $N = \max(1, \text{hardware\_concurrency}() / 2)$ (e.g., 2–4 threads on an 8-core machine), and set low thread priority (`B_LOW_PRIORITY`) on `senpai`'s indexing worker.
* **Interactive Query / Menu Action:** Priority queue inside `senpai` preempts background indexing so interactive searches, `Identify`, and `Suggested…` lookups return in <50–150 ms.

---

## Part 3: Integration into SEN, Haiku, and BFS

### 3.1 Component Architecture & Boundaries

```text
+-----------------------------------------------------------------------+
|  Desktop / UI Layer (Akita, Shoji, Toji, Ori)                         |
|   • Identify (overloaded via SEN:plugin:identify)                     |
|   • Open related… -> Similar (dynamic relation via SEN:plugin:navigate)|
|   • Open related… -> Suggested… (lazy submenu via SEN:plugin:suggest) |
+----------------------------------┬------------------------------------+
                                   │ BMessage IPC
+----------------------------------▼------------------------------------+
|  senpai_server (application/x-vnd.sen-labs.senpai-server)             |
|   • In-memory Vector Index (flat float32[256] SIMD scan + entry_ref)  |
|   • Prototype Classifier (sen-oni LinkML class/exemplar vectors)      |
|   • BNodeMonitor / watch_volume() incremental sync                    |
|   • Preprocessor (poppler-cpp text, BTranslationUtils / ffmpeg media) |
+---------------┬────────────────────────────────────┬------------------+
                │ BFS xattr (BNode)                  │ HTTP/1.1 (POSIX/libcurl)
                │ SEN:EMBED_256, SEN:EMBED_*         │ localhost:42666
+---------------▼------------------+   +-------------▼------------------+
|  BFS / Hokku Filesystem          |   |  embeddinggemma (C11 Server)   |
|   • Files keep BEOS:TYPE         |   |   • Phase 0: Mac Metal Bridge  |
|   • Semantic class in META:TYPE  |   |   • Phase 1+: Native Haiku CPU |
|   • Relations in REL:* / SEN:TO  |   |   • Dynamic batching + cache   |
+----------------------------------+   +--------------------------------+
```

---

### 3.2 BFS Extended Attribute Schema

All embedding metadata is stored directly on the target file, respecting SEN's `BEOS:TYPE` (technical) vs. `META:TYPE` (semantic) separation.

| BFS Attribute | Type Code | Size | Indexed? | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| `SEN:EMBED_256` | `B_RAW_TYPE` | **1,024 B** | No | Packed $256 \times$ little-endian IEEE-754 `float32` (L2-normalized). |
| `SEN:EMBED_MODEL` | `B_STRING_TYPE` | ~24 B | **Yes** | Model + dimension tag, e.g., `"embeddinggemma-2:256"`. Enables instant `BQuery` for stale or unindexed files. |
| `SEN:EMBED_HASH` | `B_STRING_TYPE` | ~32 B | No | Lightweight content fingerprint (`"{size}:{mtime}"` or BLAKE3 prefix) for idempotent skipping. |
| `SEN:AI_SUGGESTED_TYPE` | `B_STRING_TYPE` | ~64 B | **Yes** | Proposed `META:TYPE` awaiting user confirmation (e.g., `"document/x-vnd.sen-labs.document.datasheet"`). |
| `SEN:AI_CONFIDENCE` | `B_FLOAT_TYPE` | 4 B | No | Top-1 cosine similarity / margin score (`0.0f`–`1.0f`). |

**BFS Index Setup:**
```sh
mkindex -t string SEN:EMBED_MODEL
mkindex -t string SEN:AI_SUGGESTED_TYPE
```

**Hokku / Linux `ext4` Safety Check:** Total SENPAI xattr payload per file is **~1,150 bytes**, leaving ~2.8 KB of headroom inside `ext4`'s 4 KB total xattr limit for `SEN:ID`, `META:TYPE`, `BEOS:TYPE`, and core `SCHEMA:*` / `DC:*` attributes. *(If `WriteAttr` returns `ENOSPC`/`E2BIG` on an `ext4` file that already holds a large `'SCIT'` citation `BMessage`, `senpai` falls back to its local binary sidecar cache at `~/.cache/senpai/vectors.bin` keyed by `SEN:ID`.)*

---

### 3.3 Prototype-Vector Classification (`sen-oni` + `sensei` Fallback)

Instead of prompting a generative LLM for every unclassified file, `senpai` builds a **Prototype Bank** from `sen-oni`:

1. **Ontology Seeding:** On startup (or when LinkML schemas update), `senpai` reads class names, `description` strings, and slot names from `sen-oni` schemas, embeds each with `task: classification | query: ...`, and caches the resulting 256d prototype vectors.
2. **Few-Shot Exemplar Blending:** For any `META:TYPE` that already has user-confirmed files in BFS (queried via `BQuery` on `META:TYPE == "..." && SEN:EMBED_MODEL == "embeddinggemma-2:256"`), `senpai` computes the L2-normalized centroid of up to 20 exemplar vectors and blends it with the schema description vector (e.g., 70% exemplars / 30% schema text).
3. **Deterministic-First Handoff:**
   * Deterministic `sensei` identifiers (`paperboy`, `sensei-hw`, `Basho`, etc.) always run first.
   * Only unmatched or untyped files fall through to `senpai`.
4. **Confidence Gating (Human-in-the-Loop):**
   * **High confidence** (e.g., cosine $\ge 0.72$ and margin over 2nd place $\ge 0.08$): Write `SEN:AI_SUGGESTED_TYPE` + `SEN:AI_CONFIDENCE` and present top-$K$ candidates in the Identify UI for user approval.
   * **Low confidence:** Leave `META:TYPE` untouched; still store `SEN:EMBED_256` so the file is immediately discoverable by semantic search.

---

### 3.4 In-Memory Vector Index & `BNodeMonitor` Sync

* **Startup Hydration:** `senpai_server` runs a single `BQuery` (`SEN:EMBED_MODEL == "embeddinggemma-2:256"`) across mounted SEN volumes, reading `SEN:EMBED_256` + `SEN:ID` + `entry_ref` into a contiguous aligned `float` array.
  * **Memory:** $30,000 \text{ files} \times 1,024 \text{ B} = \text{30.7 MB RAM}$; $100,000 \text{ files} = \text{102.4 MB RAM}$.
  * **Query Speed:** Brute-force AVX2 dot-product scan over 30,000 L2-normalized 256d vectors takes **<3 ms**—eliminating any need for an external vector database (FAISS/HNSW/SQLite-vec) until corpora exceed ~250k files.
* **Live Synchronization:** `senpai_server` subscribes to `watch_volume()` (supported on both Haiku and Hokku):
  * `B_ENTRY_MOVED`: Updates `entry_ref` in-memory without re-embedding (`SEN:EMBED_256` moves with the file).
  * `B_STAT_CHANGED` / `B_ATTR_CHANGED`: Checks `SEN:EMBED_HASH`; enqueues re-embedding only if content or semantic title changed.
  * `B_ENTRY_REMOVED`: Evicts vector from the in-memory index.

---

### 3.5 Akita & `sen_server` Integration (Plugin Contract)

`senpai` follows SEN's established plugin resource convention (matching `paperboy`) using individual `SEN:plugin:<feature>` flags and Haiku's standard `file_types` resource—introducing only **one new feature flag** (`SEN:plugin:suggest`).

#### Plugin Resource Definition (`senpai.rdef`)
```cpp
/* declare as a SEN plugin so it will be detected and used accordingly. */
resource(0, "META:TYPE") "application/x-vnd.sen-labs.plugin";

// supported feature flags
resource(1, "SEN:plugin:extract")  0;
resource(2, "SEN:plugin:enrich")   1; // optional: computes & writes SEN:EMBED_256 on demand
resource(3, "SEN:plugin:identify") 1; // fallback classification via prototype vectors
resource(4, "SEN:plugin:navigate") 1; // drives the dynamic Similarity relation (menu & virtual folder)
resource(5, "SEN:plugin:suggest")  1; // new: lazily populates Relations -> "Suggested..."
resource(20, "SEN:plugin:hasSettings") true; // endpoint (Metal-bridge/local), threads, thresholds

/* supported file & relation types — Phase 1 (text & documents) */
resource file_types message {
    "types" = "text/plain",
    "types" = "text/markdown",
    "types" = "application/pdf",
    "types" = "application/epub+zip",
    "types" = "relation/x-vnd.sen-labs.relation.similarity"
    // Phase 2 (multimodal): append image/*, audio/*, video/* (or concrete MIME types)
};
```

#### 1. Dynamic `Similarity` Relation (`SEN:plugin:navigate`)
Semantic similarity is modeled as a **first-class dynamic relation** backed by `senpai_server`.
* **Menu & Folder Navigation:** `similar_to` appears inside Akita's **Open related…** menu. Hovering lists the top-$K$ nearest neighbors across all modalities; clicking the relation header opens a **virtual Relation Folder** with sortable `SEN:SIMILARITY_SCORE` and `SEN:MODALITY` columns.
* **Zero Disk Bloat:** Computed on the fly from the in-memory index (<3 ms) and never persisted as static relation files unless promoted by the user.

```yaml
  Similarity:
    is_a: Relation
    class_uri: schema:Role
    description: >-
      Dynamic, symmetric semantic similarity relation computed locally by
      SENPAI using unified EmbeddingGemma 2 vectors across text and media.
    annotations:
      mime_type: relation/x-vnd.sen-labs.relation.similarity
      forward_label: similar_to
      inverse_label: similar_to
      forward_uri: schema:isSimilarTo
      inverse_uri: schema:isSimilarTo
      dynamic: true
      provider: application/x-vnd.sen-labs.senpai-server
    attributes:
      source: { range: Entity, required: true }
      target: { range: Entity, required: true }
      similarity_score:
        range: float
        description: "Cosine similarity in [0.0, 1.0] between 256d embeddings."
      source_modality:
        range: string
        description: "Modality of the matched target (text, image, audio, video, mixed)."
```

#### 2. Overloading **Identify** (`SEN:plugin:identify`)
When **Identify** is invoked in Akita, Akita queries `META:TYPE == "application/x-vnd.sen-labs.plugin" && SEN:plugin:identify == 1` matching the file's type in `file_types`. Deterministic `sensei` plugins (`paperboy`, `sensei-hw`, `Basho`) run first; `senpai` serves as the fallback classifier returning top-3 `META:TYPE` candidates with confidence scores.

#### 3. Lazy `Suggested…` Relations Submenu (`SEN:plugin:suggest`)
When building Akita's **Open related…** menu, a `BMenuSeparator` and a lazy `"Suggested…"` submenu appear below existing and dynamic relations:

```text
Open related…  ▶
  ├── cites              ▶  (stored relations)
  ├── located_at         ▶  (stored relations)
  ├── similar_to         ▶  (dynamic AI relation)
  ├─────────────────────────
  └── Suggested…         ▶  (lazily populated by SENPAI on hover/open)
        ├── about → Vienna (91%)
        ├── cites → Garfield & Priest (2003) (86%)
        ├── related_to → Graz Talk 2026.wav (82%)
        └───────────────────
        └── Refresh suggestions
```

* **Zero Right-Click Overhead:** Akita only queries `SEN:plugin:suggest == 1` when the user actually hovers/opens `"Suggested…"`.
* **Ontology-Aware Filtering:** `senpai_server` retrieves top-$K$ nearest neighbors, filters out targets already linked via `SEN:TO` / `SEN:TARGETS`, and infers valid SEN relation types from `(source META:TYPE, target META:TYPE)` using `sen-oni` domain/range constraints.
* **EvoOntology Feedback Hook:** Accepting or dismissing a suggestion logs a lightweight trajectory entry for SENPAI's future EvoOntology feedback loop, gradually refining prototype centroids and personal rules.

#### `senpai_server` IPC Protocol (`BMessage` What-Codes)
* **Signature:** `application/x-vnd.sen-labs.senpai-server`

```cpp
enum {
    SENPAI_EMBED_FILE        = 'SPEF', // entry_ref "ref", optional bool "force"
    SENPAI_IDENTIFY_FILE     = 'SPIF', // Overloads Identify: entry_ref "ref" -> top-K META:TYPE + scores
    SENPAI_QUERY_SIMILAR     = 'SPQS', // Drives dynamic Similarity relation (menu & relation folder)
    SENPAI_SUGGEST_RELATIONS = 'SPSR', // Lazy population of Relations -> Suggested... submenu
    SENPAI_FEEDBACK          = 'SPFB', // Accept/reject signal for prototype & EvoOntology tuning
    SENPAI_INDEX_STATUS      = 'SPIS', // Query queue depth, active profile (text vs multimodal)

    SENPAI_RESULT            = 'SPRS',
    SENPAI_ERROR             = 'SPER'
};
```

---

## Implementation Milestones

1. **M0 (1–2 days) — Metal-Bridge & Client Spike:** Run `embeddinggemma-metal` on macOS, tunnel port `42666` to Haiku VM, and build a minimal C++ `SenpaiEmbedClient` (POSIX socket/libcurl + base64 decode) that writes `SEN:EMBED_256` to a test file on BFS.
2. **M1 (2–3 days) — Haiku C11 Port:** Apply the Haiku `Makefile`/POSIX patches to `embeddinggemma.c`, pass `make test-gemma2` and Guarded Heap checks on Haiku x86-64, and package `embeddinggemma.hpkg` for `kiri`.
3. **M2 (1 week) — Phase 1 Text Engine in `senpai_server`:** Implement `BQuery` startup hydration, `watch_volume()` incremental indexing, `sen-oni` prototype classification, `SEN:plugin:identify` fallback, `SEN:plugin:navigate` (`Similarity`), and lazy `SEN:plugin:suggest` (`Suggested…`).
4. **M3 (1 week) — Phase 2 Multimodal:** Drop in `mmproj-embeddinggemma-2-Q8_0.gguf`, append media MIME types to `file_types` in `senpai.rdef`, wire `BTranslationUtils` (images) and `ffmpeg` / Media Kit (16 kHz WAV audio + 1 fps video frames), and validate cross-modal desktop search.