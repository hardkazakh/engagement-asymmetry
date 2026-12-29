# Losing and Regaining Engagement: An Asymmetry Analysis of Online Learners

Code and results for the paper by Batyr Sharimbayev, Nurseit Baizhanov and Lyazzat Shinetova (manuscript in preparation).

The study tests whether losing and regaining engagement are symmetric in online courses. It uses a quasi-symmetry model for weekly moves between four states of activity (inactive, low, medium, high).

## Files

- `engagement_asymmetry_final.ipynb`: the full analysis, from the raw data to all tables and figures
- `results/tables`: tables as CSV; file names follow the numbers in the paper, and `text_` files hold numbers used only in the text
- `results/figures`: figures (600 dpi)
- `requirements.txt`: package versions

## Data

The data are not included here. Both datasets are published under CC BY 4.0.

1. Open University Learning Analytics Dataset: https://doi.org/10.1038/sdata.2017.171
2. Moodle Student Interaction Dataset: https://doi.org/10.17632/x8ntc8skgs.1

## How to run

1. Create a folder with a subfolder `data` and put both zip files there. Do not unpack them.
2. On your own computer, start the notebook in this folder. In Google Colab, name the folder `[NTC] Engagement Asymmetry` in My Drive, or change `FOLDER_NAME` in the first code cell.
3. Run all cells. No GPU is needed. The run takes about one hour in Colab. Set `N_COVER = 0` in section 16 to make it shorter.

The last cell compares the key numbers with reference values.

`tableA3_prediction.csv` and `tableA3b_prediction_gain.csv` come from a run in Google Colab. Other machines can give differences of about 0.001 in these two tables.

## Use of AI

Claude (Anthropic) was used to write the analysis code, to run it and to draw the figures. The authors take full responsibility for the content.
