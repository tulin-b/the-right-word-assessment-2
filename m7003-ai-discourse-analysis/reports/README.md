# M7003 Assessment 2: AI Discourse Analysis
**How Industry Constructs AI: Lexical Identity and Semantic Field Divergence 
Across Consulting and Technology Sector Reports, 2025–2026**

London Interdisciplinary School | 2026

---

## Research Question
Do consulting firms and technology companies construct AI differently 
at the lexical level — and what does this reveal about their distinct 
rhetorical positioning?

## Corpus
Six AI industry reports (2025–2026):
- **Consulting:** McKinsey QuantumBlack, Deloitte, PwC
- **Tech:** Google DeepMind, Microsoft, OpenAI

PDFs are not included due to copyright. See `reports/README_reports.md` 
for sources and file naming instructions.

## Methods
- TF-IDF uniqueness analysis (Sparck Jones, 1972)
- Jaccard vocabulary overlap
- KWIC concordance (Sinclair, 1991)
- GPT-4o-mini semantic field classification (MaxZero prompt)

## Repository Structure
```
notebook/   — Jupyter notebook with all analysis
data/       — Output CSV files
figures/    — All generated charts and visualisations
reports/    — Instructions for obtaining corpus PDFs
essay/      — Final HTML submission
```
