1. 参数selector：可以接受任意类型的值，但只有undefined、DOM元素、字符串、函数、jQuery对象、普通jQuery对象这几种类型有效；
2. 参数context：（选择器的上下文，限定查找条件）可以不传入，或者传入DOM元素、jQuery对象、普通jQuery对象；
3. 参数rootjQuery：(所有的jQuery对象指向)包含了document对象的jQuery对象，用于document.getElementById()查找失败、selector是选择器表达式且未指定context、selector是函数；

### 参数selector:
###参数可转换为 false；例如undefined、空字符串、null等。
代码：
* if(!selector){
*   return false
* };
###参数selector是DOM元素：
**如果参数selector有属性nodeType,则认为selector是DOM元素；**
* if ( selector.nodeType ) {
*   this.context = this[0] = selector;
*   this.length = 1;
*   return this;
* };
###参数selector是字符串"body"：
* if ( selector === "body" && !context && document.body ) {
*   this.context = document;
*   this[0] = document.body;
*   this.selector = selector;
*   this.length = 1;
*   return this;
* };
###参数selector是其他字符串：
**先检查是html代码还是＃id,如果以"<"开头,以">"结尾，并且长度大于等于3，则假设这个字符串是html片段。否则就要做正则quickExpr检查。**
* if ( selector.charAt(0) === "<" && selector.charAt( selector.length - 1 ) === ">" && selector.length >= 3 ){
*    match = [ null, selector, null ];
* } else {
*    match = quickExpr.exec( selector );
* };
正则quickExpr包含两个分组，依次匹配html代码和id。如果匹配成功，则数组的第一元素为参数selector，第二个元素为匹配的html代码或undefined,第三个元素为匹配的id或undefined。如：
* quickExpr.exec("#target");             // ["#target",undefined,"#target"]
* quickExpr.exec("#target");             // ["#target",undefined,"#target"]
* quickExpr.exec("#target");             // ["#target",undefined,"#target"]
* quickExpr.exec("#target");             // ["#target",undefined,"#target"]
