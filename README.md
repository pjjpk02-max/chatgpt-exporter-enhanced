# ChatGPT Exporter Enhanced

基于 [pionxzh/chatgpt-exporter](https://github.com/pionxzh/chatgpt-exporter) v2.44.0 修改的增强版油猴脚本，重点增强 **HTML 导出**：让离线 HTML 尽可能还原 ChatGPT 网页端的显示效果，并支持把对话中上传的附件一起内嵌进 HTML。

> 非官方修改版，与 OpenAI / ChatGPT 无关。原项目作者为 [pionxzh](https://github.com/pionxzh)，遵循 MIT 许可证。

## 两个版本

| 版本 | 定位 | 主要特性 |
| --- | --- | --- |
| [v2.45.0](./ChatGPT-Exporter-2.45.0.user.js) | 网页还原增强版 | 思考过程与耗时、日期分隔与消息时间、用户气泡、PDF 附件卡片、SVG 代码块预览、隐藏卡片组件恢复、图片内嵌、动态示意图 fallback、ChatGPT 风格样式 |
| [v2.46.0](./ChatGPT-Exporter-2.46.0.user.js) | 附件内嵌增强版（推荐） | 包含 v2.45.0 全部功能，并新增：导出时下载上传的附件并以 base64 内嵌到 HTML，点击附件卡片直接打开对应文件 |

### v2.45.0 — 网页还原增强版

在保留原脚本 Markdown / HTML / JSON / 截图等导出能力的基础上，HTML 导出新增：

- **思考内容默认展开**：显示 ChatGPT 的“思考了 12s / 35s”等耗时信息。
- **聊天版式还原**：日期分隔、消息时间、用户蓝色气泡、助手内容区。
- **附件卡片**：显示 PDF 图标、文件名和 `PDF · 944 KB` 等元信息。
- **卡片组件恢复**：从 API 中 `open_thread_summary` 隐藏节点恢复 `<card>` 组件（如纤维各向异性示意图），并展开 Svelte `{#each}` 模板。
- **SVG 代码块预览**：把 fenced SVG 渲染为图片预览，同时保留“查看 SVG 源码”折叠入口。
- **图片内嵌**：`image_group` / `safe_urls` 中的图片通过 `GM_xmlhttpRequest` 下载并转为 data URL 内嵌，离线可看。
- **动态示意图 fallback**：对 API 中不存在的热线法示意图和径向热扩散示意图，使用内置简化 SVG 补全；如果导出时网页已渲染真实组件，优先捕获页面实际内容。
- **样式增强**：表格、代码块、引用胶囊、暗色模式等 ChatGPT 风格样式。

### v2.46.0 — 附件内嵌增强版（推荐）

包含 v2.45.0 的全部功能，并新增：

- **上传附件内嵌**：导出 HTML 时通过 ChatGPT 文件接口下载对话中上传的附件（PDF、Word、Excel、文本等），转为 base64 直接嵌入 HTML，离线也能打开。
- **点击打开文件**：附件卡片变为可点击样式，右侧显示“打开”；点击后通过 Blob 打开对应文件。普通浏览器优先新标签打开 PDF，若被弹窗拦截则在当前标签打开。
- **体积控制**：单个附件超过 64 MB 时跳过内嵌并保留普通卡片，避免 HTML 过大。
- **登录态复用**：使用当前 ChatGPT 登录会话访问文件接口，不需要额外配置 Token。

## 安装

1. 安装 [Tampermonkey](https://www.tampermonkey.net/)（油猴）浏览器扩展。
2. 新建脚本，把 [`ChatGPT-Exporter-2.46.0.user.js`](./ChatGPT-Exporter-2.46.0.user.js)（推荐）或 [`ChatGPT-Exporter-2.45.0.user.js`](./ChatGPT-Exporter-2.45.0.user.js) 的内容粘贴进去并保存；也可以直接把 `.user.js` 文件拖进油猴安装。
3. 打开 ChatGPT 对话页面，点击导出按钮，格式选择 **HTML**，勾选要导出的对话后导出。
4. 首次导出带图片的对话时，油猴会请求 `GM_xmlhttpRequest` 跨域权限（`images.openai.com`、`*.openai.com`、`*.oaiusercontent.com`），允许即可。

> 建议使用 v2.46.0；如果只需要网页还原效果、不需要内嵌上传文件，可以用体积更小的 v2.45.0。

## 已知限制

- 部分服务端动态渲染组件（例如热线法测试示意图）并不存在于 API JSON 中，离线导出使用内置简化示意图替代；若导出时网页已渲染真实组件，会优先捕获页面内容。
- 附件内嵌依赖导出时的 ChatGPT 登录状态和文件接口；如果会话已失效或文件已被删除，卡片仍会保留，但无法内嵌。
- 内嵌附件会让 HTML 体积明显增大（示例对话约 6.7 MB）。
- 这是面向个人备份的修改版，导出的 HTML 可能包含对话隐私内容，分享前请自行检查。
- 为避免被官方版本覆盖，脚本移除了上游的 `@downloadURL` / `@updateURL` 自动更新地址。

## 版本记录

详见 [CHANGELOG.md](./CHANGELOG.md)。

## 许可证

[MIT](./LICENSE)。原始项目 Copyright (c) 2022-Present Pionxzh；本仓库的修改部分同样以 MIT 许可证提供。
