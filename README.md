# Helmsman ReAct + CSP Bug Localization over psf/requests

CPSC 352 Final Capstone, Project 2 (Codebase Forensic Navigator), Fall 2026, Andrew R. Hirai

## Overview

The research question I sought to address was: does a Multi-Step ReAct agent with CSP validate-repair beat a budget-matched single-turn reflex RAG baseline at localizing code in psf/requests?

- System A (baseline): Hybrid search -> top-k docs -> one Gemini Call
- System B (Helmsman): ReAct loop (d <= 5) with search_code / inspect_function / run_test tools, CSP checks on every call and on the final answer, B = 3 repairs, then abstention

Ultimately, Helmsman and the reflex baseline were statistically indistinguishable (Δ NDCG@10 = −0.038, 95% CI [−0.117, +0.030]), with most of the agent's losses based off how it finished, not on what it found.

## Quick Results

Following are some quick results

- NDCG@10: A 0.7947 [0.720, 0.864] vs B 0.7571 [0.673, 0.834]
- Effect (B − A): −0.0376, 95% CI [−0.117, +0.030]; paired t p = 0.348, Wilcoxon p = 0.904; W/L/T 10/9/2
- Budget matching: A's k = docs B saw (mean 6.27)
- CSP: 20/26 valid on first attempt → 26/26 after repair; C4 (proposed_fix must parse) was the most common violation
- Abstention: 5/5 correct on negatives; 2 wrong abstentions on answerable queries (q03, q24)

B finds the right code about as well as A, and loses at the answer step
    ![Per-query NDCG@10 difference, Helmsman minus reflex baseline, sorted](figures/Helmsman%20minus%20Reflex%20RAG%2C%20perquery%2C%20sorted.png)

## Repository Map

- 'notebook/': the main Jupyter Notebook with outputs and cells.
- 'data/': queries.tsv, qrels.tsv, and the corpus JSON
- 'logs/': logs_A.jsonl, logs_B.jsonl, helmsman_steps.jsonl
- 'figures/': image outputs from notebook
- 'report/': report pdf

## How to Run

- Open the notebook in Google Colab
- Get a free Gemini API key from Google AI Studio and add it in Colab Screts as 'GEMINI_API_KEY'
- Put the corpus (and the logs, to skip the run) in 'My Drive/cpsc352finalfiles'
- Run the cells in order
- Warning: the 26-query run cell resumes from existing logs; delete the logs to rerun from scratch (about 200 Gemini requests; results will differ slightly)
- Model used: Gemini 3.5 Flash Lite

## Benchmark

- Corpus: 120 functions/classes from psf/requests, 25,475 words
- 26 queries: 9 paraphrase, 8 exact identifier, 5 out-of-domain (should abstain), 4 multi-hop
- Annotation: dual annotation on 40 pairs, κ = 0.694, κ_w = 0.805

## Limitations

- Small n (21 answerable queries; about 88 needed to detect an effect this size)
- One LLM; latency inflated by free-tier rate-limit retries
- Corpus excludes sessions.py (affects q19, q24)
- Abstentions aren't checked by the CSP (see the report)

## Acknowledgments

- Built on the CPSC 352 Capstone Starter Template (Prof. Chakraborttii)
- Corpus from the course's turnkey Project 2 package
