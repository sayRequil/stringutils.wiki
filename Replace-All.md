```python
from stringutils import *

str = String("I like food.")
str.replaceAll("food","pizza")
print str.get()
```
Will output:
```
I like pizza.
```