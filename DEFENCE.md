# Iris flower classification

Open [Iris.ipynb](Iris.ipynb) and the [project report](PROJECT.md) side by side.

## 1. What do we predict?

We predict the species of an iris from four measurements in centimeters. We use petal length, petal width, sepal length and sepal width. The dataset has three species — setosa, versicolor and virginica.

## 2. How did we split the data?

Show steps 1 and 2. We removed the ID and three duplicate rows. We saved 10 flowers of each type for the final test. That left 117 flowers to compare models.

## 3. What does the chart show?

Show the plot in step 3. Setosa has short petals. Some versicolor and virginica flowers have similar petal sizes. The plot shows two measurements. The model uses all four.

## 4. Which model did we choose?

Show steps 4 and 5. The baseline always picks the most common type in training. Its average accuracy was 34.23% across five rounds. Three KNN models tied at 96.55%. The code selected KNN3 because it was first among the tied models. Each of the three nearest neighbors gets one vote.

## 5. Does giving more weight to closer neighbors help?

Show step 6 and the [paper experiment](PROJECT.md#related-machine-learning-paper-a-level). [Dudani (1976)](https://doi.org/10.1109/TSMC.1976.5408784) studied how distance affects voting in KNN. In our version, a flower half as far away gets twice the weight.

We kept five neighbors and the same validation groups. With all training rows, both voting rules scored 96.55%. We then used half the training rows for each species, rounded down, because the fifth neighbor might be farther away. Equal votes scored 96.59% and weighted votes scored 97.42%. Weighted KNN made one more correct prediction in round three.

## 6. Where did the model make mistakes?

Show step 7. KNN3 correctly classified 28 of 30 test flowers (93.33%). Find the 2 in the virginica row and the versicolor column. These two flowers were virginica, but KNN3 predicted versicolor. With only 10 test flowers per type, one mistake changes that group's error rate by 10 percentage points.

To repeat the demo, follow the [setup steps](PROJECT.md#reproduction-steps) and run all cells in order.
