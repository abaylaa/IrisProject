# Project report

## Submission details

- Project title — What type of iris is it?
- Target level — A
- [Kaggle Iris Species](https://www.kaggle.com/datasets/uciml/iris)
- [IrisProject](https://github.com/abaylaa/IrisProject)

## Prediction task and data

Can we name a flower from four sizes? A student can use this to learn about iris flowers. Each row is one flower. The target is Species. We use the length and width of the petal and sepal in cm. Id is just a row number. The rows are sorted by type, so Id could give away the answer.

## Data preparation and split

There are 150 rows, 50 per type and no missing values. Three rows repeat the same sizes and type. We keep one copy to avoid testing on a copy of a training flower. This may also remove real flowers with the same sizes.

We shuffle each type with seed 42. We save 10 per type for the final test. The other 117 flowers go into five groups. Each group takes one turn as validation data. The model learns only from the other four groups. No scaling or missing value step is used. All sizes are in cm, so features with a wider range can matter more.

![Flower measurements](Flowers.svg)

Setosa has short petals. The other two types overlap in length from 4.8 to 5.1 cm in the training set.

### Data check on 15 December 2026

All 150 IDs are different. We checked repeats without the ID. One setosa record appears three times and one virginica record appears twice. This leaves 48 setosa, 50 versicolor and 49 virginica. No two identical sets of sizes have different labels. No set of sizes appears in both training and test data.

We ran all code cells twice with fresh Python 3.12.16 sessions on the linked copy. Both runs matched the saved text outputs and gave the same charts as each other. Both chose KNN3 and got 28 of 30 right.

## Metric, baseline, and experiments

Accuracy is the percent of correct answers. Higher is better. The groups are about the same size and each mistake counts the same. The baseline guesses the most common type. Center picks the nearest average flower. KNN uses a vote from the closest examples. We change only the number of neighbors from 3 to 5. SD shows how much the scores vary in percentage points.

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

1. Download Iris.csv from Kaggle after checking the terms on its data card. The run used [this public CSV copy](https://github.com/antrixsh/iris-data/blob/master/data/Iris.csv) because direct Kaggle download failed. The two files have not been checked for an exact match. Use the linked copy to repeat this run. No dataset is included here. Check the source permission before sharing data.
2. Put Iris.csv next to [Iris.ipynb](Iris.ipynb). Open it in Jupyter with Python 3.11.9 and run all cells in order. Only standard Python modules are used. The last cell writes both SVG charts.
3. Check for 147 unique rows and 28 correct test answers. The seed is 42.

### Source and file check

The [College of DuPage Library](https://codlrc.org/socdata) lists the Kaggle version as CC0. We could not confirm the current Kaggle terms or download the original file directly. The [UCI source](https://archive.ics.uci.edu/dataset/53/iris) lists [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit goes to R. A. Fisher, Iris, UCI Machine Learning Repository, [DOI 10.24432/C56C76](https://doi.org/10.24432/C56C76). We removed repeated rows for analysis. If you share UCI data, credit the source, link the license and state your changes.

Run this optional check in a Python cell before training. It compares your file with the copy used here. It ignores line endings, a UTF-8 marker and final blank lines. A False result can mean a change in numbers, formatting or row order. Check the difference before comparing scores. Row order affects the split even with the same seed.

```python
import csv, hashlib
from pathlib import Path

text = Path("Iris.csv").read_text(encoding="utf-8-sig").rstrip("\n")
rows = list(csv.reader(text.splitlines()))
assert rows[0] == ["Id", "SepalLengthCm", "SepalWidthCm", "PetalLengthCm", "PetalWidthCm", "Species"]
records = rows[1:]
assert len(records) == 150 and len({r[0] for r in records if r}) == 150
assert all(len(r) == 6 and all(v.strip() for v in r) for r in records)
sizes = [tuple(map(float, r[1:5])) for r in records]
pairs = set(zip(sizes, [r[5] for r in records]))
assert len(set(sizes)) == len(pairs) == 147
digest = hashlib.sha256(text.encode()).hexdigest()
print("Same file after line cleanup:", digest == "36510cebd2b20d867956ced93753ec84ffdd6d0e389e274c211976261a4eef3d")
```

## Sources and assistance

Data links are above. ChatGPT wrote the Python code, ran the cells, made the charts and drafted the report and demo. ChatGPT also checked the data and repeated the runs. No other notebook was copied.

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
