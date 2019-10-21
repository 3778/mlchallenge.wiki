Evaluation must be done be calling `evaluate_regression` from `challenge._internal` on your prediction data.

```python3
from challenge._internal import evaluate_regression

...

data = pd.read_csv('data/data.csv')
test = pd.read_csv('data/test.csv')

model = train_my_model(data, ...)
y_pred = model(test)
metrics = evaluate_regression(y_pred)
```