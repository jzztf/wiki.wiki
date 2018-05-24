# 字体

## 字体系列（font-family）

css定义的5种通用字体

| 字体         | 描述     | 包含字体                                     |
| ---------- | ------ | ---------------------------------------- |
| Serif      | 成比例有装饰 | Times, Georigia, New Century Schoolbook  |
| Sans-serif | 成比例无装饰 | Helvetica, Geneva, Verdana, Arial, Univers |
| Monospace  | 打印体    | Courier, Courier New, Andale Mono        |
| Cursive    | 手写体    | Zapf Chancery, Author, Comic Sans        |
| Fantasy    | 无特征的一类 | Western, Woodblock, Klingon              |

基本上所有字体系列都可以归到以上5种字体中

### 使用通用字体系列

可以使用属性`font-family`在文档中采用上述任何字体，其应用于*所有元素*，*有继承性*，值可以是`[[<family-name>|<generic-family>],]* [<family-name>|<generic-family>]|inherit`

```css
/*此方法，用户代理会从该字体系列中选择一种，并将其应用到body元素，也会应用到其子元素，除非有特定的选择器将其覆盖*/
body {font-family: sans-serif;}
```

### 指定字体元素

```css
/*定义字体为Georgia，如果用户代理找不到该字体，就会寻找Serif字体，否则使用用户代理的默认字体*/
h1 {font-family: Georgia, Serif;}
```

### 使用引号

如果字体中有空格或者”#“，”%“，”$“等需要用引号将字体名括起来

```css
h2 {font-family: "New Century Schoolbook", "Karrank";}
```

## 字体加粗

| 字体加粗 | 描述                                       |
| ---- | ---------------------------------------- |
| 值    | `normal/bold/border/lighter/100/200---900/inherit` |
| 初始值  | normal                                   |
| 应用于  | 所有元素                                     |
| 继承性  | 有                                        |
| 计算值  | 数字值100等，或在某个数值加上相对数（border/lighter）      |

```css
/*最基础的使用*/
h1 {font-weight: bold;}
```

### 让字体更粗或更细

首先要确定从父元素继承的`font-weight`值

```css
p {font-weight: normal;}
p.ol {font-weight: bolder;}
p.ul {font-weight: lighter;}
```

## 字体大小

| 字体大小 | 描述                                       |
| ---- | ---------------------------------------- |
| 值    | `xx-small/x-small/small/medium/large/x-large/xx-large/smaller/larger/<length>/<percentage>` |
| 初始值  | medium                                   |
| 应用于  | 所有元素                                     |
| 继承性  | 有                                        |
| 百分数  | 根据父元素的字体大小来确定                            |
| 计算值  | 绝对长度                                     |

### 绝对大小值

7个绝对大小值

`xx-small/x-small/small/medium/large/x-large/xx-large/smaller/larger

### 相对大小

`larger/smaller`

### 百分数和大小

百分数与相对大小关键字很相似，都是根据从父元素继承过来的大小计算。

```css
body {font-size: 15px;}
h1 {font-size: 120%;}
```

### 字体大小和继承

CSS中`font-size`是可以继承的，不过继承的是计算值而不是百分数。如果有百分数则换算成计算值继承。还算少，差错不大，如果换算多，四舍五入取整，就会差很多。

`12px * 120% = 14.4px ≈ 14px`

### 使用长度单位

```css
p {font-size: 36pt;}
36pt=3pc=0.5in=1.27cm=12.7mm
```

## 风格和变形


### 有风格的字体

`font-style`

|字体风格|描述|
|-|-|
|值|`italic斜体/oblique倾斜/normal/inhert`|
|初始值|normal|
|应用于|所有元素|
|继承性|有|
|计算值|根据指定确定|

斜体和倾斜：

- italic斜体：斜体字体，单独的字体风格
- oblique倾斜：正常字体的倾斜版本

### 字体变形

|字体变形|描述|
|-|-|
|值|`small-caps/normal/inherit`|
|初始值|normal|
|应用于|所有元素|
|继承性|有|
|计算值|根据指定确定|

对于`font-variant`有两个非继承值：默认值normal和small-caps。normal是正常文本，small-caps是小型大写字母

## 拉伸和调整字体

`font-stretch`和`font-size-adjust`很多不支持

### font属性

`font-style/font-variant/font-weight/font-size/line-height/font-family/caption/icon/menu/message-box/samll-caption/status-bar/inhert`

关于顺序`font-style/font-variant/font-weight`放在前面，三个顺序可以任意；`font-size/font-family`放在后面。顺序不能变，而且声明中必须有这两个值否则无效

### 使用行高

`font-height`可以在font属性中作为`font-size`的一个补充，使用一个斜线将其分割：

```css
h2 {font: bold italic 200%/1.2 Verdana,Helvetica;}
```

### 适当使用简写

```css
h1, h2, h3 {font: italic small-caps 250% sans-serif;}
h2 {font: normal normal normal 200%/1.2 Verdana,Helvetica;}
```
在使用简写属性font时，所有被忽略的值都会被重置为其默认值

### 使用系统字体

系统字体值会调用操作系统的字体大小字体系列字体加粗字体风格和字体变形将其应用到一个元素

- caption 用于标题的控件，如按钮
- icon 用于对图标加标签
- menu 用于菜单，即下拉菜单和菜单列表
- message-box 用于对话框
- small-caption 用于对小控件加标签
- status-bar 用于窗口状态条

比如：

```css
/*采用系统的按钮*/
button {font: caption;}
```

### 字体匹配

...

### font-face规则

...


