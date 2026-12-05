#### html
```
<a href="#/">首页</a>
<a href="#/about">关于</a>
<a href="#/user/123">用户详情</a>
<a href="#/login">登录</a>
<!-- 容器 -->
<div id="router-view"></div>
```


#### js创建路由
```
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

// 4.在开启路由规则后，由于单页跳转为JS无刷跳转，并非真实重定向，所以__.$query始终为URL参数。
// 5.由于是JS无刷跳转，由于每次用户点击的时间不确定。所以到获取__.$query时，
//    需要在你的项目中实现异步获取__.$query。否则受时间的影响过早获取很可能为undefined。

```
