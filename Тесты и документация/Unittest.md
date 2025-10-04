Тестирует самые маленькие части кода
`unittest` — это встроенный модуль Python для тестирования кода.
(Точка `.` означает успешный тест, `F` — проваленный, `E` — ошибку.)
## **1. Основные компоненты unittest**
- **`TestCase`** – базовый класс для создания тестов.
- **`setUp()` / `tearDown()`** – методы для подготовки и очистки перед/после каждого теста.    
- **`setUpClass()` / `tearDownClass()`** – методы для инициализации перед всеми тестами класса.
- **`assert`-методы** – проверки условий (`assertEqual`, `assertTrue`, `assertRaises` и др.).
- **`TestSuite`** – набор тестов.    
- **`TestLoader`** – загрузчик тестов.
- **`TextTestRunner`** – запускает тесты и выводит результаты.

## **2.Основные assert-методы**

| Метод                              | Проверяет                                 |
| ---------------------------------- | ----------------------------------------- |
| `assertEqual(a, b)`                | `a == b`                                  |
| `assertNotEqual(a, b)`             | `a != b`                                  |
| `assertTrue(x)`                    | `bool(x) is True`                         |
| `assertFalse(x)`                   | `bool(x) is False`                        |
| `assertIs(a, b)`                   | `a is b`                                  |
| `assertIsNot(a, b)`                | `a is not b`                              |
| `assertIsNone(x)`                  | `x is None`                               |
| `assertIn(a, b)`                   | `a in b`                                  |
| `assertRaises(Error, func, *args)` | `func(*args)` вызывает исключение `Error` |
## **3.Фикстуры: setUp и tearDown**
**Фикстуры** Данные, которые нужны во время запуска тестов
`def setUp(self)` Выполняется **перед** КАЖДЫМ тестом
`def tearDown(self)` Выполняется **после** КАЖДОГО теста
Используются для подготовки данных перед тестами и очистки после.
## **4. Пропуск тестов**
    @unittest.skip("Пропускаем этот тест")
    def test_old_feature(self):
        self.assertTrue(False)

    @unittest.skipIf(1 > 0, "Пропуск, если условие True")
    def test_conditional_skip(self):
        self.fail("Этот тест не выполнится")
## **5. Запуск всех тестов в проекте**
Если у вас несколько тестовых файлов, можно запустить их все:
`python -m unittest discover`
(Ищет все файлы вида `test_*.py` и запускает тесты.)
## **6. Параметризованные тесты (с unittest.mock)**
Для тестирования с разными входными данными можно использовать `unittest.mock` или `parameterized` (сторонняя библиотека):
```python
from unittest.mock import patch

class TestAPI(unittest.TestCase):
    @patch("requests.get")  # Мокаем requests.get
    def test_fetch_data(self, mock_get):
        mock_get.return_value.status_code = 200
        response = fetch_data("https://api.example.com")
        self.assertEqual(response.status_code, 200)
```
	