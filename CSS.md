# 1 简介

CSS（Cascading Style Sheets）层叠样式表，又称级联样式表，简称样式表。

* 用于 HTML 文档中元素样式的定义，让网页页面美观、一致

* 文件后缀名`.css`



## 1.1 语法

CSS 规则由两个主要部分构成：选择器 + 一条或多条声明（样式）

* **选择器**：需要改变样式的 HTML 元素

* **声明**：属性及属性值

  * 属性：property，是希望设置的样式属性（style attribute）
  * 属性及属性值用 `:` 分隔
  * 多条声明用 `;` 分隔

  ```html
  <style>
      h1{
          color:blueviolet;
          font-size: 12px;
      }
  </style>
  ```



## 1.2 引入方式

### 内联样式

也称 行内样式，在相关标签内以 style属性 的方式设置

```html
<body>
    <p style="color:coral; font-size: 20px;">内联样式方案</p>
</body>
```

> 缺乏整体性和规划性，不利于维护



### 内部样式

以 `<style>` 标签在 HTML 的头部定义，适用于单个文档

```css
<head>
    <style>
        p{
            color:dimgrey;
            font-size: 20px;
        }
    </style>
</head>

<body>
    <p>内部样式方案</p>
    <p>对整个文档中的 p 都生效</p>
</body>
```

> 单个页面内CSS代码具有统一性和规划性，便于维护，但在多个页面之间容易混乱



### 外部样式

**[推荐]** 使用外部样式表，通过改变一个文件来改变整个站点的外观。

* 创建 `.css` 文件，并写入样式设置

  ```css
  /* public.css */
  p{
      color:dimgrey;
      font-size: 20px;
  }
  ```

* 引用样式表：每个页面使用 `<link>` 标签链接到样式表， `<link>` 标签在文档的头部

  ```css
  <head>
      <link rel="stylesheet" href="./public.css">
  </head>
  ```

  

# 2 选择器

优先级从高到低：

行内样式 > ID选择器 > 类选择器 > 元素选择器 > 全局选择器

> 同优先级的选择器按代码执行顺序，后执行的会覆盖先执行的代码



## 2.1 全局选择器

可以与任何元素匹配，优先级最低（低于其他选择器、外部样式），用于样式初始化

```css
*{
	margin: 0;
	padding: 0;
}
```



## 2.2 元素选择器

选择HTML文档中所有如 `p、b、div、a、img、body` 等此类标签，描述其“共性”

```html
# 内部样式
```

或者，希望对同一段话中部分字体更改，可以用 `<span>` 标签标记，然后给  `<span>` 标签添加标签选择器

```css
*{
    color:dimgrey;
    font-size: 20px;
}
span{
    color:orangered;
}

<p>学完<span>html</span>，继续学css</p>
```



## 2.3 类选择器

规定有圆点 `.` 来定义，可以被多种标签使用，非常灵活

```css
.c1{
    text-align: center;
}
.c2{
    color:blueviolet;
}

<h2 class="c1 c2">二级标题-c1+c2类</h2>
<p class="c1">段落-c1类</p>
```

> 类名不能以数字开头
>
> 同一标签可以使用多个类选择器，用空格隔开



## 2.4 ID选择器

用 `#` 定义，针对某一特定标签使用。

```css
#mytitle{
    font-style: italic;
}

<h1 id="mytitle">我的一级标题-id</h1>
```

> ID选择器只能用一次，即使是相同标签理论上也不能重复使用
>
> 命名不能以数字开头



## 2.5 合并选择器

语法：`选择器1,选择器2,...{}`

作用：提取共同样式，减少重复代码

```css
h1,h2{
    background-color: bisque;
}

<h1>一级标题-合并选择</h1>
<h2>二级标题-合并选择</h2>
```

也可以对其他选择器进行合并设置

```html
.c1,.c2{
    background-color: lightskyblue;
}
```



# 3 字体属性

* **颜色**

  |                   | 值                         | 用法                               |
  | ----------------- | -------------------------- | ---------------------------------- |
  | 英文              | red                        | `p{ color:red;}`                   |
  | **16进制 [推荐]** | #0000ff                    | `p{ color:#0000ff;}`               |
  | rgb               | (red, green, blue)         | `p{ color:rgb(255, 128,128);}`     |
  | rgba              | (red, green, blue, 透明度) | `p{ color:rgba(255, 128,128, 1);}` |

  > 透明度：0~1之间任意值，1 完全不透明，0 完全透明

* **大小**

  ```html
  h1{ font-size: 20px;}
  ```

  > Chrome浏览器可设置的最小字体值为12px

* **粗细**

  | 值                 | 描述                        |
  | ------------------ | --------------------------- |
  | normal             | 默认                        |
  | bold               | 粗体字符                    |
  | bolder             | 更粗的字符                  |
  | lighter            | 更细的字符                  |
  | **100~900 [推荐]** | 由细到粗，默认400，bold=700 |

  ```css
  h1{ font-weight: 200;}
  h1{ font-weight: bold;}
  ```

* **字体样式**

  | 值     | 描述   |
  | ------ | ------ |
  | normal | 默认   |
  | italic | 斜体字 |

  ```html
  i{ font-style: normal;}
  <i>把i标签标记的斜体字变成正常字体</i>
  ```

* **字体风格**：如微软雅黑、宋体...

  ```html
  p{ font-family: "微软雅黑";}
  p{ font-family: "Microsoft YaHei";}
  ```

  

# 4 背景属性

| 属性                | 描述         |
| ------------------- | ------------ |
| background-color    | 背景颜色     |
| background-image    | 背景图片     |
| background-position | 图片显示位置 |
| background-repeat   | 图片填充方式 |
| background-size     | 图片大小属性 |



**背景颜色**

```css
.box1{
    width: 600px;
    height: 300px;
    background-color:beige;
}
<div class="box1"></div>
```



**背景图片**

* **路径** `background-image` 

* **填充方式** `background-repeat`：图片如何平铺背景区域

  | 值        | 描述             |
  | --------- | ---------------- |
  | repeat    | 默认             |
  | repeat-x  | 只向水平方向平铺 |
  | repeat-y  | 只向垂直方向平铺 |
  | no-repeat | 不平铺           |

* **大小** `background-size` 

  | 值               | 描述                                                         |
  | ---------------- | ------------------------------------------------------------ |
  | length           | 设置宽度和高度，参数1宽度，参数2高度，若只设置一个，第二个值auto |
  | percentage       | 相对位置区域的百分比，参数1宽度，参数2高度，若只设置一个，第二个值auto |
  | **cover [常用]** | 无缩放，原图直接覆盖背景区域，≤背景的部分完全显示，超出背景的部分不显示 |
  | contain          | 缩放图片为适合背景区域的最大大小                             |

* **显示位置** `background-position` 

  | 参数1（水平位置）       | 参数2（垂直位置）       | 描述                                  |
  | ----------------------- | ----------------------- | ------------------------------------- |
  | left \| right \| center | top \| center \| bottom | 两参数任意组合，如：left top 左上角   |
  | x%                      | y%                      | (默认) 左上角 0% 0%，右下角 100% 100% |
  | xpos                    | ypos                    | 单位是像素                            |

```css
.box2{
    width: 400px;
    height: 200px;
    background-image: url("../src/bird.jpg");
    background-repeat: no-repeat;
    background-size: contain;
    background-position: center center;
}
<div class="box2"></div>
```



# 5 文本属性

* **水平对齐方式** `text-align` 

  | 值                      | 描述                 |
  | ----------------------- | -------------------- |
  | left \| right \| center | 居左 \| 居右 \| 居中 |

  ```html
  h1{ text-align: center;}
  ```

* **文本修饰** `text-decoration` 

  | 值           | 描述   |
  | ------------ | ------ |
  | underline    | 下划线 |
  | overline     | 上划线 |
  | line-through | 删除线 |

  ```html
  h1{ text-decoration: underline;}
  ```

* **单词大小写** `text-transform` 

  | 值         | 描述       |
  | ---------- | ---------- |
  | capitalize | 首字母大写 |
  | uppercase  | 全部大写   |
  | lowercase  | 全部小写   |

  ```html
  h1{ text-transform: capitalize;}
  ```

* **首行缩进** `text-indent` 

  ```html
  p{ text-indent: 50px;}
  ```

  

# 6 表格属性

* **边框** `border` 

  | 调整范围               | 粗细、线型(实线/点线...)、颜色         |
  | ---------------------- | -------------------------------------- |
  | 仅外边框               | `table{ border: 1px solid brown;}`     |
  | 所有框线（每个单元格） | `table, td{ border: 1px solid brown;}` |

* **折叠边框** `border-collapse` 

  每个单元格独立边框 or 折叠成单一边框

  ```html
  table, td{ border-collapse: collapse;}
  ```

* **宽度和高度** `width`/`height` 

  ```html
  table, td{
      width: 400px;
      height: 50px;
  }
  ```

* **文字对齐方式** 

  | 参数             | 值                      | 描述                    |
  | ---------------- | ----------------------- | ----------------------- |
  | `text-align`     | left \| right \|center  | 水平方向 居左/居右/居中 |
  | `vertical-align` | top \| bottom \| center | 垂直方向 居上/居下/居中 |

  ```html
  td{
      text-align: center;
      vertical-align: center;
  }
  ```

* **表格填充** `padding` 

  默认居中，为每个单元格内文字四周增加间隙

  ```html
  td{ padding: 20px;}
  ```

* **颜色**

  |              | 属性               | 用法                           |
  | ------------ | ------------------ | ------------------------------ |
  | 单元格背景色 | `background-color` | `td{ background-color:ivory;}` |
  | 文本颜色     | `color`            | `td{ color:blueviolet;}`       |



# 7 关系选择器

## 7.1 后代选择器

选择所有被 E元素 包含的 F元素，中间用空格隔开

**语法**

```html
E F{}
```

**示例**：对 ul 的所有 li 子代设置属性

```css
ul li{
    color:blueviolet;
}

<ul>
    <li>项目1</li>
    <li>项目2</li>
    <li>项目3</li>
    <div>
        <ol>
            <li>元素1</li>
            <li>元素2</li>
        </ol>
    </div>
</ul>
```

也可以多代选择

```html
.slide ul li a{
    display: inline-block;
    text-decoration: none; 
    color: white;
}
```



## 7.2 子代选择器

选择所有 E元素 的直接子元素 F，对更深层的元素不起作用，用 `>` 表示

**语法**

```html
E>F{}
```

**示例**

```css
div>p{
    font-weight: bold;
}

<div>
    <p>hello hello</p>
    <ul>
        <li>
            <p>你好你好</p>
        </li>
    </ul>
</div>
```



## 7.3 相邻兄弟选择器

选择紧跟 E元素 后的 F元素，即相邻的第一个兄弟元素，用 `+` 表示

**语法**

```html
E+F{}
```

**示例**

```css
h3+p{
    color: red;
}

<h3>我是h3</h3>
<p>我是段落1</p>
<p>我是段落2</p>
```



## 7.4 通用兄弟选择器

选择 E元素 之后的所有兄弟元素 F，用 `~` 表示

**语法**

```html
E~F{}
```

**示例**

```css
h2~p{
    color: red;
}

<h2>我是h2</h2>
<p>哈哈哈</p>
<p>吼吼吼</p>
<p>嘻嘻嘻</p>
```



# 8 盒子模型

Box Model，在设计和布局时使用，用于封装HTML元素，包括：

外边距（margin），边框（border），内边距（padding），实际内容（content）

<img src="./pic/box.png" alt="盒子模型" width="70%">

```css
div{
    width: 100px;
    height: 100px;
    background-color: beige;
    padding: 50px 10px;
    border: 5px solid blueviolet;
    margin: 15px;
}
```

* **margin**：清除边框外的区域，外边距是透明的

  * 一个值：`margin: 15px;` 代表上下左右间距均15px

  * 两个值：

    * `margin: 50px 10px;` 代表上下50px，左右10px
    * `margin: 0 auto;` 代表上下0，左右平均分配空间

  * 独立控制每一个方向：

    ```css
    margin-left: 15px;
    margin-right: 10px;
    margin-top: 20px;
    margin-bottom: 20px;
    ```

* **border**：围绕在内边距和内容外的边框

* **padding**：清除内容周围的区域，内边距是透明的

  * 值1 上下，值2 左右，同 margin

  * 控制每一个方向：

    ```css
    padding-left: 50px;
    padding-right: 50px;
    padding-top: 50px;
    padding-bottom: 50px;
    ```

* **content**：盒子的内容，显示文本、图像等



# 9 弹性盒模型

Flex Box，是CSS3的一种新布局模式，当页面需要适应不同屏幕大小以及设备类型时确保元素拥有恰当的行为布局方式。

通过设置属性 `display: flex;` 将盒子定义为弹性盒，弹性盒的组成包括：

弹性容器（flex container）、一个或多个弹性子元素（flex item）

```css
.flexb{
    width: 500px;
    height: 500px;
    background-color: beige;
    display: flex;
    flex-direction: row;
    justify-content: flex-start;
    align-items: center;
}
.b1{
    width: 100px;
    height: 100px;
    background-color: blueviolet;
    flex:2;
}
.b2{
    width: 100px;
    height: 100px;
    background-color:chartreuse;
    flex:2;
}
.b3{
    width: 100px;
    height: 100px;
    background-color:chocolate;
    flex:1;
}

<div class="flexb">
    <div class="b1"></div>
    <div class="b2"></div>
    <div class="b3"></div>
</div>
```

> 弹形容器外及弹性子元素内是正常渲染的，弹性盒只定义了弹性子元素如何在弹性盒内布局
>
> 弹性盒中内容默认横向摆放



## 9.1 容器属性

* flex：设置为弹性盒

* flex-direction：子元素在容器中的排列方式

  | 值             | 描述                   |
  | -------------- | ---------------------- |
  | row [默认]     | 从左到右横向排列       |
  | row-reverse    | 反转横向排列，从右到左 |
  | column         | 从上往下纵向排列       |
  | column-reverse | 反转纵向排列，从下往上 |

* justify-content：内容在垂直方向上的对齐方式

  | 值                | 描述                                           |
  | ----------------- | ---------------------------------------------- |
  | flex-start [默认] | 子元素整体在容器中**居上**                     |
  | flex-end          | 子元素整体在容器中**居下**                     |
  | center            | **居中**（若空间不足，则在两个方向上同时溢出） |

* align-items：内容在水平方向上的对齐方式

  | 值                | 描述                                           |
  | ----------------- | ---------------------------------------------- |
  | flex-start [默认] | 子元素整体在容器中**居左**                     |
  | flex-end          | 子元素整体在容器中**居右**                     |
  | center            | **居中**（若空间不足，则在两个方向上同时溢出） |

  

## 9.2 子元素属性

* flex：以每个子元素的权重分配其在弹性容器的空间

  * `flex-direction: row;` 横向排列，b1 `flex:2;`，b2 `flex:2;`，b3 `flex:1;`

    则**宽度**设置失效，重新按权重计算，b1占容器宽度的2/5=200px，b2占2/5=200px，b3占1/5=100px

  * `flex-direction: column;` 纵向排列

    则**高度**设置失效，重新计算，b1占2/5=200px，b2占2/5=200px，b3占1/5=100px



# 10 文档流

文档流是文档中可显示对象在排列时所占用的位置/空间，如：块元素自上而下摆放，内联元素从左至右摆放

标准流的限制： 

* 高矮不齐，底边对齐

  <img src="./pic/bottom.png" alt="示例" width="40%">

* 空白折叠现象：多个空格、换行、tab等折叠为一个；img间总是有间隙

  <img src="./pic/gap.png" alt="示例" width="40%">

解决方式：脱离文档流

* 浮动
* 绝对定位
* 固定定位



## 10.1 浮动

`float` 属性定义元素在哪个方向浮动，任何元素都可以浮动

| 值    | 描述         |
| ----- | ------------ |
| left  | 元素向左浮动 |
| right | 元素向右浮动 |

> 只有左右，无上下浮动



脱离文档流后，相当于在页面上增加一个图层来放置元素，一层是底层的原页面，一层是脱离文档流的上层页面，因此会出现重叠现象

<img src="./pic/float.png" alt="浮动" width="40%">

示例1：重叠现象，img无间隙

```html
.box{
    width: 100px;
    height: 100px;
    background-color:darkorange;
    float: left;
}
.container{
    width: 200px;
    height: 200px;
    background-color: blueviolet;
}
img{
    width: 200px;
    height: 200px;
    float: left;
}


<div class="box"></div>
<div class="container"></div>

<div>
    <img src="../src/tree.jpg" alt="">
    <img src="../src/tree.jpg" alt="">
</div>
```

示例2：页面导航

```html
ul li{
    float: left;
    margin: 0 20px;
}

<ul>
    <li><a href="">导航1</a></li>
    <li><a href="">导航2</a></li>
    <li><a href="">导航3</a></li>
    <li><a href="">导航4</a></li>
</ul>
```

示例3：容器空间不足时，会在下一行摆放

<img src="./pic/nextrow.png" alt="示例" width="30%">

```css
.container{
    width: 500px;
    height: 400px;
    background-color: beige;
}
div{
    width: 200px;
    height: 200px;
    float: left; 
}
.box1{
    background-color: blueviolet;
}
.box2{
    background-color: chartreuse;
}
.box3{
    background-color: chocolate;
}

<div class="container">
    <div class="box1"></div>
    <div class="box2"></div>
    <div class="box3"></div>
</div>
```



## 10.2 清除浮动

浮动的问题：

1. 造成父元素塌陷：如下列，父元素 container 显示失败
2. 后续元素受影响：`<div class="text">` 也无法使 container 的高度不为 0

>  省略container的height，在无浮动的情况下，自动根据其子元素大小计算所需height值

```css
.container{
    width: 500px;
    background-color: beige;
}
.box{
    width: 100px;
    height: 100px;
    background-color: blueviolet;
    margin: 5px;
	float: left;
}
.text{
    width: 150px;
    height: 150px;
    background-color: chocolate;
}

<div class="container">
    <div class="box"></div>
    <div class="box"></div>
    <div class="box"></div>
</div>
<div class="text"></div>
```



**清除方式**

1. 父元素设置高度

   ```css
   .container{
       width: 500px;
       height: 400px;
       background-color: beige;
   }
   
   <!-- 其余代码不变 -->
   ```

   > ❗️ 但若将 `<div class="text">` 放进 container，存在与其他 box 重叠的问题
   >
   > 解决：+ 受影响元素添加 clear 属性

2. 受影响元素添加 clear 属性

   ```css
   .text{
       width: 150px;
       height: 150px;
       background-color: chocolate;
       clear: both;
   }
   ```

   > clear: both | left | right 分别为，清除所有类型浮动、清除左浮动、清除右浮动
   >
   > ❗️ 保证此元素不受浮动影响，但不保证父元素塌陷问题被解决

3. overflow 清除

   ```css
   .container{
       width: 500px;
       background-color: beige;
       overflow: hidden;
       clear: both;
   }
   ```

   > ❗️ 同1

4. 伪对象

   为父标签添加伪类 `after`，设置 content 为空；这种情况下父布局不能设置高度

   ```css
   .container::after{
       content: "";
       display: block;
       clear:both;
   }
   ```

   > ❗️ 同1



## 10.3 定位

`position` 属性指定元素的定位类型：

| 值       | 描述     |
| -------- | -------- |
| relative | 相对定位 |
| absolute | 绝对定位 |
| fixed    | 固定定位 |

其中，**绝对**定位和**固定**定位可实现**脱离文档流**

设置定位后，可使用四个方向值分别调整位置：`left | top | right | bottom`



### 相对定位

```css
div{
    width: 200px;
    height: 200px;
    background-color: beige;
    position: relative;
    left: 15px;
    top: 100px;
}

<div></div>
```



### 绝对定位

每设置一个绝对定位，都是独立的一层

```css
.box1{
    width: 200px;
    height: 200px;
    background-color: blueviolet;
    position: absolute;
    left: 50px;
    top: 200px;
}
.box2{
    width: 300px;
    height: 300px;
    background-color:chartreuse;
}
.box3{
    width: 200px;
    height: 200px;
    background-color:burlywood;
    position: absolute;
    left: 50px;
    top: 100px;
}

<div class="box1"></div>
<div class="box2"></div>
<div class="box3"></div>
```

> 此例中有 3 层：标准流 *1 + 绝对定位层 *2



### 固定定位

⭐ 随着网页页面滚动，也保持在固定位置，即不随页面滚动而消失

```css
.box4{
    width: 200px;
    height: 200px;
    background-color:aquamarine;
    position: fixed;
    left: 50px;
    top: 100px;
}
.box5{
    width: 200px;
    height: 200px;
    background-color:lightpink;
    position: absolute;
}
<div class="box4"></div>
<div class="box5"></div>
```



> 设置定位后，相对定位和绝对定位是相对于具有定位的父级元素进行位置调整，若父级元素不存在定位，则继续向上逐级寻找，直到顶层文档

示例：box随container的位置改变而改变，相对于container在left和top有50px间隔；若container不设置`position`，则box相对于整个页面在left和top有50px间隔

```css
.container{
    width: 200px;
    height: 200px;
    background-color: beige;
    position: relative;
    margin-left: 100px;
}
.box{
    width: 100px;
    height: 100px;
    background-color: blueviolet;
    position: absolute;
    left: 50px;
    top: 50px;
}

<div class="container">
    <div class="box"></div>
</div>
```



## 10.4 堆叠顺序

`z-index` 属性设置元素的堆叠顺序，值更高的元素位于更上层

```css
.box1{
    width: 200px;
    height: 200px;
    background-color: chocolate;
    position: absolute;
    left: 100px;
    top: 200px;
    z-index: 100;
}
.box2{
    width: 200px;
    height: 200px;
    background-color:aquamarine;
    position: absolute;
    left: 10px;
    top: 200px;
    z-index: 50;
}

<div class="box1"></div>
<div class="box2"></div>
```



# 11 CSS3新特性

## 11.1 圆角

* 1个值：4个角相同

* 2个值：值1为 ↖️、↘️，值2为 ↗️、↙️

* 3个值：值1为 ↖️，值2 为 ↗️、↙️，值3为 ↘️

* 4个值：分别设置 ↖️、↗️、↘️、↙️

```css
div{
    width: 56px;
    height: 56px;
    background-color:orangered;
    border-radius: 20px;
}

<div></div>
```

> 宽高1:1，border-radius 为100%或50%时，是圆形



## 11.2 阴影

向框添加一个或多个阴影

```html
box-shadow: h-shadow v-shadow blur color;
```

| 值       | 描述                                     |
| -------- | ---------------------------------------- |
| h-shadow | 必选，水平阴影的位置，正数右移，负数左移 |
| v-shadow | 必选，垂直阴影的位置，正数下移，负数上移 |
| blur     | 可选，模糊宽度                           |
| color    | 可选，阴影的颜色                         |



## 11.3 动画

使元素从一种样式逐渐变化为另一种样式的效果，规定动画发生的时间

* 动画开始：0% 或 from
* 动画完成：100% 或 to



**@keyframes 创建动画**

* name：动画名称
* percent：百分比值，可添加多个百分比值，用于分段

```css
@keyframes myAnimation {
    from{
        background-color: aquamarine;
    }
    50%{
        width: 400px;
        background-color:blueviolet
    }
    to{
        background-color:chocolate
    }
}
```



**animation执行动画**

```html
animation: name duration timing-function delay iteration-count direction;
```

| 值                   | 描述           | 可选                                                         |
| -------------------- | -------------- | ------------------------------------------------------------ |
| name                 | 动画名称       |                                                              |
| duration             | 动画持续时间   | （单位 s）                                                   |
| timing-function      | 动画效果的速率 | ease：逐渐变慢 [默认]<br/>linear：匀速<br/>ease-in：加速<br/>ease-out：减速<br/>ease-in-out：先加速后减速 |
| delay                | 动画开始时间   | （延时执行）                                                 |
| iteration-count      | 动画循环次数   | 数字：次数<br>infinite：无限循环                             |
| direction            | 动画播放的方向 | normal：向前播放 [默认]<br/>alternate：在第偶数次向前播放，第奇数次反方向播放 |
| animation-play-state | 播放状态       | running：播放<br>paused：停止播放                            |

```css
div{
    width: 200px;
    height: 200px;
    animation: myAnimation 2s linear 0s 2;
}
div:hover{
    animation-play-state: paused;
}

@keyframes myAnimation {}
```



**呼吸效果**

```css
.box{
    width: 100px;
    height: 100px;
    margin: 200px auto;
    background-color:dodgerblue;
    border-radius: 50%;
    box-shadow: 0 1px 2px lightgray;
    animation: breathe 0.7s ease-in-out infinite alternate;
}

@keyframes breathe {
    0%{
        opacity: 0.2;
        box-shadow: 0 1px 1px rgba(255, 255, 255, 0.1);
    }
    50%{
        opacity: 0.5;
        box-shadow: 0 1px 5px rgba(18, 190, 84, 0.76);
    }
    100%{
        opacity: 1;
        box-shadow: 0 1px 10px rgba(59, 255, 255, 1);
    }
}

<div class="box"></div>
```



# 12 媒体查询

媒体查询会根据设备的大小自动加载不同的样式

<img src="./pic/device.png" alt="网页检查" width="70%">



**meta标签**

在 head 中添加 meta 标签，使用设备的宽度作为视图宽度并禁止初始的缩放

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1, user-scalable=no">
```

* `width=device-width`：宽度等于当前设备的宽度
* `initial-scale`：初始缩放比例（默认设置为1.0）
* `maximum-scale`：允许用户缩放到的最大比例
* `user-scalable`：用户是否可以手动缩放



**语法**

```css
@media screen and (max-width: 768px) {
    .box{
        background-color:coral;
    }
}
@media screen and (min-width: 768px) and (max-width: 1024px) {
    .box{
        background-color:chartreuse;
    }
}
@media screen and (min-width: 1024px) {
    .box{
        background-color:blueviolet;
    }
}
```

> 比如 手机最大宽 < 768，平板宽介于 768~1024，电脑宽 > 1024
>
> 针对不同屏幕类型，显示有所不同



# 13 雪碧图

CSS Sprite 也叫CSS精灵图、CSS雪碧图，是一种网页图片应用处理方式，允许将一个页面涉及到的所有零星图片都包含到一张大图中

**优点**

减少图片占用内存，减少http请求次数，从而提高页面性能

**原理**

1. 通过 `background-image` 引入背景图片
2. 通过 `background-position` 把背景图片移动到需要的位置 



**示例**

<img src="./pic/icon.png" alt="检查调试" width="60%">

可以在检查页面直接通过键盘⬆️⬇️来调整数值，调整出合适的显示设置

```css
.icon1{
    display: block;
    width: 40px;
    height: 40px;
    background-image: url(../src/icon.png);
    border: 1px solid black;
    background-position: -13px -6px;
}
.icon2{
    display: block;
    width: 40px;
    height: 40px;
    background-image: url(../src/icon.png);
    border: 1px solid black;
    background-position: -232px -59px;
}

<span class="icon1"></span>
<span class="icon2"></span>
```



# 14 字体图标

使用图标时，往往遇到失真的情况，图片数越多网页加载也越慢。为解决上述问题，可用字体图标的方式来显示。

常用字体图标库：[阿里字体图标库](https://www.iconfont.cn/)

**优点**

* 轻量：加载速度快，减少http请求
* 灵活：利用CSS设置大小颜色等
* 兼容：支持所有新旧版本的不同浏览器

**使用步骤**

1. 在字体图标库选择图标
2. 添加购物车
3. 下载代码
4. 解压文件中打开 demo_index.html 文件，选择 font-class 引用

```html
<link rel="stylesheet" href="../src/font/iconfont.css">
<style>
    .ali{
        font-size: 100px;
        color: #c8152d;
    }
</style>

<span class="iconfont icon-a-241_yonghuhuaxiang ali"></span>
<span class="iconfont icon-a-241_chuangzuo ali"></span>
```

> 为了让字体大小设置生效，需要多设一个类名单独定义，避免被原有的 iconfont.css 覆盖



# 15 滑动门

当鼠标悬停在某个元素上，弹出更多内容。比如：导航列表通常带有这样的交互效果

<img src="./pic/gate.png" alt="滑动门" width="90%">

示例代码：

```
# 3_css_play/1_滑动门.html
```



# 16 跳动的心

**绘制思路**

<img src="./pic/heart.png" alt="跳动的心" width="60%">

示例代码：

```
# 3_css_play/2_跳动的心.html
```

