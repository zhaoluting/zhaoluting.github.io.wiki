## vue与react
### 两者比较
**相似之处：**
- 都是JavaScript的UI框架，提供了响应式 (Reactive) 和组件化 (Composable) 的视图组件，专注于创造前端的富应用，将注意力集中保持在核心库，只有框架的骨架，其他的功能如路由、状态管理等是框架分离的组件。
- 都使用了虚拟DOM(Virtual DOM，映射真实DOM的JavaScript对象)，但在实现上有点不同：
    - Vue宣称可以更快地计算出Virtual DOM的差异，这是由于它在渲染过程中，会跟踪每一个组件的依赖关系，不需要重新渲染整个组件树。
    - 对于React，每当应用的状态被改变时，全部子组件都会重新渲染。当然，可以通过shouldComponentUpdate这个生命周期方法来进行控制，但Vue将此视为默认的优化。
- 都有自己的构建工具，可以快速搭建开发环境。React可以使用Create React App (CRA)，而Vue对应的则是vue-cli和vue/cli。
- 组件之间的通信都采用单向数据流(自上而下)。这是为了组件间更好的解耦，在开发中可能有多个子组件依赖于父组件的某个数据，假如子组件可以修改父组件数据的话，一个子组件变化会引发所有依赖这个数据的子组件发生变化，所以不推荐子组件修改父组件的数据，直接修改props会抛出警告。

**不同之处：**
1. react需要关注避免不必要子组件的重渲染，而vue可以不必关注此类优化
   - 在react中，当某组件的状态发生变化时，会以此组件为根，重新渲染整个组件子树。所以需要使用pureComponent或shouldComponentUpdate手动优化
   - 在vue中，组件依赖在渲染过程中自动追踪（响应式数据），所以系统能准确知道哪个组件需要重渲染
2. react中，所有组件的渲染功能都依靠JSX，而JSX是使用XML语法编写的JavaScript的语法糖。而Vue是把所有html、css、js组合到一起，用各自的处理方式
3. react是单向数据流，而vue是双向数据绑定
4. react需要调用setState进行状态的修改，而vue可直接修改数据，从而派发视图更新
5. react是mvc模式，而vue是mvvm模式，vm表示的是vue实例
6. react可使用HOC（高阶组件）进行扩展，而vue可使用mixin进行组件的扩展

- **尤雨溪 vs Facebook**
  - React由Facebook维护，大厂背书，生态稳定也更加繁荣。
  - vue是属于个人的团队项目，规模和Facebook没得比。
- **Templates模板 vs JSX**
  - Vue鼓励你去写近似常规HTML的模板，易学易懂，易升级。
  - React推荐JSX（使用XML语法编写JS的一种语法糖）。React推崇的是函数式编程，可以使用完整的js功能来构建视图页面，如使用临时变量、JS自带的流程控制等等，控制性、扩展性更强，最常用的转换器是 Babel。
- **对象属性 vs 状态管理**
  - Vue中数据由data属性进行管理，不需要使用如setState()之类的方法去改变它的状态，在Vue对象中，data参数就是应用中数据的保存者。
  - 状态(state)是React中非常关键的概念，state对象在React应用中是不可变的，需要使用setState()方法去更新状态。
- **MVVM vs MVC**
  - view（视图）、controller（控制器，实现业务逻辑，数据的增删改查）、model（模型，用于定义数据结构）、ViewModel（VM，视图View的模型、映射和显示逻辑，充当观察者）
  - **MVC**：view传送指令到controller => controller完成业务逻辑后要求model改变状态 => model将新的数据发送到view，用户得到反馈。
  - **MVVM**：本质上是M-V-C-VM，是在MVC的基础上增加了一层VM，只不过C变弱了，被并入到M概念中。VM用于分离V和M，并且让用户避免由于直接操V层的DOM而带来的繁琐和效率低下，MVVM使开发更高效，结构更清晰，增加代码的复用性。
  - Vue类似于MVVM框架。很多人认为React是MVC中的V（视图）。
- **选择React的原因**
  - 更适合大型应用和更好的可测试性
  - 同时适用于Web端和原生APP的框架
  - 更大的生态系统，更多的支持和好用的工具
- **选择vue的原因**
  - 模板和渲染函数的弹性选择
  - 简单的语法和项目配置
  - 更快的渲染速度和更小的体积


### 虚拟DOM
- 虚拟 DOM (VDOM)是真实 DOM 在内存中的表示，UI 的表示形式保存在内存中，并与实际的 DOM 同步。
- **优点：**
  - **保证性能下限**：框架的虚拟 DOM 需要适配任何上层 API 可能产生的操作，一些 DOM 操作的实现必须是普适的，所以性能并不是最优，但至少可以保证性能下限；
  - **无需手动操作 DOM**：不再需要手动操作 DOM，只需写好View-Model的代码逻辑，框架会根据虚拟DOM和数据双向绑定，以可预期的方式更新视图，极大提高开发效率；
  - **跨平台**：虚拟DOM本质上是 JavaScript 对象，而 DOM 与平台强相关，相比之下虚拟DOM可以进行更方便地跨平台操作，例如服务器渲染、weex 开发等等。
- **缺点:**
  - **无法进行极致优化**：虽然虚拟 DOM + 合理的优化，足以应对绝大部分应用的性能需求，但在一些性能要求极高的应用中虚拟 DOM 无法进行针对性的极致优化。
- **实现原理：**
  - 用JavaScript对象模拟真实DOM树，对真实DOM进行抽象；
  - vue中的diff算法由patch方法实现。
  - diff算法：比较两棵虚拟DOM树的差异；
  - pach算法：将两个虚拟DOM对象的差异应用到真正的DOM树。

#### react/vue列表循环为什么要使用key
> 列表循环需要加:key="唯一标识"，唯一标识可以是item里面id、index(不推荐)等。

本质原因是diff算法，vue和react的虚拟DOM的Diff算法大致相同，核心是基于两个假设：
- 两个相同的组件产生类似的DOM结构，不同的组件产生不同的DOM结构。
- 同一层级的一组节点，他们可以通过唯一的id进行区分。  
基于以上这两点假设，使得虚拟DOM的Diff算法的复杂度从O(n^3)降到了O(n)。

**key的作用：**
- 更准确：带 key可以避免就地复用的情况，会更加准确。
- 更快速：利用 key 的唯一性生成 map 对象来获取对应节点，比遍历方式更快：

## vue
参考[Vue.js](https://cn.vuejs.org/)、[20+Vue面试题整理](https://juejin.cn/post/6844904084374290446)

### vue2.x生命周期
> 推荐在 created 钩子函数中调用异步请求，一来能更快获取到服务端数据，二来ssr 不支持beforeMount、mounted钩子函数；在 mounted中可以访问操作 DOM。

- **第一阶段：创建**
  - **beforecreate**：在实例初始化之后，数据观测(data observer，开始监控Data对象数据变化)和初始化事件(init event，Vue内部初始化事件)之前被调用。这个阶段的时候data和method都是拿不到的。
  - **created**：在实例已经创建完成之后被调用。实例已完成以下的配置：数据观测、属性和方法的运算、event事件回调。挂载阶段尚未开始，$el 属性不可见。这个方法中可以调用实例数据和实例方法、调用setTimeout，setInterval或发送AJAX请求等操作。
- **第二阶段：挂载**
  - **beforeMount**：在挂载开始之前被调用。相关的render函数首次被调用。实例已完成以下的配置：编译模板，把data里面的数据和模板生成html。注意此时还没有挂载html到页面上。
  - **mounted**：在el 被新创建的 vm.$el 替换，并挂载到实例上去之后调用。实例已完成以下的配置：用上面编译好的html内容替换el属性指向的DOM对象。此时模板中的html渲染到了html页面中，此时一般可以做一些Ajax操作。注意mounted只会执行一次。
- **第三阶段：更新**
  - **beforeUpdate**：在数据更新之前调用，发生在虚拟DOM重新渲染和打补丁之前。可以在该钩子中进一步地更改状态，不会触发附加的重渲染过程。
  - **updated**：在由于数据更改导致的虚拟DOM重新渲染和打补丁之后调用。调用时，组件DOM已经更新，所以可以执行依赖于DOM的操作。然而在大多数情况下，应该避免在此期间更改状态，因为这可能会导致更新无限循环。该钩子在服务器端渲染期间不被调用。
- **第四阶段：销毁**
  - **beforeDestroy**：在实例销毁之前调用。实例仍然完全可用。
  - **destroyed**：在实例销毁之后调用。调用后，所有的事件监听器会被移除，所有的子实例也会被销毁。该钩子在服务器端渲染期间不被调用。


### vue 父子组件的生命周期顺序
- **加载渲染过程**：  
  - 同步引入:
    - `import Page from '@/components/page'`
    - 父组件的beforeCreate、created、beforeMount --> 所有子组件的beforeCreate、created、beforeMount、mounted --> 父组件的mounted
  - 异步引入: 
    - `const Page = () => import('@/components/page')`
    - 父组件的beforeCreate、created、beforeMount、mounted --> 子组件的beforeCreate、created、beforeMount、mounted
- **子组件更新过程**：父beforeUpdate->子beforeUpdate->子updated->父updated
- **父组件更新过程**：父beforeUpdate->父updated
- **销毁过程**：父beforeDestroy->子beforeDestroy->子destroyed->父destroyed

#### Vue中methods(方法)、computed(计算属性)、watch(侦听器)的区别
- **watch和computed**：都是以Vue的依赖追踪机制为基础的，都是基于watcher实现的，希望在依赖数据发生改变的时候，被依赖的数据根据预先定义好的函数，发生“自动”的变化。 
  - computed具有缓存特性，默认不执行，只有当取值时执行，内部依靠dirty变量实现缓存。
  - watch默认会执行一次，属性值变化后触发回调函数。
  - watch擅长处理的场景：一个数据影响多个数据；computed擅长处理的场景：一个数据受多个数据影响。
- **methods和computed**：我们可以将同一函数定义为一个方法而不是一个计算属性。两种方式的最终结果确实是完全相同的。然而，不同的是：
  - 计算属性是基于它们的依赖进行缓存的。只在相关依赖发生改变时它们才会重新求值。
  - 相比之下，每当触发重新渲染时，调用方法将总会再次执行函数。
- **总结**：优先考虑使用computed，当需要在数据变化时执行异步或开销较大的操作时使用watch。当不希望有缓存时使用methods。

**Computed工作流程**
```javascript
var vm = new Vue({
  el: '#example',
  data: {
    message: 'Hello'
  },
  computed: {
    // a computed getter
    reversedMessage: function () {
      // `this` points to the vm instance
      return this.message.split('').reverse().join('')
    }
  }
})
```
- data 属性初始化 getter setter。
- computed 计算属性初始化，提供的函数将用作属性vm.reversedMessage的 getter。
- 当首次获取reversedMessage计算属性的值时，设置Dep.target指向reversedMessage的watcher，Dep 开始依赖收集。
- 在执行 message getter 方法时，如果 Dep 处于依赖收集状态，则判定 message 为 reversedMessage 的依赖，并建立依赖关系。
- 当 message 发生变化时，根据依赖关系，触发 reverseMessage 的重新计算。

### 指令 (Directives) 
- 指令是带有`v-`前缀的特殊特性。指令特性的值预期是单个JavaScript表达式(v-for是例外)。指令的职责是：当表达式的值改变时，将其产生的连带影响响应式地作用于DOM。
- **v-for**：不建议和v-if连用，因为v-for优先级比v-if高，会造成性能问题，推荐使用计算属性优化。
- **v-on**：绑定事件监听器，缩写`@`。
- **v-bind**：动态地绑定一个或者多个attribute，或一个组件prop到表达式。缩写`:`

**自定义指令原理**
1. 在生成 ast 语法树时，遇到指令会给当前元素添加 directives 属性
2. 在编译的codegen生成可执行代码过程中，通过genDirectives函数，生成指令代码
3. 在执行render function之后，生成vnode，将directives属性放置于vnode的data属性中
4. 在patch前，会将指令的各个钩子收集存储于cbs属性中，并在patch过程中调用对应的钩子执行
5. 当执行指令对应钩子函数时，调用对应指令定义的方法执行


#### vue中的v-if和v-show
- `v-if`是“真正”的条件渲染，因为它会确保在切换过程中条件块内的事件监听器和子组件适当地被销毁和重建；也是惰性的，如果在初始渲染时条件为假，则什么也不做——直到条件第一次变为真时，才会开始渲染条件块。
- `v-show`不管初始条件是什么，元素总是会被渲染，并且只是简单地基于 CSS  属性 display进行切换。
- **总结**：一般来说，`v-if`有更高的切换开销，而`v-show`有更高的初始渲染开销。因此，如果需要非常频繁地切换，则使用`v-show`较好；如果在运行时条件很少改变，则使用`v-if`较好。

#### vue中的v-model
`v-model`是个实现双向绑定的指令，事实上是一个语法糖，就是传进去一个参数`:value`，监听一个事件`@input`。
```html
<input v-model="searchText">
<!--两者等价于-->
<input
  v-bind:value="searchText"
  v-on:input="searchText = $event.target.value"
>
```
[在组件上使用-v-model](https://cn.vuejs.org/v2/guide/components.html#在组件上使用-v-model)
```html
<custom-input v-model="searchText"></custom-input>
<!--将其 value 特性绑定到一个名叫 value 的 prop 上-->
<!--在其 input 事件被触发时，将新的值通过自定义的 input 事件抛出-->
Vue.component('custom-input', {
  props: ['value'],
  template: `
    <input
      v-bind:value="value"
      v-on:input="$emit('input', $event.target.value)"
    >
  `
})

```


#### .sync修饰符
主要用于组件间的双向通信。  
值 ==> (接收数据) 事件(emit) => (传播数据)

```javascript
// 子组件手动emit事件 => 这就是一个传播值得过程
this.$emit('update:title', newTitle)
```
```html
<!-- 父组件接收 -->
<!-- 1 -->
<text-document v-bind:title="doc.title" v-on:update:title="doc.title = $event"></text-document>
<!-- 2简写 -->
<text-document :title.sync="doc.title"></text-document>
```
这样得设计很大得提高了组件得可维护性和扩展性。使得组件之间得通讯非常得清除，降低了很大得维护成本。


### keep-alive
有的项目大部分组件是没必要多次渲染的，所以Vue提供了一个内置组件keep-alive来缓存组件内部状态，避免重新渲染。
- **缓存动态组件**：`<keep-alive>`包裹动态组件时，会缓存不活动的组件实例，而不是销毁它们，此种方式并无太大的实用意义。
- **缓存路由组件**：使用keep-alive可以将所有路径匹配到的路由组件都缓存起来，包括路由组件里面的组件，keep-alive大多数使用场景就是这种。
- keep-alive对应两个钩子函数`activated`和 `deactivated`，当组件被激活时，触发钩子函数`activated`，当组件被移除时，触发钩子函数`deactivated`。
- 内部采用LRU（最近最少使用）淘汰缓存算法来控制最大缓存数量，优先淘汰最近没有被访问到的数据。

**原理**
- keep-alive是Vue的内置组件，也是个抽象组件（在组件实例建立父子关系时，会被忽略）。在组件的render渲染方法中，会根据include和exclude判断是否需要缓存
  - 如果不缓存，则直接返回vnode
  - 如果需要缓存，则判断是否命中缓存，如果命中缓存，则从缓存中拿vnode的组件实例，否则，将vnode设置进缓存cache中。
  - 最后会设置vnode.data.keepAlive为true
- 在组件渲染过程中
  - 首次渲染，除了在keep-alive中建立缓存，和普通组件的渲染没有区别。
  - 缓存渲染
    - 在dom diff之前会执行prepatch钩子函数，因为keep-alive支持slot，所以会对slots做重新解析，从而触发$forceUpdate逻辑，也就是触发keep-alive的render方法。
    - 接着又会执行patch过程，因为vnode的实例存在且keepAlive为true，所以在init的钩子函数里不会再执行mount过程
    - 在isReactivated为true的情况下，还会执行reactivateComponent方法，把缓存的DOM对象直接插入到目标元素中，完成数据更新下的渲染过程

### 复用大法Mixin(混入)
混入就是把一个vue对象混入到另一个vue实例中。在被混入的组件和混入中共享this，最终合并为一个Vue组件。这样就大大的提高了模块间的可复用性。通用的data以及methods我们只需要在mixins中声明，在组件中直接就可以调用了。
```javascript
// 定义一个混入对象
var myMixin = {
  created: function () {
    this.hello()
  },
  methods: {
    hello: function () {
      console.log('hello from mixin!')
    }
  }
}
// 定义一个使用混入对象的组件
var Component = Vue.extend({
  mixins: [myMixin]
})
var component = new Component() // => "hello from mixin!"
```
- **需要注意：**
  - 混入对象的声明周期会并入组件的周期，而且要早于组件的钩子运行。
  - 当组件的数据对象和混入对象的数据对象重复的时候，组件的数据对象优先。
  - 大部分的情况下我们是使用局部混入的，在组件的mixins数组中声明就是传统的局部混入。
  - Vue也为我们提供了全局混入，但是一旦使用了全局的混入，就会影响到之后创建的所有的Vue实例。
- **执行顺序：**
  - 全局混入：按注册的顺序依次执行
  - 局部注册混入：按mixins数组里声明的顺序依次执行
  - 最后执行组件options里的钩子
- **mixin原理：**mixin合并过程主要是在mergeOptions函数中，也就是相当于是options的合并。
options合并过程中，针对不同key，有着不同的合并策略，共分为三种类型：
  - 替换型：props、methods、inject、computed
  - 合并型：data
  - 队列型：生命周期钩子函数，先进先出

### mixins、extends、Vue.extend、Vue.component之间的关系
> Vue.extend和Vue.component是为了创建构造器和组件;  
mixins和extends是为了拓展组件;

- Vue.component将通过Vue.extend生成的扩展实例构造器注册为一个全局组件,参数可以是Vue.extend()扩展的实例,也可以是一个对象(会自动调用extend方法);
- Vue.extend可以创建、扩展Vue构造器，从而用预定义选项创建可复用的组件构造器。
- mixins和extends都可以理解为继承，将在 Vue.extend() 里最终选择使用相同的选项合并逻辑合并。
    - mixins接收对象数组（可理解为多继承）；
    - extends接收的是对象或函数（可理解为单继承）；
- extend,extends和mixins都是通过选项对象合并策略进行合并的。差异优先级不同：extend > extends > mixins。如果是简单的扩展组件功能,三个方式都可以达到目的。


### Vue 数组和对象更新后页面 DOM 不更新
Vue监听不到深层次的对象属性或者数组值的改变：
- 当使用索引直接改变或者设置一个项时，例如：`vm.items[index] = newvalue`
- 当修改数组的长度时，例如：`vm.items.lenght = newValue`
- 对象属性的添加或删除

**原因**：`Object.defineProperty` 本身可以监控到数组下标的变化，但是 Vue 在性能 / 体验的性价比考虑下放弃了这个特性。

**数组更新解决方法**：
```javascript
var vm = new Vue({
  data: {
    items: ['a', 'b', 'c']
  }
})
vm.items[1] = 'x' // 不是响应性的
vm.items.length = 2 // 不是响应性的

// 方法一：Vue.set
Vue.set(vm.items, indexOfItem, newValue)
// 方法二：全局方法 Vue.set 的一个别名
vm.$set(vm.items, indexOfItem, newValue)
// 方法三：Array.prototype.splice
vm.items.splice(indexOfItem, 1, newValue)
// 方法四：Array.prototype.splice
vm.items.splice(newLength)
```

**对象更新解决方法**：

```javascript
var vm = new Vue({
  data: {
    userProfile: {
      name: 'Anika'
    }
  }
})

// 方法一：Vue.set
Vue.set(vm.userProfile, 'age', 27)
// 方法二：全局方法 Vue.set 的一个别名
vm.$set(vm.userProfile, 'age', 27)
// 方法三：Object.prototype.assign
vm.userProfile = Object.assign({}, vm.userProfile, {
  age: 27,
  favoriteColor: 'Vue Green'
})
```

### 组件中 data 为什么是一个函数
> 为什么组件中的 data 必须是一个函数，然后 return 一个对象，而 new Vue 实例里，data 可以直接是一个对象？

因为组件是用来复用的，且 JS 里对象是引用关系，如果组件中 data 是一个对象，那么这样作用域没有隔离，子组件中的 data 属性值会相互影响，如果组件中 data 选项是一个函数，那么每个实例可以维护一份被返回对象的独立的拷贝，组件实例之间的 data 属性值不会互相影响；而 new Vue 的实例，是不会被复用的，因此不存在引用对象的问题。

### Vue 组件通信
- **父子组件通信**
  - props / `$emit`
  - ref 与 `$parent` / `$children` 
  - Vuex
  - EventBus（`$emit` / `$on`）：
- **隔代组件通信**
  - `$attrs` / listeners
  - provide / inject 
  - Vuex
  - EventBus（`$emit` / `$on`）
- **兄弟组件通信**
  - Vuex
  - EventBus（`$emit` / `$on`）
- **EventBus**：通过创建一个全局的Vue 实例作为中央事件总线（事件中心）来触发事件和监听事件，从而实现任何组件间的通信，包括父子、隔代、兄弟组件。


#### Vuex
- 参考：[官网](https://vuex.vuejs.org/zh/)
- Vuex 是一个专为 Vue.js 应用程序开发的状态管理模式。每一个 Vuex 应用的核心就是 store（仓库）。“store” 基本上就是一个容器，它包含着你的应用中大部分的状态 ( state )。
- Vuex 的状态存储是响应式的。当 Vue 组件从 store 中读取状态的时候，若 store 中的状态发生变化，那么相应的组件也会相应地得到高效更新。
- 改变 store 中的状态的唯一途径就是显式地提交  (commit) mutation。这样使得我们可以方便地跟踪每一个状态的变化。
- Vuex的原理是通过`new Vue`产生实例，达到响应式数据变化的目的。
- abstract模式：是使用一个不依赖于浏览器的浏览历史虚拟管理后端。不在浏览器的环境下，会自动切换成abstract模式，适用于在原生端和nodejs中使用。原理是使用一个数组stack模拟浏览器历史记录栈的功能。
- 用户 --dispatch--> action --commit--> mutation --change--> state --触发--> 页面的更新

**主要包括以下几个模块：**
- **State**：定义了应用状态的数据结构，可以在这里设置默认的初始状态。
- **Getter**：允许组件从 Store 中获取数据，mapGetters 辅助函数仅仅是将 store 中的 getter 映射到局部计算属性。本质上是个computed。
- **Mutation**：是唯一更改 store 中状态的方法，且必须是同步函数。要唤醒一个mutation handler，你需要以相应的type调用`store.commit`方法。
- **Action**：用于提交 mutation，而不是直接变更状态，可以包含任意异步操作。Action 通过`store.dispatch`方法触发。
- **Module**：允许将单一的 Store 拆分为多个 store 且同时保存在单一的状态树中。

**实现原理：**
- install过程中：会混入beforeCreate，执行$store指向options中初始化的store对象
- 在store的实例化过程中，会调用moduleCollection类构件模块树，以及执行installModule方法递归遍历每个模块，进行各模块的getters，mutations，actions初始化
- 之后会进行state与getters关联的搭建，利用vue的computed属性实现，通过在内部实例化一个Vue，在data中设置$$state以及通过将getters方法设置为computed。在Store类中，设置state的get方法，指向store._vm.$$state。以此实现state与getters的关联

#### vue-router
- 单页应用SPA路由描述的是URL与UI之间的映射关系。这种映射是单向的，在无需刷新页面的情况下URL变化引起UI更新。
- 两种实现方式：
  - **hash**：hash是URL汇总hash（#）及后面的部分，常用作锚点在页面内进行导航。通过hashchange事件可以监听URL的变化。
  - **history**：History（HTML API）接口允许操作浏览器的曾经在标签页或者框架里访问的会话历史记录，提供了pushState和replaceState两个改变URL的path不会引起页面刷新的方法。
- 钩子
  - 全局前置守卫：router.beforeEach 
  - 全局解析守卫：router.beforeResolve 
  - 全局后置钩子：router.afterEach 
  - 路由独享守卫：beforeEnter 
  - 组件内守卫：beforeRouteEnter、beforeRouteUpdate、beforeRouteLeave
- params和query：
  - query: `/router?id=123`，接收参数`this.$route.query.id`，相当于get请求
  - params：`/router/:id`，接受参数`this.$route.params.id`，相当于post请求
- 添加新路由`router.addRoutes(routes)`，原理是：
  - addRoutes方法中，主要调用了matcher.addRoutes方法，而addRoutes方法实际只调用了createRouteMap方法。
  - 这个方法中，主要是根据传入的配置信息，构建路由映射表和名称映射表，创建各个路由的Record对象
- **原理**：通过混入beforeCreate实现，路由的绑定和监听操作。初始化router。调用Vue工具类方法defineReactive，当router发生改变时，页面能及时响应更新。最后通过registerInstance来实现对router-view的挂载操作。
- 动态路由配置

### vue3.0的更新
[值得注意的新特性](https://v3.cn.vuejs.org/guide/migration/introduction.html)

<img src="https://v3.cn.vuejs.org/images/lifecycle.svg" width="300"/>
[composition api实现原理](https://blog.csdn.net/u014046352/article/details/115668684)

## 双向绑定原理
参考：[剖析Vue原理&实现双向绑定MVVM](https://segmentfault.com/a/1190000006599500)  
目前几种主流的mvc(vm)框架都实现了单向数据绑定，而我所理解的双向数据绑定无非就是在单向绑定的基础上给可输入元素（input、textare等）添加了input/change事件，来动态修改model和 view，并没有多高深。所以无需太过介怀是实现的单向或双向绑定。


**Object.defineProperty VS Proxy**  
[实现双向绑定Proxy比defineproperty优劣如何?](https://www.jianshu.com/p/2df6dcddb0d7)

1. Object.defineProperty（ES5）的特点：
   - 只能劫持对象的属性直接修改，需要深度遍历，且新增属性时需要重新遍历对象来对其新增属性进行劫持。
   - 无法监控到数组下标的变化，当监控数组数据对象时，实质上是监控数组地址，地址不变就不会被监测到。
   - 兼容性好，支持 IE9。
2. Proxy（ES6）的特点：
   - Proxy是直接代理对象，不需要遍历，也不需要像vue2.x那样进行 hack。
   - proxy可以直接监听对象而非属性，也可以直接监听数组的变化。
   - Proxy 返回的是一个新对象，可以只操作新的对象达到劫持目的，而Object.defineProperty只能遍历对象属性直接修改。
   - proxy的拦截方法比Object.defineProperty多，比如apply、ownKey、has、deleteProperty等。
   - 作为新标准，浏览器厂商势必会对其进行持续优化。
   - 兼容性是块硬伤，目前还没有完整的 polyfill 方案，也是vue2.x没有采用的原因。


**实现数据绑定的做法有大致如下几种：**
- **发布者-订阅者模式(backbone.js)**: 一般通过sub, pub的方式实现数据和视图的绑定监听，更新数据方式通常做法是`vm.set('property',value)`。
- **脏值检查(angular.js)**:通过脏值检测的方式比对数据是否有变更，来决定是否更新视图，最简单的方式就是通过`setInterval()`定时轮询检测数据变动，angular只有在指定的事件触发时进入脏值检测，大致如下：DOM事件、XHR响应事件、浏览器Location变更事件、Timer事件、执行digest()或apply()。
- **数据劫持(vue.js)**:vue.js则是采用数据劫持结合发布者-订阅者模式的方式，通过Proxy或`Object.defineProperty`（直接在一个对象上定义一个新属性，或者修改一个已经存在的属性，并返回这个对象）来劫持各个属性的setter、getter，在数据变动时发布消息给订阅者，触发相应的监听回调。

**vue2的双向绑定实现思路：**
vue原理上不支持双向绑定，v-model 只是通过监听 DOM 事件实现的语法糖。vue是数据劫持和观察者模式结合的一种数据绑定模式。

1. 实现一个数据监听器Observer，对数据对象的所有属性进行监听。Observer会将vue.data进行深度递归遍历，利用Object.defineProperty进行数据劫持，即都加上setter（数据变化时通知对应订阅者并触发更新）和getter（在dep队列中添加订阅者）。
2. 实现一个指令解析器Compile，主要功能是解析模板指令，将模板中的变量(如`{{}}`与`v-**`)替换成数据，生成AST抽象语法树，编译成Virtual Dom，渲染视图，并将每个指令对应的节点绑定更新函数，添加监听数据的订阅者。
3. 实现一个订阅者Watcher，作为连接Observer和Compile的桥梁。实例化Watcher时，强行触发属性定义的getter方法，从而在属性订阅器dep队列中添加当前watcher实例，当属性变动发出dep.notice()通知时，实例调用自身的update()方法，并触发Compile中绑定的回调，从而更新视图。
4. MVVM作为数据绑定的入口，整合Observer、Compile和Watcher三者，通过Observer来监听自身model数据变化，通过Compile来解析编译模板指令，最终利用Watcher搭起Observer和Compile之间的通信桥梁，达到数据变化 -> 视图更新、视图交互变化(input) -> 数据model变更的双向绑定效果。

**Vue3.x响应式数据原理：**
- Vue3.x改用Proxy替代Object.defineProperty。因为Proxy可以直接监听对象和数组的变化，并且有多达13种拦截方法。并且作为新标准将受到浏览器厂商重点持续的性能优化。
- 判断当前Reflect.get的返回值是否为Object，如果是则再通过reactive方法包装成proxy返回， 这样就实现了深度观测。
- 我们可以判断key是否为当前被代理对象target自身属性，也可以判断旧值与新值是否相等，只有满足以上两个条件之一时，才有可能执行trigger。


## vue性能优化
- **代码层面的优化**
  - v-if和v-show区分使用场景
  - computed和watch区分使用场景
  - v-for遍历必须为item添加key，且避免同时使用v-if
  - 长列表性能优化：通过Object.freeze冻结对象，禁止Vue数据劫持，能减少组件初始化时间
  - 事件销毁
  - 图片资源懒加载
  - 路由懒加载
  - 第三方插件按需引入
  - 优化无限列表性能：使用虚拟列表
  - 服务端渲染SSR 或 预渲染
- **webpack层面的优化**
  - 对图片进行压缩
  - 减少es6转为es5的冗余代码
  - 提取公共代码
  - 模板预编译
  - 提取组件的CSS
  - 优化SourceMap
- **web技术优化**
  - 开启gzip压缩
  - 浏览器缓存
  - cdn使用
  - 使用chrome performance查找性能瓶颈



## 其他
- `$nextTick`：在下次DOM更新循环结束之后执行延迟回调。vue分别用Promise、Observe、setTimeout、setImmediate等方法定义了一个异步方法。
- **插件开发**：通过`Vue.use`来注册插件。如果插件是一个对象，必须提供install方法。如果插件是一个函数，它会被作为install方法。install方法调用时会将vue作为参数传入。
- **vite**：
  - 利用浏览器内置 ES Module 的支持(script 标签加上属性 type="module" 即可)，浏览器直接向 dev server 逐个请求各个模块，而不需要提前把所有文件打包。
  - 借助 esbuild 超快的编译速度把第三方库进行预构建，一方面将零散的文件打到一起，减少网络请求，另一方面全面转换为 ESM 模块语法，以适配浏览器内置的 ESM 支持。
- vue-loader：[官网](https://vue-loader.vuejs.org/zh/)


--- 

## react
参考：[React官网](https://zh-hans.reactjs.org/docs/getting-started.html)
### 基本概念
- **JSX**：一个JavaScript的语法扩展，抽象了React Element的创建过程，关注点分离。
- **props**：外部传入的数据参数，只读不可变，是纯函数。
- **state**：组件内部管理的数据，控制自身状态，可变。
- **无状态组件**：没有state。
- **受控组件**：包含表单的组件跟踪其状态中的输入值，在每次回调函数(例如`onChange`)触发时重新渲染组件，以这种方式由 React 控制其值的表单元素称为受控组件。
- **非受控组件**：表单数据将交由 DOM 节点来处理，使用ref从DOM节点中获取数据。
- **高阶组件HOC**：高阶组件是参数为组件，返回值为新组件的纯函数。不会修改传入的组件，也不会使用继承复制其行为。
- **组件通信**：基于Props、Context跨层级通信、全局状态管理工具Redux。

### 小问题
- setState是异步还是同步：
  - setState只在合成事件和钩子函数中是“异步”的，在原生事件和setTimeout中是同步的。
  - 本身它的执行过程和代码都是同步的，只是合成事件和钩子函数的调用顺序在更新之前，导致在合成事件和钩子函数中没法立马拿到更新后的值，形成了所谓的“异步”。


### 生命周期
**第一阶段：挂载**
- `constructor()`：构造函数，最先被执行，通常在构造函数里初始化state对象或者给自定义方法绑定this。
- `static getDerivedStateFromProps()`：静态方法，会在render之前调用，并且在初始挂载及后续更新时被调用。它应返回一个对象来更新state，如果返回null则不更新任何内容。
- `render()`：纯函数，只返回需要渲染的东西，不应该包含其他业务逻辑，可以返回原生DOM、React组件、Fragment、Portals、字符串和数字、Boolean和null等内容。
- `componentDidMount()`：组件装载之后调用，此时我们可以获取到DOM节点并操作。


**第二阶段：更新**
- `static getDerivedStateFromProps()`：同挂载阶段的getDerivedStateFromProps。
- `shouldComponentUpdate()`：有nextProps和nextState两个参数，表示新的属性和变化之后的state。返回一个布尔值，默认返回true，表示会触发重新渲染，false则表示不重新渲染。通常用此来优化性能。
- `render()`：同挂载阶段的render。
- `getSnapshotBeforeUpdate()`：在最近一次渲染输出（提交到 DOM 节点）之前调用。它使得组件能在发生更改之前从 DOM 中捕获一些信息（例如，滚动位置）。此生命周期方法的任何返回值将作为参数传递给`componentDidUpdate()`。
- `componentDidUpdate()`：会在更新后会被立即调用。首次渲染不会执行此方法。


**第三阶段：销毁**
- `componentWillUnmount()`：会在组件卸载及销毁之前直接调用。在此方法中执行必要的清理操作，例如，清除 timer，取消网络请求或清除在 componentDidMount() 中创建的订阅等。

**错误处理**
- `static getDerivedStateFromError()`：此生命周期会在后代组件抛出错误后被调用。 它将抛出的错误作为参数，并返回一个值以更新 state。
- `componentDidCatch()`：此生命周期在后代组件抛出错误后被调用。接收error（抛出的错误）、info（包含有关组件引发错误的栈信息）两个参数。


**废弃的生命周期**
- `UNSAFE_componentWillMount()`（挂载）：在首次渲染之前，组件初始化时调用，整个生命周期只调用一次，此时可以修改state。
- `UNSAFE_componentWillReceiveProps()`（更新）：在组件接收到一个新的 prop (更新后)时被调用，可以在该函数中对state作一些处理。这个方法在初始化render时不会被调用。
- `UNSAFE_componentWillUpdate()`（更新）：组件初始化时不调用，只有在组件将要更新、在 render 渲染之前才调用。


### Redux
Redux是一个可预测化的JavaScript状态管理容器。
**三大原则**
- **单一可信来源**：整个应用程序的状态存储在单个存储区中的对象 / 状态树中。单一状态树使我们能更容易地跟踪历史更改，更方便地调试或检查应用程序。
- **state是只读的**：更改state的唯一方法是触发action。action是描述更改的普通 JS 对象。就像state是数据的最小表示一样，action是数据更改的最小表示。
- **使用纯函数更改**：为了确认action是如何转换状态树的，你需要纯函数。纯函数是返回值仅取决于其参数值的函数。

**组件构成**
1. **Action** – 用来描述发生了什么事情的对象
2. **Reducer** –  根据操作的类型确定需要执行哪种更新，然后返回新的值
3. **Store** – 保存应用程序的整个状态/对象树，并提供一些方法来访问状态、调度操作和注册侦听器
4. **View** – 只显示 Store 提供的数据。


### Mixin
使用ES6 class定义的组件已经不支持Mixin了，因为使用Mixin的场景都可以用组合组件这种模式来做到。目前不建议在react中使用Mixin。

*Mixin的缺陷：*
- 组件与mixin之间存在隐式依赖，隐式依赖导致依赖关系不透明，维护和理解成本迅速攀升；
- 多个Mixin之间可能出现冲突，比如定义了相同的state字段；
- Mixin倾向于增加更多状态，降低了应用的可预测性，导致复杂度剧增；

*HOC相比Mixin的优势*
- HOC通过外层组件通过Props影响内层组件的状态，而不是直接改变，其state不存在冲突和互相干扰，降低了耦合度。
- 不同于Mixin的打平+合并，HOC具有天然的层级结构（组件树结构），这降低了复杂度。


### Hooks
- 允许在不编写类的情况下使用state和其他React特性；
- 可以从组件中提取有状态逻辑，就可以独立地测试和重用；
- 允许提取和重用跨多个组件通用的有状态逻辑，也而无需承担高阶组件或渲染 props 的负担；
- 函数式编程将那些跟数据计算无关的操作，都称为 "副效应" 。钩子（hook）就是 React 函数组件的副效应解决方案，用来为函数组件引入副效应。
- 使用规则：
  - 只能在函数最外层调用hook，不要在循环、条件判断或者子函数中调用。
  - 只能在react函数组件或自定义hook中调用hook，不要在其他JavaScript函数中调用。
- react hooks优点：
  - 简洁：解决了HOC和Render Props的嵌套问题
  - 解耦：更方便的把UI和状态分离
  - 组合：可以引用另外的Hooks形成新的Hooks
  - 函数友好：为函数组件而生，解决了类组件的几大问题（this指向容易错误、代码复用成本高、分割在不同声明周期中的逻辑使得代码难以理解和维护）
- react hooks缺点：
  - 写法上有限制，不能出现在条件和循环中，增加了重构成本；
  - 破坏了`PureComponent`、`React.memo`浅比较的性能优化效果（为了取最新的props和state每次render都要重新创建事件处函数）
  - 在闭包场景可能会引用到旧的state、props值（闭包陷阱）

**useEffect**
- useEffect是Hooks最重要的钩子之一，`useEffect()`是通用的副效应钩子 ，用于指定一个副效应函数。
- useEffect()的第二个参数是一个数组，指定了第一个参数（副效应函数）的依赖项。只有该变量发生变化时，副效应函数才会执行。如果第二个参数是一个空数组，就表明副效应参数没有任何依赖项，副效应函数这时只会在组件加载进入DOM后执行一次，后面组件重新渲染，就不会再次执行。
- 常见用途：获取数据、事件监听或订阅、改变DOM、输出日志

**react的useState和useEffect分别可以应用在哪些场景**
- useState：用于在函数组件中使用状态state，以及更新state
- useEffect：在函数组件中执行副作用操作，相当于react的componentDidMount、componentDidUpdate、componetWillUnmount生命周期。常见副作用：数据获取，设置订阅以及手动更改React组件中的DOM

### React Router
**定义**：React 路由是一个构建在 React 之上的强大的路由库，它有助于向应用程序添加新的屏幕和流。这使 URL 与网页上显示的数据保持同步。它负责维护标准化的结构和行为，并用于开发单页 Web 应用。

**优点：**
- 可以将 Router 可视化为单个根组件`<BrowserRouter>`，将特定的子路由`<route>`包起来。
- 无需手动设置历史值：在 React Router v4 中，我们要做的就是将路由包装在 `< BrowserRouter>` 组件中。
- 包是分开的：共有三个包，分别用于 Web、Native 和 Core，这使应用更加紧凑。


