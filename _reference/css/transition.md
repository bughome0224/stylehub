---
tags:
  - CSS
  - 动画
  - 过渡
---

# transition

## 作用

让 CSS 属性变化时产生**平滑过渡**动画，而不是瞬间跳变。

## 语法

```
transition: <属性> <时长> <缓动函数> <延迟>;
```

## 示例

```css
/* 0.3 秒渐变背景色 */
transition: background 0.3s ease;

/* 所有属性都过渡 */
transition: all 0.3s ease;

/* 多个属性分别过渡 */
transition: background 0.3s ease, transform 0.5s ease-out;
```

## 常用缓动函数

| 值 | 效果 |
|----|------|
| `ease` | 慢→快→慢（默认） |
| `linear` | 匀速 |
| `ease-in` | 慢→快 |
| `ease-out` | 快→慢 |
| `ease-in-out` | 慢→快→慢 |

## 相关属性

- [[transform]] — 最常见的过渡属性
- [[box-shadow]] — 阴影过渡
- [[rgba-hsla]] — 颜色过渡

## 使用技巧

- 时长通常在 0.2s–0.5s，太慢会卡
- `ease` 最自然，`linear` 看起来机械
- 过渡应加在元素**基础状态**上，不是 hover 状态
