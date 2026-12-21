# Project report

## Submission details

- Project title — Iris flower classification
- Target level — A
- [Kaggle Iris Species](https://www.kaggle.com/datasets/uciml/iris)
- [IrisProject](https://github.com/abaylaa/IrisProject)

## Prediction task and data

The model predicts which of three iris species a flower belongs to. In a biology lab, students could compare their own guesses with the model’s predictions before checking the correct species. The dataset includes setosa, versicolor and virginica. Each row gives four measurements in centimeters for one flower.

- Petal length and width
- Sepal length and width

A sepal is an outer part of the flower. The column we want to predict is `Species`.

## Data preparation and split

The dataset has 150 rows, 50 per species. There are no missing values. We removed `Id` because the rows are sorted by species, so the ID could give away the species. We then found and removed three duplicate rows. This keeps identical rows out of separate training and test sets. Two different flowers can have the same measurements, so we may have removed some real observations.

We shuffled the rows for each species using seed 42 so we could repeat the split. We set aside 10 flowers per species for testing. That left 117 for training and 30 for testing. We kept all measurements in centimeters. Measurements with a wider range can have more influence on the distance between flowers.

![Training flowers](Flowers.svg)

Setosa has short petals. Some versicolor and virginica flowers have similar petal sizes.

## Metric, baseline, and experiments

Accuracy tells us what percentage of flowers the model gets right. A higher score is better. We use it because the three types have similar counts and each mistake matters equally.

- Baseline always picks the most common type in training.
- Center calculates the average of each measurement for each species. It picks the species whose averages are closest to the new flower’s measurements.
- KNN (k-nearest neighbors) finds the training flowers with the most similar measurements. KNN3 uses three neighbors and KNN5 uses five. Each neighbor gets one vote.
- Weighted uses five neighbors and gives more weight to closer ones.

We use five-fold cross-validation. We divide the 117 training flowers into five groups called folds. Each model trains on four folds and predicts the fifth. We repeat this until every fold has been used once for validation. All models use the same folds.

Columns 1 to 5 show accuracy (%) in each round. Mean is the average of the five scores. SD means standard deviation. It shows how much the scores vary, in percentage points. The rows marked Half use fewer training flowers for the paper experiment.

| Model | 1 | 2 | 3 | 4 | 5 | Mean % | SD |
|---|---:|---:|---:|---:|---:|---:|---:|
| Baseline | 33.3 | 33.3 | 33.3 | 34.8 | 36.4 | 34.23 | 1.35 |
| Center | 87.5 | 95.8 | 95.8 | 95.7 | 95.5 | 94.05 | 3.67 |
| KNN3 | 95.8 | 100.0 | 95.8 | 95.7 | 95.5 | 96.55 | 1.93 |
| KNN5 | 95.8 | 100.0 | 95.8 | 95.7 | 95.5 | 96.55 | 1.93 |
| Weighted | 95.8 | 100.0 | 95.8 | 95.7 | 95.5 | 96.55 | 1.93 |
| Half · Baseline | 33.3 | 33.3 | 33.3 | 34.8 | 36.4 | 34.23 | 1.35 |
| Half · Center | 95.8 | 95.8 | 95.8 | 95.7 | 90.9 | 94.81 | 2.18 |
| Half · KNN3 | 95.8 | 100.0 | 91.7 | 91.3 | 95.5 | 94.85 | 3.56 |
| Half · KNN5 | 91.7 | 100.0 | 95.8 | 100.0 | 95.5 | 96.59 | 3.51 |
| Half · Weighted | 91.7 | 100.0 | 100.0 | 100.0 | 95.5 | 97.42 | 3.77 |

![Full training fold results](Scores.svg)

We chose the model using the first five rows of the table. KNN3, KNN5 and Weighted all averaged 96.55%. The code selected KNN3 because it was first among the tied models. Center averaged 94.05% and its scores varied more across folds.

## Final result and limitations

We trained KNN3 on all 117 training flowers. It correctly classified **28 of 30 test flowers (93.33%)**.

| True type | Flowers | Errors | Error rate |
|---|---:|---:|---:|
| Setosa | 10 | 0 | 0% |
| Versicolor | 10 | 0 | 0% |
| Virginica | 10 | 2 | 20% |

Both errors were virginica flowers that the model classified as versicolor. These types can have similar petal sizes. Each type has only 10 test flowers, so one mistake changes its error rate by 10 percentage points. A larger test could give a different result.

Kaggle leaderboard — N/A. This is a dataset project.

## Reproduction steps

1. Download [Iris Species](https://www.kaggle.com/datasets/uciml/iris) and put Iris.csv next to [Iris.ipynb](Iris.ipynb).
2. Open the notebook in Jupyter with Python 3.11.9. Keep [requirements.txt](requirements.txt) next to the notebook. Run `%pip install -r requirements.txt` in a new cell at the top.
3. Restart the kernel and run the project cells from top to bottom. Expect 147 flowers after removing repeats and 28 correct predictions on the test set.

## Sources and assistance

The final run used [Iris Species on Kaggle](https://www.kaggle.com/datasets/uciml/iris). Kaggle lists it as CC0. The first run used a [public copy](https://github.com/antrixsh/iris-data/blob/master/data/Iris.csv). The column names and all 150 rows matched in the same order.

Original dataset by [R. A. Fisher, Iris, UCI](https://doi.org/10.24432/C56C76). UCI lists [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). We removed repeated rows.

ChatGPT wrote and tested the code, checked the data, made the charts and drafted this report and demo.

## Defence materials

[Demo outline](DEFENCE.md) – six steps to show the data, compare models and explain the two mistakes.

## Related machine learning paper (A level)

S. A. Dudani (1976), [The Distance-Weighted k-Nearest-Neighbor Rule](https://doi.org/10.1109/TSMC.1976.5408784), IEEE Transactions on Systems, Man, and Cybernetics, 6(4), 325–327.

Dudani studied whether giving more weight to closer neighbors improves classification. In one rule, the closest neighbor gets a weight of 1 and the farthest gets 0. One risk is that a nearby flower with the wrong label can change the answer.

We used a different rule. Each neighbor’s weight is 1 divided by its distance. For example, a flower at distance 1 gets twice the weight of a flower at distance 2. We expected this to help when two types have similar sizes.

We compared KNN5 and Weighted. They used the same five neighbors and the same validation flowers. Only the votes changed. We also tried less training data because the fifth neighbor may then be farther away.

| Training data per round | KNN5 | Weighted |
|---|---:|---:|
| All available training rows | 96.55% | 96.55% |
| Half of each type, rounded down | 96.59% | 97.42% |

Both methods scored 96.55% with all available training rows. With less data, Weighted made one more correct prediction in the third round. This matches our expectation only when we used less data. One extra correct prediction is too little evidence to say that weighting usually helps.
