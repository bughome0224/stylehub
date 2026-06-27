---
tags:
  - CSS
  - 间距
  - Flexbox
  - Grid
---

# gap

## 作用

Flex/Grid 容器中子元素之间的间距。

## 语法

```
gap: <行间距> <列间距>;
```

- 只写一个值时，行间距和列间距相同
- 两个值时，第一个是行间距（row-gap），第二个是列间距（column-gap）

### 拆写

```
row-gap: <值>;     /* 仅设行间距 */
column-gap: <值>;  /* 仅设列间距 */
```

### 适用范围

- `display: flex` — 主轴和交叉轴间距
- `display: grid` — 行间距和列间距
- `display: inline-flex` / `inline-grid` — 同上

### 取值

- 长度：`px`、`rem`、`%` 等
- 不可以为负值
- 默认值：`normal`（Grid 中为 0，Flex 中也为 0 但对齐时有微小间距）

## 示例

```css
.container {
  display: grid;
  gap: 20px;
  /* 行列间距均为 20px */
}

.container {
  display: flex;
  gap: 16px;
  /* Flex 子元素间距 16px */
}

/* 行列不同间距 */
.container {
  gap: 24px 20px;
  /* 行间距 24px，列间距 20px */
}
```

## 依赖属性

- [[display]] — 必须设为 `flex` 或 `grid`，否则无效

## 相关属性

- [[flex-direction]] — 决定间距方向
- [[justify-content]] — 配合控制子元素分布
- [[align-items]] — 配合控制子元素位置

## 使用技巧

- 比 `margin` 好：不会在首尾元素产生多余间距
- Grid 中响应式只需改列数，`gap` 保持统一
- 移动端 `gap: 16–20px`，桌面端 `gap: 24px` 是常见节奏
