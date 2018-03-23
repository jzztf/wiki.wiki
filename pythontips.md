# python tips

> <http://book.pythontips.com/en/latest/index.html>

## 1. *args and **kargs
## 2. Debugging
## 3. Gnerators
## 4. Map,Filter and Reduce
## 5. set Data Structure
## 6. Ternary Operators
## 7. Decorators
## 8. Global & Return
## 9. Mutation
## 10. __slots__ Magic
## 11. Vitual Environmaent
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