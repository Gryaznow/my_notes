**iter**(self) – получение итератора для перебора объекта;
**next**(self) – переход к следующему значению и его считывание.

```python
class InterFibonachi:
    def __init__(self, first_num, second_nam):
        self.first_num = first_num
        self.second_nam = second_nam
        self.next_num = 0

    def __next__(self):
				# Здесь мы обновляем значение и возвращаем результат
        self.next_num = self.first_num + self.second_nam
        self.first_num = self.second_nam
        self.second_nam = self.next_num
        return self.next_num

    def __iter__(self):
		"""Этот метод позволяет при передаче объекта функции iter возвращать 
			самого себя, тем самым в точности реализуя протокол итератора."""
        return self

a = InterFibonachi(1, 1)

for i in range(10):
    print(next(a))
```