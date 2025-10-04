> Circuit Breaker — это **интеграционный паттерн**, который используется между основным сервисом и внешним (например, сторонним API). Его можно представить как **прокладку между watch dog’ом (мониторингом) и кэшем**.
> 
> Пока внешний сервис работает стабильно, **Circuit Breaker пропускает запросы насквозь**, при этом **можем кешировать данные у себя**.
> 
> Если сервис начинает часто фейлиться (таймауты, 5xx), Circuit Breaker **переходит в Open-состояние** и **прерывает дальнейшие попытки обращаться к стороннему API**, чтобы не нагружать его и не тратить ресурсы.
> 
> В этот момент система может:
> - **Возвращать данные из кэша** (если есть)
> - **Выдавать заглушки**
> - **Отказывать быстро (fail fast)**
---
### 🔍 Краткая расшифровка:

- **Watchdog** = активный мониторинг или health‑check, который проверяет состояние внешнего сервиса (иногда встроен в Circuit Breaker).
- **Circuit Breaker** = логика принятия решения: «продолжать звать внешний сервис или временно прекратить».
---
## ⚙️ Как работает?

Circuit Breaker имеет **3 состояния**:
1. 🟢 **Closed** (замкнуто — всё хорошо):
    - Запросы идут как обычно
    - Если N запросов подряд упали — переходим в Open
2. 🔴 **Open** (разомкнуто):
    - Запросы сразу отклоняются (ошибка)
    - Работает таймер (время ожидания восстановления)
3. 🟡 **Half-Open** (пробное восстановление):
    - Пропускается 1 или несколько тестовых запросов
    - Если успешны → вернуться в Closed
    - Если снова ошибка → обратно в Open
![[Pasted image 20250714230913.png]]
### Пример:
```python
class CircuitBreaker:
    def __init__(self, failure_threshold, recovery_timeout):
        self.failure_threshold = failure_threshold
        self.recovery_timeout = recovery_timeout
        self.failure_count = 0
        self.state = 'CLOSED'
        self.last_failure_time = None
​
    def call(self, func, *args, **kwargs):
        if self.state == 'OPEN':
            if time.time() - self.last_failure_time > self.recovery_timeout:
                self.state = 'HALF-OPEN'
            else:
                raise Exception("Circuit is open")
​
        try:
            result = func(*args, **kwargs)
            self.failure_count = 0
            self.state = 'CLOSED'
            return result
        except Exception as e:
            self.failure_count += 1
            self.last_failure_time = time.time()
            if self.failure_count >= self.failure_threshold:
                self.state = 'OPEN'
            raise e
```

