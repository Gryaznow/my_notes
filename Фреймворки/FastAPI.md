FastAPI — это современный фреймворк для создания API, основанный на Python и использующий стандарт ASGI. Он поддерживает автоматическую документацию, асинхронность и множество других удобств. Вот основные сущности и команды, с которыми можно работать в FastAPI:
[[FastApi CRUD]]

1. **App (Приложение)**:
    - Это основная сущность FastAPI. Создаётся с помощью класса `FastAPI()`.
```python
    from fastapi import FastAPI
    app = FastAPI()
```
1. **Path Operations (Операции путей)**:
    - Основные методы HTTP, такие как `GET`, `POST`, `PUT`, `DELETE` и другие, реализуются через декораторы:

2. **Request and Response Models**:
    - Модели для валидации данных запроса и ответа обычно создаются с помощью Pydantic.
```python
    from pydantic import BaseModel  
    class Item(BaseModel):
        name: str 
        description: str = None     
        price: float     
        tax: float = None
```

3. **Query Parameters (Параметры запроса)**:
    - В FastAPI легко можно указать параметры для GET-запросов через аннотации типов.
    ```python
    @app.get("/items/")
    def read_item(skip: int = 0, limit: int = 10):
	    return {"skip": skip, "limit": limit}
    ```

4. **Body Request (Тело запроса)**:
    - Данные, передаваемые в теле запроса, могут быть получены через модели Pydantic.
```python
    @app.post("/items/") 
    def create_item(item: Item):
	    return {"name": item.name, "price": item.price}
```
    
5. **Dependencies (Зависимости)**:
    - FastAPI поддерживает внедрение зависимостей (dependency injection), что позволяет легко обрабатывать общие операции, такие как аутентификация, валидация и другие.
```python
from fastapi import Depends
def get_query(q: str = None):
	return q  
@app.get("/items/") 
def read_item(query: 
	str = Depends(get_query)):     
		return {"query": query}
```
    
6. **Middleware**:
    
    - Middleware позволяет обрабатывать запросы до того, как они попадут в обработчики. Это может быть полезно для логирования, обработки ошибок или аутентификации.

    ```python
from starlette.middleware.base import BaseHTTPMiddleware
class MyMiddleware(BaseHTTPMiddleware):
async def dispatch(self, request, call_next):
	response = await call_next(request)
	response.headers['X-Custom-Header'] = 'Value'
	return response  
app.add_middleware(MyMiddleware)
    ```
    
8. **Background Tasks**:
    - Позволяют выполнять задачи в фоновом режиме, не блокируя основной поток обработки запросов.
```python
from fastapi import BackgroundTasks

def write_log(message: str):
    with open("log.txt", mode="a") as log:
        log.write(message)

@app.post("/send-email/")
async def send_email(background_tasks: BackgroundTasks):
    background_tasks.add_task(write_log, "Email sent")
    return {"message": "Email sent in the background"}
```

1. **Exception Handling (Обработка исключений)**:
    - FastAPI предоставляет простую обработку исключений, таких как ошибки 404 и 422, с возможностью добавления кастомных ошибок.
  ```python
from fastapi import HTTPException
@app.get("/items/{item_id}") 
def read_item(item_id: int):
	if item_id == 0:
	     raise HTTPException(status_code=404, detail="Item not found")
	return {"item_id": item_id}
```

2. **Security (Безопасность)**:
    - FastAPI поддерживает механизмы аутентификации и авторизации, такие как OAuth2 и JWT.
```python
from fastapi import Security
from fastapi.security import OAuth2PasswordBearer
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")  
@app.get("/users/me")
async def read_users_me(token: str = Depends(oauth2_scheme)):
	return {"token": token}`
```

3. **Automatic Documentation**:
    - FastAPI автоматически генерирует документацию API с использованием Swagger UI и ReDoc.
    - Документация доступна по адресу `/docs` и `/redoc` соответственно.
    