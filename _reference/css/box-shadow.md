---
tags:
  - CSS
  - 视觉效果
  - 阴影
---

# box-shadow

## 作用

给元素添加一个或多个阴影。

## 语法

```
box-shadow: <offset-x> <offset-y> <blur> <spread> <color>;
```

| 参数 | 说明 |
|------|------|
| offset-x | 水平偏移，正值向右 |
| offset-y | 垂直偏移，正值向下 |
| blur | 模糊半径，可选，默认 0 |
| spread | 扩散半径，可选，默认 0 |
| color | 颜色值 |

## 相关属性

- [[rgba-hsla]] — 阴影颜色通常用半透明值
- [[border-radius]] — 阴影会跟随圆角
- [[transition]] — 阴影过渡动画
- [[border]] — 常与阴影搭配做分层

## 示例

```css
/* 基础阴影 */
box-shadow: 0 4px 30px rgba(0, 0, 0, 0.1);

/* 向内阴影 */
box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.34);

/* 多层阴影（逗号分隔） */
box-shadow:
  0 15px 35px rgba(0, 0, 0, 0.08),
  inset 0 1px 0 rgba(255, 255, 255, 0.34);
```

## 使用技巧

- 模糊值越大越柔和，越小阴影越「硬」
- 用 `rgba()` 控制阴影透明度，比纯黑色自然
- `inset` 向内阴影常用于模拟内发光、凹槽感
