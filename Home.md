### [css 部分](#css)
#### 1、实现元素的水平、垂直居中

```
<!-- HTML 结构 -->
<div class="container">
	<div class="box"></div>
</div>
<style>
.container {
	width: 500px;
	height: 500px;
	border: 1px solid #000;
}
.container .box {
	background: #00aeff;
}
/*已知宽高*/
.container {
	position: relative;
}
.container .box {
	width: 200px;
	height: 200px;
	position: absolute;
	top: 50%;
	left: 50%;
	margin: -100px 0 0 -100px;
}
/*宽高未知，transform 实现*/
.container {
	position: relative;
}
.container .box {
	position: absolute;
	top: 50%;
	left: 50%;
	transform: translate(-50%, -50%);
}
/*宽高未知，flex 实现*/
.container {
	display: flex;
	justify-content: center;
	align-items: center;
}
</style>
```
#### 2、flex 弹性布局 

常用的两个地方： 

* 元素水平垂直居中
* 自适应平分几列

### [JS 部分](#JS)
#### 1、数组常用的一些操作

例如： 
* push、 pop、 shift、 unshift、 splice 会修改原数组；
* map、 for循环、 for...in 、 for...of(区别于for...in)、 forEach 数组的遍历
* sort 数组排序
* find、 findIndex、 indexOf、 includes 数组元素的查找
* 还有一些其他操作


### [第三方库，如Vue、 React 部分](#other)
#### 1、Vue的生命周期

new Vue()-> beforeCreate-> created-> beforeMount-> mounted-> beforeDestroy-> destroyed 参考链接： [Vue生命周期](https://cn.vuejs.org/v2/guide/instance.html#%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F%E5%9B%BE%E7%A4%BA)

#### 2、Vue 组件之间的通信
* 父组件-> 子组件 props
* 子组件-> 父组件 $emit
* Bus 中央通信
* 通过路由传值通信

#### 3、Vue里methods、 computed、 watchers的比较

* methods 里主要定义一些方法，这里的方法需要手动调用
* computed 计算属性，自动调用，且相关的数据发生改变会自动调用
* watchers 观察者，监听某一个具体的数据
[参考链接](https://www.w3cplus.com/vue/methods-computed-and-watchers-in-vue-js.html)
