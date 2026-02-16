# 硅基牛马连连看 (Vibe Coding 特别版)

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new)

一个基于 Web 的赛博朋克风格连连看游戏，集成 MediaPipe 手势识别，支持摄像头隔空操作。

## 🎮 游戏特色

*   **赛博国潮风**：融合霓虹灯效、电子灯笼与传统春节元素的独特视觉体验。
*   **Vibe Coding**：沉浸式编码氛围，弹幕反馈与故障艺术风格。
*   **慧眼识珠 (手势控制)**：
    *   🖐 **移动**：食指指尖控制光标。
    *   👌 **点击**：食指与拇指捏合触发消除。
*   **核心玩法**：
    *   消除“牛”与“马”积累财富。
    *   避开“年兽”与干扰项。
    *   连击触发高能特效。

## 🛠️ 技术栈

*   **前端核心**: HTML5, CSS3, JavaScript (ES6+)
*   **视觉算法**: MediaPipe Hands (Google)
*   **无需构建**: 纯静态文件，开箱即用。

## 🚀 部署指南

本项目为纯静态网站，非常适合部署到 Vercel。

### 方式一：使用 GitHub (推荐)

1.  将本项目上传至 GitHub 仓库。
2.  登录 [Vercel](https://vercel.com)。
3.  点击 "Add New..." -> "Project"。
4.  选择导入你的 GitHub 仓库。
5.  点击 "Deploy"。

### 方式二：使用 Vercel CLI

如果你本地安装了 Node.js：

```bash
npm i -g vercel
vercel
```

## 📂 目录结构

*   `index.html`: 游戏主入口
*   `style.css`: 游戏核心样式
*   `vision_style.css`: 视觉控制模块样式
*   `game.js`: 连连看游戏逻辑
*   `vision.js`: 摄像头与手势识别逻辑

## ⚠️ 注意事项

*   手势识别需要摄像头权限。
*   请确保在光线充足的环境下游玩。
*   推荐使用 Chrome 或 Edge 浏览器以获得最佳性能。

---
*代码万行，不如 Vibe 一场。*
