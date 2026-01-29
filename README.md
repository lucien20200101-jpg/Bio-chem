# Bio-chem

## 项目结构

- `biochem-platform/`：Vue 3 + Vite 前端应用目录。

## ONLINE DEVELOPMENT（在线开发）

以下步骤适用于 GitHub Codespaces：

1. 进入前端目录：
   ```bash
   cd biochem-platform
   ```
2. 安装依赖（任选其一）：
   ```bash
   npm install
   # 或
   npm ci
   ```
3. 启动开发服务器并开放端口：
   ```bash
   npm run dev -- --host 0.0.0.0 --port 5173
   ```
4. 在 Codespaces 的「Ports」面板中找到 5173 端口，点击「Open in Browser」打开预览。
5. 构建校验：
   ```bash
   npm run build
   ```

## 中国网络环境约束（必须遵守）

- 禁止使用外部字体（例如 Google Fonts）。
- 禁止使用外部图片 CDN。
- 禁止使用第三方脚本或 CDN 链接。

## 中文界面要求（必须遵守）

- 所有可见 UI 文本必须是中文。
- 仅保留必要的生化缩写/符号（如 ATP、NADH、TCA、pH、Km、Vmax、CoA、FADH2、β氧化）。
- “Glucose” 必须写为“葡萄糖”。
