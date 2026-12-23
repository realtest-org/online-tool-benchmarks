---
license: cc-by-4.0
language:
  - en
  - zh
pretty_name: RealTest.org Fixed-Fixture Online Tool & AI Utility Benchmark Dataset
size_categories:
  - n<1K
task_categories:
  - tabular-classification
  - image-to-image
  - image-to-text
  - automatic-speech-recognition
  - text-to-speech
tags:
  - benchmark
  - evaluation
  - web-tools
  - ai-tools
  - background-removal
  - ocr
  - image-to-text
  - document-to-mp3
  - audio-converter
  - ai-voice-cloning
  - pdf-conversion
  - image-compression
  - image-upscaling
  - video-compression
  - pricing-transparency
  - dark-patterns
configs:
  - config_name: default
    data_files:
      - split: train
        path: benchmarks.csv
---

# RealTest.org — Fixed-Fixture Online Tool & AI Utility Benchmark Dataset (v2026.12 · Schema v3.0)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24921159.svg)](https://doi.org/10.5281/zenodo.24921159)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-10b981.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Open Data Hub](https://img.shields.io/badge/Open_Data_Hub-realtest.org%2Fdata-0f172a)](https://realtest.org/data/)
[![Live Dataset JSON](https://img.shields.io/badge/Live_JSON-realtest.org%2Fapi%2Fbenchmarks.json-0ea5e9)](https://realtest.org/api/benchmarks.json)
[![Live Dataset CSV](https://img.shields.io/badge/Live_CSV-realtest.org%2Fapi%2Fbenchmarks.csv-08695d)](https://realtest.org/api/benchmarks.csv)
[![Ground-Truth Fixtures](https://img.shields.io/badge/Fixtures_%26_Inspector-realtest.org%2Fbenchmark-38bdf8)](https://realtest.org/benchmark/)

**[RealTest.org](https://realtest.org/)** is an open, reproducible benchmark evaluating **471 online utility and AI tool platforms** (within **734 verified product profiles**) across **66 scored active task categories** (**69 registered capability protocols**), comprising **801 released native-artifact benchmark assessments** (snapshot generated `2026-12-23`).

Unlike subjective review directories or synthetic API leaderboards, every released record in RealTest is executed on a physical **Mac Mini + Chromium (Ego) browser** from an **ordinary anonymous user perspective** using versioned Ground-Truth master fixtures (`anchor_*_v1`), deterministic Python/OpenXML/DSP file inspectors, network-observed server wait timings, and SHA-256 verified evidence chains.

- **Website & Task Finder**: [https://realtest.org/](https://realtest.org/)
- **Open Dataset & API Hub**: [https://realtest.org/data/](https://realtest.org/data/)
- **Ground-Truth Fixtures & Browser-Local Inspector**: [https://realtest.org/benchmark/](https://realtest.org/benchmark/)
- **No-Login & Watermark-Free Filter**: [https://realtest.org/free/](https://realtest.org/free/)
- **Task-Bound Alternatives Matrix**: [https://realtest.org/alternatives/](https://realtest.org/alternatives/)
- **Permanent Academic DOI (CERN Zenodo)**: [`10.5281/zenodo.24921159`](https://doi.org/10.5281/zenodo.24921159) (Concept DOI · Version `v2026.12.07`: [`10.5281/zenodo.24921160`](https://zenodo.org/records/24921160))
- **Official Public Mirrors**: [Zenodo (`10.5281/zenodo.24921159`)](https://doi.org/10.5281/zenodo.24921159) · [GitHub (`realtest-org/online-tool-benchmarks`)](https://github.com/realtest-org/online-tool-benchmarks) · [HuggingFace (`realtest-org/online-tool-benchmarks`)](https://huggingface.co/datasets/realtest-org/online-tool-benchmarks)

---

## What's New in `v2026.12` (`2026-12-23` Snapshot)

- **801 Released Native-Artifact Assessments** across **471 benchmarked domains**, **734 verified product profiles**, and **66 scored task categories** (out of **69 active capability protocols**).
- **Latest Verified Native-Artifact Benchmarks**:
  - `ai-portrait-stylizer` — [`fotoapta.com`](https://realtest.org/reviews/ai-portrait-stylizer/fotoapta.com/) (**98/100** (`97.9`), tested `2026-12-23`, guest-usable & watermark-free)
  - `image-to-pdf` — [`coloringparade.com`](https://realtest.org/reviews/image-to-pdf/coloringparade.com/) (**84/100** (`83.6`), tested `2026-12-23`, guest-usable & watermark-free)
  - `tattoo-stencil-maker` — [`patchwork-tattoos.com`](https://realtest.org/reviews/tattoo-stencil-maker/patchwork-tattoos.com/) (**98/100** (`97.9`), tested `2026-12-22`, guest-usable & watermark-free)
  - `tattoo-stencil-maker` — [`stencilmaker.app`](https://realtest.org/reviews/tattoo-stencil-maker/stencilmaker.app/) (**98/100** (`97.6`), tested `2026-12-22`, guest-usable & watermark-free)
  - `tattoo-stencil-maker` — [`stenciltool.com`](https://realtest.org/reviews/tattoo-stencil-maker/stenciltool.com/) (**97/100** (`97.2`), tested `2026-12-22`, guest-usable & watermark-free)
  - `audio-extractor` — [`clearclip-video-to-mp3.wuj63446.chatgpt.site`](https://realtest.org/reviews/audio-extractor/clearclip-video-to-mp3.wuj63446.chatgpt.site/) (**96/100** (`95.6`), tested `2026-12-22`, guest-usable & watermark-free)
  - `qr-code-generator` — [`styleqrcode.com`](https://realtest.org/reviews/qr-code-generator/styleqrcode.com/) (**96/100** (`95.5`), tested `2026-12-22`, guest-usable & watermark-free)
  - `image-to-pdf` — [`clearclip-video-to-mp3.wuj63446.chatgpt.site`](https://realtest.org/reviews/image-to-pdf/clearclip-video-to-mp3.wuj63446.chatgpt.site/) (**95/100** (`94.9`), tested `2026-12-22`, guest-usable & watermark-free)

---

## Core Methodology & Scope Boundaries

1. **Ordinary Anonymous User Flow**: Zero vendor-supplied VIP accounts or paid placements. Guest usability (`guest_usable`), watermarks (`watermark_free`), silent client-side pre-downscaling, and paywall gates are recorded as verifiable facts.
2. **Task-Scoped Integer Scores Only (No Cross-Task Product Averages)**: Multi-capability suites often excel in one workflow (e.g., browser-local PDF merge) while gating or rasterizing another (e.g., scanned OCR). RealTest scores each capability edge (`/reviews/<category>/<domain>/`) independently with its exact test date and fixture—**never computing a cross-task product average score**.
3. **Current Pricing Separated from Historical Benchmarks**: Site-wide pricing plans and operator provenance are maintained at the product layer (`/tools/<domain>/`) against archived official snapshots without retrospectively altering historical benchmark scores or test dates.
4. **Strict Native-Artifact Gate**: Tools blocked by hard paywalls or lacking a verified native exported file remain in internal `insufficient_evidence` records and are excluded from public rankings and this dataset.

Full scoring contracts and scope disclaimers: **[https://realtest.org/methodology/](https://realtest.org/methodology/)**

---

## Live Machine-Readable Endpoints

| Resource | Format | URL | Description |
| --- | --- | --- | --- |
| **Open Benchmark Dataset** | JSON (Schema v3.0) | [`https://realtest.org/api/benchmarks.json`](https://realtest.org/api/benchmarks.json) | All 801 released benchmark records across 471 domains with nested deterministic quality metrics & SVG badge URLs |
| **Tabular Benchmark Dataset** | CSV (UTF-8, 22 cols) | [`https://realtest.org/api/benchmarks.csv`](https://realtest.org/api/benchmarks.csv) | Flat 801-row table ready for `pandas`, `polars`, R, or HuggingFace `datasets` |
| **Bilingual Facts Catalogue** | JSON (EN / ZH) | [`https://realtest.org/api/catalog.json`](https://realtest.org/api/catalog.json) | Seven-aspect editorial assessments, structured pricing plans, and SHA-256 asset paths |
| **Extension Decision Index** | JSON (EN / ZH) | [`https://realtest.org/api/extension-index.json`](https://realtest.org/api/extension-index.json) | Lightweight read-only index powering the Manifest V3 SERP & toolbar decision assistant |
| **LLM Exhaustive Corpus** | Markdown | [`https://realtest.org/llms-full.txt`](https://realtest.org/llms-full.txt) | Complete Markdown comparison tables across all 66 scored categories & 734 verified product profiles |
| **Fixtures & Local Inspector** | WebAssembly / Canvas | [`https://realtest.org/benchmark/`](https://realtest.org/benchmark/) | Download Ground-Truth master inputs (`/pantry/anchor_*`) or inspect exported files 100% locally |

---

## Top 12 Core Benchmark Topics & Ground-Truth Master Fixtures

Explore all 66 scored categories at **[https://realtest.org/tasks/](https://realtest.org/tasks/)** and download all canonical Ground-Truth masters at **[https://realtest.org/benchmark/](https://realtest.org/benchmark/)**:

| # | Category ID | Task Benchmark Hub | Released Reports | No-Login & Watermark-Free | Canonical Fixture ID | Ground-Truth Master & Inspector Deep Links |
| --- | --- | --- | :---: | :---: | --- | --- |
| 1 | `background-remover` | [Background removal](https://realtest.org/tasks/background-remover/) | **79** | 57 | `anchor_bgremove_v1` | [Inspector](https://realtest.org/benchmark/#live-scorer) · [2048px Input](https://realtest.org/pantry/anchor_bgremove_v1_image.png) · [Alpha GT](https://realtest.org/pantry/anchor_bgremove_v1_alpha_gt.png) |
| 2 | `image-compressor` | [Image compression](https://realtest.org/tasks/image-compressor/) | **61** | 54 | `anchor_compress_v1` | [Inspector](https://realtest.org/benchmark/#live-scorer) · [4.14 MB PNG Master](https://realtest.org/pantry/anchor_compress_v1_image.png) |
| 3 | `image-generator` | [Image generation](https://realtest.org/tasks/image-generator/) | **60** | 12 | `anchor_t2i_v1` | [5-Constraint Prompt](https://realtest.org/benchmark/#copyT2iPromptBtn) · [Reference Crop](https://realtest.org/pantry/gt_crops/t2i_green.png) |
| 4 | `pdf-merge-split` | [PDF merge & split](https://realtest.org/tasks/pdf-merge-split/) | **51** | 46 | `anchor_pdfmerge_v1` | [Inspector](https://realtest.org/benchmark/#live-scorer) · [Part 1 PDF](https://realtest.org/pantry/anchor_pdfmerge_v1_part1_main.pdf) · [Part 2 PDF](https://realtest.org/pantry/anchor_pdfmerge_v1_part2_appendix.pdf) |
| 5 | `image-upscaler` | [Image upscaling](https://realtest.org/tasks/image-upscaler/) | **49** | 25 | `anchor_upscale_v1` | [Inspector](https://realtest.org/benchmark/#live-scorer) · [512px Input](https://realtest.org/pantry/anchor_upscale_v1_image.png) · [2048px GT](https://realtest.org/pantry/anchor_upscale_v1_gt_2048.png) |
| 6 | `pdf-compress` | [PDF compression](https://realtest.org/tasks/pdf-compress/) | **46** | 40 | `anchor_pdfcompress_v1` | [Inspector](https://realtest.org/benchmark/#live-scorer) · [Master PDF](https://realtest.org/pantry/anchor_pdfcompress_v1_document.pdf) · [GT Spec](https://realtest.org/pantry/anchor_pdfcompress_v1_gt.json) |
| 7 | `pdf-to-word` | [PDF to Word](https://realtest.org/tasks/pdf-to-word/) | **44** | 39 | `anchor_pdf2word_v1` | [Inspector](https://realtest.org/benchmark/#live-scorer) · [2-Page Table PDF](https://realtest.org/pantry/anchor_pdf2word_v1_document.pdf) · [OpenXML GT](https://realtest.org/pantry/anchor_pdf2word_v1_gt.json) |
| 8 | `object-remover` | [Object removal](https://realtest.org/tasks/object-remover/) | **31** | 19 | `anchor_inpaint_v1` | [Inspector](https://realtest.org/benchmark/#live-scorer) · [Occluded Input](https://realtest.org/pantry/anchor_inpaint_v1_image.png) · [Mask](https://realtest.org/pantry/anchor_inpaint_v1_mask.png) · [Clean GT](https://realtest.org/pantry/anchor_inpaint_v1_gt_2048.png) |
| 9 | `audio-transcription` | [Audio transcription](https://realtest.org/tasks/audio-transcription/) | **25** | 9 | `anchor_transcribe_v1` | [Benchmark Hub](https://realtest.org/benchmark/) · [Speech MP3](https://realtest.org/pantry/anchor_transcribe_v1_audio.mp3) · [Transcript GT](https://realtest.org/pantry/anchor_transcribe_v1_gt.json) |
| 10 | `pdf-ocr` | [Scanned PDF OCR](https://realtest.org/tasks/pdf-ocr/) | **24** | 19 | `anchor_pdfocr_v1` | [Inspector](https://realtest.org/benchmark/#live-scorer) · [Scanned PDF](https://realtest.org/pantry/anchor_pdfocr_v1_document.pdf) · [OCR GT](https://realtest.org/pantry/anchor_pdfocr_v1_gt.json) |
| 11 | `image-resizer` | [Image resizer](https://realtest.org/tasks/image-resizer/) | **23** | 21 | `anchor_imgrsz_v1` | [Benchmark Hub](https://realtest.org/benchmark/) · [Task Scorecard](https://realtest.org/tasks/image-resizer/) |
| 12 | `video-compressor` | [Video compression](https://realtest.org/tasks/video-compressor/) | **21** | 12 | `anchor_videocompress_v1` | [Benchmark Hub](https://realtest.org/benchmark/) · [1080p MP4 Master](https://realtest.org/pantry/anchor_videocompress_v1_video.mp4) · [GT Spec](https://realtest.org/pantry/anchor_videocompress_v1_gt.json) |

---

## Schema & Field Reference (801 Released Benchmark Records)

Each entry in `benchmarks.json` (`benchmarks[]`) and row in `benchmarks.csv` describes **one verified `(category, domain)` benchmark assessment**:

### 1. Core Identification, Access & Composite Scores

| JSON Field (`benchmarks.json`) | CSV Column (`benchmarks.csv`) | Type | Description |
| --- | --- | --- | --- |
| `category` | `category` | `string` | Canonical task slug (e.g., `background-remover`, `pdf-to-word`, `audio-converter`, `ai-voice-cloning`). |
| `rank` | `rank` | `integer` | 1-based rank within the specific `category` sorted by `total_score` (does not imply cross-tier equivalence). |
| `domain` | `domain` | `string` | Canonical apex/subdomain of the evaluated product (e.g., `photopea.com`). |
| `name` | `name` | `string` | Evaluated product or feature title at test time. |
| `tested_url` | *(JSON only)* | `string` | Exact entry URL tested during the anonymous browser session. |
| `tested_at` | `tested_at` | `string` | ISO-8601 date (`YYYY-MM-DD`) when the native export and screenshots were captured. |
| `anchor_id` | `anchor_id` | `string` | Versioned Ground-Truth master fixture identifier (e.g., `anchor_bgremove_v1`). |
| `total_score` | `total_score` | `number` | Task-bound composite score (`0–100`), combining `30%` Honesty & Reputation + `70%` Capability (with factual hard caps when triggered). |
| `honesty_score` | `honesty_score` | `number` | Sub-score (`0–100`) covering pricing transparency, interaction restraint, operator provenance, and engineering/privacy baseline. |
| `capability_score` | `capability_score` | `number` | Sub-score (`0–100`) covering deterministic task quality, deliverable specifications, and processing speed. |
| `guest_usable` | `guest_usable` | `boolean` | `true` if an anonymous visitor completed export without creating an account or signing in. |
| `watermark_free` | `watermark_free` | `boolean` | `true` if the native exported file contains zero visible watermarks or promotional stamps. |
| `free_output_resolution` | `free_output_resolution` | `string` | Verified resolution, format, or byte/page retention of the free native deliverable. |
| `server_speed_s` | `server_speed_s` | `number \| null` | Network-observed server wait or local processing time in seconds (includes transport/queue overhead; `null` if unrecorded). |

### 2. Deterministic Inspector Metrics & Traceability Links

Task-specific objective measurements are populated when applicable to the category's Ground-Truth protocol (`null` / empty otherwise):

| JSON Path (`metrics.*`) | CSV Column | Applicable Categories | Direction & Meaning |
| --- | --- | --- | --- |
| `metrics.mad_band` | `mad_band` | `background-remover` | **Lower is better** — Mean Absolute Difference of alpha values along the hair/edge transition band against `alpha_gt.png`. |
| `metrics.sad_k` | `sad_k` | `background-remover` | **Lower is better** — Full-image Sum of Absolute Alpha Differences divided by `1,000`. |
| `metrics.text_rendering_score` | `text_score_25` | `image-generator` | **Higher is better (`/25`)** — Exact character accuracy on `"REALTEST 2026"` wooden sign constraint. |
| `metrics.count_binding_score` | `count_color_20` | `image-generator` | **Higher is better (`/20`)** — Attribute & count decoupling accuracy (3 red apples + 2 blue ceramic mugs). |
| `metrics.anatomy_score` | `anatomy_20` | `image-generator` | **Higher is better (`/20`)** — Mechanical 5-finger right-hand structural integrity. |
| `metrics.psnr_db` | `psnr_db` | `image-upscaler`, `object-remover`, `image-compressor`, `photo-restoration` | **Higher is better (dB)** — Peak Signal-to-Noise Ratio against the Ground-Truth reference master (or masked region for inpainting). |
| `metrics.ssim` | `ssim` | `image-upscaler`, `object-remover`, `image-compressor`, `photo-colorizer` | **Higher is better (`0–1`)** — Structural Similarity Index against the Ground-Truth reference. |
| `metrics.edge_corr` | `edge_corr` | `image-upscaler` | **Higher is better (`0–1`)** — Sobel/gradient edge correlation measuring true high-frequency restoration vs plastic smoothing. |
| `metrics.hf_ratio` | *(JSON only)* | `image-upscaler` | High-frequency energy ratio relative to `gt_2048.png` (flags haloing/oversharpening vs blur). |
| `metrics.unmasked_psnr_db` | *(JSON only)* | `object-remover`, `watermark-remover` | **Higher is better (dB)** — Non-target background preservation PSNR outside the removal mask. |
| `metrics.reduction_pct` | *(JSON only)* | `image-compressor`, `pdf-compress`, `video-compressor` | File byte-size reduction percentage relative to the canonical input master. |
| `metrics.compression_ratio` | *(JSON only)* | `image-compressor`, `pdf-compress` | Input size divided by exported output size. |
| `metrics.text_retention_pct` | *(JSON only)* | `pdf-to-word`, `pdf-compress`, `pdf-ocr`, `pdf-merge-split` | **Higher is better (`0–100%`)** — Selectable character/token retention verified against `gt.json`. |
| `metrics.table_cell_count` | *(JSON only)* | `pdf-to-word`, `pdf-to-excel`, `pdf-ocr` | Extracted native structured table cell count verified via OpenXML / spreadsheet / OCR inspector. |
| `report_url` | `report_url` | All categories | Canonical URL of the full audit-trail report (`https://realtest.org/reviews/<category>/<domain>/`). |
| `panorama_url` | *(JSON only)* | All categories | Canonical URL of the product entity & verified pricing profile (`https://realtest.org/tools/<domain>/`). |
| `badge_svg_url` | *(JSON only)* | All categories | Static task-bound SVG badge (`https://realtest.org/badges/<category>/<domain>.svg`). |

---

## Quick Start (Python)

```python
import pandas as pd

# Load directly from RealTest's live CC-BY-4.0 CSV endpoint (or local HuggingFace split)
df = pd.read_csv("https://realtest.org/api/benchmarks.csv")

# Filter high-scoring (>= 88), guest-usable, watermark-free assessments per task category
clean_picks = df[
    (df["total_score"] >= 88.0)
    & (df["guest_usable"] == True)
    & (df["watermark_free"] == True)
].sort_values(["category", "total_score"], ascending=[True, False])

print(f"Total released assessments: {len(df)}")
print(f"High-score guest-usable watermark-free assessments: {len(clean_picks)}")
print(clean_picks[["category", "domain", "total_score", "tested_at", "report_url"]].head(10))
```

---

## Citation & License

Released under **[Creative Commons Attribution 4.0 International (CC-BY-4.0)](https://creativecommons.org/licenses/by/4.0/)**.
Permanently archived on **CERN Zenodo** under Concept DOI **[`10.5281/zenodo.24921159`](https://doi.org/10.5281/zenodo.24921159)** (Version `v2026.12.07` DOI: [`10.5281/zenodo.24921160`](https://zenodo.org/records/24921160)).
When citing or redistributing records from this dataset, please preserve **the specific task category, test date (`tested_at`), and fixture scope (`anchor_id`)**, and do not aggregate task scores into an unverified whole-product average.

**APA / Standard Academic Citation:**

> RealTest.org Lab. (2026). *RealTest.org: Fixed-Fixture Online Tool and AI Utility Benchmark Dataset* (v2026.12, Schema v3.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24921159

**BibTeX:**

```bibtex
@dataset{realtest2026benchmarks,
  author       = {{RealTest.org Lab}},
  title        = {RealTest.org: Fixed-Fixture Online Tool and AI Utility Benchmark Dataset},
  year         = {2026},
  publisher    = {Zenodo},
  version      = {v2026.12},
  doi          = {10.5281/zenodo.24921159},
  url          = {https://doi.org/10.5281/zenodo.24921159},
  howpublished = {\url{https://realtest.org/data/}},
  note         = {Release v2026.12 (Schema v3.0, snapshot 2026-12-23), 801 native-artifact assessments across 471 platforms and 66 scored categories. Concept DOI: 10.5281/zenodo.24921159; v2026.12.07 DOI: 10.5281/zenodo.24921160. Licensed under CC-BY-4.0.}
}
```
