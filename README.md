# Psalms Text Comparison

A computational study of textual differences between psalms drawn from the Bible and psalms drawn from the Psalter.

This repository accompanies an undergraduate thesis and provides the data, notebooks, figures, and machine-learning experiments used to compare the two traditions. The project examines linguistic style, readability, sentiment, topic structure, and translation-related features, then tests whether these features can distinguish Psalter text from Bible text.



## Research Questions

* How do Bible psalms and Psalter psalms differ in linguistic and stylistic features?
* Do readability measures, sentiment, part-of-speech distributions, topic assignments, or lexical diversity help distinguish the traditions?
* How accurately can a supervised machine-learning model classify verses or psalms by textual tradition?
* Which features contribute most strongly to classification?

## Repository Contents

| Path | Description |
| ---- | ----------- |
| `data/` | Cleaned and curated datasets, including verse-level text and derived linguistic features. |
| `ml_work/` | Data curation and machine-learning experiments. |
| `readability/` | Readability calculations and related analyses. |
| `various_research/` | Supplemental analyses, including sentiment, topics, part of speech, and translationese. |
| `psalm_stats.ipynb` | Basic descriptive statistics for individual psalms and verses. |
| `readability_correlations.ipynb` | Correlations among readability measures and categorical study variables. |

## File Structure

``` text
├── data/
│   ├── raw_psalms/
│   │   └── psalms_from_bible.pdf
│   ├── cleaned_psalm_verses.csv
│   ├── grouped_psalm.csv
│   ├── offical_psalms_data.csv
│   ├── psalms_with_bertTopic.csv
│   ├── psalms_with_data.csv
│   ├── psalms_with_data_2.csv
│   ├── psalms_with_sentiment.csv
│   └── translationese.csv
├── ml_work/
│   ├── data_curation.ipynb
│   ├── final_model_invesitgations.ipynb
│   ├── modeling .ipynb
│   ├── modeling_DO_NOT_EDIT.ipynb
│   ├── modeling_old .ipynb
│   └── images/

├── various_research/
|   ├── readability/
|   │   ├── readability.ipynb
|   │   ├── readability_correlations.png
|   │   ├── readability_old.ipynb
|   │   └── .ipynb_checkpoints/
│   ├── BERTopic.ipynb
│   ├── part_of_speech.ipynb
│   ├── psalms_with_bertTopic.csv
│   ├── readability_correlations.ipynb
│   ├── sentiment_analysis.ipynb
│   ├── translationese.ipynb
│   └── .ipynb_checkpoints/
├── psalm_stats.ipynb
├── readability_correlations.ipynb
└── README.md
```

## Main Dataset

`data/offical_psalms_data.csv` is the primary curated modeling dataset. It contains 301 observations and includes:

* Psalm number and verse text identifiers
* A Psalter/Bible class label
* Sentiment and emotional scores
* Flesch-Kincaid, Gunning Fog, and SMOG readability scores
* Word, sentence, syllable, and character-related measurements
* Kathisma and BERTopic assignments
* Lexical diversity measures
* Cohesion measures

Several source and intermediate datasets are retained in `data/` for transparency and to show how the final model-ready dataset was assembled.

## Analyses

### Text and Stylistic Analysis

The notebooks examine readability, word and verse counts, sentence length, word length, syllable patterns, sentiment, and lexical diversity.

### Topic and Part-of-Speech Analysis

Supplementary notebooks explore:

* Semantic topic modeling with BERTopic
* Correspondence analysis of part-of-speech distributions
* Translationese and lexical diversity
* VADER and TextBlob sentiment analysis

### Machine Learning

The modeling work compares feature groups such as sentiment, readability, linguistic structure, and translationese. Perceptron and other supervised classifiers are evaluated using accuracy, precision, recall, F1 score, confusion matrices, and feature contribution analysis.

Start with `ml_work/data_curation.ipynb`, then review `ml_work/modeling .ipynb` and `ml_work/final_model_invesitgations.ipynb`.

## Getting Started

The analysis was developed in Jupyter Notebook. A typical environment requires:

* Python 3
* Jupyter
* pandas
* NumPy
* scikit-learn
* matplotlib
* seaborn

Some notebooks also use optional natural-language packages. Package imports are generally included near the top of each notebook.

To run the project locally:

``` bash
git clone https://github.com/cwc09262/psalms-text-comparison.git
cd psalms-text-comparison
jupyter notebook
```

Open `ml_work/data_curation.ipynb` first to understand how the working datasets are assembled. Notebook working-directory assumptions are not identical, so check the data paths at the top of a notebook before running it.

## Data Note

Several notebooks contain intermediate, archived, or exploratory work. Results should be treated as experimental unless they are stated in the thesis. The repository should be read in conjunction with the thesis for source selection, methodological decisions.

## Thesis Citation

> Caden Clements, "In Reverence or Contemplation: A Computational Endeavor in the Exploration of Opposing Translational Purposes Between the Book of Psalms from the Bible and the Psalter," Villanova University, 2026.

