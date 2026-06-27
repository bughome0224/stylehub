---
tags:
  - CSS
  - 视觉效果
  - 动画
---

# transform

## 作用

对元素进行位移、缩放、旋转或倾斜变换，不改变文档流中的原始占位。

## 语法

```
transform: <函数> [<函数>]*;
```

多个函数用空格分隔，从右向左应用。

### 位移函数

| 函数 | 说明 |
|------|------|
| `translateX(<长度/百分比>)` | 水平位移 |
| `translateY(<长度/百分比>)` | 垂直位移 |
| `translateZ(<长度>)` | Z 轴位移（需 3D 上下文） |
| `translate(<x>, <y>)` | 水平 + 垂直 |
| `translate3d(<x>, <y>, <z>)` | 三维位移 |

### 缩放函数

| 函数 | 说明 |
|------|------|
| `scale(<倍数>)` | 整体缩放 |
| `scaleX(<倍数>)` | 水平缩放 |
| `scaleY(<倍数>)` | 垂直缩放 |
| `scale3d(<x>, <y>, <z>)` | 三维缩放 |

### 旋转函数

| 函数 | 说明 |
|------|------|
| `rotate(<角度>)` | 2D 旋转 |
| `rotateX(<角度>)` | 绕 X 轴旋转 |
| `rotateY(<角度>)` | 绕 Y 轴旋转 |
| `rotateZ(<角度>)` | 绕 Z 轴旋转 |
| `rotate3d(<x>, <y>, <z>, <角度>)` | 绕任意轴旋转 |

### 倾斜函数

| 函数 | 说明 |
|------|------|
| `skew(<ax>, <ay>)` | X + Y 倾斜 |
| `skewX(<角度>)` | X 轴倾斜 |
| `skewY(<角度>)` | Y 轴倾斜 |

### 组合示例

```css
transform: translateX(-50%) translateY(-50%);
transform: translateY(-2px) scale(1.04);
transform: rotate(45deg) scale(1.2);
```

## 常用值

## 示例

```css
.card {
  transition: transform 0.3s ease;
}

.card:hover {
  transform: translateY(-2px);
}
```

## 相关属性

- [[transition]] — 需要配合过渡才有动画效果
- [[box-shadow]] — 常一起做 hover 抬起效果

## 使用技巧

- hover 上浮通常用 `translateY(-2px)` 到 `translateY(-6px)`，幅度太大会显得跳。
- 与 [[transition]] 搭配使用可以获得平滑反馈。
- `transform` 不会触发布局重排，适合做微交互动画。
