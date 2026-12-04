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
  - ai-portrait-stylizer
  - ai-video-object-swap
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

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-10b981.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Open Data Hub](https://img.shields.io/badge/Open_Data_Hub-realtest.org%2Fdata-0f172a)](https://realtest.org/data/)
[![Live Dataset JSON](https://img.shields.io/badge/Live_JSON-realtest.org%2Fapi%2Fbenchmarks.json-0ea5e9)](https://realtest.org/api/benchmarks.json)
[![Live Dataset CSV](https://img.shields.io/badge/Live_CSV-realtest.org%2Fapi%2Fbenchmarks.csv-08695d)](https://realtest.org/api/benchmarks.csv)
[![Ground-Truth Fixtures](https://img.shields.io/badge/Fixtures_%26_Inspector-realtest.org%2Fbenchmark-38bdf8)](https://realtest.org/benchmark/)

**[RealTest.org](https://realtest.org/)** is an open, reproducible benchmark evaluating **346 online utility and AI tool platforms** (within **505 verified product profiles**) across **50 scored active task categories** (**57 registered capability protocols**), comprising **640 released native-artifact benchmark assessments** (snapshot generated `2026-12-04`).

Unlike subjective review directories or synthetic API leaderboards, every released record in RealTest is executed on a physical **Mac Mini + Chromium (Ego) browser** from an **ordinary anonymous user perspective** using versioned Ground-Truth master fixtures (`anchor_*_v1`), deterministic Python/OpenXML/DSP file inspectors, network-observed server wait timings, and SHA-256 verified evidence chains.

- **Website & Task Finder**: [https://realtest.org/](https://realtest.org/)
- **Open Dataset & API Hub**: [https://realtest.org/data/](https://realtest.org/data/)
- **Ground-Truth Fixtures & Browser-Local Inspector**: [https://realtest.org/benchmark/](https://realtest.org/benchmark/)
- **No-Login & Watermark-Free Filter**: [https://realtest.org/free/](https://realtest.org/free/)
- **Task-Bound Alternatives Matrix**: [https://realtest.org/alternatives/](https://realtest.org/alternatives/)
- **Official Public Mirrors**: [GitHub (`realtest-org/online-tool-benchmarks`)](https://github.com/realtest-org/online-tool-benchmarks) · [HuggingFace (`realtest-org/online-tool-benchmarks`)](https://huggingface.co/datasets/realtest-org/online-tool-benchmarks)

---

## What's New in `v2026.12` (`2026-12-04` Snapshot)

- **640 Released Native-Artifact Assessments** across **346 benchmarked domains**, **505 verified product profiles**, and **50 scored task categories** (out of **57 active capability protocols**).
- **Newly Scored Categories & Recent Additions (`2026-12-02` – `2026-12-04`)**:
  - **[`ai-portrait-stylizer`](https://realtest.org/tasks/ai-portrait-stylizer/)** (`anchor_portrait_stylize_v1` — [Subject Portrait Input](https://realtest.org/pantry/anchor_portrait_stylize_v1_subject_photo.png) · [Stylization GT](https://realtest.org/pantry/anchor_portrait_stylize_v1_gt.json)): Evaluates AI portrait stylizer and avatar workflows on stylistic transformation, subject composition preservation, output resolution, and free watermark gates. First released benchmark: [`gta6mandy.lol`](https://realtest.org/reviews/ai-portrait-stylizer/gta6mandy.lol/) (**90/100** (`90.4`), tested `2026-12-02`, guest-usable & watermark-free).
  - **[`ai-video-object-swap`](https://realtest.org/tasks/ai-video-object-swap/)** (`anchor_video_obj_swap_v1` — [Source Video](https://realtest.org/pantry/anchor_video_obj_swap_v1_source.mp4) · [Reference Subject](https://realtest.org/pantry/anchor_video_obj_swap_v1_ref.png) · [Swap GT](https://realtest.org/pantry/anchor_video_obj_swap_v1_gt.json)): Evaluates AI video character and object swap workflows on foreground replacement quality, static background retention, duration/resolution preservation, and free export or credit gates. First released benchmark: [`anypose.art`](https://realtest.org/reviews/ai-video-object-swap/anypose.art/) (**79/100** (`79.4`), tested `2026-12-03`, watermark-free native video export).
  - **[`image-to-text`](https://realtest.org/tasks/image-to-text/)** (`anchor_img2txt_v1` — [1200×1600 Synthetic Scanned Notice](https://realtest.org/pantry/anchor_img2txt_v1_input.png) · [OCR GT](https://realtest.org/pantry/anchor_img2txt_v1_gt.json)): Evaluates standalone image OCR utilities on full-text word recall, confusable glyph disambiguation (`0/O`, `1/I`, currency `$1,480.50`, reference code `REF-0192-O0I1`), verification token preservation, and clean plain-text export gates. First released benchmark: [`zequnweb.com`](https://realtest.org/reviews/image-to-text/zequnweb.com/) (**96/100**, tested `2026-12-02`, guest-usable & watermark-free).
  - **[`document-to-mp3`](https://realtest.org/tasks/document-to-mp3/)** (`anchor_doc2mp3_v1` — [Multi-Page PDF Master](https://realtest.org/pantry/anchor_doc2mp3_v1_document.pdf) · [Spoken Audio GT](https://realtest.org/pantry/anchor_doc2mp3_v1_gt.json)): Evaluates PDF/DOCX/TXT-to-spoken-MP3 document readers (strictly distinguished from audio-format transcoders), verifying page-2 end-of-document completeness without silent truncation, spoken duration, sample rate, and free export terms. First released benchmark: [`zamzar.com`](https://realtest.org/reviews/document-to-mp3/zamzar.com/) (**87/100** (`87.1`), tested `2026-12-02`, guest-usable native MP3 export).
  - **Expanded Task Edges (`2026-12-02` – `2026-12-04`)**: Additional verified native-artifact benchmarks added across `audio-extractor` ([`audiotranscriber.org`](https://realtest.org/reviews/audio-extractor/audiotranscriber.org/), **97/100**), `image-resizer` ([`thumbglance.com`](https://realtest.org/reviews/image-resizer/thumbglance.com/), **94/100**), `photo-text-editor` ([`typepatch.com`](https://realtest.org/reviews/photo-text-editor/typepatch.com/), **85/100**), and `background-remover` ([`photoaid.com`](https://realtest.org/reviews/background-remover/photoaid.com/), **48/100**).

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
| **Open Benchmark Dataset** | JSON (Schema v3.0) | [`https://realtest.org/api/benchmarks.json`](https://realtest.org/api/benchmarks.json) | All 640 released benchmark records across 346 domains with nested deterministic quality metrics & SVG badge URLs |
| **Tabular Benchmark Dataset** | CSV (UTF-8, 22 cols) | [`https://realtest.org/api/benchmarks.csv`](https://realtest.org/api/benchmarks.csv) | Flat 640-row table ready for `pandas`, `polars`, R, or HuggingFace `datasets` |
| **Bilingual Facts Catalogue** | JSON (EN / ZH) | [`https://realtest.org/api/catalog.json`](https://realtest.org/api/catalog.json) | Seven-aspect editorial assessments, structured pricing plans, and SHA-256 asset paths |
| **Extension Decision Index** | JSON (EN / ZH) | [`https://realtest.org/api/extension-index.json`](https://realtest.org/api/extension-index.json) | Lightweight read-only index powering the Manifest V3 SERP & toolbar decision assistant |
| **LLM Exhaustive Corpus** | Markdown | [`https://realtest.org/llms-full.txt`](https://realtest.org/llms-full.txt) | Complete Markdown comparison tables across all 50 scored categories & 505 verified product profiles |
| **Fixtures & Local Inspector** | WebAssembly / Canvas | [`https://realtest.org/benchmark/`](https://realtest.org/benchmark/) | Download Ground-Truth master inputs (`/pantry/anchor_*`) or inspect exported files 100% locally |

---

## Top 12 Core Benchmark Topics & Ground-Truth Master Fixtures

Explore all 50 scored categories at **[https://realtest.org/tasks/](https://realtest.org/tasks/)** and download all canonical Ground-Truth masters at **[https://realtest.org/benchmark/](https://realtest.org/benchmark/)**:

| # | Category ID | Task Benchmark Hub | Released Reports | No-Login & Watermark-Free | Canonical Fixture ID | Ground-Truth Master & Inspector Deep Links |
| --- | --- | --- | :---: | :---: | --- | --- |
| 1 | `background-remover` | [Background Removal](https://realtest.org/tasks/background-remover/) | **73** | 46 | `anchor_bgremove_v1` | [Inspector](https://realtest.org/benchmark/#live-scorer) · [2048px Input](https://realtest.org/pantry/anchor_bgremove_v1_image.png) · [Alpha GT](https://realtest.org/pantry/anchor_bgremove_v1_alpha_gt.png) |
| 2 | `image-generator` | [Image Generation](https://realtest.org/tasks/image-generator/) | **56** | 6 | `anchor_t2i_v1` | [5-Constraint Prompt](https://realtest.org/benchmark/#copyT2iPromptBtn) · [Reference Crop](https://realtest.org/pantry/gt_crops/t2i_green.png) |
| 3 | `image-compressor` | [Image Compression](https://realtest.org/tasks/image-compressor/) | **50** | 42 | `anchor_compress_v1` | [Inspector](https://realtest.org/benchmark/#live-scorer) · [4.14 MB PNG Master](https://realtest.org/pantry/anchor_compress_v1_image.png) |
| 4 | `image-upscaler` | [Image Upscaling](https://realtest.org/tasks/image-upscaler/) | **46** | 13 | `anchor_upscale_v1` | [Inspector](https://realtest.org/benchmark/#live-scorer) · [512px Input](https://realtest.org/pantry/anchor_upscale_v1_image.png) · [2048px GT](https://realtest.org/pantry/anchor_upscale_v1_gt_2048.png) |
| 5 | `pdf-compress` | [PDF Compression](https://realtest.org/tasks/pdf-compress/) | **42** | 34 | `anchor_pdfcompress_v1` | [Inspector](https://realtest.org/benchmark/#live-scorer) · [Master PDF](https://realtest.org/pantry/anchor_pdfcompress_v1_document.pdf) · [GT Spec](https://realtest.org/pantry/anchor_pdfcompress_v1_gt.json) |
| 6 | `pdf-to-word` | [PDF to Word](https://realtest.org/tasks/pdf-to-word/) | **40** | 31 | `anchor_pdf2word_v1` | [Inspector](https://realtest.org/benchmark/#live-scorer) · [2-Page Table PDF](https://realtest.org/pantry/anchor_pdf2word_v1_document.pdf) · [OpenXML GT](https://realtest.org/pantry/anchor_pdf2word_v1_gt.json) |
| 7 | `pdf-merge-split` | [PDF Merge & Split](https://realtest.org/tasks/pdf-merge-split/) | **36** | 30 | `anchor_pdfmerge_v1` | [Inspector](https://realtest.org/benchmark/#live-scorer) · [Part 1 PDF](https://realtest.org/pantry/anchor_pdfmerge_v1_part1_main.pdf) · [Part 2 PDF](https://realtest.org/pantry/anchor_pdfmerge_v1_part2_appendix.pdf) |
| 8 | `object-remover` | [Object Removal](https://realtest.org/tasks/object-remover/) | **30** | 8 | `anchor_inpaint_v1` | [Inspector](https://realtest.org/benchmark/#live-scorer) · [Occluded Input](https://realtest.org/pantry/anchor_inpaint_v1_image.png) · [Mask](https://realtest.org/pantry/anchor_inpaint_v1_mask.png) · [Clean GT](https://realtest.org/pantry/anchor_inpaint_v1_gt_2048.png) |
| 9 | `pdf-ocr` | [Scanned PDF OCR](https://realtest.org/tasks/pdf-ocr/) | **24** | 19 | `anchor_pdfocr_v1` | [Inspector](https://realtest.org/benchmark/#live-scorer) · [Scanned PDF](https://realtest.org/pantry/anchor_pdfocr_v1_document.pdf) · [OCR GT](https://realtest.org/pantry/anchor_pdfocr_v1_gt.json) |
| 10 | `audio-transcription` | [Audio Transcription](https://realtest.org/tasks/audio-transcription/) | **21** | 6 | `anchor_transcribe_v1` | [Benchmark Hub](https://realtest.org/benchmark/) · [Speech MP3](https://realtest.org/pantry/anchor_transcribe_v1_audio.mp3) · [Transcript GT](https://realtest.org/pantry/anchor_transcribe_v1_gt.json) |
| 11 | `video-compressor` | [Video Compression](https://realtest.org/tasks/video-compressor/) | **18** | 8 | `anchor_videocompress_v1` | [Benchmark Hub](https://realtest.org/benchmark/) · [1080p MP4 Master](https://realtest.org/pantry/anchor_videocompress_v1_video.mp4) · [GT Spec](https://realtest.org/pantry/anchor_videocompress_v1_gt.json) |
| 12 | `ai-paraphraser` | [AI Paraphrasing & Rewriting](https://realtest.org/tasks/ai-paraphraser/) | **17** | 7 | `anchor_paraphrase_v1` | [Benchmark Hub](https://realtest.org/benchmark/) · [Input Text](https://realtest.org/pantry/anchor_paraphrase_v1_input.txt) · [GT Spec](https://realtest.org/pantry/anchor_paraphrase_v1_gt.json) |

---

## Schema & Field Reference (640 Released Benchmark Records)

Each entry in `benchmarks.json` (`benchmarks[]`) and row in `benchmarks.csv` describes **one verified `(category, domain)` benchmark assessment**:

### 1. Core Identification, Access & Composite Scores

| JSON Field (`benchmarks.json`) | CSV Column (`benchmarks.csv`) | Type | Description |
| --- | --- | --- | --- |
| `category` | `category` | `string` | Canonical task slug (e.g., `background-remover`, `pdf-to-word`, `image-to-text`, `document-to-mp3`). |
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

## License & Citation

Released under **[Creative Commons Attribution 4.0 International (CC-BY-4.0)](https://creativecommons.org/licenses/by/4.0/)**.
When citing or redistributing records from this dataset, please preserve **the specific task category, test date (`tested_at`), and fixture scope (`anchor_id`)**, and do not aggregate task scores into an unverified whole-product average.

```bibtex
@misc{realtest2026benchmarks,
  title        = {RealTest.org: Fixed-Fixture Online Tool and AI Utility Benchmark Dataset},
  author       = {{RealTest.org Lab}},
  year         = {2026},
  howpublished = {\url{https://realtest.org/data/}},
  note         = {Release v2026.12 (Schema v3.0, snapshot 2026-12-04), 640 native-artifact assessments across 346 platforms and 50 scored categories. Licensed under CC-BY-4.0.}
}
```
