---
tags:
  - CSS
  - 布局
---

# display

## 作用

决定元素的**显示类型**，是 CSS 布局的根基。

## 语法

### 外层显示类型（决定自身盒模型）

```
display: block | inline | inline-block | none;
```

### 内层显示类型（决定子元素排列方式）

```
display: flex | grid;
```

### 旧式二值写法

```
/* 等同于 inline flex */
display: inline-flex;

/* 等同于 inline grid */
display: inline-grid;
```

### 完整值列表

| 值 | 外层 | 内层 | 说明 |
|----|------|------|------|
| `block` | block | flow | 块级，占满整行 |
| `inline` | inline | flow | 行内，不换行 |
| `inline-block` | inline | flow-root | 行内但可设宽高 |
| `flex` | block | flex | 块级弹性容器 |
| `inline-flex` | inline | flex | 行内弹性容器 |
| `grid` | block | grid | 块级网格容器 |
| `inline-grid` | inline | grid | 行内网格容器 |
| `none` | — | — | 隐藏元素，不占空间 |
| `contents` | — | — | 自身消失，子元素提升到父级 |
| `list-item` | block | flow | 生成 `::marker` 伪元素 |

## 示例

```css
div {
  display: flex;          /* 子元素横向排列 */
}

section {
  display: grid;          /* 子元素网格排列 */
}

body {
  display: grid;
  place-items: center;    /* 快速居中 */
}
```


## 相关属性

- [[flex-direction]] — Flex 排列方向
- [[align-items]] — 交叉轴对齐
- [[justify-content]] — 主轴对齐
- [[gap]] — 子元素间距
- [[grid-template-columns]] — Grid 列定义

## 使用技巧

- `display: flex` + `align-items: center` + `justify-content: center` = 水平垂直居中三件套
- `display: grid` + `place-items: center` = 一行搞定水平垂直居中
