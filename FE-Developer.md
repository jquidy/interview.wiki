 *  javascript
  *  [继承](http://www.w3school.com.cn/js/pro_js_inheritance_implementing.asp)
    
    对象冒充 call & apply
    
    原型链

      <pre>
      function ClassA() {}
      ClassA.prototype.color = "blue";
      ClassA.prototype.sayColor = function () {
          alert(this.color);
      };
      function ClassB() {}
      ClassB.prototype = new ClassA();
      </pre>
      
    混合方式，对象冒充和原型链相结合
      <pre>
      function ClassA(sColor) {
          this.color = sColor;
      }
      ClassA.prototype.sayColor = function () {
          alert(this.color);
      };
      function ClassB(sColor, sName) {
          ClassA.call(this, sColor);
              this.name = sName;
      }
      ClassB.prototype = new ClassA();
      ClassB.prototype.sayName = function () {
          alert(this.name);
      };
      </pre>

  *  作用域
    js中变量作用域是函数级别的
    js中用var声明的变量没有块级作用域，用let声明的变量有块级作用域

    <pre>
    var a = 6;
    function test() {
      alert(a);
      var a = 66;
      console.log(a);
    }

    test();
    console.log(a);
    </pre>
  *  跨域
    
    跨子域，通过document.domain + iframe <br/>
    jsonp，通过script标签发送请求，后端返回数据 </br>
    location.hash + iframe，tmall.com域名下一个页面嵌入了第三方的页面，第三方的是一些数据报表，这时候想在第三方页面里面的内容变化而导致页面高度变化的时候去让外层容器高度达到高度自适应。 <br/>
    window.name + iframe <br/>
    postMessage + onmessage <br/>
    flash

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

    标记清除（mark and sweep）
    
    这是JavaScript最常见的垃圾回收方式，当变量进入执行环境的时候，比如函数中声明一个变量，垃圾回收器将其标记为“进入环境”，当变量离         开环境的时候（函数执行结束）将其标记为“离开环境”。至于怎么标记有很多种方式，比如特殊位的反转、维护一个列表等，这些并不重要，重要的是使用什么策略，原则上讲不能够释放进入环境的变量所占的内存，它们随时可能会被调用的到。垃圾回收器会在运行的时候给存储在内存中的所有变量加上标记，然后去掉环境中的变量以及被环境中变量所引用的变量（闭包），在这些完成之后仍存在标记的就是要删除的变量了，因为环境中的变量已经无法访问到这些变量了，然后垃圾回收器相会这些带有标记的变量机器所占空间。

    引用计数(reference counting)
  
    在低版本IE中经常会出现内存泄露，很多时候就是因为其采用引用计数方式进行垃圾回收。引用计数的策略是跟踪记录每个值被使用的次数，当声明了一个变量并将一个引用类型赋值给该变量的时候这个值的引用次数就加1，如果该变量的值变成了另外一个，则这个值得引用次数减1，当这个值的引用次数变为0的时候，说明没有变量在使用，这个值没法被访问了，因此可以将其占用的空间回收，这样垃圾回收器会在运行的时候清理掉引用次数为0的值占用的空间。

  *  安全

*  html
  *  html4语义化处理
  *  优化

*  css
  *  兼容性问题
  *  优化
*  html5 

*  css3

*  性能优化