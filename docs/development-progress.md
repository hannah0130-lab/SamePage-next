# SamePage 开发进度

## 2026-12-06 · 阅读随记按文章归档

基于 GitHub `main` 的 `8a3d1b2`。浏览库、日记库随记和日记整理素材使用同一份阅读记录。原对话使用已保存的会话与消息。

### 数据与兼容性

- `reading_history` 提供文章 ID、实际标题、原文地址、作者及阅读时间。`notes.content_id` 关联文章，原文收录在 `original_text`，普通随记仍保存于 `note_text`。
- `messages` 保留文章 ID、会话 ID 和消息 ID。`quote_message_links` 在收到用户的引用消息时写入引用随记 ID、原始会话 ID 和用户消息 ID。同一引用可以保留多个定位。已有高亮可按稳定记录 ID，或文章内精确偏移和原文复用。
- `/api/library` 的随记提供 `quoteLinks`、`sourceMessageIds`、`createdAt` 和 `creationOrder`。`/api/conversations` 保持原有响应结构，按实际文章与会话分别返回已保存的消息。时间相同的随记和消息按写入顺序展示。
- 仅高亮、真正引用后聊天、手动保存个人想法或书友回复都可以成为文章素材。普通阅读聊天保留在原对话里。无文章来源的旧随记继续保留，已有日记仍能查看历史来源。
- 数据库启动时增量创建关联表。已有随记、原始消息、日记和模拟数据标识原样保留。历史引用只有在可以确定消息 ID 时才会显示定位入口。

### 验证

- 后端单元与集成测试共 42 项通过，包含原文高亮复用、多位置定位、会话边界和用户数据隔离。
- 在真实 Chromium 和独立 SQLite 测试库中验证了文章分组、仅高亮、无引用聊天、会话切换、两次引用定位、筛选及滚动状态恢复、素材多选与部分选中、日期筛选、已删除消息提示及空状态。消息经实际应用接口持久化，书友回复使用测试模型。
- 已通过实际界面验证不选素材发起聊天、生成及保存日记、渲染纪念书签和回溯旧日记的无文章来源随记。生成请求仅包含明确选择的素材或本次整理发言。
- 在浏览器阅读页通过真实正文选区发送消息，验证原文与已保存的消息 ID 关联。取消引用后继续聊天，原引用关联数保持不变。
- 网页与扩展后端分别通过 `4190` 和 `4181` 提供本次改动。Chrome 已重新加载 `0.1.4`。在知乎中从扩展打开「书友空间」会进入 `4181`，继承该服务已有的阅读数据。

### 界面截图

| 界面 | 修改前 | 修改后 |
| --- | --- | --- |
| 浏览库和文章层级 | [修改前](verification/reading-archive/before-01-reading-library.png) | [修改后](verification/reading-archive/after-01-reading-library.png) |
| 日记库随记 | [修改前](verification/reading-archive/before-02-journal-notes.png) | [修改后](verification/reading-archive/after-02-journal-notes.png) |
| 日记整理素材 | [修改前](verification/reading-archive/before-03-journal-materials.png) | [修改后](verification/reading-archive/after-03-journal-materials.png) |
| 原对话和引用定位 | | [完整会话](verification/reading-archive/after-04-original-conversation.png) · [定位到原消息](verification/reading-archive/after-05-targeted-conversation.png) |

### 历史关联边界

已归属文章的历史聊天仍可从文章打开。没有可靠原文锚点的历史摘录不会显示定位入口。同一个扩展标签页刷新时延续当前会话，独立会话按真实会话 ID 展示。浏览库中的日期筛选使用实际已保留的最近阅读时间及随记日期。

### 文件清单

- 新增 `frontend/services/reading-archive.js`、`frontend/styles/reading-archive.css`、本进度文档和 `docs/verification/reading-archive/` 中的验收截图。
- 数据与接口修改 `backend/database/schema.sql`、`backend/services/store.py`、`backend/agent/companion.py`、`backend/main.py`。
- 阅读空间修改 `frontend/index.html`、`frontend/services/bridge.js`、`frontend/services/samepage-space-guide.js`、`frontend/src/zhihu-reading.js`。
- 阅读端修改 `frontend/services/samepage-panel.js`、`frontend/services/companion-page.js`、`extension/content.js`、`extension/manifest.json`。
- 回归测试修改 `tests/integration/test_flow.py`。
