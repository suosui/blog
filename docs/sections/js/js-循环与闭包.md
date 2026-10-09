- [循环与闭包](#循环与闭包)
  * [问题](#问题)
  * [闭包捕获的是绑定，不是值](#闭包捕获的是绑定不是值)
  * [为什么 for (let i) 能打印 0 1 2](#为什么-for-let-i-能打印-0-1-2)
  * [回调里的 i 不是形参](#回调里的-i-不是形参)
  * [想要 0 1 2 的几种写法](#想要-0-1-2-的几种写法)
  * [小结](#小结)

# 循环与闭包

## 问题

同样是三次 `setTimeout`，只把 `let` 的位置挪了一下，输出就变了：

```javascript
for (let i = 0; i < 3; i++) {
    setTimeout(() => console.log(i));
}
// 0 1 2
```

```javascript
let i = 0;
for (i = 0; i < 3; i++) {
    setTimeout(() => console.log(i));
}
// 3 3 3
```

直觉上第二段会被理解成下面这样，所以才觉得应该打印 `0 1 2`：

```javascript
// ❌ 错误的等价改写
setTimeout(() => console.log(0));
setTimeout(() => console.log(1));
setTimeout(() => console.log(2));
```

但这个改写是错的。`console.log(i)` 里的 `i` 是一个**标识符引用**，不是一个已经求好值的字面量。它要等箭头函数被**调用**的那一刻，才沿作用域链去查当前的值。而 `setTimeout` 的回调是宏任务，必须等同步代码全部跑完才执行——此时循环早就结束了。

正确的等价改写是：

```javascript
// ✅ 正确的等价改写
let i = 0;
setTimeout(() => console.log(i)); // 回调里引用的是外层那个 i
setTimeout(() => console.log(i)); // 同一个 i
setTimeout(() => console.log(i)); // 同一个 i
i = 3;                            // 循环因为 i < 3 不成立才退出，所以退出时 i 是 3
// 同步代码到此结束，三个回调才开始跑，都读到 3
```

## 闭包捕获的是绑定，不是值

闭包持有的是“**去哪儿找这个变量**”，而不是“这个变量当时是几”。可以直接验证：

```javascript
let i = 0;
const fns = [];
for (i = 0; i < 3; i++) {
    fns.push(() => i);
}
console.log(fns.map(fn => fn())); // [3, 3, 3]

i = 100;
console.log(fns.map(fn => fn())); // [100, 100, 100]
```

循环结束之后再改 `i`，三个闭包的返回值跟着一起变——说明它们引用的是**同一个绑定**，而不是各自存了一份快照。

## 为什么 for (let i) 能打印 0 1 2

因为 `for (let i = ...)` 被语言规范特殊对待：每一轮迭代都会创建一个**全新的环境记录**，把上一轮的值拷贝进新绑定里（规范里叫 `CreatePerIterationEnvironment`）。粗略脱糖成这样：

```javascript
{
    let i_0 = 0;
    setTimeout(() => console.log(i_0));  // 捕获 i_0

    let i_1 = i_0 + 1;                   // 1，全新的绑定
    setTimeout(() => console.log(i_1));  // 捕获 i_1

    let i_2 = i_1 + 1;                   // 2，全新的绑定
    setTimeout(() => console.log(i_2));  // 捕获 i_2

    let i_3 = i_2 + 1;                   // 3，条件不成立，退出循环
}
```

三个闭包捕获了三个**不同的**绑定，互不干扰，所以打印 `0 1 2`。

而 `let i = 0; for (i = 0; ...)` 里，`for` 头部的 `i = 0` 只是一个**赋值表达式**，不是声明；没有声明就没有 per-iteration 环境，整个循环从头到尾只有 `i` 这**一个**绑定。

| 写法 | 绑定数量 | 输出 |
| --- | --- | --- |
| `for (let i = 0; i < 3; i++)` | 每轮一个，共 3 个 | `0 1 2` |
| `let i; for (i = 0; i < 3; i++)` | 整个循环共 1 个 | `3 3 3` |
| `for (var i = 0; i < 3; i++)` | 整个循环共 1 个（函数作用域） | `3 3 3` |

也就是说：`let` 能解决循环闭包问题的前提，是**它出现在 `for` 的声明位置**。把声明提到循环外面，`let` 就退化成了 `var` 的行为。关于两者作用域的区别见 [var，let，const](./var，let，const.md)。

## 回调里的 i 不是形参

`setTimeout(() => console.log(i))` 中的 `i` 是**自由变量**（free variable），不是形参。

```javascript
() => console.log(i)
// ↑↑ 形参列表在这里，是空的
```

| 概念 | 含义 | 在这段代码里 |
| --- | --- | --- |
| 形参 parameter | 函数声明时括号里的名字，属于函数自己的局部变量 | 箭头函数的形参列表是 `()`，一个都没有 |
| 实参 argument | 调用时传进去的值 | `setTimeout` 没给回调传任何实参 |
| 自由变量 free variable | 函数体里用到、但既不是形参、也不是函数内声明的变量 | `i` 和 `console` 都是 |

判断方法很机械：函数体里出现的标识符，先看它是不是形参、是不是函数内 `let / const / var / function` 声明的——都不是，那它就是自由变量，要沿作用域链往外找。`console` 同理，最终在全局对象上找到。

如果它**真是**形参，行为完全不同：

```javascript
let i = 0;
for (i = 0; i < 3; i++) {
    setTimeout((i) => console.log(i)); // 现在 i 是形参了
}
// undefined undefined undefined
```

形参 `i` 遮蔽（shadow）了外层的 `i`，而 `setTimeout` 调用回调时没传实参，所以拿到的是 `undefined`。

反过来，把值真正传进去就能拿到 `0 1 2`：

```javascript
let i = 0;
for (i = 0; i < 3; i++) {
    setTimeout((i) => console.log(i), 0, i);
    //          ↑形参            ↑实参，在同步阶段就求值了
}
// 0 1 2
```

**实参在调用 `setTimeout` 的那一刻就求值并拷贝了**，之后外层 `i` 怎么变都影响不到形参；而自由变量要延迟到回调执行时才查，所以看到的是循环结束后的 `3`。这就是下面几种解法的共同原理。

## 想要 0 1 2 的几种写法

```javascript
// 1. 把 let 写回 for 的声明位置（最自然）
for (let i = 0; i < 3; i++) {
    setTimeout(() => console.log(i));
}
```

```javascript
// 2. 循环体内做一份快照
let i = 0;
for (i = 0; i < 3; i++) {
    const cur = i; // 块级作用域，每轮一个新绑定
    setTimeout(() => console.log(cur));
}
```

```javascript
// 3. 把值当实参传进去
let i = 0;
for (i = 0; i < 3; i++) {
    setTimeout(console.log, 0, i); // 第三个参数起会被透传给回调
}
```

```javascript
// 4. IIFE（var 时代的经典解法）
for (var i = 0; i < 3; i++) {
    (function (i) {
        setTimeout(() => console.log(i));
    })(i);
}
```

四种写法的本质是同一件事：**在同步阶段就把值固化下来**，让每个回调持有一个属于自己的绑定。

## 小结

1. 闭包捕获的是**变量绑定**，不是捕获时刻的值；值在回调执行时才查。
2. `for (let i = ...)` 每轮迭代新建一个绑定，所以三个回调各看到各自的值。
3. 声明一旦移出 `for` 头部，`let` 就只剩一个绑定，行为和 `var` 一致。
4. 回调形参列表为空时，函数体里的变量都是自由变量；实参是同步求值的，自由变量是延迟求值的。
