---
tags:
  - CSS
  - 盒子模型
  - 间距
---

# padding

## 作用

元素的**内边距**，内容与边框之间的空间。

## 语法

```
padding: <值>;                             /* 四边统一 */
padding: <上下> <左右>;                      /* 2 值 */
padding: <上> <左右> <下>;                   /* 3 值 */
padding: <上> <右> <下> <左>;               /* 4 值 */
```

### 拆写

```
padding-top:    <值>;
padding-right:  <值>;
padding-bottom: <值>;
padding-left:   <值>;
```

### 取值

- 长度：`px`、`rem`、`em` 等
- 百分比：相对**包含块的宽度**（不是高度），如 `padding: 10%`
- 不可以为负值
- 默认值：`0`

## 相关属性

- [[margin]] — 外边距，padding 的内外对应
- [[border]] — 边框，padding 在边框内侧
- [[width-height]] — `box-sizing: border-box` 时包含在宽高内
- [[gap]] — padding 是容器到子元素，gap 是子元素之间

## 使用技巧

- 不影响元素背景色覆盖范围（背景色会覆盖 padding 区域）
- 与 `gap` 的区别：`padding` 是容器与子元素的关系，`gap` 是子元素之间的间距
