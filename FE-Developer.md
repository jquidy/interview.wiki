 *  javascript
  *  继承
    *  对象冒充 call&apply
    *  原型链

      function ClassA() {}<br/>
      ClassA.prototype.color = "blue";<br/>
      ClassA.prototype.sayColor = function () {<br/>
      alert(this.color);<br/>
      };<br/>
      function ClassB() {}<br/>
      ClassB.prototype = new ClassA();
      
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