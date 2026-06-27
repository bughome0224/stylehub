---
tags:
  - CSS
  - Flexbox
  - 布局
---

# justify-content

## 作用

Flex/Grid 容器中，子元素在**主轴**上的对齐方式。

## 语法

```
justify-content: normal | flex-start | flex-end | center | space-between |
                 space-around | space-evenly | start | end | left | right;
```

- `normal` — Flexbox 中等同 `flex-start`，Grid 中等同 `start`（默认值）
- `flex-start` / `start` — 主轴头部对齐
- `flex-end` / `end` — 主轴尾部对齐
- `center` — 主轴居中
- `space-between` — 两端对齐，间距均分，首尾无间距
- `space-around` — 每个子元素两侧间距相等（首尾间距是中间的一半）
- `space-evenly` — 所有间距完全相等（包括首尾与容器之间）

### 默认值

- 默认：`normal`（Flex 中为 `flex-start`，Grid 中为 `start`）

## 依赖属性

- [[display]] — 必须设为 `flex` 或 `grid`，否则无效
- [[flex-direction]] — 决定主轴方向，影响对齐行为

## 相关属性

- [[align-items]] — 交叉轴对齐，常一起实现居中
- [[gap]] — 子元素间距

## 示例

```css
.container {
  display: flex;
  justify-content: center;
  /* 子元素水平居中 */
}
```
