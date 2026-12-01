# Анализ сервиса чтения книг по подписке (SQL)

**Учебный проект курса «Аналитик данных» (Яндекс Практикум).**

**Задача:** проанализировать базу данных сервиса для чтения книг по подписке и сформулировать ценностное предложение для нового продукта.

## Данные (таблицы)
- `books` — книги (id, автор, название, страницы, дата публикации, издатель)
- `authors` — авторы
- `publishers` — издательства
- `ratings` — оценки
- `reviews` — обзоры

## Этапы
1. Подключение к БД через SQLAlchemy.
2. SQL-запросы для выявления популярных книг и активности пользователей.
3. Оценка качества данных.
4. Формулирование ценностного предложения.

## Стек
`Python`, `SQL`, `SQLAlchemy`, `PostgreSQL`

## Пример запроса
```sql
SELECT b.title, COUNT(r.id) AS rating_count, AVG(r.rating) AS avg_rating
FROM books b
JOIN ratings r ON r.book_id = b.book_id
GROUP BY b.title
ORDER BY avg_rating DESC;
```

## Полный код
[открыт в репозитории Portfolio](https://github.com/APolisakov/Portfolio/tree/main/reading_service)