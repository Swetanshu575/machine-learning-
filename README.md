# Flight Delay Cause Prediction

A guided notebook on preparing data and training models with pandas and scikit-learn. The goal is to predict why a flight arrived late.

It covers choosing useful columns, handling missing values, building the target, dealing with unbalanced classes, grid search and cross-validation.

## Results

The two evaluated models reach 38% and 35% accuracy on 423,034 test rows. That is weak, and it is a useful lesson: the schedule and route alone say little about the cause of a delay. Weather and earlier delays of the same aircraft would be the next features to add.

## Run it

```bash
git clone https://github.com/Swetanshu575/machine-learning-.git
cd machine-learning-
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook
```

The notebook needs `flights_sampled.csv`, which is not included.
