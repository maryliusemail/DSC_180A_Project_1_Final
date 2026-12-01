# Project 1 Final

## Setup

Use Python 3.12. From this repository's folder, install the packages:

```sh
python -m pip install -r requirements.txt
```

PLINK 2 is included in `tools/`: `plink2` for Apple Silicon Macs and `plink2.exe` for Windows. 

On Mac/Linux, run:

```sh
chmod +x tools/plink2
```

## Data

All the required data inputs are in `project_1_final_data/`. If you want to see the sources, they are in `project_1_final_data/sources.json`.

## Run

From the repository's folder:

```sh
python -m jupyter lab project_1_final.ipynb
```

Open the notebook and choose Run All Cells.

- ONLY_22 = False: means that it will run the analysis on chromosomes 1–22, which is what is described in the report.
- ONLY_22 = True: means that it will run the analysis on only chromosome 22. This will save time.
- The EUR–YRI comparison always uses chromosome 22. 

The results appear in the notebook as tables or words, and also can be seen in  `results/`. If you rerun, it will replace the past results.

Report: `Report/project_1_final_report.pdf`. Figure code is at the end of the notebook.

*Codex was used to help me stay organized with the code, understand the structure and meaning in the datasets, and write assert statements for debugging and data validation. I was responsible for defining the research questions, selecting the statistical methods, writing and reviewing the code, interpreting the results, and drawing the conclusions.*
