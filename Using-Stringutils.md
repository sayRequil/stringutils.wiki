## Import Stringutils
First you need to ```import``` Stringutils into your Python script.
```python
# Method 1
import stringutils

# Method 2
from stringutils import *
```
Method 2 is most recommended if you want to use every feature.

## Making your first Stringutils String
Now that you have imported Stringutils at the TOP of your script, you will need to create a new String object.
Lets start by defining one.
```python
# Method 1
str = String("Your string here.")

# Method 2
s = "My string!"
str = String(s)
```
Both work.