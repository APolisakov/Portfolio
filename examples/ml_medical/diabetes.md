# Прогнозирование сахарного диабета

**Задача:** предсказать наличие сахарного диабета у пациентов по демографическим и клиническим данным.

**Условия заказчика:**
- split 70/30, stratified
- метрика — F1 macro
- обработать пропуски до генерации признаков

## Этапы
1. Загрузка таблиц с признаками и их описанием.
2. Предобработка: удаление строк без значений, обработка большого числа пропусков.
3. EDA и анализ признаков.
4. Отбор признаков фильтрационным методом SelectKBest.
5. Построение и подбор гиперпараметров моделей, кросс-валидация.

## Результат
- F1 macro повышен с **0.73 до 0.75** за счёт отбора признаков.
- Лучшая модель — **CatBoostClassifier**.

## Стек
`scikit-learn`, `SelectKBest`, `CatBoost`, `pandas`, `numpy`

## Пример использования подходов

```python
import pandas as pd
from sklearn.feature_selection import SelectKBest
from sklearn.model_selection import train_test_split, cross_val_score
from catboost import CatBoostClassifier

# df - предобработанный датасет, X - признаки, y - целевая переменная
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.3, random_state=654321, stratify=y
)

selector = SelectKBest(k=30)
X_train_sel = selector.fit_transform(X_train, y_train)
X_test_sel = selector.transform(X_test)

model = CatBoostClassifier(verbose=False)
scores = cross_val_score(model, X_train_sel, y_train, cv=5, scoring='f1_macro')
print(f"F1 macro: {scores.mean():.2f}")
```

> Данные не публикуются — пример носит демонстрационный характер.