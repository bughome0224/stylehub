---
tags:
  - CSS
  - 尺寸
---

# width / height

## 作用

设置元素的宽度和高度。

## 语法

```
width: <length> | <percentage> | auto | max-content | min-content | fit-content;
height: <length> | <percentage> | auto | max-content | min-content | fit-content;
```

### 固定值

| 写法 | 说明 |
|------|------|
| `width: 200px;` | 固定像素 |
| `width: 50%;` | 父元素宽度的 50% |
| `height: 100vh;` | 视口高度 |
| `height: 100dvh;` | 动态视口高度（移动端避开地址栏） |

### 关键字

| 值 | 说明 |
|----|------|
| `auto` | 浏览器自动计算（默认值），块级元素占满整行 |
| `max-content` | 内容不换行的最大宽度 |
| `min-content` | 内容能换行的最小宽度 |
| `fit-content` | 收缩到内容宽度，但不超过可用空间 |
| `stretch` / `fill` | 拉伸填满容器（Flex/Grid 子项） |

### 函数值

```css
width: min(1060px, calc(100vw - 48px));
/* min() 取较小值 */;

width: max(320px, 50%);
/* max() 取较大值 */;

width: clamp(320px, 50%, 800px);
/* clamp() 在最小值和最大值间弹性缩放 */;
```

### 边界控制

| 属性 | 说明 |
|------|------|
| `min-width` | 最小宽度，不可小于此值 |
| `max-width` | 最大宽度，不可大于此值 |
| `min-height` | 最小高度 |
| `max-height` | 最大高度 |

### 默认值

- `width: auto`（块级占满整行）
- `height: auto`（由内容撑开）
- 未设置时不参与 `min()`/`max()`/`clamp()` 的计算

## 常用值

| 值 | 效果 |
|----|------|
| `100px` | 固定像素 |
| `50%` | 父元素宽度的 50% |
| `100vw` | 视口宽度 |
| `100vh` | 视口高度 |
| `auto` | 自动计算（默认） |
| `min-content` | 内容最小宽度 |
| `fit-content` | 收缩到内容大小 |

## 示例

```css
div {
  width: 44px;
  height: 44px;
}

.container {
  width: min(1060px, calc(100vw - 48px));
  /* 取 1060px 和视口减48px 中的较小值 */
}
```


## 相关属性

- [[padding]] — `content-box` 下会增加实际尺寸
- [[border]] — 边框影响总尺寸
- [[margin]] — 负 margin 可突破宽高限制
- [[display]] — `inline` 元素忽略宽高

## 使用技巧

- `min()` / `max()` / `clamp()` 做响应式比媒体查询更简洁
- 设置 `width` 的同时可能需要 `box-sizing: border-box`，否则 padding/border 会让实际宽度变大
