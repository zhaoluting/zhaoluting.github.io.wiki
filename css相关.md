## CSS基础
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
- 嵌入方式：在 HTML 头部中的 <style\> 标签下书写 CSS 代码。
- 链接方式(推荐)：使用 HTML 头部的 <head> 标签引入外部的 CSS 文件：<link rel="stylesheet" type="text/css" href="style.css">。
- 导入方式(不推荐)：使用 CSS 规则引入外部 CSS 文件：<style>@import url(style.css);</style>。



### 百分比
- 宽度（width）、间距（maring/padding）支持百分比值，但默认的相对参考值是包含块的宽度。
- 高度（height）百分比的大小是相对其父级元素高的大小。
- 边框圆角半径（border-radius）支持百分比值，但水平方向相对参考值是盒子的宽度，垂直方向相对参考值是盒子的高度。
- 文本大小（font-size）支持百分比值，但相对参考值是父元素的font-size的值。
- 边框（border）不支持百分值、盒阴影（box-shadow）、文本阴影（text-shadow）不支持百分比值。


### 什么是CSS 预处理器 / 后处理器？
- 预处理器例如：Less、Sass、Stylus，用来预编译Sass或less，增强了css代码的复用性，还有层级、mixin、变量、循环、函数等，具有很方便的UI组件模块化开发能力，极大的提高工作效率。
 - 后处理器例如：PostCSS，通常被视为在完成的样式表中根据CSS规范处理CSS，让其更有效；目前最常做的是给CSS属性添加浏览器私有前缀，实现跨浏览器兼容性的问题。

**less特性**：变量、嵌套、合并Merge、混合mixin、导入@import、插件@plugin、属性/变量访问器、函数

### CSS动画
- animation（动画）：用于设置动画属性，他是一个简写的属性，包含6个属性。
- transition（过渡）：用于设置元素的样式过度，和animation有着类似的效果，但细节上有很大的不同。
- transform（变形）：用于元素进行旋转、缩放、移动或倾斜。
- translate（移动）：translate只是transform的一个属性值，即移动。

### canvas 和 svg 常用API


## 布局模型
### 对BFC规范(块级格式化上下文：block formatting context)的理解？
BFC(Block Formatting Context)是Web页面中盒模型布局的CSS渲染模式，它的定位体系属于常规文档流。
- BFC内部和外部区域的渲染相互之间不影响，有自己的一套内部子元素渲染的规则。
- BFC在计算高度的时候，内部浮动元素的高度也要计算在内。
- 外边距折叠只会发生在属于同一BFC的块级元素之间。
- 浮动不会影响其它BFC中元素的布局，清除浮动只能清除同一BFC中在它前面的元素的浮动。

**作用**
- 清除内部浮动，触发父div的BFC，使子元素都处在父div的同一个BFC区域之内，如：防止字体环绕。
- 分别处于不同BFC时，可以防止margin重叠。
- 多列布局中使用BFC（双飞翼、圣杯）。

**创建块格式化上下文的方式**：根元素、浮动元素、绝对定位元素、行内块元素、表格单元格、表格标题、匿名表格单元格元素、overflow计算值不为visible的块元素、display为flow-root、contain为layout或content或paint、弹性元素、网格元素、多列容器、column-span为all的元素始终会创建一个新的BFC。

参考文章：[块格式化上下文](https://developer.mozilla.org/zh-CN/docs/Web/Guide/CSS/Block_formatting_context)

### 清除浮动
清除浮动是为了清除使用浮动元素产生的影响，父级元素的高度会因为浮动的子元素而塌陷。
- 设置父元素`overflow:hidden/auto`和`*zoom:1`或者`display: table`属性来闭合浮动，触发BFC。
- 在浮动元素末尾添加一个空的标签例如`<div style="clear:both"></div>`，或者`<br clear="all"/>`。（clear属性不允许被清除浮动的元素的左边/右边挨着浮动元素）
- 父元素也设置浮动。
- (推荐)在浮动元素的末尾添加一个空元素。除了`clear：both`用来闭合浮动的，其他代码无非都是为了隐藏掉content生成的内容。

```css
// 全浏览器通用的clearfix方案【推荐】
.clearfix::before, .clearfix::after { // 加入:before以解决现代浏览器上边距折叠的问题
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

### ::before 和 :hover中双冒号和单冒号有什么区别？解释一下这2个伪元素的作用
- 单冒号(:)用于CSS3伪类，双冒号(::)用于CSS3伪元素。
- 双冒号是在css3规范中引入的，用于区分伪类和伪元素。对于CSS2之前已有的伪元素，比如:before，单冒号和双冒号的写法::before作用是一样的。如果网站只需兼容webkit、firefox、opera等浏览器，建议对于伪元素采用双冒号的写法，如果不得不兼容IE浏览器，还是用CSS2的单冒号写法比较安全。
- 伪类与伪元素都是用于向选择器加特殊效果，伪类的效果可以通过添加实际的类来实现，伪元素的效果可以通过添加实际的元素来实现，它们的本质区别就是是否抽象创造了新元素，伪类与伪元素优先级分别与类、标签优先级相同。


### CSS层叠上下文
**定义**：每一个盒子处在三维空间中。除了水平轴和垂直轴外，还有一个z轴（z-axis），这三个轴共同决定了盒子在三维空间中的位置。 
**层叠上下文顺序(由上而下)**:
- 正z-index
- z-index: auto或z-index: 0
- line/link-block
- float
- block块状盒子
- 负z-index
- background/border

**z-index相关**:
- 有A、B两个同级div，B内有个子元素C，A的z-index为10，B的z-index为9，C的z-index为11，三个的叠层顺序？
    - z-index只可比较同级元素。A > C > B，会先比较父级的
- z-index:0(默认值)和 auto的区别
    - z-index:0会创建一个新的层叠上下文,而auto不会。


### 盒子模型
- 盒模型：内容(content)、内边距(padding)、 边框(border)、外边距(margin)；
- box-sizing: W3C盒子模型(content-box)、IE盒子怪异模型(border-box)、继承父元素属性值(inherit);
- 区别：
    - IE盒子模型的content部分把border和padding计算了进去
    - W3C盒子模型则不包括border和padding;

#### 元素分类
- 块级元素(block)
    - 每个块级元素都从新的一行开始，并且其后的元素也另起一行。
    - 元素的高度、宽度、行高以及顶和底边距都可设置。
    - 元素宽度在不设置的情况下，是它本身父容器的100%（和父元素的宽度一致），除非设定一个宽度。
- 行内元素/内联元素(inline)
    - 和其他元素都在一行上；
    - 元素的高度、宽度及顶部和底部边距(margin、padding)设置无效；设置竖直方向的内边距(padding)虽然会看到效果，但无法撑开高度，对其他元素无影响。
    - 元素的宽度就是它包含的文字或图片的宽度，不可改变。
- 内联块状元素（inline-block）
    - 和其他元素都在一行上；
    - 元素的高度、宽度、行高以及顶和底边距都可设置。

### position的值relative和absolute定位原点是？
> position的值为absolute、fixed的元素脱离文档流，    
static、relative没有脱离文档流。

- absolute：生成绝对定位的元素，**相对于值不为static的第一个父元素进行定位**。
- fixed：（老IE不支持）生成绝对定位的元素，相对于浏览器窗口进行定位。
- relative：生成相对定位的元素，相对于其正常位置进行定位。
- static：默认值。没有定位，元素出现在正常的流中（忽略 top, bottom, left, right z-index 声明）。
- inherit：规定从父元素继承 position 属性的值。

### line box的vertical-align属性与baseline基准线
参考：[深入理解css中vertical-align属性](https://www.cnblogs.com/starof/p/4512284.html)  

- 字体有顶线、中线、基线、底线，分别对应四线格的四条线。
- **内容区content-area**：指顶线和底线包裹的区域，根据font-size和字数进行变化。
- **行高line-height**：包括内容区与以内容区为基础对称拓展的空白区域。
- **行距half-leading**：指相邻文本间上一个文本行基线和下一个文本行顶线之间的距离，由font-size值和line-height值之差决定。
- **line box**：主要存在于block元素和inline-block元素中。line box中可以含有普通文本框、inline-block元素、inline元素。
- **包含关系**：containing box由多个line box组成；每一行内容就是一条line box；line box由该行的多个inline box组成；inline box包含很多内容，包括em框、内容区、行间距、行内框、行框等等。
- **vertical-align**：用来设置元素的垂直对齐方式，影响inline-level元素(inline和inline-block)和table-cell元素垂直方向上的布局。

#### vertical-align的值
- baseline：默认值，元素的基线与其父元素的基线对齐；
- middle：元素行内框的垂直中点与父元素基线上方0.5个x（相对于父元素的字体大小，即x的中心点）处对齐；
- text-top / text-bottom：元素顶/底端与父元素文本区域顶/底端对齐(顶/底端为margin-top边界)；
- sub / super：垂直对齐文本的下/上标。
- length：将元素基于基线升高（正值）或降低（负值）；
- percentage：将元素基于基线升高或降低父元素的行高乘以百分比，即line-height * percentage；
- top  / bottom：元素行内框的顶/底端与包含该元素的行框的顶/底端对齐；
- initial、inherit;

#### baseline的确定规则
- inline-table元素的baseline是table第一行的baseline。
- 父元素linebox的baseline是最后一个inline box 的baseline。 
- 内部有linebox的inline-block元素，它的baseline是最后一个内容元素的baseline。
- 内部没有line box或overflow属性不是visible的inline-block元素，它的baseline是元素的底margin边界。

#### inline元素产生的问题
##### 元素塌陷
- 情况：两个inline-block的div，在第二个div中加元素后会塌陷。
- 原因：内部有linebox的inline-block元素，baseline是最后一个内容元素的baseline。
- 解决方案：给第二个div加上vertical-align:top。


##### 垂直空隙
- 情况：div里有个img元素，图片底部会出现间隙
- 原因：vertical-align是baseline，baseline的下方会给文本的一部分留出空间
- 解决办法：vertical-align:middle

##### 水平空隙
- 情况：li之间有空白间隔、一排inline-block元素之间有间隙
- 原因：是因为换行引起的，换行会变成一个空白，空白会被解析为DOM中的文本节点。
- 解决办法：父元素设置font-size:0；父元素设置letter-spacing: -8px；代码不换行；。


### 三种基本的布局模型：Flow、Layer、Float。
- 流动模型（Flow）
    - 默认的网页布局模式
    - 块状元素都会在所处的包含元素内自上而下按顺序垂直延伸分布；内联元素都会在所处的包含元素内从左到右水平分布显示。
- 浮动模型 (Float)
    - float:left/right
    - 可以实现块状元素并排显示
- 层模型（Layer）
    - position: 绝对定位(absolute)、相对定位(relative)、固定定位(fixed)
    - 让html元素在网页中精确定位


### Flexbox弹性布局
Flexbox弹性布局是一个一维布局系统（行或列），主要思想是让容器有能力让其子项目能够改变其宽度、高度(甚至顺序)，以最佳方式填充可用空间。  
参考文章：[CSS3 Flexbox 布局完全指南(图解 Flexbox 布局详细教程)](https://www.css88.com/archives/8629)

- **flex容器**(flex container)：所有项的直接父级元素，需设置display: flex
- **flex子元素**(flex item)：flex容器的子元素。
- **主轴**(main axis)：flex 项沿着主轴排布，主轴不一定是水平的，主轴是水平还是垂直取决于 flex-direction属性。
- **交叉轴**(cross axis)：垂直于主轴的轴线称为交叉轴，其方向取决于主轴方向。

```css
/* flex容器 */
.container {
    /* 定义为flex容器: flex(块级容器) | inline-flex(内联容器) */
    display: flex;
    
    /* 定义了 flex 项在 flex 容器中的排布方向。 
    flex-direction: row(默认值,行排布) | row-reverse(反向行排布) | column(列排布) | column-reverse(反向列排布); */
    flex-direction: column;
    
    /* 决定 flex 项是否允需要换行。
    flex-wrap: nowrap(默认值)不换行 | wrap(从上到下换行) | wrap-reverse(从下到上换行); */
    flex-wrap: nowrap;
    
    /* 定义了flex项沿主轴方向的对齐方式。
    justify-content: flex-start(默认值)靠主轴开始位置  | flex-end 靠主轴结束位置 | center靠主轴居中 | space-between两端对齐 | space-around 各项均匀 | space-evenly 容器内均匀; */
    justify-content: flex-start;
    
    /* 定义了flex项沿交叉轴（垂直于主轴）上的对齐方式。
    align-items: flex-start靠交叉轴开始位置 | flex-end靠交叉轴结束位置 | center靠交叉轴居中 | baseline按文字基线对齐 | stretch(默认值)拉伸 flex 项以填充整个容器;*/
    align-items: start;
}

/* 子元素 flex项 */
.item {
    /* 控制在容器中的显示顺序，默认值是 0，小值靠前 */
    order: -1;
    
    /* 在元素拉伸时，和兄弟元素之间相比的拉伸比例，只适用于主轴，无单位，默认值为 0。 */
    flex-grow: 1;
    
    /* 在元素收缩时，和兄弟元素之间相比的收缩比例，只适用于主轴，无单位，默认值为1。 */
    flex-shrink: 2;
    
    /* 分配剩余空间之前flex项默认的大小，影响元素在主轴上的大小，根据 flex-direction 的不同来确定 width 或 height 的。。
    flex-basis: <length> | auto; /* default auto */
    flex-basis: auto;
    
    /* flex 是 flex-grow、flex-shrink、flex-basis 三个属性的缩写。默认值为0 1 auto。 
    flex: none | [ < 'flex-grow'> < 'flex-shrink'>? || < 'flex-basis'> ] */
    flex: 1 2 auto;
    
}
```
#### Flex计算规则
- flex-basis可设为百分比，是相对于祖先申明为display:flex的元素而言。
- Flex计算多余或溢出空间的宽度依据优先级：flex-basis > width > 内容宽度(content)

##### 当子项小于父容器
- flex-grow为0，不伸展
- flex-grow不为0，且子项宽度之和 < Flex容器内容宽度，那么子项会根据flex-grow值去分配剩余的空间。
    - 这里的子项宽度指 content + padding + border + margin
    - 这里的Flex容器内容宽度指父容器的content

过程：
- 计算剩余空间：父容器content - 子项margin之和
- 计算权重之和：子项flex-grow值之和
- 计算单个子项占有空间：剩余空间 *（该子项权重/权重之和）

##### 当子项超过父容器
- 当flex-shirk为0，
- 当flex-shirk不为0

过程：
- 计算溢出值：Flex容器内容宽度 - 子项宽度之和
- 计算加权后的总宽度：所有(单个子项权重 * 单个子项宽度)之和
- 计算单个子项需要缩小的值：(该子项权重 * 该子项宽度 / 加权总宽度) * 溢出值


### Grid网格布局
Grid(网格) 布局是一个基于网格的二维布局系统（行与列），可以同时处理列和行。     
参考文章：[CSS Grid 布局完全指南(图解 Grid 详细教程)](https://www.css88.com/archives/8510)

- **网格容器**(Grid Container)：所有网格项的直接父级元素，需设置display: grid。
- **网格项**(Grid Item)：网格容器的子元素。
- **网格线**(Grid Line)：构成网格结构的分界线。既可以是垂直的列网格线(column grid lines)，也可以是水平的行网格线(row grid lines)，并位于行或列的任一侧。
- **网格轨道**(Grid Track)：两条相邻网格线之间的空间，即网格的列或行。
- **网格单元格**(Grid Cell)：两个相邻的行和两个相邻的列网格线之间的空间，即Grid系统的一个“单元”。
- **网格区域**(Grid Area)：可以由任意数量的网格单元格组成。


```css
/* 网格容器 */
.container {
    /* 定义为网格容器: grid(块级网格) | inline-grid(内联网格) */
    display: grid;
    
    /* 网格列的轨道大小：可以是长度值、百分比、等份网格容器中可用空间（fr）*/
    grid-template-columns: 50px 50px 50px 50px;
    
    /* 网格行的轨道大小：同grid-template-columns */
    grid-template-rows: auto;
    
    /* 通过引用grid-area指定的网格区域名称来定义模板：
    点号（.）：代表一个空单元格
    none：不定义网格区域 */
    grid-template-areas: 
        "header header header header"
        "main main . sidebar"
        "footer footer footer footer";
    
    /* 网格线(grid lines)的大小，即列/行之间的间距
    简写  grid-gap: <grid-row-gap> <grid-column-gap>; */
    grid-column-gap: 10px;
    grid-row-gap: 15px;
    
    /* justify-items: start | end | center | stretch; 
    将网格项  左侧对齐 | 右侧对齐 | 水平居中对齐 | 填满单元格宽度（默认值） */
    justify-items: start;
    /* align-items: start | end | center | stretch;
    将网格项  顶部对齐 | 底部对齐 | 垂直居中对齐 | 填满单元格高度（默认值） */
    align-items: start;
}

/* 子元素 网格项 */
.item-a {
/* 为网格项提供一个名称，以便可以 被使用网格容器 grid-template-areas 属性创建的模板进行引用。*/
  grid-area: header;
}
.item-b {
  grid-area: main;
}
.item-c {
  grid-area: sidebar;
}
.item-d {
  grid-area: footer;
}
```

## 实践应用
### 移动端适配
参考文章：[rem, vw, 还是...? 各凭本事的移动端适配方案](https://juejin.cn/post/6844903693020758029)
- rem方案：
  - rem和em：rem和em很容易混淆，其实两个都是css的单位，并且也都是相对单位，只不过一个计算的规则是依赖根元素一个是依赖父元素计算。
    - em作为font-size的单位时，其代表父元素的字体大小，em作为其他属性单位时，代表自身字体大小。em做弹性布局的缺点在于一旦某个节点的字体大小发生变化，那么其后代元素都得重新计算。
  - rem作用于非根元素时，相对于根元素字体大小；rem作用于根元素字体大小时，相对于其出初始字体大小。
  - 缺点：需要用js额外设置字体大小，强制设置根元素的字体大小，在webview中部分机型下用户设置系统默认字体大小会造成布局错乱
- vw方案：
  - 原理：1vw就等于屏幕宽度的1%。
  - 使用`postcss-px-to-viewport` + `postcss-loader`
  - 缺点：没能很好的解决 1px 边框在高清屏下的显示问题，需要自行处理。由于vw方案是完全的等比缩放，在完全等比还原设计稿的同时带来的一个问题是无法很好的限定一个最大最小宽度值。


### 移动端1px
原因：像素可以分为物理像素（CSS像素）和设备像素。在PC端上像素可以称为CSS像素，PC端上dpr（设备像素比）为1。如果是Retina高清屏幕，那么dpr的值可能为2或者3，那么当pc端上1px时，在移动端上就会是2px或者3px。

**方案**
- 使用`transform: scale`缩放实现，元素的伪元素下设置scale属性，对1px高度线条进行0.5倍缩放。
- 通过`linear-gradient`线性渐变，也可以实现移动端1px的线。原理大致是使用渐变色，上部分为白色，下部分为黑色。这样就可以将线从视觉上看只有1px。
- 设置background-image，base64编码实现或者base64编码嵌入SVG。
- 也可以通过meta视口标签根据不同的dpr对不同的页面进行缩放。这需要通过JS进行动态的设置。比如想设置1px的线，在dpr=2情况下，页面就缩放到原来的一半。


### 瀑布流
- 不建议使用CSS布局，大部分都是使用JS实现的
- 纯CSS可以使用column-count和column-gap来实现瀑布流布局，适合简单的瀑布流排版，缺点是图片顺序是从上到下排列
- 纯CSS使用flex布局也可以实现，flex-direction设置为colunm，再使用order值来改变图片顺序，从而满足有从左至右排序的要求，缺点是缩放浏览器宽度后，布局会变混乱。

### 如何水平垂直居中div（几种典型方法）
- margin（水平居中）：div设置宽度并添加margin:0 auto属性。
```css
div{
 	width:200px;
 	margin:0 auto;
  }
```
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

### css实现两边定宽，中间自适应
参考文章：[css三列布局--两边固定中间自适应和中间固定两边自适应](https://blog.csdn.net/a18792627168/article/details/79686746)
- **flex布局**：将父元素box设为display:flex;可将box设置为弹性盒模型进行布局
- **float**：让左右元素浮动，缺点是中间元素必须置于二者之后，不然right元素会进入下一行
- **position绝对定位**：center居中并利用margin为左右两边留出位置，左右绝对定位
- **中间宽度calc计算**：三个元素都向左浮动，左右定宽，中间的对其进行计算，让100%宽度减去左右宽度，即为中间宽度
- **双飞翼布局**：
```html
	<head>
		<style type="text/css">
			body {min-width: 550px;}
			.col {float: left;}			
			#main {
				width: 100%;
				height: 200px;
				background-color: #ccc;
			}			
			#main-wrap {
				margin: 0 190px;/*这是圣杯和双飞翼最明显的区别，在main内部使用的是margin，而圣杯是直接在container部分使用padding*/		
			}
                        #left,#right {
				width: 190px;
				height: 200px;
				background-color: #0000FF;
			}	
			#left{
				margin-left: -100%;
			}		
			#right {
				margin-left: -190px;
				background-color: #FF0000;
			}
		</style>
	</head>
	<body>
		<div id="container">
		    <div id="main" class="col">
		        <div id="main-wrap"> #main </div>
		    </div>
		    <div id="left" class="col">#left</div>
		    <div id="right" class="col">#right</div>
		</div>
	</body>
```
- **圣杯布局**：
```html
  <!-- 圣杯布局的缺点：浏览器无限放大时，或者当main部分的宽小于left部分时就会发生布局混乱。 -->
	<head>
		<style type="text/css"> 
		.wrapper {
			padding: 0 100px; 
			overflow:hidden;
		}
		.col {
			position: relative; 
			float: left;
		}
		.main {
			width: 100%;
			height: 200px;
			background:yellow;
		}
		.left,.right {
			width: 100px; 
			height: 200px; 
			background:red;
		}
		.left{
			margin-left: -100%;
			left: -100px;
		}
		.right {
			margin-left: -100px; 
			right: -100px;
		}
		
		</style>
	</head>
	<body>
		<section class="wrapper">
		    <section class="col main">main</section>
		    <aside class="col left">left</aside>
		    <aside class="col right">right</aside>
		</section>
	</body>
```
