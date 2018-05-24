# python tips

> <http://book.pythontips.com/en/latest/index.html>

## 1. *args and **kargs
## 2. Debugging
## 3. Gnerators
## 4. Map, Filter and Reduce

- Map函数
> map函数将一个列表中的元素应用给定函数

用法: `map(function_to_apply, list_of_inputs)`

实例:

```python
>>> def times(x):
...     return x ** 2
... 
>>> map(times,[x for x in range(5)])
<map object at 0xb767a84c>
>>> list(map(times,[x for x in range(5)]))
[0, 1, 4, 9, 16]
# map中"function_to_apply"是对函数的引用,并非调用,不需要括号
```

- Filter
> filter函数创建一个由函数"function_to_apply"执行后返回True的元素构成的列表

用法: `filter(function_to_apply, list_of_inputs)`

实例:

```python
list(filter(lambda y: y < 0, [x for x in range(-5,5)]))
[-5, -4, -3, -2, -1]
```

- Reduce
> reduce函数先对集合中的第1,2个元素操作,然后将结果和第3个元素操作,也可以添加初始值

用法: `reduce(function, iterable[, initializer])`

实例:

```python
>>> from functools import reduce
>>> reduce(lambda x,y: x+y,[i for i in range(5)])
10
# 设定初始值
>>> reduce(lambda x,y: x*y,[i for i in range(1,4)],2)
12
```

## 5. set Data Structure
## 6. Ternary Operators
## 7. Decorators
## 8. Global & Return
## 9. Mutation
## 10. __slots__ Magic
## 11. Virtual Environmaent

"virtualenv"是python的包管理工具,创建一个独立的开发环境;
现在有pipenv融合了virtualenv和pip的功能.

- virtualenv

安装: `pip install virtualenv`

使用:
```bash
# 进入项目目录
$ virtualenv myvenv_name
# 可用参数
$ virtualenv myvenv_name --no-site-packages # 创建独立于系统的环境
$ virtualenv myvenv_name --python=python3  # 创建指定python版本的开发环境
$ source ./myvenv_name/bin/activate  # 激活虚拟环境
(e)$ pip install packages # 安装该项目所需python包
$ deactivate  # 退出虚拟环境
```

- pipenv

安装: `pip install pipenv`

使用:

```bash
# 进入项目目录
$ pipenv install
# 常用参数
$ pipenv --help  # 寻求帮助
$ pipenv install --three  # 安装python3, 也可以指定安装具体版本
# pipenv会在工作目录下生成"Pipfile"文件,如果需要修改pip安装源可以在这里修改
$ pipenv install package  # 安装包
$ pipenv graph  # 查看当前包
$ pipenv shell  # 进入虚拟环境
$ exit # 退出虚拟环境
$ pipenv --rm  # 删除当前虚拟环境
```


## 12. Collection
## 13. Enumerate
## 14. Object introspection
## 15. Comprehension
## 16. Exceptions
## 17. Lambdas

Lambdas是单行函数的一种,通常被称为匿名函数.在函数复用率不高的情况下使用.
其和普通函数是一样的只是没有函数名.

用法: `lambda argument: manipulate(argument)`

实例:
```python
>>> f = lambda x,y:x*y
>>> f(2,3)
6
# 列表排序
a = [(1, 2), (4, 1), (9, 10), (13, -3)]
a.sort(key=lambda x: x[1])
# sorted(a,key=lambda x: x[1]) 
# 可根据不同的关键字排序
print(a)
# Output: [(13, -3), (4, 1), (1, 2), (9, 10)]

# 列表的并行排序
data = zip(list,list2)
# data.sort() in python2
# sorted(data) in python3
list,list2 = map(lambda d: sorted(d),zip(*data))
# python3中zip函数返回一个可迭代对象,sort()方法不再适用
# 参考: https://stackoverflow.com/questions/43698531/sorting-a-zipped-object-in-python-3
```

## 18. One-Liners
## 19. For-Else
## 20. Python C extensions
## 21. open Function
## 22. Targeting Python 2+3
## 23. Coroutines
## 24. Function caching
## 25. Context mangers