---
tags:
  - CSS
  - 盒子模型
  - 间距
---

# margin

## 作用

元素的**外边距**，元素与周围元素之间的空间。

## 语法

```
margin: <值>;                             /* 四边统一 */
margin: <上下> <左右>;                      /* 2 值 */
margin: <上> <左右> <下>;                   /* 3 值 */
margin: <上> <右> <下> <左>;               /* 4 值 */
```

### 拆写

```
margin-top:    <值>;
margin-right:  <值>;
margin-bottom: <值>;
margin-left:   <值>;
```

### 取值

- 长度：`px`、`rem`、`em` 等
- 百分比：相对**包含块的宽度**，如 `margin: 5%`
- `auto` — 浏览器自动计算（水平居中常用：`margin: 0 auto`）
- 可以为负值（元素向外偏移）
- 默认值：`0`

### margin 合并

相邻块级元素的上下 margin 会**合并**，取较大值而非相加。以下情况不会合并：Flex/Grid 子元素、有 `padding`/`border` 隔开、浮动/绝对定位元素

## 相关属性

- [[padding]] — 内边距，margin 的内外对应
- [[display]] — Flex/Grid 子元素不受 margin 合并影响
- [[width-height]] — 负 margin 可让元素超出容器

## 使用技巧

- `margin: 0` 是常见的 reset，清除浏览器默认外边距
- 相邻元素的 margin 会**重叠**（取较大值而非相加）
- 与 padding 的区别：padding 在内部，margin 在外部
