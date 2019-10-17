# имеется кортеж элементов: 
```python
my_tuple = (1, 30, 'root', 'password')
```
# или список (хранить подобную информацию в списке не безопасно, но для примера...)
```python
my_list = [1, 30, 'root', 'password']
```

# в некотором контексте мы пытаемся обратиться с элементам по непонятным индексам:
```python
get_some_connection(name=my_tuple[2], password=my_tuple[3])
get_some_connection(name=my_list[2], password=my_list[3])
```
# предлагаю не использовать непонятные цифры, которые затрудняют чтение кода,
# вместо этого предлагаю использовать namedtuple:
```python
from collections import namedtuple
# обратите внимание, что экземпляр namedtuple - это класс, поэтому именуем его согласно PEP8
MyTuple = namedtuple('MyTuple', ['int', 'timeout', 'name', 'password'])
my_tuple = MyTuple(1, 30, 'root', 'password')
get_some_connection(name=my_tuple.name, password=my_tuple.password)
```
# hint помимо конструктора через перечисление элементов у namedtupel есть другие способы создания
# так же при необходимости можно заменить один элемент, а не создавать кортеж заного в памяти


# либо в случае со списком - именнованные срезы [slice doc](https://docs.python.org/3/library/functions.html?highlight=slice#slice)
NAME = 2
PASSWORD = 3
SUB_LIST_SLICE = slice(0,2)

get_some_connection(name=my_list[NAME], password=my_list[PASSWORD])
new_list = my_list[SUB_LIST_SLICE]

# пример с именованием слайсов и просто цифр константами - просто показывает, что списки тоже можно сделать
# удобочитаемыми
