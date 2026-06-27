---
tags:
  - CSS
  - 布局
  - Grid
---

# grid-template-columns

## 作用

定义 CSS Grid 容器的列轨道数量与宽度，是控制网格横向结构的核心属性。

## 语法

```
grid-template-columns: <track-size> ...;
```

`track-size` 接受以下类型：

| 值类型 | 示例 | 说明 |
|--------|------|------|
| 固定宽度 | `200px`、`20rem` | 固定列宽 |
| 弹性单位 | `1fr`、`2fr` | 按比例瓜分剩余空间 |
| 百分比 | `50%`、`33%` | 相对容器宽度 |
| `auto` | `auto` | 内容自适应 |
| `minmax()` | `minmax(160px, 1fr)` | 最小/最大范围 |
| `repeat()` | `repeat(4, 1fr)` | 重复模式 |
| `auto-fit` | `repeat(auto-fit, minmax(200px, 1fr))` | 自动填满，空列折叠 |
| `auto-fill` | `repeat(auto-fill, minmax(200px, 1fr))` | 自动填满，空列保留 |

### `repeat()` 详细语法

```
repeat(<重复次数>, <轨道大小> [, <轨道大小>]*)
repeat(auto-fill, <轨道大小>)
repeat(auto-fit, <轨道大小>)
```

### 默认值

- 默认：`none`（无显式网格轨道）
- 未设置 `grid-template-columns` 时，Grid 容器只创建一列自动大小的隐式轨道

## 示例

```css
.grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 20px;
}

@media (min-width: 768px) {
  .grid {
    grid-template-columns: repeat(4, 1fr);
  }
}
```

## 依赖属性

- [[display]] — 必须设为 `grid`，否则无效

## 相关属性

- [[gap]] — 列间距和行间距
- [[justify-content]] — 网格整体水平对齐
- [[align-items]] — 网格项垂直对齐

## 使用技巧

- 卡片列表常用 `repeat(n, 1fr)` 保持等宽。
- 响应式布局中，可以在移动端减少列数，桌面端增加列数。
- 与 `gap` 搭配使用，比手动给卡片 margin 更稳定。
