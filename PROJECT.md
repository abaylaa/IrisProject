# Project report

## Submission details

- Project title — What type of iris is it?
- Target level — A
- [Kaggle Iris Species](https://www.kaggle.com/datasets/uciml/iris)
- [IrisProject](https://github.com/abaylaa/IrisProject)

## Prediction task and data

Can we tell three types of iris apart? A student can measure a flower and use the model to guess its type. Each row is one flower. We use the length and width of the petal and sepal in cm. The answer is called Species.

## Data preparation and split

There are 150 flowers, 50 of each type. No values are missing. We remove Id because it is a row number and the file is sorted by type. Three rows repeat other rows. We keep one copy so the same sizes cannot appear in both sets. This may remove real flowers with the same sizes.

We shuffle each type with seed 42. We save 10 of each type for the final test. That leaves 117 for training and 30 for testing. We keep the original units. A size with a wider range can affect distance more.

![Training flowers](Flowers.svg)

Setosa has short petals. The other two types overlap.

## Metric, baseline, and experiments

Accuracy is the percent of right answers. Higher is better. Each mistake counts the same and the three groups are close in size.

- Baseline always picks the most common type in training.
- Center finds the average sizes for each type and picks the closest one.
- KNN checks the closest flowers. We try 3 and 5 votes. Weighted gives closer flowers more say.

We split the training flowers into five groups. Each group gets one turn as a check. Each model learns from the other four groups only. We use the same groups for every model. SD shows how much scores change across groups, in percentage points.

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

All three KNN versions tied on full folds. We chose KNN3 by list order. It needs only three votes. Center varied more across folds. The half runs answer a separate research question.

## Final result and limitations

KNN3 used all 117 training rows. It got **28 of 30 right (93.33%)** on the test set.

| True type | Flowers | Errors | Error rate |
|---|---:|---:|---:|
| Setosa | 10 | 0 | 0% |
| Versicolor | 10 | 0 | 0% |
| Virginica | 10 | 2 | 20% |

Both missed virginica flowers got the label versicolor. Their similar sizes may explain this. One error changes a group rate by 10 points, so these rates are uncertain. Kaggle leaderboard — N/A. This is a dataset project.

## Reproduction steps

1. Download [Iris Species](https://www.kaggle.com/datasets/uciml/iris) and put Iris.csv next to [Iris.ipynb](Iris.ipynb).
2. Open the notebook in Jupyter with Python 3.11.9. In a new cell at the top, run `%pip install pandas==3.1.2 scikit-learn==1.9.1 matplotlib==3.11.2`.
3. Restart the kernel and run the project cells from top to bottom. Expect 147 flowers after removing repeats and 28 correct test answers.

## Sources and assistance

The [Kaggle data card API](https://api.kaggle.com/v1/datasets/view/uciml/iris) lists CC0 (public domain). On 16 December 2026 we checked the Kaggle download against the [copy used in the first run](https://github.com/antrixsh/iris-data/blob/master/data/Iris.csv). The header and all 150 data rows matched in order. We ignored empty lines. The new run used the Kaggle file.

Original source: [R. A. Fisher, Iris, UCI](https://doi.org/10.24432/C56C76). UCI lists [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). We removed repeated rows.

ChatGPT wrote and tested the code, checked the data, made the charts and drafted this report and demo.

## Defence materials

[Demo outline](#demo-outline)

### Demo outline

1. Show the flower chart. My question is simple. Can four sizes tell us the type of flower?
2. Show the split. I kept 30 flowers for a final check. The model did not see their answers.
3. Show the scores. Always guessing one type gave about 34%. Three neighbors gave about 97% in validation.
4. Show the paper experiment below. Did closer flowers help more?
5. Show the test cell. The model got 28 right. It mixed up two types. The test was small.

## Related machine learning paper (A level)

S. A. Dudani (1976), [The Distance-Weighted k-Nearest-Neighbor Rule](https://doi.org/10.1109/TSMC.1976.5408784), IEEE Transactions on Systems, Man, and Cybernetics, 6(4), 325–327.

Should a close neighbor have more say than a far one? Dudani studied votes based on distance. In one rule the nearest gets 1 and the farthest gets 0. A limit is that a very close example with a wrong label can have too much power. We adapt the idea using 1 divided by distance. A flower twice as close gets twice the vote. Duplicate removal prevents zero distances here.

We expect this to help near the border between types. Compare KNN5 and Weighted. Both use the same five neighbors, sizes, distance and validation rows. Only the vote changes.

- Full folds — 96.55% for both. No gain.
- Half the training flowers per type, rounded down — 96.59% vs 97.42%. The gain was 0.83 points, just one extra right answer in fold 3.

With fewer examples, the fifth neighbor may be far away. This is why we tested less data. The small gain fits the paper's idea in that case only. One split and one extra answer are weak evidence. We cannot say weighting always helps.
