(function(window,undefined){
  var jQuery = (function(){
    var jQuery = function(selector,context){
      return new jQuery.fn.init(selector,context,rootjQuery);
    };
    jQuery.fn = jQuery.prototype = function(){
       constructor:jQuery, #1
       init:function(){},
       // 原型属性方法
    };
    jQuery.fn.init.prototype = jQuery.fn; #2
    jQuery.extentd = jQuery.fn.extentd = function(){};
    jQuery.extentd({
      // 静态属性 方法；
    });
    return jQuery;
  })();
  window.jQuery = window.$ = jQuery;
})(window)

#1
/*
* 译者注：定义一个构造函数时，其默认的prototype对象是一个Object 类型的实例，
* 其constructor属性会被自动设置为该构造函数本身。
* 如果手工将其prototype 设置为另外一个对象，
* 那么新对象自然不会具有原对象的constructor值，
* 所以需要重新设置其constructor 值。
覆盖了原型对象属性constructor，使他指向jQuery构造函数。
*/
#2运用jQuery构造函数的原型对象jQuery.fn覆盖jQuery.fn.init()的原型对象。
