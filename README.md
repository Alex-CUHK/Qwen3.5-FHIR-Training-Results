# Qwen3.5 FHIR Training Results

Curator: Alex-CUHK <alexus20568@gmail.com>

This repository contains the selected Qwen3.5 clinical-text-to-FHIR training and evaluation results prepared for manuscript-facing release. It is a clean snapshot with only the result folders selected for publication support.

## Included Result Folders

- `eval_qwen35_08b_v1/`: Qwen3.5 0.8B evaluation outputs.
- `eval_qwen35_2b_v2/`: Qwen3.5 2B evaluation outputs, including the `2b_final/` learning-curve artifacts.
- `eval_qwen35_4b_v1/`: Qwen3.5 4B evaluation outputs.
- `qwen35_08b_pre_post_paper_figure_v2/`: pre/post comparison figure and summary tables for the 0.8B model.

## Main Artifact Types

- split-level prediction and metric CSV files
- final validation, test, robustness, and all-split metrics
- resource-type and source-dataset summary tables
- training/evaluation curve points
- publication-ready PNG/JPG figures
- Markdown evaluation summaries

## Scope

Temporary folders, unrelated experiments, and source Git history are not included. Model checkpoints and LoRA adapters are not stored here; use a model repository or DOI-bearing archive for those artifacts if they are needed for manuscript reproducibility.
