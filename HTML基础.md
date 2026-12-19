# 1 HTML

## 1.1 概述

HTML5 (H5)，是描述网页的一种语言，称超文本标记语言，文件后缀为 .html

HTML 是一种标记语言，标记语言是一套标记标签。标签是由尖括号包围的关键字，如：<html>

标签形式：

* 双标签：<html></html>
* 单标签：<img>



## 1.2 基本骨架

在 vscode 新建 .html 文件后，输入`!+回车`，自动生成基础模板：

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    
</body>
</html>
```

> **DOCTYPE申明**
>
> document type (文档类型)，<!DOCTYPE html>位于文档最前面，标明HTML文档，避免浏览器怪异模式
>

* **html 标签**：限定了文档的开始与结束

* **head 标签**：

  定义文档的头部，描述文档的各种属性和信息，如：文档的标题、在 Web 中的位置以及和其他文档的关系等。绝大多数文档头部包含的信息不会真正作为内容显示全。(给开发者看)

  * **title 标签**：定义文档标题，显示在浏览器窗口的标题栏or状态栏。有利于SEO优化 (搜索引擎优化，通过对网站内容调整，满足搜索引擎的排名需求)
  * **meta 标签**：描述文档属性、关键词等。<font color=red>**单标签！**</font>

* **body 标签**：

  定义文档的主题，包含文档的所有内容，如：文本、超链接、图像、表格等。直接在页面中完整显示，被用户直观看到。




## 1.3 VSCode

**常用快捷键**

* 代码格式化：`Shift+Alt+F`
* 代码行向上/向下移动一行：`Alt+↑`、`Alt+↓`
* 向上/向下复制一行代码：`Shift+Alt+↑`、`Shift+Alt+↓`

* 替换：`Ctrl+H`

* 默认浏览器打开 html 文件：`Alt+B`



**代码生成快捷键**

* h1~h6 标题：`h$*6`+回车
* n条项目的无序列表：`ul>li*3`+回车（数字根据需要的 li 数量修改）
* n行m列的表格：`table>tr*4>td*3{单元格}`+回车（每个单元格都显示相同文本‘单元格’）
* k个标签：`div*3`+回车（其它标签同理）



**常用插件**：open in browser，



# 2 `<body>`

## 2.1 标题

Heading，由大到小通过`<h1> - <h6>`标签定义：

```html
<h1 align="left">一级标题</h1>
<h2 align="center">二级标题</h2>
<h3 align="right">三级标题</h3>
<h4>四级标题</h4>
<h5>五级标题</h5>
<h6>六级标题</h6>
```

**属性**：`align="left | center | right"` 默认居左



## 2.2 段落

通过`<p>`标签标记

```html
<p>这里是段落</p>
```

**换行**：在段落中添加单标签`<br>`或`<br />`

```html
<p>段落1（换行）</p>
<p>段落2（不产生新段落的换行）<br>可以通过添加br单标签</p>
<p>段落3（不产生新段落的换行）<br />或通过添加br /单标签</p>
```



## 2.3 水平线

`<hr/>`标签在页面中创建水平线，<font color=red>**单标签**</font>

```html
<hr color="" width="" size="" align=""/>
<hr color="green" width="300px" size="6" align="left"/>
```

* color：设置水平线颜色
* width：宽度，单位像素，如 300px
* size：高度，单位像素，如 8px
* align：对齐方式（默认居中），还可取 left | right



## 2.4 图片

`<img>`标签定义页面中的图像，<font color=red>**单标签**</font>

```html
<img src="" alt="" title="" width="" height="">

<img src="src/bird.jpg" alt="🐦" title="bird" width="100px" height="100px">
<img src="https://iconfont.alicdn.com/p/illus_3d/file/3Qcs2s9lPGRr/2f68ba68-814f-434b-85f7-3ae3f37c453f.png" alt="🌲" title="tree" width="200px" height="200px">
```

* src：路径（本地路径 / 网络路径）
* alt：图像的替代文本（当图像无法显示时，用此文本代替）
* title：鼠标悬停在图片上时显示文本
* width：宽度，如 300px
* height：高度，如 300px



## 2.5 超链接

`<a>`标签设置超文本连接，对象可以是文本、图像，通过点击这些内容跳转到新的文档或当前文档的某部分

```html
<a href="url">链接对象</a>

<a href="https://www.iconfont.cn/">超链接文本</a>
<a href="https://www.iconfont.cn/search/index?searchType=icon&q=%E5%8A%A8%E7%89%A9&page=1&tag=complex">
    <img src="src/tiger.svg" alt="虎" title="tiger" width="100px" height="100px">
</a>
```

* href：跳转链接的地址



## 2.6 文本

| 标签       | 描述         |
| :--------- | ------------ |
| `<em>`     | 着重文字     |
| `<b>`      | 粗体字       |
| `<i>`      | 斜体字       |
| `<strong>` | 加重语气     |
| `<del>`    | 删除字       |
| `<span>`   | 没有特定含义 |

```html
<p>
    <em>着重文字</em>
    <b>粗体字</b>
    <i>斜体字</i>
    <strong>加重语气</strong>
    <del>删除字</del>
    <span>无特定含义</span>
</p>
```

> 段落是一段文本，以上文本均可以嵌套在段落中



## 2.7 列表

### 有序列表

用数字标记的一系列项目，有序列表始于`<ol>`标签，每个项目始于`<li>`标签

```html
<ol type="a">
    <li>苹果</li>
    <li>橘子</li>
    <li>香蕉</li>
</ol>
```

* type：标号类型
  * 1：数字标号（1,2,3...），默认值
  * a：小写字母标号（a,b,c...）
  * A：大写字母标号（A,B,C...）
  * i：小写罗马数字标号（i,ii,iii...）
  * I：大写罗马数字标号（I,II,III...）



**有序列表嵌套**

```html
<ol>
    <li> 水果
        <ol type="i">
            <li>苹果</li>
            <li>橘子</li>
            <li>香蕉</li>
        </ol>
    </li>

    <li> 蔬菜
        <ol type="i">
            <li>白菜</li>
            <li>花菜</li>
        </ol>
    </li>
</ol>
```



### 无序列表

用粗体圆点标记的一系列项目，无序列表始于`<ul>`标签，每个项目始于`<li>`标签

```html
 <ul type="circle">
    <li>成都</li>
    <li>重庆</li>
    <li>长沙</li>
</ul>
```

* type：标号类型
  * disc：实心圆，默认值
  * circle：空心圆
  * square：方块
  * none：不显示

> 无序列表也可以嵌套，或有序和无序相互嵌套



**应用场景**：导航栏

<img src="./src/xiaomi.png" alt="无序列表" width="100%">



## 2.8 表格

表格 `<table>`，行 `<tr>`，列 `<td>`

2 行 3 列的表格：

```html
<table border="1" width="300" height="100">
    <tr>
        <td>单元格</td>
        <td>单元格</td>
        <td>单元格</td>
    </tr>
    <tr>
        <td>单元格</td>
        <td>单元格</td>
        <td>单元格</td>
    </tr>
</table>
```

* border：表格的边框
* width：表格的宽度，="300" 和 ="300px"效果同
* height：表格的高度



**单元格合并**

水平合并 `colspan`：保留左边，删除右边

垂直合并 `rowspan`：保留上边，删除下边

```html
<table border="1" width="500" height="100">
    <tr>
        <td colspan="2">单元格1、2</td>
        <td>单元格3</td>
        <td>单元格4</td>
    </tr>
    <tr>
        <td rowspan="3">单元格5、9、13</td>
        <td rowspan="2">单元格6、10</td>
        <td>单元格7</td>
        <td>单元格8</td>
    </tr>
    <tr>
        <td colspan="2" rowspan="2">单元格11、12、16、17</td>
    </tr>
    <tr>
        <td>单元格14</td>
    </tr>
</table>
```

<img src="./src/table.png" alt="合并单元格" width="60%">



## 2.9 From表单

在网页中用于给用户填写信息，从而采取用户信息，使网页具有交互功能。如：登录注册、搜索框。

表单由**容器**和**控件**组成， 表单即容器，可以容纳各种控件，如：输入框、按钮。

<img src="./src/form.png" alt="表单" width="100%">

**表单属性**

```html
<form action="url" method="get" name="login"></form>
```

* action：服务器地址
* method：数据提交方式
  * get：提交的数据 url 可以看到，用于提交少量数据
  * post：提交的数据 url 看不到，用于提交大量数据
* name：表单名称



**表单元素**

1. 表单标签：`<form></form>`
2. 表单域：`<input type="">`，用于接收用户输入
3. 表单按钮：`<input type="submit">`，用于提交 / 重置表单

```html
<form>
    <input type="">
    <input type="submit">
</form>
```



### 表单域

* 文本域：用于在表单中键入文本内容

  ```html
  <form>
      用户名: <input type="text" name="user"><br>
  </form>
  ```

* 密码框：用于隐式输入密码，字符以 * 或 • 代替

  ```html
  <form>
      密码: <input type="password" name="pwd">
  </form>
  ```



### 提交按钮

用户点击提交按钮时，表单内容会被传送到另一文件。表单的动作属性定义了目的文件的文件名，由动作属性定义的这个文件通常会对接收到的输入数据进行相关处理。

```html
<form action="https://www.bilibili.com/" name="input" method="get" >
    用户名: <input type="text" name="user">
    密码: <input type="password" name="pwd">
    <input type="submit" value="登录">
</form>
```



## 2.10 `<div>`

容器元素，增加代码编写的清晰度，比如：分别用 `<div>` 标记头部、导航栏、banner、侧边栏、底部等。

旧写法：不同人可能取不同 id，导致识别混乱

```html
<div id="header"></div>
<div id="nav"></div>
<div id="article">
    <div id="section"></div>
</div>
<div id="slider"></div>
<div id="footer"></div>
```



H5 新标签，标准化命名，更有利于SEO，本质上仍是 div

* `<header></header> `：头部
* `<nav></nav>`：导航
* `<article></article>`：代表独立的、完整的内容块，如：一篇帖子、一篇博客、一条用户评论
* `<section></section>`：定义稳当中的节，如：章节、页眉、页脚
* `<aside></aside>`：侧边栏
* `<footer></footer>`：底部

> 可能与老旧版本浏览器存在兼容问题





# 3 内联元素&块级元素

| 块级元素                                 | 内联元素（行内元素）                     |
| ---------------------------------------- | ---------------------------------------- |
| 块元素在页面独占一行（自上向下垂直排列） | 行内元素不独占页面中的一行，只占自身大小 |
| 可设置 width，height 属性                | 行内元素无 width，height 属性            |
| 一般包含行内元素和其他块级元素           | 一般包含内联元素，不包含块级元素         |

**常见块级元素**

> div、form、h1~h6、hr、p、table、ul

**常见内联元素**

> a、b、em、i、span、strong

**行内块级元素** （不换行，可设置宽高）

> button、img、input

