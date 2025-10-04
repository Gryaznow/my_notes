Асинхронная библиотека для работы с HTTP-запросами, создания клиентов и серверов. Она построена на **asyncio** и позволяет обрабатывать тысячи запросов одновременно без блокировки кода.
**Полная поддержка WebSockets** 
**Aiohttp** Низкоуровневый HTTP-клиенты и серверы асинхронный, легковесный
«голый» HTTP, нужно вручную прописывать роуты, middleware, валидацию.
**FastAPI** Высокоуровневое API, простые ручки, фаст апи сделает все сам +   `Swagger` + `Pydantic` 

**1. Роуты (Routes) — маршруты**
	Роуты определяют, какой код выполнять при обращении к определённому URL.
- `web.get()` — GET-запрос.
- `web.post()` — POST-запрос.
- `web.put()`, `web.delete()` и др.
```python
from aiohttp import web

async def handle_get(request):
    return web.Response(text="GET запрос")

async def handle_post(request):
    data = await request.json()
    return web.json_response({"data": data})

app = web.Application()
app.add_routes([
    web.get("/", handle_get),
    web.post("/submit", handle_post),
])
```

**2. Middleware — промежуточный слой**
	Middleware обрабатывает запросы до или после основного обработчика.
	1. Запрос поступает в первый middleware.=
1. Последний middleware вызывает основной обработчик (`handler`).
    
2. Ответ проходит обратно через middleware.
**3. Сессии (ClientSession)**
	`ClientSession` управляет HTTP-соединениями при работе с внешними API.
 **4. Таски (Tasks) — фоновые задачи**
	Запускают код в фоне, даже если запрос завершён.
	- Таски **не привязаны** к жизненному циклу запроса.
	- Для отмены задач используйте `task.cancel()`.
### Работа с клиентом
**1. Как отправить GET/POST запрос с помощью aiohttp?**  
Пример отправки GET-запроса:
```python
import aiohttp
import asyncio

async def fetch_data():
    async with aiohttp.ClientSession() as session:
        async with session.get('https://example.com') as response:
            return await response.text()

asyncio.run(fetch_data())
```
POST-запрос аналогичен, но используется метод `session.post()`.
**3. Как обрабатывать HTTP-ответы?**  
Используйте:
- `response.status` — для получения кода состояния.
- `await response.text()` — для текста ответа.    
- `await response.json()` — для обработки JSON.
**4. Как задать тайм-аут для запроса?**
```python
import aiohttp
import asyncio

async def fetch_with_timeout():
    timeout = aiohttp.ClientTimeout(total=5)
    async with aiohttp.ClientSession(timeout=timeout) as session:
        async with session.get('https://example.com') as response:
            return await response.text()

asyncio.run(fetch_with_timeout())
```
### Работа с сервером
**5. Как создать базовый HTTP-сервер на aiohttp?**
```python
from aiohttp import web

async def handle(request):
    return web.Response(text="Hello, World!")

app = web.Application()
app.router.add_get('/', handle)

web.run_app(app)
```
**6. Как передавать данные в запросах?**  
Используйте `request.query` для параметров URL и `await request.json()` для данных тела.

**7. Как отправить JSON-ответ?**
```python
from aiohttp import web

async def handle(request):
    return web.json_response({'message': 'Hello, World!'})

app = web.Application()
app.router.add_get('/', handle)

web.run_app(app)
```
### Асинхронность и производительность
**8. Почему aiohttp эффективен?**  
aiohttp использует **asyncio** для обработки запросов. Это позволяет обрабатывать множество запросов одновременно, не блокируя event loop.

**9. Что произойдет, если забыть закрыть соединение?**  
Это может привести к утечке ресурсов. Используйте `async with aiohttp.ClientSession()` для автоматического управления соединениями.
### WebSocket

**10. Как работать с WebSocket в aiohttp?**
```python
from aiohttp import web

async def websocket_handler(request):
    ws = web.WebSocketResponse()
    await ws.prepare(request)
    async for msg in ws:
        if msg.type == web.WSMsgType.TEXT:
            await ws.send_str(msg.data + '/response')
    return ws

app = web.Application()
app.router.add_get('/ws', websocket_handler)
web.run_app(app)
```
### Ошибки и исключения

**11. Как обрабатывать ошибки?**  
Используйте `try/except`:
```python
try:
    async with session.get('https://example.com') as response:
        response.raise_for_status()
        data = await response.json()
except aiohttp.ClientError as e:
    print(f"HTTP Error: {e}")
```
### Middleware

**12. Как добавить middleware?**
```python
@web.middleware
async def logging_middleware(request, handler):
    print(f"Incoming request: {request.method} {request.path}")
    response = await handler(request)
    return response

app = web.Application(middlewares=[logging_middleware])
```
### Дополнительные вопросы
**13. Что такое event loop и как он связан с aiohttp?**  
Event loop — это механизм управления асинхронными задачами. aiohttp использует event loop для управления операциями ввода-вывода, что позволяет обрабатывать множество запросов одновременно.

**14. Как обрабатывать файлы с aiohttp?**  
Скачивание файла:
```python
async with session.get('https://example.com/file.zip') as response:
    with open('file.zip', 'wb') as f:
        while chunk := await response.content.read(1024):
            f.write(chunk)
```
**15. Какие недостатки есть у aiohttp?**
- Сложность для начинающих из-за асинхронности.
- Ручное управление ресурсами, что требует осторожности.
- Ограниченная функциональность в сравнении с более крупными фреймворками, такими как FastAPI.

