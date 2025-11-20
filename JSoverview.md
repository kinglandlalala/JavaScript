# ES

问题：

- undefined和null的区别？
  
- String和string的区别？
  
- BigInt和Number的区别？
  
- Symbol的应用场景？
  
- Symbol为什么有那么多属性？
  
- Infinity的应用场景？
  
- == 与 ===的区别？
  
- ??是什么？
  
- 普通函数和箭头函数的区别？
  
- 原始值和引用值的区别？
  
- typeof和instanceof的区别?
  
- 虽然JS有自己的垃圾回收机制，但是我们在编写代码时还是要注意什么？
  
- delete有什么作用？
  
- 对于V8引擎来说，隐藏类是什么？
  
- 什么是闭包？
  
- 什么是原型？
  
- 什么是Promise?
  
- 对象池的实现对性能提升有什么帮助？
  
- 构造函数的作用?
  
- Date()详解
  
- 正则表达式详解
  
- toString()和toLocalString()的区别和用法
  
- Number()、String()、Array()这些都有哪些常用方法？
  
- new String() 和 String()的区别？
  
- 连个单例内置对象Global()和Math()都有哪些方法和应用场景？
  
- Map()和Set()的区别？
  
- WeakMap()和Map()的区别？
  
- 生成器是什么？
  
- JavaScript面向对象编程
  
- JavaScript函数式编程
  
- 代理与反射
  
- 代理的不足
  
- 解释`...arguments`的作用
  
- `...`的作用
  
- 函数名大写与小写有什么区别？
  
- JS函数内部有什么方法和规范？
  
- 函数的递归应用
  
- 函数表达式的立即调用
  

## PRIMITIVE AND REFERENCE VALUES

```js
let person = new Object();
person.name = "Alice";
console.log(person.name); // Alice
```

```js
let name = "Alice";
name.age = 27;
console.log(name.age); // undefined
console.log(typeof name); // string
```

```js
let name2 = new String("Bob");
name2.age = 18;
console.log(name2.age); // 18
console.log(typeof name2); // object
```

```js
let num1 = 5;
let num2 = num1;
num1 = 4;
console.log(num2); // 5
```

```js
let obj1 = new Object();
let obj2 = obj1;
obj1.name = "Alice";
console.log(obj2.name); // Alice
```

```js
function addTen(num) {
  num += 10;
  return num;
}
let count = 20;
let result = addTen(count);
console.log(count); // 20 - no change
console.log(result); // 30
```

```js
function setName(obj) {
  obj.name = "Alice";
}
let person = new Object();
setName(person);
console.log(person.name); // "Alice"
```

```js
function setName(obj) {
  obj.name = "Alice";
  obj = new Object();
  obj.name = "Greg";
}
let person = new Object();
setName(person);
console.log(person.name); // "Alice"
```

由此可见，即使是object类型，在函数内也是按值传递的，而不是按引用，不然打印的就是`Greg`了，不过由于object本身的引用性，值会改变。

## Basic Reference Types

```js
let value = "25";
let number = Number(value);
console.log(typeof number); // "number"
```

```js
let value = "25";
let obj = new Number(value);
console.log(typeof obj); // "object"
```

```js
let falseObject = new Boolean(false);
let result = falseObject && true;
console.log(result); // true
```

```js
let falseValue = false;
let result = falseValue && true;
console.log(result); // false
```

## Proxies and Reflect

```js
const target = {
    id: 'target'
}
const handler = {};
const proxy = new Proxy(target, handler);
console.log(target.id); // target
console.log(proxy.id); // target
target.id = 'foo';
console.log(target.id); // foo
console.log(proxy.id); // foo
proxy.id = 'bar';
console.log(target.id); // bar
console.log(proxy.id); // bar
console.log(target.hasOwnProperty('id')); // true
console.log(proxy.hasOwnProperty('id')); // true
console.log(target === proxy); // false
```

```js
const target = {
    foo: 'bar'
};
const handler = {
    get() {
        return 'handler override';
    }
};
const proxy = new Proxy(target, handler);
console.log(target.foo); // foo
console.log(proxy.foo); // handler override
```

```js
const target = {
    foo: 'bar'
};
const handler = {
    get(trapTarget, property, receiver) {
        console.log(trapTarget === target);
        console.log(property);
        consolr.log(receiver === proxy);
    }
}
const proxy = new Proxy(target, handler);
proxy.foo;
// true
// foo
// true
```

```js
const target = {
    foo: 'bar'
}
const proxy = new Proxy(target, Reflect);
console.log(target.foo); // bar
console.log(proxy.foo); // bar
```

```js
const target = {
    foo: 'bar',
    baz: 'qux',
}

const handler = {
    get(trapTarget, property, receiver) {
        let decoration = '';
        if (property === 'foo') {
            decoration = '!!!';
        }
        return Reflect.get(...arguments) + decoration;
    }
}
const proxy = new Proxy(target, handler);
console.log(proxy.foo); // bar!!!
console.log(target.foo); // bar
console.log(proxy.baz); // qux
console.log(target.baz); // qux
```

在外部的改变target和proxy是同步的，说明它们是相同的引用，但是proxy内部的返回值改变了，只能改变proxy本身。

handler是一个陷阱函数，proxy的意义是拦截target，对target的值进行处理。如果target不可写，那么proxy就会报错。

```js
const target = {
    foo: 'bar'
};
const firstProxy = new Proxy(target, {
    get() {
        console.log('first proxy');
        retrun Reflect.get(...arguments);
    }
});
const secondProxy = new Proxy(firstProxy, {
    get() {
        console.log('second proxy');
        return Reflect.get(...arguments);
    }
})
console.log(secondProxy.foo);
// second proxy
// first proxy
// bar
```

## this

```js
window.color = 'red';
let o = {
    color: 'blue';
}
function sayColor() {
    console.log(this.color);
}
sayColor(); // red
o.sayColor = sayColor;
o.sayColor(); // blue
```

```js
window.color = 'red';
let o = {
    color: 'blue';
}
let sayColor = () => {
    console.log(this.color);
}
sayColor(); // red
o.sayColor = sayColor;
o.sayColor(); // red
```

```js
function King() {
    this.royaltyName = 'Henry';
    setTimeout(() => console.log(this.royaltyName), 1000);
}


function Queen() {
    this.royaltyName = 'Elizabeth';
    setTimeout(function() {console.log(this.royaltyName)}, 1000);
}


new King(); // Henry
new Queen(); // undefined
```

## CLOSURES

闭包是能够访问另一个函数作用域内变量的函数。即函数套函数

```js
window.identity = 'The Window';
let object = {            
    identity: 'My Object',
    getIdentityFunc() {
        return function() {
            return this.identity;
        };
    }
};
console.log(object.getIdentityFunc()()); // 'The Window'
```

这怎么解释？

```js
window.identity = 'The Window';
let object = {    
    identity: 'My Object',
    getIdentityFunc() {
        let that = this;
        return function() {
            return that.identity;
        };    
    }
};
console.log(object.getIdentityFunc()()); // 'My Object'
```

这又怎么解释？
