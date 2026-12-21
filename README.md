# Iris flower classification

ITB-3004 final project

The model predicts the species of an iris from four measurements in centimeters. We measure the length and width of both the petal and the sepal. The three species in the dataset are setosa, versicolor and virginica.

![Petal sizes of the three iris types](Flowers.svg)

## Results

The dataset had 150 flowers. After removing three duplicate rows, we used 117 flowers to compare models and saved 30 for the final test.

KNN3 uses the three training flowers with the most similar measurements. Each neighbor gets one vote. KNN3 averaged **96.55% accuracy** in five validation rounds. On the final test, it correctly classified **28 of 30 flowers (93.33%)**. It predicted versicolor for two virginica flowers.

## Project files

- [Notebook](Iris.ipynb) – code and results in seven steps
- [Report](PROJECT.md) – model scores, errors, paper and sources
- [Demo outline](DEFENCE.md) – what to show during the defence

## How to run it

Keep [requirements.txt](requirements.txt) next to the notebook. Download [Iris Species from Kaggle](https://www.kaggle.com/datasets/uciml/iris). Put `Iris.csv` in the same folder as `Iris.ipynb`. Follow the [setup steps](PROJECT.md#reproduction-steps) and run the cells in order.

[Course instructions](https://github.com/ardakshalkar/itb-3004-kaggle-final-project#project-levels) · [Sources and AI assistance](PROJECT.md#sources-and-assistance)
