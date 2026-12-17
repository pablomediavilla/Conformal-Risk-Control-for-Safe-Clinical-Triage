================================================================================
CMT Paper ID: 14 — Conformal Risk Control for Safe Clinical Triage
================================================================================

Author: Pablo Mediavilla Vázquez (pablo.mediavillavazquez@aalto.fi)
Course: AI in Health Technologies, Aalto University


HOW TO RUN THE CODE
--------------------------------------------------------------------------------
All experiments are contained in conformal_triage_experiment.ipynb and must be 
executed sequentially from Cell 1 to Cell 5.

1. Running Locally (JupyterLab / VS Code)
   a) Install the required Python packages:
      pip install medmnist torch torchvision scikit-learn pandas matplotlib jupyter
   b) Open conformal_triage_experiment.ipynb in JupyterLab or VS Code.
   c) Optional: Comment out the !pip install line in Cell 1 if the packages are 
      already installed. (Note: On Linux/macOS, num_workers=2 in Cell 2 works as 
      written; on Windows, set num_workers=0 inside DataLoader.)
   d) Run the cells in strict order.

2. Running in Google Colab
   a) Upload conformal_triage_experiment.ipynb to Google Colab.
   b) Optional: Enable a GPU runtime via Runtime > Change runtime type > T4 GPU.
   c) Click Runtime > Run all to execute Cells 1 through 5 in order.


TRACEABILITY OF EXPERIMENTAL RESULTS
--------------------------------------------------------------------------------
Every result, figure, and table in the report is directly produced by the 
following notebook cells and saved outputs:

* Cell 1 (Environment Setup): 
  Creates the saved_preds/ and results/ directories and verifies whether CUDA 
  GPU or CPU is active.

* Cell 2 (Feature Extraction & Linear Probe): 
  Downloads BreastMNIST and DermaMNIST (224x224), extracts frozen ResNet50 
  embeddings, trains the 5-fold cross-validated L2 logistic regression probe on 
  the training split, and saves saved_preds/breastmnist_resnet50.npz and 
  saved_preds/dermamnist_resnet50.npz. Its printed output provides the dataset 
  counts, malignant class indices ([0] and [0, 1, 4]), and baseline Accuracy / 
  ROC AUC reported in Section 4.

* Cell 3 (Triage Policies): 
  Defines crc_malignancy, tuned_softmax, marginal_cp, class_conditional_cp, and 
  evaluate_triage, and prints a single-split sanity check on DermaMNIST 
  (alpha = 0.05).

* Cell 4 (200-Split Evaluation): 
  Runs 200 stratified 50/50 calibration/test splits across 
  alpha in {0.01, 0.02, 0.05, 0.10} and saves results/summary_metrics.csv. This 
  file and the Cell 4 console output directly produce Table 1 (DermaMNIST 
  results), Table 2 (BreastMNIST results), and all numerical comparisons in 
  Sections 5 and 6.

* Cell 5 (Plotting): 
  Reads the 200-split evaluation results and saves results/dermamnist_results.png 
  (Figure 1 in the report) and results/breastmnist_results.png (Figure 2 in the 
  report).


CONTRIBUTION STATEMENT
--------------------------------------------------------------------------------
* Pablo Mediavilla Vázquez: 
  Formulated the research question and experimental design, ran the feature 
  extraction and 200-split conformal triage experiments, analyzed the results, 
  and wrote the final report.

* AI Tools — Gemini: 
  Assisted with structuring the notebook cells, debugging runtime and conformal 
  quantile edge cases, and formatting the Springer LNCS LaTeX template.
