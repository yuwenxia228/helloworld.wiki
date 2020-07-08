# 2020.07.07学习小结
ps：今天是第一次使用GitHub记录学习收获，纪念一下！
* 模拟call(apply)的实现
* 模拟bind的实现
* 模拟new的实现
* arguments对象
* 等高布局

## 模拟call
思路：1、context.fn=this<br>
     2、context.fn()<br>
`Function.prototype.call2 = function(context){`<br>
&nbsp;&nbsp;`context = window || context`<br>
&nbsp;&nbsp;`context.fn = this`<br>
&nbsp;&nbsp;`args = []`<br>
&nbsp;&nbsp;`for(let i = 1;i<arguments.length;i++){`<br>
&nbsp;&nbsp;&nbsp;&nbsp;`args.push('arguments[' + i + ']')`<br>
&nbsp;&nbsp;`}`<br>
&nbsp;&nbsp;`var result = eval('context.fn('+ args +')')`<br>
&nbsp;&nbsp;`return result`<br>
`}`

## 模拟bind
`Function.prototype.bind2 = function(context){`<br>
`  var self = this;`<br>
`  var args = [].prototype.slice.call(arguments,1);`<br>
  `return function(){`<br>
    `var bindArgs = [].prototype.slice.call(arguments);`<br>
    `var result = self.apply(context,args.concat(bindArgs));`<br>
    `return result;`<br>
  `}`<br>
`}`<br>

## 模拟new
`function newCopy(){`<br>
`var obj = new Object();`<br>
`var constructor = [].shift.call(auguments);`<br>
`obj._proto_ = constructor.prototype;`<br>
`var ret = constructor.apply(obj,arguments);`<br>
`return typeof(ret) === 'object' ? ret : obj;`<br>
`}`<br>

##auguments类数组对象<br>
arguments是函数的参数对象，类数组不同于数组，不可以直接使用数组方法，但是可以通过call调用，类数组也可以通过索引来访问元素。可以直接改变参数内容，调用函数时传入的参数可以通过name='xxxx'同时改变实参和arguments内容，调用时未绑定的参数不能改变arguments的内容可以改变实参的值（非严格模式下实参和arguments内容共享，基于绑定的前提）。传入的参数，实参和 arguments 的值会共享，当没有传入时，实参与 arguments 值不会共享。除此之外，以上是在非严格模式下，如果是在严格模式下，实参和 arguments 是不会共享的。callee函数，通过它可以调用函数自身。<br>
类数组转数组的方法：[].prototype.slice(auguments)或[].prototype.splice(arguments,0)或Array.from(arguments)

## 多列等高布局
1、利用margin和padding对冲实现。父容器设置overflow:hidden;padding设置成很大的数值（9999px），margin设置成相反数（-9999px）<br>
2、利用table-cell实现。table-cell默认等高