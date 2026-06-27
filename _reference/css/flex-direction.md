---
tags:
  - CSS
  - Flexbox
  - 布局
---

# flex-direction

## 作用

设置 Flex 容器中子元素的**排列方向**。

## 语法

```
flex-direction: row | row-reverse | column | column-reverse;
```

- `row` — 主轴水平，左→右（默认值）
- `row-reverse` — 主轴水平，右→左
- `column` — 主轴垂直，上→下
- `column-reverse` — 主轴垂直，下→上

注意：改变方向后，交叉轴对齐属性（`align-items`/`justify-content`）的行为会互换。

### 默认值

- 默认：`row`

## 依赖属性

- [[display]] — 必须设为 `flex`，否则无效

## 相关属性

- [[align-items]] — 交叉轴对齐，方向改变后交叉轴也改变
- [[justify-content]] — 主轴对齐方向由本属性决定
- [[gap]] — 子元素间距

## 值

| 值 | 效果 |
|----|------|
| `row` | 水平从左到右（默认） |
| `row-reverse` | 水平从右到左 |
| `column` | 垂直从上到下 |
| `column-reverse` | 垂直从下到上 |


## 示例

```css
.card {
  display: flex;
  flex-direction: column;
  /* 子元素垂直堆叠 */
}
```
