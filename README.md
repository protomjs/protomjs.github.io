<br>
<br>
<h1 align="center">ProtoJS</h1>

<h4 align="center">类似VueJS的ProtoJS</h4>

<br>
<br>

<h5 align="center">Proto【 原型链 】。顾名思义：HTML的起点，也是HTML的终点。HTML最终生成的DOM本质上就是一个巨大的JS链式对象、编译器。</h5>

<h5 align="center">根据DOM从上自下逐个渲染解释。所以【 原型链 】就是一个巨大的关系型映射表。原型链最终跑在浏览器。由浏览器引擎解释执行。</h5>

<h5 align="center">ProtoJS　采用MVVM，虚拟dom，局部刷新技术，响应式设计。</h5>　

<br>
<br>

<h3 align="center">功能详情介绍</h3>

<br>

- 声明式渲染：通过模板中的指令控制 DOM。
- 响应式系统：通过代理属性来实现数据驱动的视图更新。
- 单页应用能力：内置路由和 HTTP 请求支持。
- 安全性：内置了解析器以防止非法的 JS 代码执行。

1. 头部信息与全局预处理 (Initial Script)

    _初始化脚本：
        在页面加载时立即执行（IIFE）。
        指令标准化：遍历 DOM 元素，将 Vue 风格的指令属性（如 v-if, @click, v-cloak）重命名为内部识别的属性名（如 if, click, vcloak），以便后续处理。
        样式注入：为 v-cloak 指令添加默认 CSS，防止组件未加载前闪烁。_

2. 核心组件类 Proto 

	_框架的基本单元，类似于 Vue 中的实例。_

    _构造函数 (constructor)：
        接收配置对象 \_object（包含 data, methods, el 等）。
        初始化数据 (\_data)，提取生命周期钩子 (\_created, \_init)。
        注册方法 (\_func)，将 methods 映射到实例上。
        调用 render 渲染视图，建立 VDOM (\_json_temp, renders)。
        绑定引用 (\_ref)，处理动态指令 (\_directive)。
        启动主循环 requestAnimationFrame(\_st\_out\_) 用于监听状态变化。
    数据处理：
        data()：将 options.data() 返回的对象平铺到实例属性中，方便模板访问。
        $watch()：使用 Object.defineProperty 实现简单的依赖观察，当属性变更时触发回调。
    生命周期：支持 created 和 onLoad 钩子。_

3. 模板编译系统 (Template Compiler) 

	_负责将 HTML 模板字符串转换为可执行的渲染函数。_

    _词法分析 (tokenize)：
        将模板字符串切分为 Tokens（文本、插值、标签开始/结束）。
        处理特殊指令：如 v-if, v-for, v-model, 事件绑定等。
    代码生成 (generateCodeFromTokens)：
        根据 Tokens 生成 JavaScript 代码片段。例如，遇到 {{ variable }} 会生成输出变量的代码；遇到 v-if 会生成条件判断语句。
        包含复杂的逻辑处理器（如 handleVIf, handleVFor, handleOnClick），用于构建带有指令属性的渲染代码。
    编译入口 (compile)：
        调用 tokenize 和 generateCodeFromTokens，最终封装成 new Function 形式的渲染函数。
        生成的代码在 with(data) 上下文中执行，模拟 Vue 2.x 的数据上下文行为。_

4. 虚拟 DOM 与渲染引擎 (Virtual DOM & Rendering)

    _基础构建符：
        h(tag, props, children)：创建虚拟节点 (VNode) 的工厂函数。
        text(str)：创建文本 VNode。
    真实 DOM 操作：
        createDom(vnode)：递归地将 VNode 转化为真实的 DOM 节点。
        renders(vnode, container)：清空容器并将新 DOM 插入（全量更新）。
        patch(...)：核心差异算法。对比新旧 VNode，只更新发生变化的部分（如属性变更、子节点增删替换），以提高性能。
    主更新循环 (\_st\_out\_)：
        利用 requestAnimationFrame 持续运行。
        检测事件统计标志 (event\_stats)，触发相应的事件处理函数 (events)。
        更新模型数据 (vmodel())，缓存状态。
        重新生成 VNode 并调用 patch 进行 DOM 修补。_

5. 路由系统 (Router)

    _RouterController 类：
        基于 Hash 路由 (window.location.hash) 实现前端 SPA 路由。
        维护路由表 (routes)，匹配路径参数。
        支持前置守卫 (beforeEach)。
        渲染目标组件到指定容器 (router-view)。
    Router 函数：快捷方式，用于初始化路由器并设置页面标题。_

6. 网络请求模块 (proRequest) 

	_封装了浏览器原生的 fetch API。_

    _功能：
        支持 GET, POST, PUT, DELETE 等方法。
        自动处理 URL 查询参数和 JSON Body。
        包含超时控制 (timeout)。
        支持拦截器 (interceptors)：允许在请求发送前或响应处理后修改数据。_

7. JS 词法解析器 (Parser Block)

    _用途：在该框架中，它被用于安全地解析和验证模板表达式。
        例如在 buildVNode 函数中，通过 parseModule 来检查模板内使用的 JavaScript 表达式是否合法。
    关键部分：
        TokenTypes / KeywordDescTable：定义关键字和符号的类型映射。
        Parser 类：执行实际的解析流程，包括词法扫描 (scanNumber, scanString, scanIdentifier) 和语法树构建。
        errorMessages：定义了解析错误提示。_

8. 辅助工具函数

    _HTML 处理：escapeHtml, decodeHtmlEntities 用于 XSS 防护和字符编码转换。
    DOM 转换：domToJson 将 DOM 树转为 JSON 对象，jsonToHFunction 将其转为 h 函数调用链。
    正则/标识符处理：大量的 Unicode 查找表和处理函数用于正确识别 JS 标识符（如 \_ 开头，Unicode 字符等）。_


<br>

<br>

<h3 align="center">ProtoJS 使用说明</h3>

<br>

1) 下载proto.js文件

```bash
git clone https:\/\/gitee.com/chuan_fu/protojs.git
```
或者：

```bash
git clone https:\/\/github.com/protomjs/protomjs.github.io.git
```

2) 引入proto.js

```javascript
import { Proto,__,ref,Router,query,pro } from "./proto.min.js"
```

<br>

| [H5演示地址](https://protomjs.github.io) |
|-----|

<br>

###### \_\_取代this，在methods的函数中调用全局属性，都需要使用\_\_而不是this

##### created() 生命周期钩子函数

###### created的参数只能在不使用Router路由的情况下进行，单页应用无法通过钩子函数调用GET参数。created参名紧跟随GET参名。顺序没有限制。默认类型：String。

##### onLoad() 生命周期钩子函数

###### onLoad生命周期钩子函数，为主运行挂载函数。也包括对methods中的函数调用和全局属性调用都可以从这里开始。

##### mounted() 生命周期钩子函数

###### mounted 在 created 之后 onLoad 之前被加载。所以刚好渲染完成可以操作Dom。但render函数没有完全渲染完成。需要谨慎使用。

```html
<script type="module">
	import { Proto,__,ref,Router,query,pro } from "./proto.min.js";
	new Proto({
		el:"#app",
		data() {
			return {
			}
		},
		created( nickname ){
			console.log(`https://example.com/?nickname=${nickname}`);
		},
		mounted(){

		},
		onLoad(){
			this.start();
		},
		methods:{
			start(){
				console.log('Running...');
			}
		}
	})
</script>
```

##### \_\_属性监听

```javascript
// 属性监听完全跟vue使用一样。
setTimeout(function(){
	__.title = "proto.js";　
},5000)

out.$watch("title",function(newVal,oldVal){ // 属性名称，function( 新值, 旧值 )
	console.log(newVal,oldVal); 
}); 
```

###### 按理说Proto,\_\_,ref,Router,watch这五个对象可以在\<scrpit\>\<\/script\>内import下任何地方使用，
也就是说\_\_可以在Proto中被调用，也可以在watch中被调用。所以它的全局远超于VueJS的限制。
在ProtoJS中\_\_全局属性没有任何限制条件。
你只需要理解，\_\_不是Proto对象的绝对成员属性的绝对全局共享属性。

##### Router：

###### 内置的路由，适用于单页应用。Router文档有介绍使用方法。

```html
<a href="#/">首页</a>
<a href="#/about">关于</a>
<a href="#/user/123">用户详情</a>
<a href="#/login">登录</a>
<!-- 容器 -->
<div id="router-view"></div>

<script>
	// 1. js创建路由
	const Home = '<div>Home</div>';
	const About = '<div>About</div>';
	const UserDetail = '<div>UserDetail</div>';
	const Login = '<div class="max-w-md mx-auto mt-10">Login</div>';

	// 2. 配置路由表
	const routes = [
		{ path: '/', component: Home, meta: { title: '首页' } },
		{ path: '/about', component: About, meta: { title: '关于' } },
		{ path: '/user/:id', component: UserDetail, meta: { title: '用户' } },
		{ path: '/login', component: Login, meta: { title: '登录' } } 
	];
	// 3.调用router
	Router(routes)

	// 4. 路由可以配合点击事件获取GET参数
	console.log(query(window.location.href))
</script>
```

##### ref获取dom

```html
<div ref="refs" ></div>

<script>
	console.log(ref.refs)
</script>
```

##### 指令集：

- v-if
- v-for
- v-bind
- v-model
- v-show
- v-html
- click
- mouseover
- 插值指令{{}}

###### v-for同级标签，可以使用v-if，但在使用v-if需要注意，v-for内层的v-if跟外层的普通v-if指令处理方式是不一样的，内层v-if实际上是一种类似的虚拟出来的另一种if语句。所以在使用内层v-if时，双引号中不能有空格v-if="key==0"。而外层v-if必须有空格v-if="ok == 1"

```html
<ul>
	<li v-for="user in list" v-if="key==0"></li>
</ul>
<ul>
	<li v-for="user in list" v-if="user!=''"></li>
</ul>
```

###### v-for指令包含一个隐含key，也就是说可以使用插值指令{{key?"y":"n"}}或表达式来使用他们。

##### v-if：

###### 支持条件判断、支持运算符、基本都支持、条件分支语句。

```html
<div v-if="ok < 2">Hello</div>
```

##### v-else：

###### v-else 语句,否则执行。条件分支语句。

```html
<div v-if="true === 1">1</div>
<div v-else>2</div>
```

##### v-else-if：

###### v-else-if语句。条件分支语句。

```html
<div v-if="true === 1">1</div>
<div v-else-if="false === 0">2</div>
<div v-else>3</div>

<!-- 或者 -->
<div v-if="true === 0">1</div>
<div v-else-if="false === 0">2</div>
<div v-else-if="false === 0">3</div>
<div v-else>4</div>
```

##### v-bind：

###### 绑定属性，也支持三目运算符

```html
<div v-bind:class="style ? style : 'css'">Hello</div>
```

###### v-bind指令在写三目运算符时，注意留空格位，如：style ? style : 'css'，如果不留空格style?style:'css'这样的错误的。

##### v-model：

###### 获取输入标签的值，支持input、textarea，textarea支持换行符。v-model指令防止XSS攻击，转存数据时需要对 ` \ 两个字符转义回来。否则存储的内容为转义字符。

```html
<input  v-model="str1">
```

```html
<textarea v-model="str2"></textarea>
```

##### v-show：

###### 布尔类型，true 或者 false。为false时，不显示；为true时，显示。

```html
<div v-show="true">Hello</div>
```

##### v-html：

###### 输出一段html

```html
<div v-html="html"></div>
```

##### v-cloak指令：

###### 控制插值指令不闪烁问题。v-cloak需要配合css来使用。

```html
<style>
[v-cloak]{
	display: none;
}
</style>

<div v-cloak></div>
```

###### 以上示例：可完全避免页面闪烁的问题。

##### v-text指令：

###### 文本插值指令

```html
<div v-text="value"></div>
```

##### 鼠标事件绑定

##### click

###### 点击事件

```html
<button  click="output(2,val1,val2)">点击事件</button>
```

##### mouseover

###### 移入事件

```html
<button  mouseover="output(2,val1,val2)">移入事件</button>
```

###### 更多的事件绑定，需要也可自行在proto.js中加入，也就是说框框已做好，只等你往里面填充功能，作者已填入两个事件。其它的你可以看着搞。

##### dblclick：

###### 双击事件。

```html
<button dblclick="output()">双击事件</button>
```

##### change：

###### 输入框失去焦点事件。

```html
<button change="output()">输入框失去焦点事件</button>
```

##### scroll：

###### 滚动事件。

```html
<button scroll="output()">滚动事件</button>
```

###### 事件也可以使用@符号，如：

```html
<div @click="output()">点击</div>
```

##### v:on 自定义事件

```html
<div v-on:auxclick="output()">自定义事件</div>
```

##### 插值{{}}：

###### 支持三目运算符、运算符、函数调用等

```html
<div>{{title}}</div>

<div>{{title ? title : "html"}}</div>

<div>{{list.length+1}}</div>

<div>{{new Date()}}</div>
```

##### components

###### 组件、插槽

##### computed

###### 属性计算

```html
<div>{{ reversedMessage }}</div>

<script type="module">
import { Proto,__,ref,Router,query,pro } from "./proto.min.js";

new Proto({
	el:"#app",
	data() {
		return {
			message:"hello",
		}
	},
	computed: {
	// 计算属性的 getter
		reversedMessage: function () {
			return __.message.split('').reverse().join('');
		}
	}
})
</script>
```

```html
<slot></slot>

<script type="module">
import { Proto,__,ref,Router,query,pro } from "./proto.min.js";
import { badge } from "./badge.js";

new Proto({
	components:{
		slot: badge
	},
	el:"#app",
	data() {
		return {
		}
	}
})
</script>
```

##### 自定义指令 directive 钩子方法。

###### 自定义指令以 v- 为前缀。只能加一个"-"。比如：v-proto、v-demo，Proto.directive为静态方法。由于先加载静态方法再加载Proto类构造方法。所以暂不支持获取属性。

```html
<script>
import { Proto,__,ref,Router,query,pro } from "./proto.min.js";

Proto.directive( 'proto', function( el, binding ){
	el.innerHTML=binding.value;
	el.style.color="red";
	el.style.backgroundColor='aliceblue';
});
</script>
```

##### Request HTTP请求：

##### POST示例：

```html
<script>
pro.request({
	url: 'http://',
	header: {
		'Content-Type': 'application/x-www-form-urlencoded'
	},
	method: 'POST',
	data: { name: "" },
	success: (res) => {
		console.log(res.data);
	},fail: (err) => {
		console.error(err.errMsg);
	}
})
</script>
```

##### GET示例：

```html
<script>
pro.request({
	url: 'http://',
	header: {
		'Content-Type': 'application/x-www-form-urlencoded'
	},
	method: 'GET',
	success: (res) => {
		console.log(res.data);
	},fail: (err) => {
		console.error(err.errMsg);
	}
})
</script>
```

##### 示例代码：

```html
<!-- 示例代码 -->
<script type="module">
	import { Proto,__,ref,Router,query,pro } from "./proto.min.js";
	new Proto({
		components:{
			
		},
		el:"#app",
		data() {
			return {
				list:[
					"hello",
					"world"
				],
				title:'Proto.JS',
			}
		},
		created(){
			document.title=this.title;
		},
		onLoad(){
			this.p();
			//__.p();
		},
		methods:{
			p(){
				console.log(`${__.list[0]} ${__.list[1]}!!!`);
			}
		}
	})

</script>
```
<br>

<h3 align="center">修复的问题</h3>

<br>

```
v1.0.6.dev+
[ok] 1. 修复同级标签使用 v-for 指令，不能同时使用 v-if 的问题。
[ok] 2. 修复轮询函数，静态标签不刷新的问题。
[ok] 3. 去除 Router 函数中错误的 title 标签赋值。
[ok] 4. 封装 Router 函数，弃用 Router 类，改为 RouterController。
[ok] 5. 增加 watch 属性监听钩子函数。
[ok] 6. 增加 Components 组件、插槽。
[ok] 7. 完善 Components 功能、限制 components 各种报错问题。
[ok] 8. 增加 dblclick、change、scroll 三个鼠标事件处理。

v1.0.7.dev+
[ok] 1. 增加 GET/POST HTTP 请求。
[ok] 2. Components 组件导致在谷歌浏览器报错重现 BUG，已修复。
[ok] 3. 暴露一个 query 函数，方便处理 GET 参数。
[ok] 4. 增加 v-cloak 防闪烁指令。
[ok] 5. 增加 v-text 插值指令。
[ok] 6. 修复 v-cloak 指令依然闪烁问题。
[ok] 7. 修复 Components 插槽放入网页开头影响到其它 dom 节点。
[ok] 8. 修复自定义 el 出现的错误。 

v1.0.8.dev+
[ok] 1. 修复 el 不能选取 class 标签的问题。
[ok] 2. 统一标准使用 ES6 语法。
[ok] 3. 修复一条 if 语句爆出的巨雷。
[ok] 4. 消灭多余的“依娃”，减少性能开销，使ProtoJS更加健全。
[ok] 5. 修复所有鼠标事件指令集也可以使用如：@click、@scroll。
[ok] 6. 修复事件指令->回调函数的参数类型推导。
[ok] 7. 修复 textarea 标签不能换行的问题。
[ok] 8. 修复 v-model 指令，预防用户无感知 XSS 攻击。

v1.0.9.dev+
[ok] 1. 提升 ProtoJS 性能，使用 requestAnimationFrame 取代 setTimeout。
[ok] 2. 移除 watch, 改为 $watch，使用方式跟VueJS完全一样。
[ok] 3. 增加 computed 属性计算对象，使用方式跟 vue 的 computed 一样。
[ok] 4. 消灭三个“伊娃”，还剩三个，必须消灭到只剩一个为止。绝对不能让“伊娃”蔓延。
[ok] 5. “伊娃” 已全部消灭，只剩一个。目标已达成。
[ok] 6. 修复 v-bind 指令内置的三目运算符规则。
[ok] 7. 增加 v-else-if、v-else 条件分支语句。
[ok] 8. 增加 @right 右键点击指令。

v1.1.0.dev+
[ok] 1. 增加 directive 自定义指令。自定义指令主要作用是获取、操作Dom元素。以及获取绑定的属性和值。
[ok] 2. 增加 AST 解析、分析、代码重新组合的功能，专门解决防止 XSS 攻击。
[ok] 3. 增加 mounted 生命周期钩子函数。
[ok] 4. 增加 v-on 自定义事件指令。
[ok] 5. 修复onLoad钩子弹窗时渲染停止[严重]，排查后得知，是一个异步回调的问题。钩子跟渲染器不能同步执行。需要错开还不能多线程执行。
[ok] 6. 修复 XSS 漏洞，防止注入风险，已修复。
[ok] 7. 修复 directive 自定义指令内存泄漏问题。
[ok] 8. 修复 v-for 同级标签中的v-if指令跟内层 v-if指令 的缺陷。
```
