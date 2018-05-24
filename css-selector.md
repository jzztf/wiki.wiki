# 选择器

选择器优点：

- 比较容易地向所有类型的元素应用一组样式

## 基本规则

### 规则结构

- 基本规则`h1` `{color: red; background: yellow;}`
  - 选择器`h1`
  - 声明块`{color: red; background: yellow;}`
    - 声明`color: red;`
      - 属性`color`
      - 值`red`

每个规则都由两个基本部分组成：选择器（selector）和声明块（declaration block）。

选择器（selector）决定了将影响文档中的哪些部分；声明块由一个或多个声明（declaration）组成；声明（declaration）由属性（property）和值（value）组成；不同的声明之间使用分号隔开。

### 元素选择器

选择器由元素构成比如“p”，“h1“等

```css
p {color: red;}
```

### 声明和关键字

每个声明都包含一个属性和值（关键字）；一个属性的值也可以取多个关键字（关键字列表）

```css
/*前一个关键字表明字体大小，后一个关键字表明字体名称*/
p {font: medium Helvetica}
```

## 分组

多个元素应用同一个样式就要应用到分组

### 选择器分组

不同选择器使用逗号`,`隔开

```css
h2, p {color: grey;}
```

### 通配选择器

```css
/*所有元素都应用*/
* {color: red;}
```

### 声明分组

不同声明使用分号`;`隔开，通常使得最后一个声明以分号结尾

```css
p {color: red; font-size: 13px;}
```

### 结合选择器和声明分组

选择器分组和声明分组同时使用

```css
h2, h3 {color: red; font-weight: bold}
```

## 类选择器和ID选择器

类选择器和ID选择器都是独立于元素的选择器，使得应用样式更具体

### 类选择器

html文档添加class属性

```html
<div class="main"></div>
```

css格式

```css
/*通配类选择器*/
*.main {font-weight: bold;}
/*通用类选择器*/
.main {font-weight:bold;}
/*特定类选择器*/
div.main {font-weight: bold;}
```

### 多类选择器

- html文档

```html
<p class="urgent warning">help!</p>
<p class="urgent">help!</p>
<p class="warning">help!</p>
```

- css文档

```css
.urgent.warning {color: red; font-weight: bold;}
.urgent {color: yellow;}
.warning {color: blue;}
```

### ID选择器

ID选择器类似于类选择器，不同的是ID选择器只能针对个体元素，不能针对一组；而且使用`#`而不是`.`号

- html文档

```html
<p id="important">help!</p>
```

- css文档

```css
#important {color: red;}
```



### 类选择器还是ID选择器？

##属性选择器

对于类选择器和ID选择器，实际是选择属性值；而属性选择器可以根据元素的属性和属性值来选择元素，共有四种类型的属性选择器。

### 简单属性选择器

```css
/*所有具有class属性的一级标题都是银色*/
h1[class] {color: siliver;}
/*既具有href属性又具有title属性的链接字体为加粗*/
a[href][title] {font-weight: bold;}
```

### 根据具体属性选择

```css
/*class属性值为“warning”字体加粗*/
p[class="warning"] {font-weight: bold;}
```

### 根据部分属性值选择

```css
/*波浪线，根据属性值中出现一个用空格分隔的词来完成选择*/
p[class~="warning"] {font-weight: bold}
```

#### 子串匹配属性选择器

| 类型           | 描述              |
| ------------ | --------------- |
| `foo^="bar"` | 子串中以bar开头的所有元素  |
| `foo$="bar"` | 子串中以bar结尾的所有元素  |
| `foo*="bar"` | 子串中包含bar的所有元素   |
| `foo~="bar"` | 子串中有空格+bar的所有元素 |

### 特定属性选择器类型

```css
/*所有lang属性为“en”或“en-”元素开头的所有元素*/
*[lang|="en"] {color: white;}
```

## 使用文档结构

CSS的强大功能依靠HTML文档的结构来实现

### 理解父子关系

如果一个元素出现在文档层次结构中另一个元素的上一层，则称前者是后者的父元素；一个元素出现在另一个元素的下一层，则称前者是后者的子元素。

### 后代选择器

后代选择器（descendant selector）又称包含选择器

```css
/*无序列表中的li元素标签内的内容缩进15px*/
ul li {margin: 15px;}
```

值得注意的是，后代选择器可以透过无限层级选择子元素

### 选择子元素

选择特定的子元素

```css
/*作为h1元素的子元素的a元素的中的内容为红色*/
h1 > a {color: red}
```

### 选择相邻兄弟元素

```css
/*选择紧凑接在一起的两个元素*/
h1 + p {margin-top: 0;}
```


## 伪类和伪元素

伪类选择器和伪元素选择器对文档中不一定存在的结构指定样式

### 伪类选择器

伪类（pseudo-class）伪类选择器（pseudo-class selector）；所有伪类和伪元素关键字之前都要有一个冒号。

```css
a:link {color: red;}
```

#### 链接伪类

CSS定义了两个只用于超链接的伪类

| 伪类名        | 描述                  |
| ---------- | ------------------- |
| `:link`    | 指示超链接并指向一个未访问地址的所有锚 |
| `:visited` | 指示所有已访问地址超链接的所有锚    |

```css
/*未访问链接红色；访问过的链接黄色*/
a:link {color: red;}
a:visited {color: yellow;}
```

#### 动态伪类

3个动态伪类：

| 伪类名       | 描述            |
| --------- | ------------- |
| `:focus`  | 指示当前拥有输入焦点的元素 |
| `:hover`  | 指示鼠标停留在哪个元素上  |
| `:active` | 指示被用户激活的元素    |

```css
/*可以突出显示一个准备接受键盘输入的表单*/
input:focus {background: silver; font-weight: bold;}
/*强调的效果*/
body *:hover {background: yellow;}
```

一般这些伪类有一定的顺序: 

1. `a:link {color: navy;}`
2. `a:visited {color: gray;}`
3. `a:hover {color: red;}`
4. `a:active {color: yellow;}`

前两个为静态伪类，后两个为动态伪类

#### 动态样式

```css
/*已访问和未访问的链接字体为13px，鼠标停留的链接字体为20px*/
a:link, a:visted {font-size: 13px;}
a:hover {font-size: 20px;}
```

#### 选择第一个子元素

```css
/*第一个p元素的内容会加粗*/
p:first-child {font-weight: bold;}
/*第一个li元素的内容会变成大写*/
li:first-child {text-transform: uppercase;}
```

#### 根据语言选择

```css
/*将所有的法语元素变成斜体*/
*:lang(fr) {font-style: iatlic;}
```

#### 结合伪类

可以在同一个选择其中结合使用伪类，鼠标停留在未访问链接上时，可以让链接变成红色，而鼠标停留在已访问链接上时，链接变成紫红色

```css
a:link:hover {color: red;}
a:visited:hover {color:maroon;}
```

还可以为不同的语言设置特定的样式`a:link:hover:lang(en) {color: red;}`

### 伪元素选择器

CSS2.1设置了4个伪元素：设置首字母样式，设置第一行样式，设置之前和之后样式。

#### 设置首字母样式

```css
/*set the first letter purple*/
p:first-letter {color-purple;}
```

#### 设置第一行的样式

```css
/*set the first line purple*/
p:first-line {color-purple;}
```

- 在浏览器显示的第一行会变成紫色，如果在一个段落的某个地方添加换行符`<br />`，之前存在于第一行的内容就会变化。
- `:first-letter`和`:first-line`伪元素*只能应用于段落一类的块级元素*，不能用于超链接等的行内元素。而且其所允许的属性也有一定限制
- 所有伪元素都必须放在伪元素的选择器的最后面`p:first-line em`，就是违法的

- `:first-letter`和`:first-line`伪元素所允许的属性：

| `:first-letter` | `:first-line`   |
| --------------- | --------------- |
| 所有font属性        | 所有font属性        |
| color           | color           |
| 所有background属性  | 所有background属性  |
| 所有margin属性      | word-spaceing   |
| 所有padding属性     | letter-spacing  |
| 所有border属性      | text-decoration |
| text-decoration | vertical-align  |
| ...             | ...             |



#### 设置之前和之后元素的样式

```css
/*在二级标题前添加红色内容“笑脸”*/
h2:before {content: "^_^"; color: red;}
/*在body内容之后添加“The End.”*/
body:after {content:"  The End.";}
```
