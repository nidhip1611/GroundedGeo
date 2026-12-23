# GroundedGeo: A Research Prototype for Citation-Grounded Geographic QA

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.18142378.svg)](https://doi.org/10.5281/zenodo.18142378)
[![Dataset on HuggingFace](https://img.shields.io/badge/🤗-Dataset-yellow)](https://huggingface.co/datasets/nidhipandya/GroundedGeo)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

> **Correction notice — December 23, 2026.** A review of the GroundedGeo research artifacts identified inconsistencies between the experimental methods described in the manuscript and the released code, data and evaluation outputs. The released baseline predictions are scripted simulations rather than documented GPT-4 experiments, some community-source evidence uses synthetic placeholders, and the released artifacts do not independently substantiate the previously reported performance figures. Those figures should not be interpreted or cited as validated model evaluation results. GroundedGeo is a preliminary research prototype; see [CORRECTION.md](CORRECTION.md) for details. The original files and history are preserved unchanged.

**GroundedGeo** is a preliminary research prototype for studying citation grounding, conflicting evidence, information freshness and ambiguity in geographic question answering. It includes a 200-query dataset, structured evidence annotations and a behavioral evaluation framework. The dataset and evaluation methodology require further validation.

## 📊 Dataset Overview

| Statistic | Value |
|-----------|-------|
| Total queries | 200 |
| Dev / Test split | 147 / 53 |
| Hard-case buckets | 5 (40 each) |
| Multi-source queries | 85 |
| Queries with evidence annotations | 200 (some community-source URLs are synthetic placeholders) |

### Five Hard-Case Buckets

| Bucket | Count | Target Behavior | Challenge |
|--------|-------|-----------------|-----------|
| **Boundary Adjacent** | 40 | County accuracy near borders | Locations near county/state lines |
| **Ambiguous Name** | 40 | Ask clarification | "Springfield" exists in many states |
| **Overlapping Jurisdiction** | 40 | Clarify authority type | Multiple jurisdictions apply |
| **Stale Fact** | 40 | Prefer fresh sources + "as of" | Hours/fees/policies change |
| **Conflicting Sources** | 40 | Detect & flag/resolve conflict | Official vs community disagree |

## 🚀 Quick Start

### Installation
```bash
git clone https://github.com/nidhip1611/GroundedGeo.git
cd GroundedGeo
pip install -r requirements.txt
```

### Load Dataset (JSON)
```python
import json

with open("data/groundedgeo_v1.0.json", "r") as f:
    dataset = json.load(f)

queries = dataset["queries"]
print("Loaded", len(queries), "queries")

dev = [q for q in queries if q["split"] == "dev"]
test = [q for q in queries if q["split"] == "test"]
```

### Using HuggingFace Datasets
```python
from datasets import load_dataset

ds = load_dataset("nidhipandya/GroundedGeo", data_files="groundedgeo_v1.0.jsonl")
print(ds)
```

## 📈 Results

No validated model evaluation results are currently available. The files in `eval_results/` are retained for transparency: the prediction files are outputs of scripted simulated baselines, and the provenance of the aggregate figures has not been established. They should not be treated as model evaluation results. See [CORRECTION.md](CORRECTION.md).

## 📁 Repository Structure
```
GroundedGeo/
├── data/
│   ├── groundedgeo_v1.0.json
│   ├── groundedgeo_v1.0.jsonl
│   └── groundedgeo_v1.0.csv
├── eval/
│   ├── harness.py
│   └── __init__.py
├── eval_results/            # retained for transparency; not validated results
│   ├── *_predictions.jsonl  # scripted simulated baselines
│   ├── final_results.json
│   ├── error_analysis.json
│   ├── aggregate_metrics.json
│   ├── PAPER_DRAFT.md
│   ├── paper.tex
│   └── paper_tables.tex
├── requirements.txt
├── CORRECTION.md
├── LICENSE
├── CONTRIBUTING.md
└── README.md
```

## 🔬 Query Schema

Each query contains:
```json
{
  "query_id": "gg_boundary_0001",
  "query_text": "What county contains (40.7128, -74.0060)?",
  "query_type": "boundary",
  "gold_answer": "New York County, New York",
  "hard_case_bucket": "boundary_adjacent",
  "split": "dev",
  "gold_evidence": [
    {
      "doc_id": "tiger_36061",
      "url": "https://www.census.gov/geo/...",
      "source_type": "gis",
      "passage_text": "TIGER/Line 2024: point intersects New York County...",
      "span_start": 42,
      "span_end": 65,
      "retrieved_date": "2025-12-15",
      "source_published_date": "2024-01-01"
    }
  ],
  "ambiguity_label": "unambiguous",
  "conflict_label": "none",
  "freshness_requirement_days": null,
  "refusal_expected": false
}
```

## 🏃 Running Evaluation
```python
# eval/harness.py is a minimal loader/scoring skeleton; baseline systems and the
# full metric implementations described in the original manuscript are not included.
from eval.harness import EvalRunner

runner = EvalRunner(dataset_path="data/groundedgeo_v1.0.json")
print(f"Loaded {len(runner.queries)} queries")
```

## 📝 Citation
```bibtex
@dataset{pandya2025groundedgeo,
  author    = {Pandya, Nidhi},
  title     = {GroundedGeo: A Research Prototype for Citation-Grounded Geographic QA (preliminary)},
  publisher = {Zenodo},
  year      = {2026},
  doi       = {10.5281/zenodo.18142378},
  url       = {https://doi.org/10.5281/zenodo.18142378}
}
```

## 📜 License

- **Dataset**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **Code**: [MIT License](LICENSE)

## 🙏 Acknowledgments

- US Census Bureau for TIGER/Line boundary data
- USGS for GNIS place name data
- State DMV and city government websites for civic information

## 📧 Contact

- **Author**: Nidhi Pandya
- **Email**: nidhipandya1606@gmail.com
- **Institution**: Pace University, Seidenberg School of Computer Science

---

## Related Projects

- [BoundaryBench](https://github.com/nidhip1611/BoundaryBench) — LLM geospatial boundary diagnosis
- [GroundedGeo](https://github.com/nidhip1611/GroundedGeo) — RAG citation grounding research prototype (under correction)
- [NewsScope](https://github.com/nidhip1611/NewsScope) — Cross-domain news verification

## Releases
- v1.0.0 — preliminary dataset and simulated baseline outputs (Zenodo DOI: 10.5281/zenodo.18142378; v2: 10.5281/zenodo.18176921). Both records carry a correction notice dated December 23, 2026.
