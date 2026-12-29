# Automatic Detection and Classification of Fish Species in Underwater Images from the Amazon River

final career project at Universidad del Valle (School of Systems and Computing Engineering), framed within the macro-project *"Sistema Robótico Móvel Para Veículos de Superfície Não Tripulados Visando o Monitoramento de Ecossistemas Aquáticos, Espécies e Recursos Hídricos"*.

## Target Species
1. `bryconops` (*Bryconops caudomaculatus*)
2. `hypselecara` (*Hypselecara coryphaenoides*)
3. `hemiodus` (*Hemiodus semitaeniatus*)
4. `tambaqui` (*Colossoma macropomum*)
5. `piau` (*Piau-três-pintas*, Anostomidae)

## Repository Structure
- `data/` — Local storage for raw, interim, and processed image batches (ignored by Git).
- `configs/` — YAML/JSON configs for preprocessing, splits, and training runs.
- `src/characterize/` — Dataset inventory, anomaly detection, and master CSV manifest scripts.
- `src/preprocess/` — Classical enhancement (CLAHE, Unsharp Mask, WB + fusion) and UCIQE/UIQM evaluation.
- `src/train/` — Transfer learning and fine-tuning pipelines (YOLO family, Faster R-CNN).
- `src/eval/` — Held-out evaluation, confusion matrices, error breakdown, and latency benchmarks.
- `gui/` — Interactive prototype for inference, manual correction, and export.
- `reports/` — Summary tables, figures, and visual inspection grids.
- `docs/` — Annotation protocol, design artifacts (requirements, wireframes), and logs.

## Status
- [x] Project proposal approved & PRISMA 2020 systematic review completed (25 studies)
- [ ] Pilot batch characterization & curation (300 images)
- [ ] Baseline training & controlled preprocessing ablation
- [ ] Prototype GUI & final evaluation