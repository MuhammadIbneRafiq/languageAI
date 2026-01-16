 # Label Leakage Experiments
 
 Code + scripts for label-leakage experiments (polluted vs cleaned splits) with baselines (SVM, RoBERTa).
 
 ## Google Drive
 
 https://drive.google.com/drive/folders/1NmA1qLoNgBiBwMLR_LPbL-OLMpm8Di5l?usp=sharing
 
 The Drive folder mirrors the repo layout:
 - **`experiments/`**: prepared splits and prep artifacts
   - `E1_baselines/`, `E2_hypothesis/`, `E4_final/`, `P0_data_prep/`
   - `preparation_results.json`, `preparation_summary.csv`
 - **`models/`**: saved checkpoints (including `*.safetensors`) and tokenizer/config files
 - **`results/`**: metrics and outputs (JSON/CSV summaries)
 - **`data/`** (NOT included): raw CSVs used to generate splits directly from canvas, put to gitignore due to storage limitations
 
 Download what you need and place the folders at the repo root (e.g., `./experiments`, `./models`, `./results`).
 
 ## Setup
 
 ```bash
 pip install -r experiment_scripts/requirements.txt
 ```
 
 ## Run
 
 ```bash
 python experiment_scripts/run_all.py --dataset gender
 python experiment_scripts/run_all.py --all
 ```
 
 To aggregate results:
 
 ```bash
 python experiment_scripts/evaluate_all.py
 ```
 
 If you have raw `data/` and want to regenerate `experiments/` locally:
 
 ```bash
 python prepare_datasets_fast.py
 ```
