 *  javascript
  *  [继承](http://www.w3school.com.cn/js/pro_js_inheritance_implementing.asp)
    *  对象冒充 call & apply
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

  *  跨域
    *  跨子域，通过document.domain + iframe
    *  jsonp，通过script标签发送请求，后端返回数据
    *  location.hash + iframe，tmall.com域名下一个页面嵌入了第三方的页面，第三方的是一些数据报表，这时候想在第三方页面里面的内容变化而导致页面高度变化的时候去让外层容器高度达到高度自适应。
    *  window.name + iframe
    *  postMessage + onmessage
    *  flash
  *  闭包
    
    当在一个函数中定义另一个函数，且内部函数对外部函数的变量进行了引用，这样的环境就形成了闭包。闭包最长用的场景是Singleton模式
    <pre>
    var singleton = function () {
    var privateVariable;
    function privateFunction(x) {
        ...privateVariable...
    }
 
    return {
        firstMethod: function (a, b) {
            ...privateVariable...
        },
        secondMethod: function (c) {
            ...privateFunction()...
        }
    };
    }();
    </pre>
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