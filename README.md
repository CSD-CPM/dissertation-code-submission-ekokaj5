

# FFNN Healing Experiments for Classification & Regression

This repository contains the code and results for an MSc-level study on **progressive weight damage and healing in feedforward neural networks (FFNNs)**. The study investigates the effects of optimizer choice, damage severity, layer position, and network size on recovery performance.

## Project Structure

```
.
├── README.md
├── environment.yml          # Conda environment with all dependencies
├── requirements.txt         # pip fallback dependencies
├── healingffnn.ipynb   # Main notebook containing all experiments
├── data/                    # Datasets (ignored in git except README/.gitkeep)
├── models/                  # Saved model checkpoints (ignored in git)
├── results/                 # Plots, CSVs, and JSON results
├── figures/                 # Figures for analysis and reporting
```

## Datasets

* **Classification:** Breast cancer dataset (binary classification).
* **Regression:** California Housing dataset.
* Datasets are expected in `data/` (can use `.gitkeep` for empty folder structure).

## FFNN Architectures

### Classification FFNN

* Input: number of features in the breast cancer dataset
* Hidden layers: 3 Linear layers, **full network neurons per layer:** `[128, 64, 32]`
* Activation: ReLU
* Output: single neuron (sigmoid) for binary classification

### Regression FFNN

* Input: number of features in California Housing dataset
* Hidden layers: 3 Linear layers, **full network neurons per layer:** `[128, 64, 32]`
* Activation: ReLU
* Output: single neuron (linear) for regression

> **Half-size networks:** latest experiments used `[64, 32, 16]` neurons per layer, with all other configurations unchanged.

## Experiments

1. **Optimizer & Weight Decay Sweep (Short-run)**

   * Tasks: classification & regression
   * Output: best optimizer (`Adam`) and best weight decay (`1e-4`) for long healing runs

2. **Long Healing Runs (Opt-Best)**

   * Progressive weight damage (`p = 0.40`, 10 repeats) applied at middle linear layer
   * Training with best optimizer & weight decay
   * Metrics tracked: accuracy & F1 (classification), RMSE & MAE (regression)
   * Observations: quick recovery in classification, steady RMSE reduction in regression

3. **Damage Severity Sweep (Short-run)**

   * Damage percentages: `0.10, 0.20, 0.40, 0.60`
   * Damage modes: random & block
   * Recovery measured for both tasks
   * Observations: higher damage slows recovery, block damage sometimes easier to recover than random

4. **Layer Position Sweep (Short-run)**

   * Damage applied to first, middle, last linear layers
   * Observations: damage to middle layers had slightly slower recovery; last layer less sensitive

5. **Half-size Networks (Short-run)** — **Latest additions**

   * Networks with **half the neurons per layer** (`[64, 32, 16]`)
   * Damage: `p = 0.40` applied to middle layer, 10 repeats
   * Observations:

     * Classification: almost identical recovery and final metrics to full-size network
     * Regression: slightly higher RMSE and MAE, recovery slower, but still acceptable
   * Confirms that the healing procedure is robust to reduced network capacity

## Outputs

* **CSV results:** `results/healing_runs.csv` contains all logged metrics
* **Summary tables:** `results/summary_*` CSVs for severity sweep, layer position, and half-size comparisons
* **Plots:** `figures/` contains loss/metric curves for all experiments

## Usage

1. Create the environment:

```bash
conda env create -f environment.yml
conda activate ffnn_healing
```

or using `pip`:

```bash
pip install -r requirements.txt
```

2. Open the notebook:

```bash
jupyter notebook healingffnn.ipynb
```

3. Run all cells sequentially to reproduce experiments.

---


