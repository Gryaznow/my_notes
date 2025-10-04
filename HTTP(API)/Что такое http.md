**HTTP (HyperText Transfer Protocol)** — протокол прикладного уровня для передачи данных между клиентом и сервером.

- Работает поверх TCP
- По умолчанию использует ==порт **80**==
- Не шифрует данные
- Поддерживает методы: `GET`, `POST`, `PUT`, `DELETE` и др.
- Не сохраняет состояние (stateless)
- Используется для передачи HTML, JSON и других данных
## ⚙️ Как работает HTTP?
Клиент отправляет HTTP-запрос → Сервер обрабатывает → Возвращает HTTP-ответ.
Пример:
```plaintext
Клиент (браузер) → HTTP-запрос → Сервер (например, Flask) → HTTP-ответ
```
Передача данных — **в открытом виде**, без шифрования.
Пример HTTP-запроса:
```http
GET /index.html HTTP/1.1
Host: www.example.com
```
Ответ сервера:
```http
HTTP/1.1 200 OK
Content-Type: text/html
​
<html>
  <head>
    <title>Example Page</title>
  </head>
  <body>
    <h1>Welcome to Example.com!</h1>
  </body>
</html>
```
