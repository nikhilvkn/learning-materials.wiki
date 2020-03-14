Here we discuss about basic fundamentals [version 1] in python programming

**Data Types**<br/>
There are 3 types of datatypes in python<br/>
Fundamental data types - init, float, str, bool, list, dict, set, tuple, complex<br/>
Custom types - classes<br/>
Specialised types - modules<br/>

To store a **float type** takes more memory than storing an **int type**. Reason being, computer stores everything in binary format in memory. To store a float number (11.29). There is no way to store the "." in memory, so computer stores it in two memory location with 11 in one and 29 in another.

**More Information** <br/>
round(3.9)`Output : 4`<br/>
bin(5)`Output : 0b101`<br/>
int('0b101', 2)`Output: 5`<br/>

There is a thing called constants (writing in capital letters) in variable definition. They are not meant to be changed in program execution `PIE = 3.14`. Variables should be in snake_case

Augmented assignment operator - `data += 2`<br/>
Long String : `print('''data''')`<br/>
Type Conversion : `print(type(init(str(100))))`<br/>
Escape Sequence : `print("It's sunny")`<br/>
Formatted Strings : <br/>
```
name = 'Nikhil'
age = '31'
print('I am {}'.format('Nikhil'))
print('I am {}'.format(name))
print(f'Iam {name}') [this is called F string (recommended way)]
print('hi {0}, you are {1} years old'.format(name, age))
print('hi {0}, you are {1} years old'.format(new_name'Mr Nikhil', age=100))
```
String slicing/indexing : `data[::-1]` reverses the string

Strings are immutable, we can change a string by assigning a new value to a whole string, not any index<br/>
`len()` will start from `index[1]` not from `index[0]` like string indexing.

**Data structures** <br/>
Every time we slice a list, we are creating a new copy of list<br/>
`basket.pop()` method by default removes an item from end of list. If given an index, removes from index. It removes from list and also, it returns what it is deleted. `basket.pop(4)`. `basket.remove(4)` removes the first occurrence of 4 in list. <br/>
`basket.clear()` everything from list, makes it empty<br/>

`sorted.basket()` creates a new copy of list other than modifying existing one like `basket.sort()`.
`basket.reverse()`. list slicing creates a new list `basket[::-1]`

Dictionary keys<br/>
- should be immutable. I can have numbers, boolean, but not list<br/>
- key should be unique<br/>
- `user.get('age')` returns `None`. `user.get('age', 55)` returns `55`<br/>
