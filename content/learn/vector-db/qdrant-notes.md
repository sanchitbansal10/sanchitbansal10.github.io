---
title: "Vector Databases & Qdrant Study Notes"
date: "2026-12-04"
description: "Hands-on notes from learning vector databases using a local Qdrant instance"
tags: ["vector-db", "qdrant", "embeddings", "similarity-search", "study-notes"]
---

## 0. Lab Setup (verified 2026-12-04)

| Thing | Value |
|---|---|
| Qdrant version | `1.20.3` |
| How it runs | `docker run -p 6333:6333 -p 6334:6334 -v /home/sanchit/qdrant_storage:/qdrant/storage:z qdrant/qdrant` |
| REST API port | `6333` (HTTP — what `curl` talks to) |
| gRPC port | `6334` (binary protocol, used by some clients) |
| Data on disk | `/home/sanchit/qdrant_storage` — survives container restarts |
| Dashboard | `http://localhost:6333/dashboard` |
| Local Python | `3.14.9` system, `numpy 2.5.4`; also `python3.12` and `uv` available |
| Embedding env | `~/.venvs/vec` (created by `uv venv --python 3.12`), `fastembed 0.9.1` |
| Model | fastembed default `BAAI/bge-small-en-v1.5` — **384 dims**, ~67 MB download, ONNX (no torch) |

Everything in these notes is done against **this** instance, with `curl` for the REST calls
(so the wire format is visible) and plain `python3` + numpy for the math.

---

## Learning Roadmap

1. **What a vector is, and what "similar" means** — cosine vs. dot vs. Euclidean
2. **Anatomy of a vector DB** — collection, point (id + vector + payload), distance metric
3. **Talking to Qdrant over REST** — create a collection, upsert points, run a search by hand
4. **Where vectors actually come from** — turning text into embeddings, semantic search
5. **Payloads and filtering** — vector search *plus* structured conditions
6. **The index under the hood** — brute force vs. HNSW, `m` / `ef_construct` / `hnsw_ef`, recall vs. speed
7. **Memory and cost** — raw float32 size, quantization (scalar/binary), segments
8. **Durability and scale** — snapshots, shards, replicas, on-disk vs. in-RAM
9. **When not to use one** — vector DB vs. pgvector vs. plain numpy vs. BM25

---

## 1. What a vector is, and what "similar" means

An **embedding** is an ordered list of floats that places an item at a point in space.
"Similar meaning" = "nearby point". A vector database's whole job is answering *"which of
these N points is nearest to this one?"* fast.

### The three distances

| Metric | Formula | Reads as | Magnitude matters? |
|---|---|---|---|
| Euclidean (L2) | `√Σ(aᵢ-bᵢ)²` | straight-line distance | yes |
| Dot product | `Σaᵢbᵢ` | projection of a onto b | yes, strongly |
| Cosine | `Σaᵢbᵢ / (‖a‖‖b‖)` | angle between them, −1…+1 | no |

### The experiment (2-D, so we can picture it)

```python
a = [1, 1]     # up-right
b = [2, 2]     # same direction, twice as long
c = [1, -1]    # perpendicular
```

| pair | cosine | euclidean | dot | interpretation |
|---|---|---|---|---|
| a vs b | **+1.000** | 1.414 | +4.0 | same direction → cosine says "identical"; L2 still reports distance 1.414 because b is longer |
| a vs c | **+0.000** | 2.000 | +0.0 | perpendicular → zero shared direction, i.e. unrelated |

### The lesson

- **Cosine ignores length on purpose.** For text embeddings, length is noise: a longer
  document or a more frequent word produces a bigger vector without meaning more.
- **Dot product is cosine × both lengths**, so it silently rewards long vectors. Only
  trustworthy when every vector is normalized to length 1 — in which case dot and cosine
  rank identically (and dot is cheaper to compute, which is why some engines use it).
- **Euclidean on normalized vectors is monotonic with cosine** (`‖a−b‖² = 2 − 2cos`), so
  L2 is also fine *provided* the vectors are unit length.
- Practical rule: store **unnormalized** vectors and let Qdrant use `Cosine` (it normalizes
  internally at insert time), or normalize yourself and use `Dot`.

**Verified norms:** `‖a‖ = ‖c‖ = 1.414`, `‖b‖ = 2.828` — b is exactly 2× a, which is why
cosine = 1 but L2 = 1.414.

---

## 2. Anatomy of a vector DB (collection / point / payload)

| Term | Meaning |
|---|---|
| **collection** | Named group of vectors sharing one `size` and one `distance`. The "table". |
| **point** | One row: `id` + vector(s) + optional `payload`. Nothing else is stored. |
| **payload** | Free-form JSON per point (nested objects/arrays OK). Filterable, not similarity-searchable. |
| **distance** | Fixed at collection creation (`Cosine` / `Dot` / `Euclid` / `Manhattan`). Immutable — changing it means rebuilding the collection. |
| **segment** | Internal shard of a collection; the unit of parallel search. `default_segment_number: 0` = auto, roughly one per CPU core (6 here). |
| **WAL** | Write-ahead log. Every write is logged before it is applied, so a crash doesn't lose it. |

### Create a collection

```bash
curl -s -X PUT http://localhost:6333/collections/test1 \
  -H 'Content-Type: application/json' \
  -d '{"vectors": {"size": 4, "distance": "Cosine"}}'
# -> {"result":true,"status":"ok","time":0.114}
```

`{"vectors": {...}}` is the **anonymous default vector slot** (`""`). Several named
vectors can be declared here instead — same collection, different embedding models.

### Inspect it

```bash
curl -s http://localhost:6333/collections/test1 | python3 -m json.tool
```

Response shape (same for every collection endpoint):

| Field | Meaning |
|---|---|
| `result.status` | `green` healthy / `yellow` still indexing / `red` broken |
| `result.points_count` | rows stored (the number to trust) |
| `result.indexed_vectors_count` | vectors already in the HNSW graph; `0` is normal below the indexing threshold |
| `result.segments_count` | internal segments (6 on this 6-core box, **even when empty**) |
| `result.config.params.vectors.size/.distance` | what you set |
| `result.config.hnsw_config.m` / `.ef_construct` | graph knobs, defaults 16 / 100 (section 6) |
| `result.config.params.on_disk_payload` | `true` → payloads read from disk, not pinned in RAM |
| `result.config.optimizer_config.full_scan_threshold` | below this many vectors, brute-force scan instead of building HNSW (default 10000) |
| `result.config.wal_config` | write-ahead log sizing |
| `result.payload_schema` | index/type declarations for payload fields (section 5) |

**Observed on the empty collection:** `points_count: 0`, `segments_count: 6` — segments
exist before any data, and the count reflects CPU parallelism, not data volume.

### Upsert points

```bash
curl -s -X PUT 'http://localhost:6333/collections/test1/points?wait=true' \
  -H 'Content-Type: application/json' \
  -d '{"points": [
        {"id": 1, "vector": [1.0, 0.0, 0.0, 0.0], "payload": {"name": "north", "kind": "direction"}},
        {"id": 2, "vector": [0.0, 1.0, 0.0, 0.0], "payload": {"name": "east"}},
        {"id": 3, "vector": [-1.0, 0.0, 0.0, 0.0], "payload": {"name": "west"}},
        {"id": 4, "vector": [0.7, 0.7, 0.0, 0.0], "payload": {"name": "northeast"}},
        {"id": 5, "vector": [0.0, 0.0, 1.0, 0.0], "payload": {"name": "up"}}
      ]}'
# -> {"result":{"operation_id":2,"status":"completed"},"status":"ok"}
```

| Detail | Rule |
|---|---|
| `?wait=true` | block until applied, not merely queued. Without it a later read may miss the write. |
| `id` | integer or UUID. Re-using an id **overwrites** (version increments); it never duplicates. |
| `vector` length | must equal the collection's `size` exactly, else `400`. |
| `payload` | per-point JSON, no shared schema — mixed shapes are legal. |
| batching | one request = one WAL append = one round trip. How you load data. |
| idempotence | upsert = insert-or-replace, so replaying the same batch is safe. |

Read one point back (the ack is a promise, this is proof):

```bash
curl -s 'http://localhost:6333/collections/test1/points/1' | python3 -m json.tool
```

Just the counts:

```bash
curl -s 'http://localhost:6333/collections/test1' \
  | python3 -c 'import json,sys; r=json.load(sys.stdin)["result"]; print("points:", r["points_count"], "indexed:", r["indexed_vectors_count"])'
# points: 5 indexed: 0
```

`indexed: 0` is correct: 5 vectors ≪ `full_scan_threshold` (10000), so Qdrant
brute-forces — exact, perfect recall, no graph.

### Search

```bash
curl -s -X POST 'http://localhost:6333/collections/test1/points/search' \
  -H 'Content-Type: application/json' \
  -d '{"vector": [1.0, 0.2, 0.0, 0.0], "limit": 3, "with_payload": true}'
```

| Request field | Meaning |
|---|---|
| `vector` | the query point — transient, not stored, must match `size` |
| `limit` | how many best hits to return (default 10; always be explicit) |
| `with_payload` | include payloads (default true); `false` shrinks responses |

| Response field | Meaning |
|---|---|
| `id` | which point matched |
| `score` | **similarity, not distance** — higher is closer. Cosine range −1…1 |
| `version` | upsert counter per point (optimistic-concurrency signal) |
| `payload` | the attached JSON |

**Verified result** for query `[1.0, 0.2, 0.0, 0.0]` (‖q‖ = 1.0198):

| id | name | score | by hand |
|---|---|---|---|
| 1 | north | 0.9806 | 1.0 / 1.0198 |
| 4 | northeast | 0.8321 | (0.7 + 0.14) / (0.9899 × 1.0198) |
| 2 | east | 0.1961 | 0.2 / 1.0198 |

(up scores 0.0, west −0.9806 — orthogonal and opposite respectively.) Scores are returned
**descending**; on equal scores ordering is unspecified.

---

## 3. Where vectors actually come from (text → embeddings)

### Environment

```bash
uv venv --python 3.12 ~/.venvs/vec
uv pip install --python ~/.venvs/vec/bin/python fastembed
~/.venvs/vec/bin/python script.py      # call by path, no activation needed
```

`fastembed` runs ONNX models — no `torch`, so it installs cleanly on a modern Python and
downloads ~67 MB per model into `~/.cache/fastembed` on first use. System Python is 3.14,
which has no torch wheels; 3.12 does, which is why the venv pins 3.12.

### First embedding (verified)

```python
from fastembed import TextEmbedding
import numpy as np

model = TextEmbedding()                       # default: BAAI/bge-small-en-v1.5
vecs = np.array(list(model.embed(texts)))     # .embed() is a generator, batches internally
```

| Observation | Value | Meaning |
|---|---|---|
| `vecs.shape` | `(3, 384)` | one row per input, 384 dims per row |
| first floats | `[-0.0403, 0.0304, 0.0363, 0.0124, ...]` | small values, no interpretable per-dimension meaning |
| raw norms | `[1. 1. 1.]` | model already emits unit vectors |
| "I love pizza" vs "Pizza is my favourite food" | **0.9175** | paraphrases land high |
| "pizza" vs "stock market" | **0.4406** | unrelated text is *not* near 0 |
| "food" vs "stock market" | **0.4350** | 0.005 below the previous line → noise |

### The three lessons

1. **Unit norms are a model property, not a law.** Because bge returns `‖v‖ = 1`, `Dot`,
   `Cosine` and `Euclid` all rank identically here (`‖a−b‖² = 2 − 2cos`). So the distance
   setting mostly matters for other models and self-computed vectors.
2. **There is no "orthogonal" in embedding space.** 384-D semantic space has no axis that
   means *finance*, so everything shares a background similarity (~0.44 here).
3. **Never hardcode a score threshold.** 0.44 = unrelated for this model; another model
   might put unrelated at 0.1. Either rank and cut at top-K, or calibrate against a
   known-negative set (section 5). Differences under ~0.01 are noise.

### Loading embeddings into Qdrant (verified pattern)

```python
def api(method, path, body=None):
    data = json.dumps(body).encode() if body is not None else None
    req = urllib.request.Request(QDRANT + path, data=data, method=method,
                                 headers={"Content-Type": "application/json"})
    with urllib.request.urlopen(req) as r:
        return json.loads(r.read())

api("DELETE", f"/collections/{COLL}")                       # idempotent re-runs
api("PUT", f"/collections/{COLL}", {"vectors": {"size": dim, "distance": "Cosine"}})
api("PUT", f"/collections/{COLL}/points?wait=true", {"points": points})
```

| Rule | Why |
|---|---|
| No `qdrant-client` required | the REST API *is* the API; `urllib` + JSON is enough |
| Derive `dim` from `vecs.shape[1]` | hardcoding 384 breaks silently when you swap models |
| DELETE before create in demos | makes the script re-runnable |
| One batch upsert | one WAL append, one round trip, 6 points |

Demo collection: `text_demo`, 6 sentences about pizza / finance / cats, ids 1–6,
payload `{"text": ...}`. Query side (paraphrase → ranked hits) is the next step.

### Shell pitfall: pasting heredocs

`EOF` must sit at **column 0**. Code blocks pasted with leading indentation never terminate
the heredoc; bash hangs at the `>` (PS2) continuation prompt and only Ctrl-C escapes.
Workarounds that cannot break:

```bash
# readable, no delimiter
printf '%s\n' 'line one' 'line two' '' 'line three' > /tmp/x.py

# exact bytes, no quoting at all
echo 'BASE64...' | base64 -d > /tmp/x.py
```

`printf '%s\n' A B C` repeats the format per argument (one line each); `''` makes a blank
line; single quotes protect `"`, `$` and backticks from the shell.

---

## Where we stopped (session 2)

| Roadmap item | Status |
|---|---|
| 1. Vectors & distance | done (§1) |
| 2. Anatomy: collection / point / payload | done (§2) |
| 3. Qdrant over REST | done (§2) |
| 4. Text → embeddings | environment + first embeddings done, **collection `text_demo` loaded** (§3) |
| 5. Payloads & filtering | not started |
| 6. HNSW knobs (`m`, `ef_construct`, `hnsw_ef`, recall vs speed) | not started |
| 7. Memory & quantization | not started |
| 8. Snapshots, shards, replicas | not started |
| 9. When *not* to use a vector DB | not started |

**Resume here:** run `~/.venvs/vec/bin/python /tmp/load_demo.py` (recreates `text_demo`,
6 points, dim 384), then query it with a *paraphrase* that shares no keywords —
e.g. "equity prices fell sharply" and "I enjoy eating pizza" — via
`POST /collections/text_demo/points/search`. Then section 5: payload filters
(`must` / `should` / `range`) combined with the vector query, plus `score_threshold`.

**Session-2 lessons that cost time:** pasting indented heredocs breaks `EOF` matching
(use `printf` or `base64 -d`); `python3 -m json.tool` beats reading raw JSON by eye;
always read back after a write (`?wait=true` + `GET points/{id}`) rather than trusting
an `"acknowledged"`.
