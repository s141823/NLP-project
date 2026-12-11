# Answer-Order Sensitivity in LLM-as-a-Judge Pairwise Evaluation

Reproducible code for evaluating position bias in `Qwen/Qwen2.5-3B-Instruct` on a 200-pair sample from MT-Bench human judgments.

## Environment Setup

1. **Hardware:** NVIDIA T4 GPU (16 GB VRAM) via Google Colab (`Runtime -> Change runtime type -> T4 GPU`) or a local CUDA GPU.
2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

## Reproducing the Results

1. Open `notebook.ipynb` in Google Colab or Jupyter.
2. Ensure **Omit code cell output when saving** is disabled.
3. Run all cells top-to-bottom (**Runtime -> Run all**).
4. The notebook automatically:
   - Downloads `lmsys/mt_bench_human_judgments` and samples 200 pairs (`seed=42`).
   - Runs deterministic (`do_sample=False`) paired evaluations in original (`A vs. B`) and reversed (`B vs. A`) orders.
   - Prints Position Consistency, Order-Flip Rate, First-Position Preference, and Human Agreement (Accuracy & Cohen's Kappa) with 95% bootstrap CIs.
   - Saves `experiment_log.jsonl`, `flip_rate_by_clarity.png`, and `qualitative_error_analysis.csv`.
3. .gitignore
