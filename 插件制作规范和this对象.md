在[回到顶部插件](https://github.com/seed-fe/sidebar-toolbar)里，我记录了一下[jQuery插件制作的思路](https://github.com/seed-fe/sidebar-toolbar/wiki/%E5%9B%9E%E5%88%B0%E9%A1%B6%E9%83%A8%E6%8F%92%E4%BB%B6%E5%88%B6%E4%BD%9C%E6%80%9D%E8%B7%AF)，这次制作tab切换插件又进一步学习了jQuery插件制作的规范格式，这里也记录整理一下。
## 插件制作规范格式
为避免`$`别名与其他库发生冲突和防止污染全局命名空间，要把封装插件的代码放在立即调用函数（IIFE）里，并且将jQuery对象作为参数传入，然后用`$`接收：
```
;(function($, window, document, undefined) {
    ......
})(jQuery, window, document);
```
上面的代码还将window/document等系统变量作为参数传递到插件内部，这样在需要访问这些系统变量的时候就可以访问这些参数，也就是访问局部变量，比访问全局变量速度更快，有少许性能提升。
## 几处this对象的运用
1.**在事件绑定回调函数中**，在事件绑定回调函数中this对象指向被绑定事件的元素（在jQuery）里是jQuery对象；