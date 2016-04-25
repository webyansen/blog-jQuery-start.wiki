1. 参数selector：可以接受任意类型的值，但只有undefined、DOM元素、字符串、函数、jQuery对象、普通jQuery对象这几种类型有效；
2. 参数context：（选择器的上下文，限定查找条件）可以不传入，或者传入DOM元素、jQuery对象、普通jQuery对象；
3. 参数rootjQuery：(所有的jQuery对象指向)包含了document对象的jQuery对象，用于document.getElementById()查找失败、selector是选择器表达式且未指定context、selector是函数；

**参数selector:**
* 参数可转换为 false；例如undefined、空字符串、null等。
代码：
if(!selector){
  return false
};
* 参数selector是DOM元素：
如果参数selector有属性nodeType,则认为selector是DOM元素；
if ( selector.nodeType ) {
  this.context = this[0] = selector;
  this.length = 1;
  return this;
};
* 参数selector是字符串"body"：
if ( selector === "body" && !context && document.body ) {
  this.context = document;
  this[0] = document.body;
  this.selector = selector;
  this.length = 1;
  return this;
};
* 参数selector是其他字符串：
先检查是html代码还是＃id
if ( selector.charAt(0) === "<" && selector.charAt( selector.length - 1 ) === ">" && selector.length >= 3 )