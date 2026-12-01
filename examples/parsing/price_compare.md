# Сравнение цен на сайтах

**Тип:** пет-проект.

**Задача:** собрать открытые данные о ценах с двух сайтов, проанализировать среднюю цену, долю акционных товаров и средний процент скидок по ценовым категориям, группам и брендам. Результат выводится в дашборд Tableau.

## Этапы (упрощённо)
1. Сбор данных с сайтов (парсинг).
2. Объединение данных в общую таблицу.
3. Добавление признаков (бренд, флаг акции, скидка).
4. Аналитика и группировка по категориям и группам.
5. Выгрузка в Tableau для визуального анализа.

## Стек
`BeautifulSoup`, `Requests`, `pandas`, `numpy`, `Tableau`

## Пример сбора данных

```python
import requests
from bs4 import BeautifulSoup
import pandas as pd

def parse_page(url):
    resp = requests.get(url, timeout=10)
    soup = BeautifulSoup(resp.text, "html.parser")
    rows = []
    for item in soup.select(".product"):
        rows.append({
            "name": item.select_one(".name").text.strip(),
            "price": item.select_one(".price").text.strip(),
        })
    return rows

products = []
for page_url in ["URL_1", "URL_2"]:
    products.extend(parse_page(page_url))

df = pd.DataFrame(products)
```

> Реальные URL и данные не публикуются — пример демонстрационный.