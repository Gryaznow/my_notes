1. **Создание пользователя**
```python
@app.post('/users/', response_model=User)  
async def create_user(user: User):  
    if user.phone_number in user_db:  
        raise HTTPException(status_code=400, detail='Пользователь уже существует!')  
    user_db[user.phone_number] = user  
    return user
```
2. **Чтение пользователя (`GET /users/{phone_number}`)**:
```python
@app.get('/users/{phone_number}', response_model=User)
async def read_user(phone_number: str):
    user = user_db.get(phone_number)
    if not user:
        raise HTTPException(status_code=404, detail="Пользователь не найден")
    return user
```
3. **Обновление пользователя (`PUT /users/{phone_number}`)**:
```python
@app.put('/users/{phone_number}', response_model=User)
async def update_user(phone_number: str, updated_user: User):
    if phone_number not in user_db:
        raise HTTPException(status_code=404, detail="Пользователь не найден")
    user_db[phone_number] = updated_user
    return updated_user
```
**Удаление пользователя (`DELETE /users/{phone_number}`)**:
```python
@app.delete('/users/{phone_number}')
async def delete_user(phone_number: str):
    if phone_number not in user_db:
        raise HTTPException(status_code=404, detail="Пользователь не найден")
    del user_db[phone_number]
    return {'detail': 'Пользователь удален!'}
```