# Iris flower classification

ITB-3004 final project

Can we tell which type of iris we have by measuring a flower? This project uses the length and width of its petals and sepals. The three types are setosa, versicolor and virginica.

![Petal sizes of the three iris types](Flowers.svg)

## What happened?

The dataset had 150 flowers. After removing three duplicate rows, we used 117 flowers to compare models and saved 30 for the final test.

KNN3 looks at the three most similar flowers and lets them vote. It got **28 out of 30 right (93.33%)**. Both times it made a mistake, it called a virginica flower versicolor.

## Project files

- [Notebook](Iris.ipynb) – code and results in seven steps
- [Report](PROJECT.md) – model scores, errors, paper and sources
- [Demo outline](DEFENCE.md) – what to show during the defence

## How to run it

Keep [requirements.txt](requirements.txt) next to the notebook. Download [Iris Species from Kaggle](https://www.kaggle.com/datasets/uciml/iris). Put `Iris.csv` in the same folder as `Iris.ipynb`. Follow the [setup steps](PROJECT.md#reproduction-steps) and run the cells in order.

[Course instructions](https://github.com/ardakshalkar/itb-3004-kaggle-final-project#project-levels) · [Sources and AI assistance](PROJECT.md#sources-and-assistance)
