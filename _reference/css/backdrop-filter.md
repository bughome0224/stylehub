---
tags:
  - CSS
  - 视觉效果
  - 滤镜
---

# backdrop-filter

## 作用

对元素**背后区域**应用滤镜效果（模糊、亮度、对比度等）。实现毛玻璃效果的核心属性。

## 常用值

| 值 | 效果 |
|----|------|
| `blur(px)` | 背景模糊 |
| `brightness(%)` | 背景亮度 |
| `contrast(%)` | 背景对比度 |
| `saturate(%)` | 背景饱和度 |
| `opacity(%)` | 背景透明度 |

## 示例

```css
backdrop-filter: blur(12px);
/* 对背后内容做 12px 高斯模糊 */

backdrop-filter: blur(12px) brightness(0.8);
/* 模糊 + 变暗，可组合多个滤镜 */
```

## 兼容性

需要加 `-webkit-` 前缀兼容 Safari/旧版 Chrome：

```css
backdrop-filter: blur(12px);
-webkit-backdrop-filter: blur(12px);
```

## 相关属性

- [[rgba-hsla]] — 半透明背景色，让下层内容透出
- [[border]] — 半透明边框增强玻璃边缘感
- [[box-shadow]] — 配合阴影增强浮层感
- [[border-radius]] — 圆角，毛玻璃卡片必备

## 相关参考

- [[box-shadow]]
- [[rgba-hsla]]
- [[linear-gradient]]
