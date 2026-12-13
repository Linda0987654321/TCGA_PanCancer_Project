# TCGA Pan-Cancer RNA-seq classification

This Machine Learning and Pattern Recognition project asks how many gene-expression measurements are needed to classify five tumour types. The notebook starts with an all-gene logistic regression baseline, then compares logistic regression, a decision tree, and random forest using 5, 20, 100 and all 20,531 genes.

## Quick start

1. Install a Conda distribution if you do not already have one.
2. Clone this repository or download its ZIP from GitHub and extract it. Open a terminal in the repository folder containing `environment.yml` and the notebook.
3. Create the project environment and launch JupyterLab.

```bash
conda env create -f environment.yml
conda activate pancan-mlpr
jupyter lab TCGA_PanCancer_Discussion.ipynb
```

Select the Python kernel from `pancan-mlpr` and run the cells from top to bottom. Keep the `data` folder next to the notebook. Once the environment is installed, the analysis runs with the bundled data and does not need internet access. The broader random forest grid can take several minutes to complete.

The same environment works with a notebook-capable editor such as VS Code or PyCharm. Open the repository as a folder, select the `pancan-mlpr` Conda interpreter as the notebook kernel, and run the notebook from the project root. If the editor has trouble detecting the environment, start JupyterLab using the terminal commands above.

### Reproducibility

The reported analysis was run with **Python 3.14.11** and **scikit-learn 1.10.0**.

## Files

| File | Contents |
|---|---|
| `TCGA_PanCancer_Discussion.ipynb` | Analysis, report, plots and saved outputs. |
| `environment.yml` | Conda environment definition. |
| `report-print.html.j2` | Print layout for the HTML report. |
| `data/data.csv.gz` | The 801 × 20,531 UCI expression matrix, plus sample IDs. Python reads it directly. |
| `data/labels.csv` | Tumour type for every sample ID. |
| `data/gene_annotation.csv` | Verified legacy gene symbols and aggregate match counts for the 20-gene panel. The notebook uses this file to name the selected features after modelling. |

## Dataset and provenance

Fiorini, S. (2016). *Gene expression cancer RNA-Seq* [Dataset]. UCI Machine Learning Repository. DOI 10.24432/C5R88H. [Dataset citation](https://doi.org/10.24432/C5R88H) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

The expression CSV was gzip-compressed for distribution. The original expression CSV SHA-256 after decompression is `e3e7eff51f4a5fe5f121fb183c09786c767c755ef10d1c7b3ce3c193a7082ca9`. The labels CSV SHA-256 is `e1653ccf5a630deb3b953ccac5a8b331b89adc5433e5d2d3444c1fc01d79e7aa`. Gene symbols were verified separately against the [UCSC Xena legacy HiSeqV2 matrix](https://legacy.xenahubs.net/download/TCGA.PANCAN.sampleMap/HiSeqV2.gz).

## Run from the command line or export for reading

For a fresh executed copy, activate the project environment and run:

```bash
jupyter nbconvert --to notebook --execute TCGA_PanCancer_Discussion.ipynb --output TCGA_PanCancer_rerun --ExecutePreprocessor.timeout=1800
```

From the project folder, save the completed notebook and run the command below. It exports the saved report and figures without code cells. The repository's `report-print.html.j2` template adds the A4 margins and print spacing.

```bash
jupyter nbconvert --to html --template classic --template-file report-print.html.j2 --no-input --no-prompt --output TCGA_PanCancer_Report TCGA_PanCancer_Discussion.ipynb
```

The command creates `TCGA_PanCancer_Report.html` with the A4 print layout built in. Open the HTML in a browser, let the formulas render, and choose **Print → Save as PDF**. Use A4 and 100% scale. The print template hides the browser date, title and file path in Chromium-based browsers. If your print preview still shows them, turn off Headers and footers. MathJax loads from the web to display the formulas. Remove `--no-input` to include the code. The notebook stores the tuning results in `tuning_scores` and `tuning_summary`, the selected configurations in `best`, and the final test comparisons in `test_results`.

## Troubleshooting

On Windows, some IDE-launched Conda kernels need their own DLL directory registered before importing numerical packages. The notebook’s setup cell handles this once Python starts. If the operating system blocks the Python executable itself, ask the device administrator which Conda installation or interpreter is approved.

The notebook uses fixed seeds. The software versions for the reported run are listed above. Minor differences can occur with different library versions, and fit times depend on the machine. The AI-use declaration is in the notebook.

