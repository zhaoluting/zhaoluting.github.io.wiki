
### 盒子模型
- box-sizing: W3C盒子模型(content-box)、IE盒子怪异模型(border-box);
- 盒模型：内容(content)、填充(padding)、 边框(border)、边界(margin)；
- 区别：IE的content部分把 border 和 padding计算了进去, W3C盒子模型则不包括;


### CSS选择符有哪些？
1. id选择器（ # myid）   
2. 类选择器（.myclassname）  
3. 标签选择器（div, h1, p）  
4. 相邻选择器（h1 + p）  
5. 子选择器（ul > li）  
6. 后代选择器（li a）  
7. 通配符选择器（ * ）  
8. 属性选择器（a[rel = "external"]）  
9. 伪类选择器（a:hover, li:nth-child）

### CSS优先级算法如何计算？
- 优先级就近原则，同权重情况下样式定义最近者为准，载入样式以最后载入的定位为准;
- !important > 行内样式 > ID选择器 > 类选择器 > 标签 > 通配符 > 继承 > 浏览器默认属性;
- 内联样式表> 嵌入样式表 > 外部样式表。
- 权重的规则：标签的权重为1，class的权重为10，id的权重为100。

### 引入 CSS 的方式
- 内联方式：直接在 HTML 标签中的 style 属性中添加 CSS。
- 嵌入方式：在 HTML 头部中的 <style> 标签下书写 CSS 代码。
- 链接方式(推荐)：使用 HTML 头部的 <head> 标签引入外部的 CSS 文件：<link rel="stylesheet" type="text/css" href="style.css">。
- 导入方式(不推荐)：使用 CSS 规则引入外部 CSS 文件：<style>@import url(style.css);</style>。

### 请解释一下CSS3的Flexbox（弹性盒布局模型）
Flexbox意为”弹性布局”，可以简便、完整、响应式地实现各种页面布局。Flexbox可以把列表放在同一个方向（从上到下排列，从左到右），并让列表能延伸到占用可用的空间。常规布局是基于块和内联流方向，而Flex布局是基于flex-flow流可以很方便的用来做居中，能对不同屏幕大小自适应。


### 请解释一下为什么需要清除浮动？清除浮动的方式
清除浮动是为了清除使用浮动元素产生的影响。浮动的元素，高度会塌陷，而高度的塌陷使我们页面后面的布局不能正常显示。
- 设置父元素 overflow:hidden/auto 和*zoom:1或者display: table 属性来闭合浮动,触发BFC。
- 在浮动元素末尾添加一个空的标签例如\<div style="clear:both"><\/div>，或者<br clear="all"\/>。
- 父元素也设置浮动。
- (推荐)在浮动元素的末尾添加一个空元素。除了clear：both用来闭合浮动的，其他代码无非都是为了隐藏掉content生成的内容。

```css
.clearfix::before, .clearfix::after {
  content: " ";
  display: table;
}
.clearfix::after {
  clear: both;
}
.clearfix {
  *zoom: 1; // IE浏览器的专有属性，它可以设置或检索对象的缩放比例。
}
```


### 对BFC规范(块级格式化上下文：block formatting context)的理解？
BFC(Block Formatting Context)是Web页面中盒模型布局的CSS渲染模式，它的定位体系属于常规文档流。
- BFC内部和外部区域的渲染相互之间不影响，有自己的一套内部子元素渲染的规则。
- BFC的区域不会和外部浮动盒子的外边距区域发生叠加。
- BFC在计算高度的时候，内部浮动元素的高度也要计算在内。
- 毗邻块盒子的垂直外边距折叠只有他们是在同一BFC时才会发生，通过创建一个新BFC可以防止外边距折叠。


### li与li之间有看不见的空白间隔是什么原因引起的？
> 一排的行内元素，都加上 display：inline-block 会发生什么？  
会出现4个像素间隙，原理同此题。

行框的排列会受到中间空白（回车\空格）等的影响，因为空格也属于字符,这些空白也会被应用样式，占据空间，所以会有间隔。

去除空隙的方法：对父元素添加，{font-size:0}，即将字体大小设为0，那么那个空白符也变成0px，从而消除空隙。现在这种方法已经可以兼容各种浏览器。

### 元素竖向的百分比设定是相对于容器的高度吗?
对于height属性取值百分比，是现对于容器高度的;对于margin-top、margin-bottom、padding-top、padding-bottom这些竖直方向的内外边距属性的百分比取值，参考的是容器的宽度。

### position的值relative和absolute定位原点是？
position的值为absolute、fixed的元素脱离文档流，static、relative没有脱离文档流。
- absolute：生成绝对定位的元素，**相对于值不为static的第一个父元素进行定位**。
- fixed：（老IE不支持）生成绝对定位的元素，相对于浏览器窗口进行定位。
- relative：生成相对定位的元素，相对于其正常位置进行定位。
- static：默认值。没有定位，元素出现在正常的流中（忽略 top, bottom, left, right z-index 声明）。
- inherit：规定从父元素继承 position 属性的值。


### ::before 和 :after中双冒号和单冒号有什么区别？解释一下这2个伪元素的作用
- 单冒号(:)用于CSS3伪类，双冒号(::)用于CSS3伪元素。
- 双冒号是在css3规范中引入的，用于区分伪类和伪元素。对于CSS2之前已有的伪元素，比如:before，单冒号和双冒号的写法::before作用是一样的。如果网站只需兼容webkit、firefox、opera等浏览器，建议对于伪元素采用双冒号的写法，如果不得不兼容IE浏览器，还是用CSS2的单冒号写法比较安全。
- 伪类与伪元素都是用于向选择器加特殊效果，伪类的效果可以通过添加实际的类来实现，伪元素的效果可以通过添加实际的元素来实现，它们的本质区别就是是否抽象创造了新元素，伪类与伪元素优先级分别与类、标签优先级相同。

### 什么是CSS 预处理器 / 后处理器？
- 预处理器例如：LESS、Sass、Stylus，用来预编译Sass或less，增强了css代码的复用性，还有层级、mixin、变量、循环、函数等，具有很方便的UI组件模块化开发能力，极大的提高工作效率。
 - 后处理器例如：PostCSS，通常被视为在完成的样式表中根据CSS规范处理CSS，让其更有效；目前最常做的是给CSS属性添加浏览器私有前缀，实现跨浏览器兼容性的问题。
 
### rem 和em
 rem和em很容易混淆，其实两个都是css的单位，并且也都是相对单位，只不过一个计算的规则是依赖根元素一个是依赖父元素计算。
- em作为font-size的单位时，其代表父元素的字体大小，em作为其他属性单位时，代表自身字体大小。em做弹性布局的缺点在于一旦某个节点的字体大小发生变化，那么其后代元素都得重新计算。
- rem作用于非根元素时，相对于根元素字体大小；rem作用于根元素字体大小时，相对于其出初始字体大小。

### 如何水平垂直居中div（几种典型方法）
- margin（水平居中）：div设置宽度并添加margin:0 auto属性。
- 绝对定位：
```css
 div{
 	position: absolute;
 	width: 300px;
 	height: 300px;
 	margin: auto;
 	top: 0;
 	left: 0;
 	bottom: 0;
 	right: 0;
 	background-color: pink;
 }
```
- table-cell
```css
.box1{
    display: table-cell;
    vertical-align: middle;
    text-align: center;        
}
```
- display:flex

```css
.box2{
    display: flex;
    justify-content:center;
    align-items:Center;
}
```
或
```css
.box2{
    display: flex;
    text-align: center;
}
.box2 span{margin: auto;}
```


- translate

```css
.box3{
    position: absolute;
    top:50%;
    left:50%;
    width:100%;
    transform:translate(-50%,-50%);
    text-align: center;
}
```
- :after占位

```css
.box4{
  text-align:center;
  font-size:0;
}
.box4 span{
  vertical-align:middle;
  display:inline-block;
  font-size:16px;
}
.box4:after{
  content:'';
  width:0;
  height:100%;
  display:inline-block;
  vertical-align:middle;
}
```

### css实现左侧固定宽度，右侧宽度自适应的五种方式
```css
/* 浮动布局 */
.box1{
	background: red;
	width: 200px;
	float: left;
}
.box2{
	background: darkcyan;
	 margin-left: 200px;
}

/* clac()计算属性 */
.box3{
	background: red;
	width: 200px;
	float: left;
}
.box4{
	background: darkcyan;
	width: calc(100% - 200px);
	float: right;/*或者float:left*/
}

/* flex布局,需考虑兼容性 */
.type3{
	display: flex;
}
.box5{
	background: red;
	width: 200px;
}
.box6{
	background: darkcyan;
	flex: 1;
}

/* overflow */
.box7{
	background: red;
	width: 200px;
	float: left;
}
.box8{
	background: darkcyan;
	overflow: hidden;
}

/* 绝对定位absolute+margin */
.box9{
	background: red;
	width: 200px;
	position: absolute;
}
.box10{
	background: darkcyan;
	margin-left: 200px;
}

/* 左右都absolute,右侧加left- */
.box11{
	background: red;
	width: 200px;
	position: absolute;
}
.box12{
	background: darkcyan;
	width: 100%;
	position: absolute;
	left: 200px;
}
```