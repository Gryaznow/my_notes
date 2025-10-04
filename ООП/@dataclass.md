`dataclass` это декоратор который призван автоматизировать написание классов. Оборачивая класс декоратором нам не нужно вручную прописывать методы `__init__` `__repr__` `__str__` `__eq__`
- При этом указывать аннотацию типа для каждого атрибута обязательно.
- Возможность использовать изменяемые объекты в качестве значений по умолчанию все же есть. Для этого необходимо воспользоваться функцией `field()` из модуля `dataclasses` передав ей в качестве параметра `default_factory` функцию, возвращаемое значение которой и является желаемым значением по умолчанию.
`friends: list = field(default_factory=list)`
```python
from dataclasses import dataclass

@dataclass
class Customer:
    name: str
    balance: int

jack = Customer('jack', 500)
print(jack)
print(jack.name, jack.balance)
```
Пример с реализацией изначальных значений
```python
from dataclasses import dataclass

@dataclass
class InventoryItem:
    name: str
    price: float = 9.99
    quantity: int = 1
```