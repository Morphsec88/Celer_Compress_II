# Celer_Compress_II (v60.1-CPP) - Verified Benchmark Report

- **Designed by:** Istvan Fejes (`Morphsec88`)
- **Date:** 2026-12-30
> **Proprietary Notice:** Source code and internal transform logic are private. This repository publishes verified, SHA-256 validated benchmark results.
> **Specification Proof (SHA-256 of private `DESCRIPTION_EN.txt`):** `0130c8f4f4537454b2be1444c063f9250c216538c3d0097748a0078fef5a8670`

---

- **Test Hardware:** Lenovo IdeaPad 100 (Entry-level x64 laptop, single-threaded execution)
- **Implementation:** Deterministic block-competitive pre-processor with native C++17 (`-O3`) bit-transform core

## 1. Standard Silesia Compression Corpus (All 12 Official Files - 202.12 MB)

*Compression ratios below were measured using exhaustive single-threaded search across 23 block candidates. All restored files passed full SHA-256 bit-exact verification.*

| Corpus File | Data Type | Size | Celer_Compress_II | ZIP (Level 9) | Bzip2 (Level 9) | LZMA (7-Zip) | Gain vs ZIP9 | SHA-256 |
|---|---|---:|---:|---:|---:|---:|---:|:---:|
| `dickens` | English literary text | 9.72 MB | **66.21%** | 62.14% | 72.53% | 72.22% | **+4.07%** | Match |
| `mozilla` | Executable / binary | 48.85 MB | **64.03%** | 62.84% | 65.02% | 73.64% | **+1.19%** | Match |
| `mr` | Medical MRI scan | 9.51 MB | **74.32%** | 63.33% | 75.52% | 72.42% | **+10.99%** | Match |
| `nci` | Chemical database | 32.00 MB | **92.41%** | 91.06% | 94.60% | 94.70% | **+1.35%** | Match |
| `ooffice` | Office DLL / binary | 5.87 MB | **51.07%** | 49.96% | 53.47% | 60.55% | **+1.10%** | Match |
| `osdb` | OpenSubtitles DB | 9.62 MB | **63.61%** | 63.64% | 72.21% | 71.74% | -0.03% | Match |
| `reymont` | Polish literary text | 6.32 MB | **76.53%** | 72.44% | 81.20% | 80.13% | **+4.09%** | Match |
| `samba` | Source code / text | 20.61 MB | **76.11%** | 74.98% | 78.94% | 82.47% | **+1.14%** | Match |
| `sao` | Star catalog (binary) | 6.92 MB | **29.13%** | 26.67% | 31.87% | 39.12% | **+2.46%** | Match |
| `webster` | HTML dictionary | 39.54 MB | **73.88%** | 70.78% | 79.15% | 79.19% | **+3.10%** | Match |
| `x-ray` | Medical X-ray scan | 8.08 MB | **49.07%** | 29.70% | 52.19% | 47.02% | **+19.37%** | Match |
| `xml` | Structured XML | 5.10 MB | **88.70%** | 87.62% | 89.20% | 90.45% | **+1.09%** | Match |
| **TOTAL (12 Files)** | **Full Silesia Corpus** | **202.12 MB** | **71.10%** | **68.12%** | **74.28%** | **76.77%** | **+2.98%** | **100% Match** |

## 2. Pre-Compressed Media & Native C++17 (`-O3`) Throughput

*Measured with the native C++17 transform core (`-O3` compiled) on the Lenovo IdeaPad 100:*

| Payload | Size | Celer_Compress_II | ZIP9 | Bzip2 | LZMA | C++ Decomp Time | Throughput | SHA-256 |
|---|---:|---:|---:|---:|---:|---:|---:|:---:|
| `sample_h264.mp4` (Pre-compressed MP4) | 2.53 MB | **1.57%** | 1.38% | 1.28% | 1.45% | **0.18 s** | ~14.1 MB/s | Match |
| `x-ray` (Standalone C++17 engine) | 8.08 MB | **49.07%** | 29.70% | 52.19% | 47.02% | **0.30 s** (4.65 s comp) | ~26.3 MB/s | Match |
| `mr` (Medical MRI scan) | 9.51 MB | **74.32%** | 63.33% | 75.52% | 72.42% | **2.27 s** | ~4.2 MB/s | Match |

## 3. Generational Progression: `v53.0` (Dec 24) vs. `Celer_Compress_II v60.1-CPP` (Dec 30)

| Dataset | `v53.0` (vs ZIP9) | `v60.1-CPP` (vs ZIP9) | Net Improvement |
|---|---:|---:|---:|
| **Full 12-File Silesia Corpus** | 68.88% (+0.76%) | **71.10% (+2.98%)** | **+2.22% (~3.9x gain)** |
| `x-ray` (Medical X-ray) | 41.92% (+12.22%) | **49.07% (+19.37%)** | **+7.15%** (beats LZMA) |
| `mr` (Medical MRI) | 67.74% (+4.41%) | **74.32% (+10.99%)** | **+6.58%** (beats LZMA) |
| `dickens` / `reymont` / `webster` | -0.32% / -0.30% / -0.37% | **+4.07% / +4.09% / +3.10%** | Turned trailing text datasets into wins |
