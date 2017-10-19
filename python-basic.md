[[_TOC_]]

# 变量和简单数据类型

## 变量

变量：存储一个值——与变量相关联的信息

变量名命名规则：

- 变量名只能包含字母、数字和下划线。变量名可以是子母和下划线开头，但不能是数字开头。
- 变量名不能有空格，但可以用下划线分割单词
- 不要将Python关键字用作变量名，如if,as等。
- 变量名应简短而具有描述性。
- 慎用小写字母“l”和大写字母“O”，因为其与数字“1”和“0”太像。

## 字符串

字符串：一系列字符，用引号括起来，可以是单双引号

字符串的方法

- 大写

```python
greet = “hello world”
greet.upper()
'HELLO WORLD'
```

- 小写

```python
greet.lower()
'hello world'
```

- 大写开头

```python
greet.title()
'Hello World'
```

- 拼接字符串

```python
greet = greet + "!"
greet
'hello world!'
```

- 制表符换行符添加空白

```python
greet = "\t" + greet + "\n"
print(greet)
	hello world

```

- 删除空白

```python
print(greet.rstrip()) # 删除左空白
     hello world

print(greet.lstrip()) # 删除右空白
hello world
```

注意：

- 使用字符串时需注意单撇号，单双引号包含关系避免出错

## 数字

- 整数

python支持加`+`减`-`乘`*`除`%`基本整数运算还有运算次序`(2+3)*4`

- 浮点数

Python将带有小数点的数字称为`浮点数`

- 避免类型错误

在使用数字时，如果将其和字符串一起使用需要使用函数`str()`将其转乘字符串类型

```python
num = 3
message = "There are " + num + " eggs!"
# 此表述会报错，因为num变量是一个整数类型，而非字符串
message = " There are " + str(num) + " eggs!"
# 使用str()函数将其转成字符串类型
print(message)
There are 3 eggs!
```

注意：

- Python2中计算整数时，计算方式不是四舍五入，而是将小数部分直接删除，所以在Python2中计算整数，至少保证一个数位浮点数

```python
3/2
1
---
3/2.0
1.5
```

## 注释

注释`#`号开头，阐述代码要做什么，怎么做。编写注释要注意清晰简洁。

## Python之禅

**The Zen of Python**
*by Tim Peters*

- Beautiful is better than ugly. # 漂亮的总比丑的好
- Explicit is better than implicit.
- Simple is better than complex. # 简单的总比复杂的好
- Complex is better than complicated. # 可行的比更复杂的好
- Flat is better than nested.
- Sparse is better than dense.
- Readability counts. # 代码要易于阅读
- Special cases aren't special enough to break the rules.
- Although practicality beats purity.
- Errors should never pass silently.
- Unless explicitly silenced.
- In the face of ambiguity, refuse the temptation to guess.
- There should be one-- and preferably only one --obvious way to do it. # 通常最常见方法能解决大问题 
- Although that way may not be obvious at first unless you're Dutch.
- Now is better than never. #不要企图完美的代码，做总比不做好！
- Although never is often better than *right* now.
- If the implementation is hard to explain, it's a bad idea.
- If the implementation is easy to explain, it may be a good idea.
- Namespaces are one honking great idea -- let's do more of those!


# 列表简介

## 列表定义

- 定义
  python中使用`[]`方括号来表示列表，并用逗号`,`来分隔其中的元素

```python
colors = ['red', 'green', 'blue', 'black']
print(colors)
['red', 'green', 'blue', 'black']
```

- 列表索引

列表索引从`0`开始，列表名加方括号`[]`索引位置表示那个位置的值

```python
colors[0]
'red'
---
colors[1]
'green'
---
colors[-1]
'black'
```

## 修改、添加和删除元素

- 修改列表

```python
colors[0] = 'white' # 对列表元素赋值修改列表
colors[0]
'white'
```

- 添加列表元素

```python
colors.append('grey') # 对列表使用“append”方法，在列表末尾添加元素
colors[-1]
'grey'
---
colors.insert(0, 'yellow') # 对列表使用“insert”方法，在指定位置添加元素
colors[0]
'yellow'
```

- 删除列表元素

```python
del colors[0] # 对列表使用“del”语句，删除指定位置的元素
colors[0]
`white`
---
popped_colors = colors.pop() # 对列表使用“pop”方法，剔除列表中最后一个元素
colors[-1]
'blue'
popped_colors
['black']
---
popped_colors = colors.pop(2) # 对列表使用“pop”方法，剔除列表中第2个元素
popped_colors
‘blue’
---
colors.remove('blue') # 对列表使用方法“remove”，删除特定值的元素
colors[-1]
'green'
```

## 组织列表

- 使用`sort()`方法对列表进行永久排序；使用`sorted()`函数对列表进行临时排序

```python
colors = ['red', 'green', 'blue', 'black']
colors.sort()  # sort()方法对列表永久排序
print(colors)
['black', 'blue', 'green', 'red']
colors.sort(reverse=True) # sort()方法对列表永久排序，reverse=True参数对列表逆排序
print(colors)
['red', 'green', 'blue', 'black']
print(sorted(colors)) # sorted()函数对列表临时排序
['black', 'blue', 'green', 'red']
print(colors)
['red', 'green', 'blue', 'black']
```

- 使用`reverse()`方法永久性修改列表顺序，再次使用，可恢复之前状态

```python
colors.reverse() # 使用reverse()函数对列表永久性改变顺序
print(colors)
['black', 'blue', 'green', 'red']
```

- 使用函数`len()`确定列表长度

```python
len(colors)
4
```

**注意**： 使用列表时，避免索引错误

## 操作列表

### 遍历列表

使用`for`循环遍历列表

```python
 for color in colors:
     print(color)
black
blue
green
red
```

**注意**： 使用`for`循环时，避免缩进错误和遗忘冒号

### 创建数值列表

- 使用`range()`函数生成一系列数字

```python
for value in range(1,3):
    print(value)
1
2
```

- 使用`range()`函数和`list()`函数生成数字列表

```python
numbers = list(range(1,4))
print(numbers)
[1, 2, 3]
```

- 对数字列表执行简单的统计运算

```python
min(numbers) # 求最小值
1
max(numbers) # 求最大值
3
sum(numbers) # 求平均数
6
```

### 列表解析

更简单的方式生成列表---列表解析---将`for`循环和创建新元素的代码合并成一行，并自动附加新元素

基本语法`[expression for loop]`

```python
squares = [value**2 for value in list(range(1,11))]
print(squares)
[1, 4, 9, 16, 25, 36, 49, 64, 81, 100]
```

### 使用列表一部分

- 切片

```python
colors = ['black', 'blue', 'green', 'red']
colors[1:3] # 切片表示，位置1到位置3的元素，前包后不包
['blue', 'green']
colors[:3] # 切片从头开始
['black', 'blue', 'green']
colors[3:] # 切片到列表尾部
['red']
colors[-2:] # 列表后面两个元素
['green', 'red']
```

- 遍历切片

```python
for color in colors[1:]: # 将切片当做列表处理
    print(color)
blue
green
red
```

- 复制列表

```python
new_colors = colors[:] # 使用切片复制列表
new_colors
['black', 'blue', 'green', 'red']
colors
['black', 'blue', 'green', 'red']
```

### 元组

python将不可变的值称作**不可变的**，不可变的列表称作**元组**。

**元组**由圆括号来标识，元组的特点就是不可变的，它的顺序不可变，但是可以进行遍历

- 遍历元组

```python
user = ('john', 'male')
for info in user:
    print(info)
john
male
```

- 修改元组变量

```python
user = ('alex', 'male') # 元组的元素不可变，但可以对元组重新赋值
for info in user:
    print(info)
alex
male
```

### 设置代码格式

- PEP 8(python enhancement proposal---python改进提案)
- 缩进，采用四个空格
- 行长不超80个字符
- 空行隔离区块，但不能滥用

## if语句

### 条件测试

```python
color = 'red'
color == 'red': # 检测是否相等
True
```

**注意**:

- 比较时区分大小写
- `!=`表示不相等；`==`表示相等
- 比较数字`>,<,==,!=`都适用
- 检查多个条件时可以使用`and`和`or`
- 检查特定的值是否在列表中，可以使用`in`，比如`if 'red' in colors:`
- 检查特定的值不在列表中，可以使用`not in`
- **布尔表达式**其实是*条件测试*的别名，其结果要么为`True`要么为`False`

### if语句

语法：

```python
if conditional_test:
    do something
```

变体：

- if-else

```python
if conditional_test:
    do something
else
    do something
```
- if-elif-else

```python
if conditional_test:
    do something
elif conditional_test:
    do something
else
    do something
```

- if-elif-elif-else

```python
if conditional_test:
    do something
elif conditional_test:
    do something
elif conditional_test:
    do something
else
    do something
```

## 字典

字典由`{}`来标识，存储了一系列`键-值`对；可将Python中任何对象都放进字典中

### 使用字典

- 访问字典中的值

```python
users = {'john':'male', 'lily':'female'}
users['john'] # 访问字典中的值，引用键就能查看值
'male'
```

- 添加键-值对

```python
users['alex'] = 'male' # 添加键-值对
print(users)
{'alex': 'male', 'john': 'male', 'lily': 'female'}
```

- 创建空字典

```python
new = {}
new['bill'] = 'male'
print(new)
{'bill':'male'}
```

- 修改字典中的值

```python
new['bill'] = 'female'
print(new)
{'bill':'female'}
```

- 删除键-值对

```python
del new['bill']
print(new)
{}
```

### 遍历字典

- 遍历所有键-值对

字典中有`items()`方法，返回一组键-值对

```python
for key, value in users.items():
    print("Key: " + key)
    print( "Value: " + value)
Key: alex
Value: male
Key: john
Value: male
Key: lily
Value: female
```

- 遍历字典中所有键

字典中有`keys()`方法，返回所有的键

```python
for key in users.keys():
    print("Key: " + key)
Key: alex
Key: john
Key: lily
```

- 遍历字典中所有值

字典中有`values()`方法，返回所有的值

```python
for value in users.values(): # 也可以结合函数“sorted()”有顺序的遍历所有值
    print("Value: " + value)
Value: male
Value: male
Value: female
```

### 嵌套

- 列表中存储字典
- 字典中存储列表
- 字典中存储字典

## 用户输入和while循环

### input()使用


### while循环简介
### 使用while循环处理列表和字典

## 函数

### 定义函数
### 传递实参
### 返回值
### 传递列表
### 传递任意数量的实参
### 将函数存储在模块中
### 函数编写指南

## 类

### 创建和使用类
### 使用类和实例
### 继承
### 导入类
### python标准库

## 文件和异常

### 从文件读取数据
### 写入文件
### 异常
### 存储数据

## 测试代码

### 测试代码
### 测试类
```

```