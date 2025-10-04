- **BFS** — это «осмотрись вокруг!»: как пожарный, который тушит огонь слоями.
Гарантированно находит кратчайший путь в **невзвешенном графе**.

- **"Осматриваемся слоями"**: Сначала все соседи стартовой вершины, затем их соседи и так далее.    
- **Использует очередь** (FIFO) вместо стека (как в DFS).

### 🔹 **Как работает BFS?**

1. **Шаг 1**: Помещаем стартовую вершину в очередь.
2. **Шаг 2**: Извлекаем вершину из очереди, добавляем её соседей **если они не посещены**.
3. **Шаг 3**: Повторяем, пока очередь не опустеет.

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
# Пример графа
def bfs(root: TreeNode):  
    q = deque()  
    q +=[root]  
    while q:  
        for _ in range(len(q)):  
            node = q.popleft()  
            if node is not None:  
                print(node.val, end=" ")  
                q += [node.left]  
                q += [node.right]
# Вывод: [A, B, C, D, E, F, G]
```
### 🔹 **Сложность алгоритма (Big O)**

|Параметр|Временная сложность|Пространственная сложность|
|---|---|---|
|**Граф**|`O(V + E)`|`O(V)`|
|**Дерево**|`O(V)`|`O(V)`|

- **V** — число вершин, **E** — число рёбер.
- **Почему `O(V + E)`?** Каждая вершина и ребро обрабатываются ровно один раз.

