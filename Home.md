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
&nbsp;`context = window || context`<br>
`context.fn = this`<br>
`args = []`<br>
`for(let i = 1;i<arguments.length;i++){`<br>
`args.push('arguments[' + i + ']')`<br>
&nbsp;`}`<br>
`eval('context.fn('+ args +')')`<br>
`}`