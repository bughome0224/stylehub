---
tags:
  - CSS
  - 边框
---

# border

## 作用

给元素添加边框。

## 语法

### 简写

```
border: <border-width> <border-style> <border-color>;
```

### 拆写（分别控制各边）

| 属性 | 说明 |
|------|------|
| `border-width` | 四边宽度 |
| `border-style` | 四边样式 |
| `border-color` | 四边颜色 |

### 单边控制

```
border-top:    <width> <style> <color>;
border-right:  <width> <style> <color>;
border-bottom: <width> <style> <color>;
border-left:   <width> <style> <color>;
```

### 默认值

- `border-width` 默认 `medium`（约 3px），设为 `0` 可隐藏
- `border-style` 默认 `none`（不显示，除非显式设置样式）
- `border-color` 默认 `currentColor`

## 示例

```css
/* 实线边框 */
border: 1px solid rgba(0, 0, 0, 0.06);

/* 半透明白色边框 — 玻璃态亮边效果 */
border: 1px solid rgba(255, 255, 255, 0.3);

/* 单独设置某一边 */
border-bottom: 2px solid #000;
```

## 常用样式值

| 值 | 效果 |
|----|------|
| `solid` | 实线 |
| `dashed` | 虚线 |
| `none` | 无边框 |

## 相关属性

- [[border-radius]] — 圆角
- [[rgba-hsla]] — 半透明边框颜色
- [[box-shadow]] — 阴影配合分层
- [[padding]] — 边框内侧到内容的距离

## 使用技巧

- 玻璃态效果中，`1px solid rgba(255,255,255,0.3)` 产生边缘亮边
- 边框颜色用 `rgba()` 更柔和，比 `#ccc` 灵活
