# Predicting Upset Vulnerability in College Football Using Machine Learning 
## Setup and Reproduction

1. Open the notebooks in Google Colab. Mount Google Drive and create a folder named CFB_Upset_Project in MyDrive. Adjust paths if necessary.
2. Download the College Football dataset from Kaggle: https://www.kaggle.com/datasets/cviaxmiwnptr/college-football-team-stats-2002-to-january-2024. Run the preprocessing and feature engineering notebooks to generate the required files in data/processed/.
3. Install the required libraries using the setup cells in each notebook. Add a CollegeFootballData API key to Colab's secrets under CFBD_API_KEY.
4. Run Notebook 14 with SEARCH_PROFILE="thorough" for model selection. Then run notebooks 15B, 16, 17, 18A, and 18B. 
5. Run notebooks 19 and 20 to reproduce the final report figures. Evaluation results are saved under outputs/final_holdout/n18b_final_holdout_v1/ and figures under outputs/report_figures/.
