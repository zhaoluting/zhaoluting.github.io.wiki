

## 数据类型相关
参考：[js中判断数据类型的四种方法](https://blog.csdn.net/liwenfei123/article/details/77978027)
### 分类
- **基本类型（简单/原始/值类型）**：String、Number、Boolean、Undefined、Null、Symbol(创建后独一无二且不可变的数据类型 )
- **引用类型（复杂/对象类型）**：Object、Array、Date、Function等。

> null 是一个对象(空对象, 没有任何属性和方法)；  
undefined表示一个变量声明了没有初始化(赋值)；

### 判断方法
#### typeof 判断值类型
typeof 返回一个表示数据类型的字符串，但只能区分基本类型，对于引用类型都会统一返回'object'。
```javascript
typeof '';             // string
typeof 1;              // number
typeof Symbol();       // symbol
typeof true;           // boolean
typeof undefined;      // undefined
typeof null;           // object，未具体
typeof [] ;            // object，未具体
typeof new Function(); // function
typeof String;         // function
typeof new Date();     // object，未具体
typeof new RegExp();   // object，未具体
```

#### instanceof 判断引用类型
instanceof运算符可以用来判断某个构造函数的prototype属性是否存在于要检测对象的原型链上。
- instanceof 不能获取对象的具体类型。
- 如果网页中包含多个框架，就存在两个以上不同的全局执行环境，从而存在两个以上不同版本的构造函数。如果从一个框架向另一框架传入一数组，那么传入的数组与在第二个框架中原生创建的数组分别具有各自不同的构造函数。为了解决这个问题，可以使用Array.isArray() 方法。

```javascript
function Person(){};
new Person() instanceof Person; //true
new Person() instanceof Object; //true

new Number(1) instanceof Number //true
[] instanceof Array;            //true
[] instanceof Object;           //true
new Date() instanceof Date;     //true
new Date() instanceof Object;   //true
```

#### toString （推荐）
toString是Object原型对象上的一个方法，该方法默认返回toString运行时this指向的对象类型，基本上所有对象的类型都可以通过这个方法获取到。 
```javascript
Object.prototype.toString.call('') ;         // [object String]
Object.prototype.toString.call(null) ;       // [object Null]
Object.prototype.toString.call(new Date()) ; // [object Date]
Object.prototype.toString.call(document) ;   // [object HTMLDocument]
Object.prototype.toString.call(window) ;     //[object global] window是全局对象global的引用
```


#### constructor
constructor是原型对象的属性指向构造函数。当一个函数F被定义时，JS引擎会为F添加prototype原型，然后再在 prototype上添加一个 constructor 属性，并让其指向 F 的引用。

```javascript
''.constructor === String               //true
new Number(1).constructor === Number    //true
new Date().constructor === Date         //true
new Function().constructor === Function //true
document.constructor === HTMLDocument   //true
```
- null和undefined是无效对象，因此无法使用 constructor。
- Function的constructor不稳定，当开发者重写prototype后，原有的constructor引用会丢失，constructor会默认为Object


#### 其他
- Array.isArray() 判断是否为数组
- jquery.type() 基于ES5的Object.prototype.toString.call进一步封装

### 转换
```javascript
var a = 42;
var b = a + "";      // 隐式
var c = String(a); // 显式
```
- toString()、toNumber()、toBoolean()、、、
- JSON.stringify()

## JavaScript原型、原型链及继承相关
参考文章：[JS原型和原型链](https://blog.csdn.net/haoaiqian/article/details/79825620)、[JS实现继承的几种方式](https://www.cnblogs.com/humin/p/4556820.html)

- **原型**：所有函都数拥有prototype属性（显式原型对象，仅限函数），prototype原型是函数的一个默认属性，在函数的创建过程中由js编译器自动添加。
- **原型链**：每个对象都会在其内部初始化一个属性，就是prototype(原型)，当我们访问一个对象的属性时，如果这个对象内部不存在这个属性，那么他就会去prototype里找这个属性，这个prototype又会有自己的prototype，就这样一直找下去，也就是我们平时所说的原型链的概念。其基本思想是：利用原型让一个引用类型继承另一个引用类型的属性和方法。
- **原型对象**：JS设计之初为了实现简单继承，引入了prototype属性，也叫原型对象。
- **\_\_proto\_\_属性**：在本质上为一个指针，指向创造obj对象的函数对象的prototype属性。所有的对象obj都具有proto属性(null和undefined除外)。即instance.constructor.prototype = instance.\_\_proto\_\_。
- **函数对象**：由函数new Function()创建得来的对象都是函数对象。系统内置的函数对象有Function、Object、Array、Date、String、自定义函数等，函数对象拥有\_\_proto\_\_属性和prototype属性。。
- **普通对象**：除函数对象外的对象都是普通对象，且只有指向原型链的\_\_proto\_\_属性，没有prototype属性。
- **构造函数**：主要用来在创建对象时初始化对象的一种特殊方法。constructor 属性返回对创建此对象的函数对象的引用。
- **特点**：原型链是实现继承的主要方法。JavaScript对象是通过引用来传递的，创建的每个新对象实体中并没有一份属于自己的原型副本。当修改原型时，与之相关的对象也会继承这一改变。

### 继承的几种方法
1、构造继承
```javascript
// 使用call或apply方法，将父对象的构造函数绑定在子对象上
function Animal(){
    this.species = "动物";
}
function Cat(name,color){
　Animal.apply(this, arguments);
　this.name = name;
　this.color = color;
}
var cat1 = new Cat("大毛","黄色");
alert(cat1.species); // 动物
```

2、原型继承
```javascript
function Animal(){
    this.species = "动物";
}
// 将Cat的prototype对象指向一个Animal的实例
Cat.prototype = new Animal();
// 任何一个prototype对象都有一个constructor属性，指向它的构造函数。
// 必须手动纠正，将Cat.prototype对象的constructor值改为Cat。
Cat.prototype.constructor = Cat;
var cat1 = new Cat("大毛","黄色");
alert(cat1.species); // 动物
```

3、拷贝继承
```javascript
// 把父对象的所有属性和方法，拷贝进子对象
function Animal(){ }
Animal.prototype.species = "动物";
// 这个函数的作用，就是将父对象的prototype对象中的属性，一一拷贝给Child对象的prototype对象。
function extend2(Child, Parent) {
    var p = Parent.prototype;
    var c = Child.prototype;
    for (var i in p) {
        c[i] = p[i];
　　}
　　c.uber = p;
}
// 使用的时候，这样写：
extend2(Cat, Animal);
var cat1 = new Cat("大毛","黄色");
alert(cat1.species); // 动物
```

4、组合继承(推荐)
```javascript
// 通过调用父类构造，继承父类的属性并保留传参的优点，然后通过将父类实例作为子类原型，实现函数复用
function Cat(name){
  Animal.call(this);
  this.name = name || 'Tom';
}
Cat.prototype = new Animal();
Cat.prototype.constructor = Cat;
var cat = new Cat();
```
### new操作符具体干了什么呢?
```javascript
var obj  = {};
obj.__proto__ = Base.prototype;
Base.call(obj);
```
- 创建一个空对象，并且 this 变量引用该对象，同时还继承了该函数的原型。
- 属性和方法被加入到 this 引用的对象中。
- 新创建的对象由 this 所引用，并且最后隐式的返回 this 。


### javascript创建对象的几种方式？
javascript创建对象简单的说,无非就是使用内置对象或各种自定义对象，当然还可以用JSON；但写法有很多种，也能混合使用。

1、对象字面量的方式
```javascript
 person={firstname:"Mark",lastname:"Yun",age:25,eyecolor:"black"};
```
2、用function来模拟无参的构造函数
```javascript
 function Person(){}
 //定义一个function，如果使用new"实例化",该function可以看作是一个Class
 var person=new Person();
 person.name="Mark";
 person.age="25";
 person.work=function(){
 alert(person.name+" hello...");
 }
 person.work();
```
3、用function来模拟参构造函数来实现（用this关键字定义构造的上下文属性）
```javascript
function Pet(name,age,hobby){
    this.name=name;//this作用域：当前对象
    this.age=age;
    this.hobby=hobby;
    this.eat=function(){
       alert("我叫"+this.name+",我喜欢"+this.hobby+",是个程序员");
    }
 }
 var maidou =new Pet("麦兜",25,"coding");//实例化、创建对象
 maidou.eat();//调用eat方法
```
4、用工厂方式来创建（内置对象）
  
```javascript
var wcDog =new Object();
  wcDog.name="旺财";
  wcDog.age=3;
  wcDog.work=function(){
    alert("我是"+wcDog.name+",汪汪汪......");
  }
  wcDog.work();
```

5、用原型方式来创建
```javascript
function Dog(){  }
  Dog.prototype.name="旺财";
  Dog.prototype.eat=function(){
  alert(this.name+"是个吃货");
  }
  var wangcai =new Dog();
  wangcai.eat();
```

5、用混合方式来创建
```javascript
function Car(name,price){
   this.name=name;
   this.price=price;
 }
  Car.prototype.sell=function(){
    alert("我是"+this.name+"，我现在卖"+this.price+"万元");
   }
 var camry =new Car("凯美瑞",27);
 camry.sell();
```


## 执行上下文
### 执行上下文简单解释
- JS有执行上下文
- 浏览器首次载入脚本，它将创建全局执行上下文，并压入执行栈栈顶（不可被弹出）
- 然后每进入其它作用域就创建对应的执行上下文并把它压入执行栈的顶部
- 一旦对应的上下文执行完毕，就从栈顶弹出，并将上下文控制权交给当前的栈。
- 这样依次执行（最终都会回到全局执行上下文）

每一个执行上下文，都有三个重要属性：
- 变量对象(Variable object，VO)
- 作用域链(Scope chain)
- this


### 作用域链
- 全局函数无法查看局部函数的内部细节，但局部函数可以查看其上层的函数细节，直至全局细节。
- 当需要从局部函数查找某一属性或方法时，如果当前作用域没有找到，就会上溯到上层作用域查找，直至全局函数，这种组织形式就是作用域链。

### this
this是执行上下文环境的一个属性，而不是某个变量对象的属性。
- this永远指向函数执行时的上下文，而不是定义时的（ES6的箭头函数不算）。this总是指向函数的直接调用者（而非间接调用者）；
- 如果有new关键字，this指向new出来的那个对象；
- 在事件中，this指向触发这个事件的对象，特殊的是，IE中的attachEvent中的this总是指向全局对象Window；

### 变量提升
参考：[js之变量提升](https://blog.csdn.net/demo_18/article/details/78493489)
- js引擎在读取js代码时会进行两个步骤，第一个步骤是解释，第二个步骤是执行。所谓解释就是会先通篇扫描所有的Js代码，然后把所有声明提升到顶端，第二步是执行，执行就是操作一类的。
- JavaScript变量有创建(create)、初始化(initialize) 和赋值(assign)三个阶段。变量只要在初始化之后才能访问，否则就会报错。
- var 是函数作用域，即function内的变量不可以在function外访问到；var 会把变量创建和初始化过程提升到函数顶部。
- let、const是块级作用域，即{}内的变量不可以在{}外访问到。let、const只提升了创建过程。
- const 和 let 只有一个区别，就是const只有创建、初始化，没有赋值过程。
- function 的创建、初始化、赋值都被提升了。

#### var 声明的「创建、初始化和赋值」过程
```
function fn(){
  var x = 1
  var y = 2
}
fn()
```
在执行 fn 时，会有以下过程：
- 进入 fn，为 fn 创建一个环境。
- 找到 fn 中所有用var声明的变量，在这个环境中「创建」这些变量。
- 将这些变量「初始化」为 undefined。
- 开始执行代码
- x = 1 将 x 变量「赋值」为 1
- y = 2 将 y 变量「赋值」为 2

也就是说 var 声明会在代码执行之前就将「创建变量，并将其初始化为 undefined」。

#### let 声明的「创建、初始化和赋值」过程
```
{
  let x = 1
  x = 2
}
```
 {} 里面的过程:
- 找到所有用 let 声明的变量，在环境中「创建」这些变量
- 开始执行代码（注意现在还没有初始化）
- 执行 x = 1，将x「初始化」为1（这并不是一次赋值，如果代码是 let x，就将 x 初始化为 undefined）
- 执行 x = 2，对 x 进行「赋值」



### 函数提升
- 函数提升在变量提升之上。
- js中创建函数有两种方式：函数声明式和函数字面量式。只有函数声明才存在函数提升。如:
```JavaScript
console.log(f1); // function f1() {}   
console.log(f2); // undefined  
function f1() {}
var f2 = function() {}
```
####  function 声明的「创建、初始化和赋值」过程
```
fn2()
function fn2(){
  console.log(2)
}
```
JS 引擎会有一下过程：
- 找到所有用 function 声明的变量，在环境中「创建」这些变量。
- 将这些变量「初始化」并「赋值」为 function(){ console.log(2) }。
- 开始执行代码 fn2()

也就是说function声明会在代码执行之前就「创建、初始化并赋值」。
`

### 什么是闭包（closure），为什么要用它？
闭包是指有权访问另一个函数作用域中变量的函数，创建闭包的最常见的方式就是在一个函数内创建另一个函数，通过另一个函数访问这个函数的局部变量,利用闭包可以突破作用链域，将函数内部的变量和方法传递到外部。

**闭包的特性**：
1. 函数内再嵌套函数
2. 内部函数可以引用外层的参数和变量
3. 参数和变量不会被垃圾回收机制回收
```javascript
//li节点的onclick事件都能正确的弹出当前被点击的li索引
  <ul id="testUL">
     <li> index = 0</li>
     <li> index = 1</li>
     <li> index = 2</li>
 </ul>
 <script type="text/javascript">
 var nodes = document.getElementsByTagName("li");
 for(i = 0;i<nodes.length;i+= 1){
    nodes[i].onclick = (function(i){
        return function() {
            console.log(i);
        } //不用闭包的话，值每次都是3
    })(i);
 }
 </script>
```
- 执行say667()后，say667()闭包内部变量会存在,而闭包内部函数的内部变量不会存在。
- 使得Js的垃圾回收机制GC不会收回say667()所占用的资源。
- 因为say667()的内部函数的执行需要依赖say667()中的变量。

```javascript
function say667() {
 // 闭包内的局部变量
 var num = 666;
 var sayAlert = function() {
 	alert(num);
 }
 num++;
 return sayAlert;
}

var sayAlert = say667();
sayAlert()//执行结果应该弹出的667
```



## 其他
### iframe有那些缺点？
- iframe会阻塞主页面的Onload事件；
- 搜索引擎的检索程序无法解读，不利于SEO;
- iframe和主页面共享连接池，而浏览器对相同域的连接有限制，所以会影响页面的并行加载。
- 使用iframe之前需要考虑这两个缺点。如果需要使用iframe，最好是通过javascript动态给iframe添加src属性值，这样可以绕开以上两个问题。



### 我们给一个dom同时绑定两个点击事件，一个用捕获，一个用冒泡。会执行几次事件，会先执行冒泡还是捕获？
[分析文章](https://blog.csdn.net/u013217071/article/details/77613706)
- 按照W3C的标准，无论是冒泡事件还是捕获事件，元素都会先执行捕获阶段。
- 绑定在被点击元素的事件是按照代码顺序发生，其他元素通过冒泡或者捕获“感知”的事件。  
- 所有事件的顺序是：其他元素捕获阶段事件 -> 本元素代码顺序事件 -> 其他元素冒泡阶段事件 。


### 事件是什么？IE与火狐的事件机制有什么区别？ 如何阻止冒泡？
 1. 我们在网页中的某个操作（有的操作对应多个事件）。例如：当我们点击一个按钮就会产生一个事件。是可以被 JavaScript 侦测到的行为。
 2. 事件处理机制：IE是事件冒泡、Firefox同时支持两种事件模型，也就是：捕获型事件和冒泡型事件；
 3. ev.stopPropagation();（旧ie的方法 ev.cancelBubble = true;）


### 回调，.call() 和 .apply() 的区别



### html5新特性

### es6新特性

### 事件节流、函数防抖