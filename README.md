# 3D 粒子圣诞树 · Merry Christmas

单文件 Three.js 粒子圣诞树，打开即玩。

- 在线地址：https://zeyusong-bot.github.io/xmas-tree-3d/
- 原始文件：`C:\Users\27345\.gemini\antigravity\scratch\christmas-tree-3d\index.html`

## 线上版相对原文件的三处自适应修正

原文件在宽屏 / 手机会把树顶星星、树底与「Merry Christmas」文字裁出画面，本仓库的 index.html 做了三处改动（其余渲染与交互完全一致）：

1. 横屏相机距离 `26.5 → 34`（`const heroZ = aspect < 1 ? Math.min(60, Math.max(34, 24 / aspect)) : 34;`）
2. 相机高度 `2.8 → 3.4`
3. 文字基线上移 `GROUND_Y + 1.05 → GROUND_Y + 3.25`；竖屏文字缩放 `0.0155 → 0.0110`

## 操作

| 操作 | 效果 |
|---|---|
| 拖拽 / 滚轮 | 旋转 / 缩放视角 |
| 空格 或「星云」按钮 | 圣诞树 ⇄ 星云 |
| 「暖金」按钮 | 切换配色 |
| 「音乐」按钮 | 八音盒开 / 关 |
| 「纯净」按钮 | 隐藏界面 |
| 点击夜空 | 放烟花 |

## 自定义祝福语

`https://zeyusong-bot.github.io/xmas-tree-3d/?text=%E6%96%B0%E5%B9%B4%E5%BF%AB%E4%B9%90`
