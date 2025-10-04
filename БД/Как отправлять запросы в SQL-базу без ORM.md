Отправка запросов в SQL-базу данных без использования ORM предполагает работу напрямую через драйверы для баз данных или стандартные библиотеки Python. Рассмотрим основные шаги и примеры.

---
### **Шаги для работы с SQL-базой данных без ORM**

1. **Установить необходимый драйвер для базы данных**  
    Например:
    - Для SQLite: стандартный модуль `sqlite3`.
    - Для PostgreSQL: библиотека `psycopg2` или `asyncpg`.
    - Для MySQL: `mysql-connector-python` или `PyMySQL`.
2. **Подключиться к базе данных**  
    Создаётся соединение с базой данных через драйвер.

3. **Создать курсор (cursor)**  
    Курсор позволяет отправлять SQL-запросы и получать результаты.
4. **Отправить SQL-запросы (SELECT, INSERT, UPDATE и т.д.)**
5. **Обработать результаты и закрыть соединение**

---
### **Пример: Работа с SQLite**

```python
import sqlite3

# Создание или подключение к базе данных
conn = sqlite3.connect('example.db')
cursor = conn.cursor()

# Создание таблицы
cursor.execute('''
CREATE TABLE IF NOT EXISTS users (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    age INTEGER
)
''')

# Вставка данных
cursor.execute('INSERT INTO users (name, age) VALUES (?, ?)', ('Alice', 25))
cursor.execute('INSERT INTO users (name, age) VALUES (?, ?)', ('Bob', 30))

# Сохранение изменений
conn.commit()

# Выборка данных
cursor.execute('SELECT * FROM users')
rows = cursor.fetchall()

# Вывод данных
for row in rows:
    print(row)

# Закрытие соединения
cursor.close()
conn.close()

```

---

### **Пример: Работа с PostgreSQL через `psycopg2`**
```python
import psycopg2

# Подключение к базе данных
conn = psycopg2.connect(
    dbname="testdb",
    user="username",
    password="password",
    host="localhost",
    port="5432"
)
cursor = conn.cursor()

# Создание таблицы
cursor.execute('''
CREATE TABLE IF NOT EXISTS employees (
    id SERIAL PRIMARY KEY,
    name VARCHAR(50),
    age INTEGER
)
''')

# Вставка данных
cursor.execute('INSERT INTO employees (name, age) VALUES (%s, %s)', ('Alice', 25))
cursor.execute('INSERT INTO employees (name, age) VALUES (%s, %s)', ('Bob', 30))

# Сохранение изменений
conn.commit()

# Выборка данных
cursor.execute('SELECT * FROM employees')
rows = cursor.fetchall()

# Вывод данных
for row in rows:
    print(row)

# Закрытие соединения
cursor.close()
conn.close()
```

---

### **Асинхронный запрос через `asyncpg`**
```python
import asyncio
import asyncpg

async def main():
    # Подключение к базе данных
    conn = await asyncpg.connect(
        user='username',
        password='password',
        database='testdb',
        host='127.0.0.1'
    )

    # Создание таблицы
    await conn.execute('''
        CREATE TABLE IF NOT EXISTS products (
            id SERIAL PRIMARY KEY,
            name VARCHAR(50),
            price NUMERIC
        )
    ''')

    # Вставка данных
    await conn.execute('INSERT INTO products (name, price) VALUES ($1, $2)', 'Laptop', 999.99)
    await conn.execute('INSERT INTO products (name, price) VALUES ($1, $2)', 'Phone', 599.99)

    # Выборка данных
    rows = await conn.fetch('SELECT * FROM products')

    # Вывод данных
    for row in rows:
        print(dict(row))

    # Закрытие соединения
    await conn.close()

asyncio.run(main())
```

---

### **Преимущества работы без ORM**

1. Полный контроль над SQL-запросами.
2. Лучшая производительность для сложных запросов.
3. Отсутствие необходимости изучать синтаксис ORM.
---

### **Недостатки**
1. Больше кода для работы с CRUD-операциями.
2. Сложнее поддерживать крупные проекты с множеством таблиц.
3. Требуется ручное управление связями между таблицами.

---

Работа без ORM подходит для простых или высоконагруженных систем, где важно оптимизировать SQL-запросы и минимизировать накладные расходы.