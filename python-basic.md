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

- `input()`函数允许接受参数，向用户提示填写内容

```python
#!/user/bin/env python3
name = input("Enter your name: ")
print("Hello " + name)
---
$ python3 name.py 
Enter your name: john
Hello john!
```

- `+=`符号

```python
name = 'john'
name += '-conna'
print(name)
---
‘john-conna’
```

- 使用`int`函数来获得数值输入

```python
age = input('Enter your age: ')
age = int(age) # 将字符串数字修改为整数型
```

- 求模运算`%`，将两个数相处并返回余数，可以用此求奇偶数

```python
number = input('Enter a number: ')
number = int(number)

if number%2 == o:
    print('Number is even')
else:
    print('Number is odd')
```

## while循环简介

for循环针对一个集合中的每个元素，而while循环能一直循环下去，直到条件不满足

```python
current_number = 1
while current_number <= 5:
    print(current_number)
    current_number += 1
```

- 让用户选择何时退出

```python
promot = "Tell me something, and I whill repeat it to you"
promot += "\n Enter 'q' to quit!"

message = ""
while message != 'q': # 确定用户输入‘q’即可退出
    message = input(promot)
    print(message)
```

- 使用标志

```python
promot = "Tell me something, and I whill repeat it to you"
promot += "\n Enter 'q' to quit!"

active = True 
while active:
    message = input(prompt)
    
    if message == 'q':
        active = False
    else:
        print(message)
```

active 就是个标志，如果输入框没有活动，那么就会终止循环，输入为‘q’也会终止循环

- 使用break退出

`break`语句，是在触发了某个条件后终止了循环

- 使用continue退出

`continue`语句，是在条件没得到满足时中止循环，在条件满足后可以再次恢复循环

- 避免无限循环

`ctrl + c`可终止循环

### 使用while循环处理列表和字典

- 在列表之间移动元素

```python
colors = ['red', 'green', 'blue', 'black']
colors_used = []

while colors:
    colors_used = colors.pop()
    print(colors_used)
    
print(colors)
print(colors_used)
```

- 删除包含特定值的列表元素


```python
colors = ['red', 'green', 'blue', 'black']

while 'red' in colors:
    colors.remove('red')
    
print(colors)
```

- 使用用户输入来填充字典

```python
user_info = {}

active = True

while active:
    name = input("Enter your name: ")
    age = input("Enter your age")
    user_info[name] = age

    repeat = input("continue?(yes/not)")
    if repeat == 'not':
        active = False
        
    print(user_info)
```

# 函数

## 定义函数

```python
def greet(): # 定义函数
    ‘’‘注释，说明函数是用来做什么的’‘’
    print('Hello')

greet() # 调用函数
```

## 传递实参

```python
def greet(name): # 需要参数的函数 
    print('Hello' + name + '!')

greet('john') # 需要参数的函数在调用时，也需要提供参数
```

- 实参和形参

“name”是一个形参---函数完成工作需要的一项；‘John’是一个实参，是调用函数时传递给函数的参数

- 位置实参

调用函数时，调用使用的每个实参都对应函数定义的一个形参，这种关联基于位置上的一致，这样的实参就是位置实参

```python
def describe_flowser(type, color):
    print('This ' + type + ' is ' + color + '.')
    
describe_flowser('rose', 'red')
```

- 关键字实参

```python
def describe_flowser(type, color):
    print('This ' + type + ' is ' + color + '.')
    
describe_flowser(type = 'rose', color = 'red')
describe_flowser(color = 'white', type = 'dasiy')
```

- 默认值

```python
def describe_flowser(type, color = 'red'):
    print('This ' + type + ' is ' + color + '.')
    
describe_flowser(type = 'rose', color = 'red')
describe_flowser(type = 'rose')
```

在函数定义时给一个默认值，在调用函数时不提供对应实参就会使用默认参数

- 等效函数调用

使用赋值调用或者直接按照位置参数对应调用是等效的

## 返回值

函数并非总是直接显示输出，相反它可以处理一些数据，并返回一个或一组值，函数返回的值称为返回值

- 返回简单值

```python
def get_formated_name(first_name, last_name):
    full_name = first_name + ' ' + last_name
    return full_name.title()
    
musician = get_formated_name('jimi', 'hendrix')
print(muscian)
```

- 让实参可选

```python
def get_formated_name(first_name, middle_name = '', last_name):
    full_name = first_name + ' ' + middle_name + ' ' + last_name
    return full_name.title()
    
musician = get_formated_name('jimi', 'hendrix')
print(muscian)
```

提供一个空的形参，在提供实参时，可以可有可无

- 返回字典

```python
def build_person(first_name, last_name):
    person = {'first': firstname, 'last': last_name}
    return preson
    
musician = build_person('jimi', 'hendrix')
print(musician)
```

## 传递列表

```python
def greet_users(names):
    for name in names:
        msg = "Hello " + name.title() + "!"
        print(msg)
        
usernames = ['john', 'david', 'alex']
greet_users(usernames)
```

## 传递任意数量的实参

- 使用`*`号，让python创建了一个以'colors'命令的元组
- 使用`**`号，创建了一个以'colors'命名的字典
- 位置实参最先考虑，其次是其他的关键字实参等


```python
def set_colors(*colors):
    print(colors)
    
set_colors('red')
set_colors('red', 'blue', 'white')
```

## 将函数存储在模块中

函数的优点之一就是可以使代码块和主程序分离，通过给函数制定可描述性名称，可让主程序理解得多一些。更进一步，可以将函数存储在模块中，再将模块倒入程序中调用函数。

- **导入整个模块**`import module_name`，之后调用函数可以使用`module_name.function_name()`
- **导入特定函数**`from module_name import function_name`，因为是特定函数，**无需点号表示法**
- **使用`as`给特定函数重新命名**`from module_name import funtion_name as new_function_name`，因为重新命了名，所以使用函数可以直接使用重命名的函数
- **使用`as`给模块重新命名**
- **导入模块中所有函数** `from module_name import *`**慎用！！！**，因为导入所有函数，**无需点号表示法**，可以直接使用函数


## 函数编写指南

- 给函数指定描述性名称且只在其中使用**小写字母和下划线**
- 给模块命名时也应该 遵循以上原则
- 给形参指定默认值，或者对于函数调用关键字实参时，**等号两边不留空白**
- 如果形参数量太多以至于超过79个字符，可在写下小括号后换行，两次‘tab’键，区别于函数体的缩进
- 如果程序或模块包含多个函数，可使用**两行空行**将相邻函数分开
- 所有import语句都应放在文件开头；除非开头是用了注释来描述整个程序


# 类

类可以将函数和数据整齐的封装起来

## 创建和使用类

在python中首字母大写的名称指的是类，类可以理解成了类别，包含了一些共性信息

### 创建类

```python
Class Dog():
    """模拟小狗的简单类"""
    def __init__(self, name, age):
        """初始化属性name和"""
        self.name = name
        self.age = age
    
    
    def sit(self):
        """模拟坐"""
        print(self.name.title() + "is sitting!")
        
        
    def roll_over(self):
        """模拟打滚"""
        print(self.name.title() + "rolled over!")
```

**注意**:
- 类中的函数称为方法
- `__init__()`是一个特殊的方法，每次根据Dog类创建实例，都会自动运行
- 每个与类相关联的方法调用都会自动传递实参self，它是用来指向实例本身的引用
- 以self为前缀的变量可以供类中所有方法使用
- self.name获取存储在形参name中的值，并将其存储到变量name中去


### 创建实例

```python
Class Dog():
---snip---

my_dog = ('white', 5)

print(my_dog.name)
print(my_dog.age)
```

**注意**：
- `my_dog = ('white', 5)`就是创建的实例
- `my_dog.name`此时就调用`__init__()`方法，关于”self是对自身实例的引用“，这里可以理解一下，`my_dog`就是一个实例，`my_dog.name`其实就是`self.name`，自然对应的`my_dog.name == self.name == 实例中的变量‘white’`

### 访问属性

访问实例的属性，可以使用句点表示法

```python
Class Dog():
---snip---
my_dog = Dog('white', 5)

print(my_dog.name) # 打印my_dog的属性name
print(my_dog.age) # # 打印my_dog的属性age
```

### 调用方法

类中的函数叫做方法，调用方法，也是用句点分开

```python
Class Dog():
---snip---
my_dog = Dog('white', 5)

my_dog.sit() # 调用my_dog的‘sit()’方法
my_dog.roll_over() # 调用my_dog的‘roll_over()’方法
```

### 创建多个实例

```python
Class Dog():
---snip---
my_dog = Dog('white', 5)
your_dog = Dog('black', 3)

my_dog.sit()
my_dog.roll_over()
your_dog.sit()
your_dog.roll_over()
```

## 使用类和实例

### 给属性指定默认值

```python
class Dog():

    def __init__(self, name, age):
        self.name = name
        self.age = age
        self.color = 'white' # 给属性指定默认值
        
        
    def describe_dog(self):
        print(self.name.title() + " is " + str(self.age) + " years old, whith " + self.color + " color.")
        
my_dog = Dog('abi', 4)
my_dog.describe_dog()
```


### 修改属性的值

- 直接修改属性的值

```python
my_dog = Dog('abi', 4)
my_dog.age = 5 # 引入实例后，直接修改属性的值
my_dog.describe_dog()
```
- 通过方法修改属性的值，递增修改值

```python
---snip---
def update_age(self, age_add):
    self.age += age_add # 对属性递增
    
my_dog = Dog('abi', 4)
my_dog.update_age(1) # 类中添加修改属性的方法，使用方法修改属性
my_dog.describe_dog()
```

## 继承

## 导入类

## python标准库

# 文件和异常

## 从文件读取数据

## 写入文件

## 异常

## 存储数据

## 测试代码

## 测试代码

## 测试类
