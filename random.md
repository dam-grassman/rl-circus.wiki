## Underscore in Naming 

### Single Pre-Underscore: _variable

Single Pre Underscore is used for internal use. Most of us don't use it because of that reason. Nothing special for variable naming but it affects the names of functions that are imported from the module.

```python 
class Test:
    def __init__(self):
        self._num = 7

def _private_func():
    return 7

obj = Test()
print(obj._num)
>> 7
```

```python
from test_file import *
_private_func()
>> NameError: name '_private_func' is not defined

import test_file
test_file._private_func()
>> 7
```

### Single Post-Underscore: variable_

Sometimes if you want to use Python Keywords as a variable, function or class names, you can use this convention for avoiding conflicts.

### Double Pre-Underscores: __variable

Double Pre Underscores tells the Python interpreter to rewrite the attribute name of subclasses to avoid naming conflicts.

```python
class Sample():
    def __init__(self):
        self.a = 1
        self._b = 2
        self.__c = 3
obj1 = Sample()
dir(obj1)

>>['_Sample__c',
 '__class__',
 ...
 '__weakref__',
 '_b',
 'a']
```

The above code returns all the attributes of the class object. Let's see our variables in the attributes list. self.a and self._b appear in the list without any changes. BUT self.__c appears as _Sample__c. This is the **name mangling**. It is to avoid the overriding of the variable in subclasses.

```python
class SecondClass(Sample):

    def __init__(self):
        super().__init__()
        self.a = "overridden"
        self._b = "overridden"
        self.__c = "overridden"
obj2 = SecondClass()
print(obj2.a, obj2._b)
print(obj2.__c)

>> overridden overridden
>> AttributeError: 'SecondClass' object has no attribute '__c'
```

Here, the name mangling works again. It changes the obj2.__c to _SecondClass__c. Now, print that element using modified Attribute.

```python
print(obj2._SecondClass__c, obj1._Sample__c)
>> overriden 3
```

Remark : Works exactly the same with method names. you can access the Double Pre Underscore variables using methods in the class. ie use __variable inside a function(self) in a class. 

### Double Pre and Post-Underscores: \_\_variable\_\_

In Python, you will find different names which start and end with the double underscore. They are called as magic methods or dunder methods.