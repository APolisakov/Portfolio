# ML-пайплайны и scikit-learn

Самостоятельное углублённое изучение библиотеки scikit-learn: построение пайплайнов предобработки и моделей, подбор гиперпараметров, оценка качества.

## Освоенные навыки
- `Pipeline`, `ColumnTransformer`
- `GridSearchCV`, кросс-валидация
- Метрики классификации (F1, precision, recall, ROC-AUC)
- Работа с категориальными и числовыми признаками

## Пример пайплайна

```python
from sklearn.pipeline import Pipeline
from sklearn.compose import ColumnTransformer
from sklearn.preprocessing import StandardScaler, OneHotEncoder
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import GridSearchCV

num_cols = ["age", "balance"]
cat_cols = ["gender", "city"]

preprocessor = ColumnTransformer([
    ("num", StandardScaler(), num_cols),
    ("cat", OneHotEncoder(handle_unknown="ignore"), cat_cols),
])

pipe = Pipeline([
    ("prep", preprocessor),
    ("model", RandomForestClassifier(random_state=654321)),
])

grid = GridSearchCV(pipe, {"model__n_estimators": [100, 200]}, cv=5, scoring="f1_macro")
grid.fit(X, y)
print(f"Best F1 macro: {grid.best_score_:.2f}")
```

> Пример обобщённый, иллюстрирует подход к построению пайплайнов.