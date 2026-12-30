# 更新记录

## v2.47.0 — 2026-12-30（附件内嵌可选版）

### 新增

- 整合为单一脚本“ChatGPT Exporter（附件内嵌可选版）”：单对话 HTML / JSON、批量 HTML / JSON / JSON (ZIP) 均可选择是否内嵌附件。
- 单对话 HTML 和 JSON 对话框新增“内嵌附件”复选框；点击“导出 HTML”或“OpenAI 官方格式”时按当前勾选状态导出。
- 批量导出对话框在 HTML / JSON / JSON (ZIP) 格式下显示“内嵌附件”复选框；Markdown、TavernAI、Ooba 不显示。
- 设置新增“内嵌附件”开关，作为默认状态（默认开启）；单对话和批量导出对话框中的复选框与设置同步。
- 关闭“内嵌附件”后，导出文件只保留附件文件名和链接，不再写入 base64 数据，体积显著减小。
- 旧版本按定位命名：v2.45.0 为“无附件内嵌版”，v2.46.0 为“附件内嵌版”。

### 继承自 v2.46.0

- HTML 和 JSON 导出支持内嵌上传附件；JSON 写入 `metadata.attachments.__exporterDataUrl` / `__exporterMime`。
- 附件卡片可点击打开，单文件内嵌上限 64 MB。
- 思考过程与耗时显示、日期分隔与消息时间、用户气泡、PDF 附件卡片。
- 隐藏 `open_thread_summary` 卡片组件恢复、SVG 代码块预览、图片内嵌。
- 热线法 / 径向热扩散示意图 fallback 与网页渲染内容捕获。
- ChatGPT 风格样式与暗色模式。

## v2.46.0 — 2026-12-30（附件内嵌版）

### 新增

- HTML 导出支持内嵌上传附件：通过 ChatGPT 文件接口下载对话中上传的 PDF、Word、Excel、文本等附件，转为 base64 写入 HTML。
- JSON 导出支持内嵌上传附件：单对话 JSON、批量 JSON、JSON (ZIP) 会将附件 base64 写入 `metadata.attachments.__exporterDataUrl`，并记录 `__exporterMime`；v2.45.0 的 JSON 保持不内嵌。
- 附件卡片支持点击打开：点击后通过 Blob 打开对应文件；普通浏览器优先新标签打开，被弹窗拦截时在当前标签打开。
- 附件卡片增加“打开”提示，保留文件类型图标、文件名和大小信息。
- 单文件内嵌上限 64 MB，超过上限时跳过内嵌并保留普通卡片。

### 继承自 v2.45.0

- 思考过程与耗时显示、日期分隔与消息时间、用户气泡、PDF 附件卡片。
- 隐藏 `open_thread_summary` 卡片组件恢复、SVG 代码块预览、图片内嵌。
- 热线法 / 径向热扩散示意图 fallback 与网页渲染内容捕获。
- ChatGPT 风格样式与暗色模式。

## v2.45.0 — 2026-12-30（无附件内嵌版）

### 新增

- 思考内容默认展开，显示“思考了 12s / 35s”等耗时。
- 聊天版式还原：日期分隔、消息时间、用户蓝色气泡、助手内容区。
- PDF 附件卡片：显示图标、文件名与 `PDF · 944 KB` 等元信息。
- 从 `open_thread_summary` 隐藏节点恢复 `<card>` 组件（含 Svelte `{#each}` 展开）。
- SVG 代码块渲染为图片预览，并保留“查看 SVG 源码”折叠。
- `image_group` / `safe_urls` 图片通过 `GM_xmlhttpRequest` 下载并内嵌为 data URL。
- 为 API 中缺失的热线法示意图、径向热扩散示意图提供内置简化 SVG fallback；支持捕获网页实际渲染内容优先替换。
- 补充表格、代码块、引用胶囊、暗色模式等 ChatGPT 风格 CSS。

### 其他

- 基于 ChatGPT Exporter v2.44.0 修改，版本号调整为 2.45.0。
- 移除 `@downloadURL` / `@updateURL`，避免自定义版本被上游更新覆盖。
