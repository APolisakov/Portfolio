# Рекомендация типа операции — Тетрада Фалло

**Задача:** прогнозирование целесообразного типа операции при врождённом пороке сердца «Тетрада Фалло» (синий порок).

**Условия заказчика:**
- split 70/30, stratified
- метрика — F1 macro
- метрики на train и test

## Этапы
1. Загрузка таблиц с названиями признаков и данными.
2. EDA и обработка пропусков.
3. Работа с сильным дисбалансом классов.
4. Синтез данных разными способами для балансировки (лучший — ADASYN).
5. Взвешивание классов и построение моделей (RandomForest).

## Результат
- F1 macro: **0.73 → 0.75** (синтез ADASYN).
- Лучший результат — **RandomForestClassifier со взвешиванием классов: 0.78**.

## Стек
`scikit-learn`, `imbalanced-learn (ADASYN)`, `RandomForestClassifier`, `pandas`

## Пример балансировки классов

```python
from imblearn.over_sampling import ADASYN
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import cross_val_score

ada = ADASYN(random_state=654321)
X_res, y_res = ada.fit_resample(X_train, y_train)

model = RandomForestClassifier(class_weight='balanced', random_state=654321)
scores = cross_val_score(model, X_res, y_res, cv=5, scoring='f1_macro')
print(f"F1 macro: {scores.mean():.2f}")
```

> Данные не публикуются — пример носит демонстрационный характер.