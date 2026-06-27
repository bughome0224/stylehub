---
tags:
  - CSS
  - 形状
---

# border-radius

## 作用

给元素设置圆角。

## 示例

```css
/* 统一圆角 */
border-radius: 12px;

/* 四个角分别设置 */
border-radius: 12px 24px 12px 24px;

/* 正圆（搭配等宽高） */
border-radius: 50%;

/* 胶囊形 */
border-radius: 999px;
```

## 相关属性

- [[border]] — 圆角与边框配合
- [[box-shadow]] — 阴影会跟随圆角
- [[width-height]] — `50%` 圆角需等宽高

## 使用技巧

- 小圆角（4–8px）：卡片、输入框
- 中等圆角（12–24px）：按钮、弹窗
- 大圆角（32px+）：大卡片、浮层
- `50%` + 等宽高 = 正圆形
- `999px` = 胶囊形（两端半圆）
