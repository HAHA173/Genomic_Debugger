# 🧬 Genomic Debugger

> **Watson Code Fest 2026** — Nepal's First Premier Biohackathon  
> Kathmandu University, Dhulikhel | May 8-9, 2026

## The 3.2 Billion-Line Codebase Needs a Debugger

Software engineering is about building apps. But what if your codebase was 3.2 billion lines long, undocumented, and responsible for human life?

**Genomic Debugger** treats the human genome as a massive, uncommented legacy codebase. It parses VCF (Variant Call Format) files and presents pathogenic mutations as bugs in an IDE-style debugging interface, inspired by VS Code's Problems panel and Call Stack view.

## Features

| Feature | Description |
|---|---|
| **🐛 Problems Panel** | All variants listed by severity, like VS Code Problems. Pathogenic = 🔴, VUS = 🟡, Benign = 🟢 |
| **📋 Stack Trace View** | Click any variant → see call stack: Chromosome → Gene → Transcript → Exon → DNA change → Protein change → Clinical impact |
| **🔥 Variant Heatmap** | Per-chromosome bar chart showing pathogenic/VUS/benign distribution |
| **📊 Summary Dashboard** | Classification breakdown, gene hit counts, mutation effect types, ClinVar coverage |
| **📂 Open Any VCF** | Drag or upload your own `.vcf` files. Works entirely offline |
| **🏥 ClinVar Integration** | Reads CLNSIG/CLNDN from INFO field for clinical significance |
| **📐 ACMG Evidence** | Auto-infers ACMG/AMP variant interpretation criteria (PVS1, PS1, PM2, etc.) |

## Quick Start

```bash
# Clone
git clone <this-repo>
cd genomic-debugger

# Open in browser (no server needed)
open index.html
```

Or just double-click `index.html`. Zero dependencies, pure HTML/CSS/JS.

## Demo Data

Click **📦 Demo Data** to load 20 pre-annotated variants spanning:
- **BRCA1/BRCA2** (breast/ovarian cancer)
- **TP53** (Li-Fraumeni syndrome)
- **BRAF** (melanoma)
- **ATM, PTEN, APC, MSH2, CHEK2, PALB2, NBN, VHL**
- Multiple effect types: stop_gained, frameshift, missense, splice_donor, synonymous, intron

## Architecture

```
index.html          ← Everything in one file
├── VCF Parser      ← Parses VCFv4.2, extracts INFO/ANN/CLNSIG fields
├── Classifier      ← Rule engine: HIGH impact → pathogenic, MODERATE → VUS, LOW → benign
├── ACMG Engine     ← Infers ACMG evidence codes from variant properties
├── UI (VS Code theme) ← Problems panel + Stack Trace + Heatmap + Summary
└── Demo Data       ← Embedded 20-variant dataset
```

## Competition Tracks

This project spans both tracks:

- **Computational Route**: VCF parsing engine, variant classification pipeline, per-chromosome aggregation, efficient in-memory data structures
- **Bio-analytical Route**: Clinical interpretation via ClinVar integration, ACMG evidence inference, pathogenic variant prioritization, disease-gene mapping

## Technologies

Pure HTML5/CSS3/JavaScript. No frameworks, no build step, no server. Uses the hackathon's recommended bioinformatics concepts (VCF format, ClinVar, ACMG/AMP guidelines, snpEff ANN notation).

## Submission

- **GitHub**: This repository
- **Demo Video**: Screen recording showing: load demo data → browse pathogenic variants → inspect BRCA1 stop_gained stack trace → view heatmap → upload real VCF
