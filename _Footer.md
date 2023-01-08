### hi

```python
from collections import defaultdict

dic = defaultdict(int)

dic["key1"] = 50
dic["key2"] = 2000

# 출력
for k, v in dic.items():
    print(k, v)
```