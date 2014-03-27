*  javascript
  *  继承
    *  [ECMAScript 继承机制实现](http://www.w3school.com.cn/js/pro_js_inheritance_implementing.asp)
    *  对象冒充 call&apply
    *  原型链

      function ClassA() {}<br/>
      ClassA.prototype.color = "blue";<br/>
      ClassA.prototype.sayColor = function () {<br/>
          alert(this.color);<br/>
      }

      function ClassB() {}

      ClassB.prototype = new ClassA();

    *  混合方式
      function ClassA(sColor) {
    ``````this.color = sColor;``````
``````}``````

``````ClassA.prototype.sayColor = function () {``````
    ``````alert(this.color);``````
``````};``````

``````function ClassB(sColor, sName) {``````
    ``````ClassA.call(this, sColor);``````
    ``````this.name = sName;``````
``````}``````

``````ClassB.prototype = new ClassA();``````

``````ClassB.prototype.sayName = function () {``````
    ``````alert(this.name);``````
``````};``````
  *  跨域
    *  jsonp
    *  iframe
  *  闭包
  
  *  垃圾回收
*  html
  *  html4语义化处理
  *  优化

*  css
  *  兼容性问题
  *  优化
*  html5 

*  css3

*  性能优化