
1. Использование индексов
	 Используйте индексы на часто используемых в фильтрах (`WHERE`), сортировках (`ORDER BY`), группировках (`GROUP BY`) и соединениях (`JOIN`) столбцах.
	 ``CREATE INDEX idx_users_name ON users (last_name, first_name);``
2. Выбор только необходимых данных
	Не используй `SELECT *`, выбирайте только нужные столбцы.
```sql
-- Плохо:
SELECT * FROM users;
-- Хорошо:
SELECT first_name, last_name FROM users;
```
3. Используйте инструменты анализа запросов:
	 **EXPLAIN** или **EXPLAIN ANALYZE** — покажут, как оптимизатор базы данных выполняет запрос.
    `EXPLAIN SELECT * FROM users WHERE age > 18;`
4. Уменьшить избыточность данных и сложность запросов.
- Старайтесь фильтровать данные на уровне SQL, а не в приложении.
```sql
	-- Плохо (фильтрация на уровне приложения):
SELECT * FROM users;

-- Хорошо (фильтрация в SQL):
SELECT * FROM users WHERE age > 18;
```
	Убедитесь, что ключи для соединений (`ON` или `USING`) индексированы
	 Используйте минимальное количество таблиц для соединений.
```sql
SELECT u.id, u.name, o.order_date
FROM users u
JOIN orders o ON u.id = o.user_id
WHERE o.status = 'completed';
```