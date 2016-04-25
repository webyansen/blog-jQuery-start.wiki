1. 参数selector：可以接受任意类型的值，但只有undefined、DOM元素、字符串、函数、jQuery对象、普通jQuery对象这几种类型有效；
2. 参数context：可以不传入，或者传入DOM元素、jQuery对象、普通jQuery对象；
3. 参数rootjQuery：包含了document对象的jQuery对象，用于document.getElementById()查找失败、selector是选择器表达式且未指定context、selector是函数；