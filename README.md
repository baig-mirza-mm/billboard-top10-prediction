# Billboard Top 10 Prediction

A DATA 443 group project at the University of Calgary examining whether Spotify audio features, artist history, genre and charting year can predict which Billboard Hot 100 songs reach the Top 10.

## Project overview

The objective was to compare the predictive value of audio features against information about the artist and the era in which a song charted. The target is binary: a song is classified as a Top 10 hit if its best recorded chart position is 10 or better.

- [Analysis notebook](Billboard_Top10_Prediction.ipynb)

## Interactive Dashboard

[![Tableau Dashboard](visuals/dashboard.png)](https://public.tableau.com/views/DATA443_Final_Project_Dashboard/Dashboard1)

[View interactive dashboard on Tableau Public](https://public.tableau.com/views/DATA443_Final_Project_Dashboard/Dashboard1)

## Data

The notebook loads both datasets directly from the [September 14, 2021 TidyTuesday release](https://github.com/rfordatascience/tidytuesday/tree/main/data/2021/2021-09-14).

| Dataset | Description | Original records |
| --- | --- | ---: |
| [Billboard chart history](https://raw.githubusercontent.com/rfordatascience/tidytuesday/main/data/2021/2021-09-14/billboard.csv) | Weekly Hot 100 chart positions, August 1958 to May 2021 | 327,895 |
| [Spotify audio features](https://raw.githubusercontent.com/rfordatascience/tidytuesday/main/data/2021/2021-09-14/audio_features.csv) | Audio measurements and artist genre tags | 29,503 |

The original chart data was collected by Sean Miller (Data.World), and the audio measurements were obtained through the Spotify API. After merging and cleaning, the analysis contains **24,211 songs and 21 predictor variables**. Approximately 18.5% of the songs reached the Top 10.

## Methodology

1. Aggregate weekly chart records by song ID to obtain each song's peak position and first chart appearance.
2. Remove duplicate audio records, join the datasets by song ID, and exclude tracks with missing audio data or invalid tempo and duration values.
3. Construct predictors from audio measurements, charting year, explicit-content status, genre indicators and counts of the artist's earlier charting songs and Top 10 hits.
4. Split the data into stratified training (80%) and test (20%) sets.
5. Tune Logistic Regression, Decision Tree and Random Forest classifiers using grid search and stratified five-fold cross-validation, with ROC AUC as the selection metric and balanced class weights.
6. Evaluate the models on the test set and compare the Random Forest using audio features alone against the full feature set.

## Results

### Model performance

| Model | Accuracy | Precision | Recall | F1 | ROC AUC |
| --- | ---: | ---: | ---: | ---: | ---: |
| Logistic Regression | 0.632 | 0.283 | 0.646 | 0.394 | 0.683 |
| Decision Tree | 0.637 | 0.280 | 0.613 | 0.385 | 0.678 |
| Random Forest | 0.693 | 0.319 | 0.585 | 0.413 | 0.717 |

### Audio and additional features

| Random Forest inputs | Test ROC AUC |
| --- | ---: |
| Audio features only | 0.587 |
| Audio, artist history, genre and other features | 0.717 |

The Random Forest achieved the highest test ROC AUC and F1-score. Artist history, genre and charting year were among its most influential predictors. Logistic Regression achieved the highest recall, identifying a larger proportion of actual Top 10 songs at the cost of more false positives.

Because the classes are imbalanced, accuracy alone is misleading: predicting every song as non-Top 10 would achieve about 81.5% accuracy while identifying no hits.

## Limitations

- The dataset only includes songs that already reached the Hot 100. The models do not predict whether an uncharted song will enter the chart.
- Excluding songs with missing Spotify features may introduce selection bias, particularly for older recordings.
- Genre tags describe artists rather than individual tracks.
- Artist-history counts use songs from earlier chart-entry weeks, but their eventual peak positions may not have been known at the prediction date. The counts also reflect the cleaned sample rather than complete artist histories.
- The random train/test split mixes historical periods. A chronological split and features restricted to information available at prediction time would better evaluate prospective forecasting performance.
- Precision remains relatively low, so the results should be interpreted as exploratory classification rather than a reliable commercial forecasting system.

## Running the notebook

Python 3 and an internet connection are required. Clone the repository and install the dependencies:

```bash
git clone https://github.com/baig-mirza-mm/billboard-top10-prediction.git
cd billboard-top10-prediction
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter notebook
```

Open `Billboard_Top10_Prediction.ipynb` and run the cells in order. The datasets are downloaded automatically. The interactive dashboard can also be viewed separately through the Tableau link above.

## Tools

Python, pandas, NumPy, Matplotlib, scikit-learn, Jupyter Notebook, Google Colab and Tableau.

## Contributors

This project was completed collaboratively for DATA 443 at the University of Calgary.

- Hassan Adnan
- Abdur Rafay
- Aryan Kalia
- Mirza Baig

The analysis, results and notebook are credited to the group.
