---
tags:
  - CSS
  - 字体
---

# font-size

## 作用

设置字体大小。

## 语法

```
font-size: <absolute-size> | <relative-size> | <length> | <percentage>;
```

### 长度值

| 写法 | 说明 |
|------|------|
| `font-size: 14px;` | 像素，最常用 |
| `font-size: 14pt;` | 磅，主要用于打印 |
| `font-size: 1rem;` | 相对根元素字号（推荐） |
| `font-size: 1em;` | 相对父元素字号 |

### 关键字值

`<absolute-size>` 关键字，相对于用户默认字号（`medium`，通常 16px）按比例缩放：

| 值 | 比例 | 参考像素（16px 默认） | 映射 HTML |
|----|------|----------------------|-----------|
| `xx-small` | 60% | ~10px | h6 |
| `x-small` | 75% | ~12px | — |
| `small` | 89% | ~14px | h5 |
| `medium` | 100% | 16px | h4 |
| `large` | 120% | ~19px | h3 |
| `x-large` | 150% | 24px | h2 |
| `xx-large` | 200% | 32px | h1 |
| `xxx-large` | 300% | 48px | — |

`<relative-size>` 关键字，相对父元素缩放一档：

| 值 | 说明 |
|----|------|
| `smaller` | 比父元素小一档 |
| `larger` | 比父元素大一档 |

### Viewport 单位

| 值 | 说明 |
|----|------|
| `font-size: 2vw;` | 视口宽度的 2% |
| `font-size: clamp(1rem, 2vw, 2rem);` | 响应式字号，在 min/max 间随视口缩放 |

## 常用值

| 值 | 场景 |
|----|------|
| 12px | 辅助说明 |
| 13–14px | 描述文字 |
| 15–16px | 正文 / 小标题 |
| 18–24px | 中等标题 |
| 32–48px | 页面大标题 |

## 示例

```css
.title {
  font-size: 15px;
}

.desc {
  font-size: 13px;
}
```

## 相关属性

- [[font-weight]] — 字重，与字号搭配形成视觉层级
- [[line-height]] — 行高，推荐行高 = 字号 × 1.5
- [[letter-spacing]] — 字距，大标题常需稍收紧
- [[color]] — 文字颜色

## 使用技巧

- 移动端字体通常比桌面端小 1px
- 尽量用 `rem` 做相对单位（1rem = 根元素字号），但像素值更直观
