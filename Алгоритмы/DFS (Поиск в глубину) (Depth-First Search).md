Алгоритм обхода или поиска в **графах** и **деревьях**, который исследуют ветви как можно глубже перед возвратом (backtracking).
- Использует **стек** (явно или через рекурсию).
### 🔹 **Как работает DFS?**
1. **Начало**: Выбираем стартовую вершину, помечаем её как посещённую.
2. **Рекурсивный обход**:
    - Для каждой **непосещённой** смежной вершины:
        - Переходим в неё.
        - Повторяем процесс.
3. **Возврат (backtracking)**: Когда все смежные вершины посещены, возвращаемся назад.

```python
from collections import deque  
from typing import Optional  
  
class TreeNode:  
    def __init__(self, val=0, left=None, right=None):  
        self.val = val  
        self.left = left  
        self.right = right  
  
root = TreeNode(val="A")  
root.left = TreeNode(val="B")  
root.right = TreeNode(val="C")  
root.left.left = TreeNode(val="D")  
root.left.right = TreeNode(val="E")  
root.right.left = TreeNode(val="F")  
root.right.right = TreeNode(val="G")
#Пример графа
def dfs(root: TreeNode):  
    if root is None:  
        return  
    print(root.val, end=" ")  
    dfs(root.left)  
    dfs(root.right)
# Вывод: [A, B, D, E, C, F, G]
```