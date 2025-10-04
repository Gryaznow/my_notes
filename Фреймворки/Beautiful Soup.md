Beautiful Soup — это библиотека Python, используемая для парсинга HTML и XML
```python
# Установка библиотек (выполните в терминале)
# pip install beautifulsoup4 requests

import requests
from bs4 import BeautifulSoup

# Шаг 1: Получение HTML-кода страницы
url = 'https://example.com'  # Замените на нужный URL
response = requests.get(url)

# Шаг 2: Создание объекта Beautiful Soup
soup = BeautifulSoup(response.text, 'html.parser')

# Шаг 3: Извлечение данных
# Например, извлечение всех заголовков h1
for h1 in soup.find_all('h1'):
    print(h1.text)

# Извлечение всех ссылок
for link in soup.find_all('a'):
    print(link.get('href'))

```
### Объяснение кода

- **Установка библиотек**: Убедитесь, что у вас установлены `beautifulsoup4` и `requests`.
- **Импортирование модулей**: Импортируем необходимые библиотеки.
- **Получение HTML-кода**: Используем `requests.get()` для получения содержимого страницы.
- **Создание объекта Beautiful Soup**: Создаем объект для парсинга HTML.
- **Извлечение данных**: Используем методы `find_all()` для поиска элементов, таких как заголовки и ссылки.