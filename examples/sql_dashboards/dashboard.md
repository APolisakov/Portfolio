# BI-дашборды и работа с SQL Server

Типовой подход к построению дашбордов и сводных отчётов на SQL Server из Python.

## Что реализовано в работе
- Сводки по мойкам и выпуску ТС.
- Состав смены, динамика КП СБО / СПВ / ПЗР по площадкам.
- Мониторинг жалоб.
- Автоматический расчёт агрегатов и контроль качества данных.

## Стек
`SQL Server`, `PyODBC`, `SQLAlchemy`, `pandas`

## Пример подключения и запроса (упрощённый)

```python
import urllib.parse
import pyodbc
import pandas as pd

params = urllib.parse.quote_plus(
    r"DRIVER={ODBC Driver 17 for SQL Server};"
    r"SERVER=SERVER_NAME;"   # сервер задаётся конфигурацией окружения
    r"DATABASE=DB_NAME;"     # база задаётся конфигурацией окружения
    r"Trusted_Connection=yes;"
)

query = """
    SELECT date, metric, value
    FROM dbo.metrics
    WHERE date >= dateadd(day, -7, getdate())
"""

engine = pyodbc.connect(params)
df = pd.read_sql(query, engine)
```

> Имена серверов и баз не публикуются — определяются конфигурацией окружения.