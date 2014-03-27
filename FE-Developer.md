 *  javascript
  *  继承
    *  对象冒充 call&apply
    *  原型链

      <pre>
          function ClassA() {}

          ClassA.prototype.color = "blue";
          ClassA.prototype.sayColor = function () {
              alert(this.color);
          };

          function ClassB() {}

          <code>ClassB.prototype = new ClassA();</code>
      </pre>
      
    *  混合方式
      对象冒充和原型链相结合
      <pre>
          function ClassA(sColor) {
              this.color = sColor;
          }

          ClassA.prototype.sayColor = function () {
              alert(this.color);
          };

          function ClassB(sColor, sName) {
              <code>ClassA.call(this, sColor);</code>
              this.name = sName;
          }

          <code>ClassB.prototype = new ClassA();</code>

          ClassB.prototype.sayName = function () {
              alert(this.name);
          };
      </pre>

      [w3c](http://www.w3school.com.cn/js/pro_js_inheritance_implementing.asp)
      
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