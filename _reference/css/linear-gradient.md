---
tags:
  - CSS
  - 颜色
  - 渐变
---

# linear-gradient

## 作用

创建**线性渐变**背景，沿一条直线从一种颜色过渡到另一种。

## 语法

```
linear-gradient(角度, 色标1, 色标2, ...)
```

## 示例

```css
/* 135 度对角渐变 */
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);

/* 从左到右 */
background: linear-gradient(to right, #ff7e5f, #feb47b);

/* 多色渐变 */
background: linear-gradient(to bottom, #e66465, #9198e5, #4a90d9);
```

## 常用角度

| 角度 | 方向 |
|------|------|
| `to bottom` / `180deg` | 上→下 |
| `to right` / `90deg` | 左→右 |
| `135deg` | 左上→右下 |
| `45deg` | 左下→右上 |
