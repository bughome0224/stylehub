---
tags:
  - CSS
  - Flexbox
  - 布局
---

# align-items

## 作用

Flex/Grid 容器中，子元素在**交叉轴**上的对齐方式。

## 语法

```
align-items: normal | stretch | center | start | end | flex-start | flex-end |
             baseline | first baseline | last baseline | safe center | unsafe center;
```

- `stretch` — 拉伸填满交叉轴（默认值，除非子元素有固定高度）
- `center` — 交叉轴居中
- `flex-start` / `start` — 交叉轴头部对齐
- `flex-end` / `end` — 交叉轴尾部对齐
- `baseline` — 文字基线对齐
- `normal` — Flexbox 中等同 `stretch`，Grid 中等同 `stretch`

注意：`start`/`end` 比 `flex-start`/`flex-end` 更新，行为基本相同，但后者兼容性更好。

### 默认值

- Flexbox：`stretch`
- Grid：`normal`（行为等同 `stretch`）

## 依赖属性

- [[display]] — 必须设为 `flex` 或 `grid`，否则无效
- [[flex-direction]] — 决定交叉轴方向

## 相关属性

- [[justify-content]] — 主轴对齐，常一起实现居中
- [[gap]] — 子元素间距

## 示例

```css
.container {
  display: flex;
  align-items: center;
  /* 子元素垂直居中 */
}
```
