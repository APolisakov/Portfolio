# Прогнозирование цены автомобиля

**Тип:** пет-проект (в работе).

**Задача:** собрать открытые данные с сайта продажи автомобилей, обработать данные и построить модель предсказания цены продажи автомобиля.

Полный цикл: **парсинг → EDA → машинное обучение**.

## Этапы
1. Парсинг объявлений с сайта.
2. Предобработка и очистка данных.
3. EDA и отбор признаков.
4. Построение модели регрессии цены.

## Стек
`scikit-learn`, `BeautifulSoup`, `Requests`, `pandas`, `numpy`, `seaborn`

## Пример

```python
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.ensemble import GradientBoostingRegressor

X_train, X_test, y_train, y_test = train_test_split(
    features, target, test_size=0.25, random_state=42
)
model = GradientBoostingRegressor(random_state=42)
model.fit(X_train, y_train)
print(f"R2: {model.score(X_test, y_test):.2f}")
```

> Данные с сайта не публикуются — пример демонстрационный.