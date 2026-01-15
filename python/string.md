# 字符串

---

## *拆分字符串*

### *把字符串按每 n 个字符一项拆分成一个列表*

- 如果我们有如下字符串:
  "1234567890"

- 要将字符串拆分成下面这样的列表:
  ["12","34","56","78","90"]

#### method 1:

```python
line = "1234567890"
n = 2
l = [line[i:i+n] for i in range(0, len(line), n)]
# ["12", "34", "56", "78", "90"]
```

#### method 2:

```python
import re
l = re.findall("..?","1234567890") # re.findall(".{1, 2}","1234567890")
# ["12", "34", "56", "78", "90"]
```

#### method 3:

```python
s = "1234567890"
l = list(map("".join, zip(*[iter(s)]*2)))
# ["12", "34", "56", "78", "90"]
```

#### method 4:

```python
def split_string(seq, n):
    """A generator to divide a sequence into chunks of n units."""
    while seq:
        yield seq[:n]
        seq = seq[n:]

l = list(split_string("1234567890", 2))
# ["12", "34", "56", "78", "90"]
```

#### method 5:

```python
split_string = lambda x, n: [x[i:i+n] for i in range(0, len(x), n)]

s = "1234567890"
l = split_string(s, 2)
# ["12", "34", "56", "78", "90"]
```

## 