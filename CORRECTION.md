# Correction notice — December 23, 2026

A review of the GroundedGeo research artifacts found that the experimental methods described in the manuscript (Zenodo DOI 10.5281/zenodo.18142378, v2 10.5281/zenodo.18176921) do not match the code, data and evaluation outputs released in this repository. The previously reported performance figures (for example, 79.2% → 94.3% accuracy and 1/9 → 9/9 conflicts handled) should not be interpreted or cited as validated model evaluation results.

GroundedGeo remains a preliminary research prototype. The original files, commits and release history are preserved unchanged for transparency.

## Confirmed findings

1. **Baselines are simulated.** The prediction files in `eval_results/*_predictions.jsonl` were produced by scripted templates, not by calls to GPT-4 as the manuscript states. Each system's 147 predictions were generated within a few milliseconds, and answers repeat fixed templates.
2. **Some evidence is synthetic.** Most community-source evidence in the conflicting-sources bucket uses placeholder URLs on `example.com` hosts, not verified Google Maps, Yelp or news pages.
3. **Conflict gold answers encode the expected source.** Most conflicting-sources gold answers include the instruction "Use official source", so a system that ranks official sources first is favoured by construction.
4. **Released predictions do not match the released dataset.** The prediction files use query IDs that do not appear in `data/groundedgeo_v1.0.json`, and only development-split predictions are included.
5. **Full evaluation code is not included.** `eval/harness.py` is a minimal skeleton; the baseline systems and the citation, freshness, conflict and clarification metrics described in the manuscript are not part of this repository.

## Other known limitations

- Boundary-adjacent coordinates and the stated distances to boundaries were not computed from TIGER/Line data in any released code and have not been verified.
- Freshness-compliance scores reflect templated "As of" text in the simulated outputs rather than date reasoning.
- The manuscript's schema description differs from the released data (for example, source types `gis` and `encyclopedia`, and conflict labels).
- All queries were authored by a single person; no inter-annotator agreement was measured.

## What remains usable

The problem framing, the five-bucket design, the per-query behavior specifications and the evidence schema. Any future version will be released with real model runs, verified evidence and complete evaluation code.

Questions: nidhipandya1606@gmail.com
