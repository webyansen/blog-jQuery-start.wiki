1.jQuery(selector[,context]);
传入的是一个字符串参数。
dome：
$('span',this).addClass("on");
这种方式可以写为：
$(this).find('span').addClass("on");

2.jQuery(html[,ownerDocument])、jQuery(html,props);
传入的字符串参数像一段html代码。
dome：
$("<div/>",{
    "class" :"test",
    "text":"click",
    click:function(){
        console.log(123);
    }
}).appendTo("body");

3.jQuery(element)、jQuery(elementArray);
传入的是一个dom元素或者dom元素数组。
dome：
$("div.foo").click(function(){
    $(this).hide();
});

4.jQuery(object)
传入的是普通的javascript对象，则把该对象封装到jQuery对象中并返回。
这个功能方便在普通javascript对象上实现自定义事件的绑定和触发。
dome：
var foo = {foo:'bar',hello:'world'};
var $foo = $(foo);
$foo.on('custom',function(){
    console.log("custom事件被触发了");
});
$foo.trigger('custom');

5.jQuery(callback)
允许你绑定一个在dom文档载入完成后执行的函数。
等于$(document).ready(function(){});
dome：
$(function(){
    alert("haha");
});

6.jQuery(jQuery object)
如果传入的一个jQuery对象，则创建该对象的一个副本并返回，副本与传入的jQuery对象引用完全相同。
dome：
$($(".test"));

7.jQuery()
如果不传任何参数，则返回一个空的jQuery对象。
jQuery();