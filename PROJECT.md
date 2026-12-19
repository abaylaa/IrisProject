# Project report

## Submission details

- Project title — What type of iris is it?
- Target level — A
- [Kaggle Iris Species](https://www.kaggle.com/datasets/uciml/iris)
- [IrisProject](https://github.com/abaylaa/IrisProject)

## Prediction task and data

A student can use this model to identify an iris. The three possible answers are setosa, versicolor and virginica. Each row describes one flower. The model uses four measurements in cm.

- Petal length and width
- Sepal length and width

A sepal is an outer part of the flower. The column we want to predict is `Species`.

## Data preparation and split

There are 150 flowers, 50 of each type. No values are missing. We remove `Id` because it is a row number and the file is sorted by type. We found three duplicate rows. We keep one copy so the same sizes cannot appear in both sets. This may remove real flowers with the same sizes.

We shuffle each type with seed 42. We save 10 of each type for the final test. That leaves 117 for training and 30 for testing. We keep the original units. A size with a wider range can affect distance more.

![Training flowers](Flowers.svg)

Setosa has short petals. Some versicolor and virginica flowers have similar petal sizes.

## Metric, baseline, and experiments

Accuracy tells us what percentage of flowers the model gets right. A higher score is better. We use it because the three types have similar counts and each mistake matters equally.

- Baseline always picks the most common type in training.
- Center finds the average sizes for each type and picks the closest one.
- KNN (k-nearest neighbors) looks at flowers with similar measurements. We change the number of neighbors from 3 to 5. Weighted uses 5 neighbors and gives closer ones a bigger vote.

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

The three KNN models tied at 96.55% on average. The code picks KNN3 because it comes first in the list. Center had a lower average (94.05%) and its scores varied more. We used only the first five rows to choose the final model.

## Final result and limitations

KNN3 used all 117 training rows. It got **28 of 30 right (93.33%)** on the test set.

| True type | Flowers | Errors | Error rate |
|---|---:|---:|---:|
| Setosa | 10 | 0 | 0% |
| Versicolor | 10 | 0 | 0% |
| Virginica | 10 | 2 | 20% |

The model called two virginica flowers versicolor. These types can have similar petal sizes. Each type has only 10 test flowers, so one mistake changes its error rate by 10 percentage points. A larger test could give a different result.

Kaggle leaderboard — N/A. This is a dataset project.

## Reproduction steps

1. Download [Iris Species](https://www.kaggle.com/datasets/uciml/iris) and put Iris.csv next to [Iris.ipynb](Iris.ipynb).
2. Open the notebook in Jupyter with Python 3.11.9. In a new cell at the top, run `%pip install pandas==3.1.2 scikit-learn==1.9.1 matplotlib==3.11.2`.
3. Restart the kernel and run the project cells from top to bottom. Expect 147 flowers after removing repeats and 28 correct test answers.

## Sources and assistance

The final run used [Iris Species on Kaggle](https://www.kaggle.com/datasets/uciml/iris). Kaggle lists it as CC0. The first run used a [public copy](https://github.com/antrixsh/iris-data/blob/master/data/Iris.csv). The column names and all 150 rows matched in the same order.

Original dataset by [R. A. Fisher, Iris, UCI](https://doi.org/10.24432/C56C76). UCI lists [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). We removed repeated rows.

ChatGPT wrote and tested the code, checked the data, made the charts and drafted this report and demo.

## Defence materials

[Demo outline](#demo-outline)

### Demo outline

1. Open [the notebook](Iris.ipynb) and show the four measurements.
2. Show the petal chart and explain why two types can be hard to tell apart.
3. Explain why 30 flowers were saved for the final test.
4. Compare the baseline (34.23%) and KNN3 (96.55%) in the five rounds.
5. Explain Dudani's idea and show what changed with less training data.
6. Show the two errors in the test table. Explain why 10 flowers per type is a small sample.

## Related machine learning paper (A level)

S. A. Dudani (1976), [The Distance-Weighted k-Nearest-Neighbor Rule](https://doi.org/10.1109/TSMC.1976.5408784), IEEE Transactions on Systems, Man, and Cybernetics, 6(4), 325–327.

Dudani asked if closer neighbors should have a bigger vote. In one rule, the closest neighbor gets a weight of 1 and the farthest gets 0. One risk is that a nearby flower with the wrong label can change the answer.

Our version uses 1 divided by distance. For example, a flower at distance 1 gets twice the vote of a flower at distance 2. We expected this to help when two types have similar sizes.

We compared KNN5 and Weighted. They used the same five neighbors and the same validation flowers. Only the votes changed. We also tried less training data because the fifth neighbor may then be farther away.

| Training data per round | KNN5 | Weighted |
|---|---:|---:|
| All available training rows | 96.55% | 96.55% |
| Half of each type, rounded down | 96.59% | 97.42% |

With all training rows, the scores were equal. With less data, Weighted got one more flower right in the third round. This small gain supports the idea only in the second test. We would need more tests to know how often it helps.
