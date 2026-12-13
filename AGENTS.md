# 通用刷题宝 · 维护规范（AGENTS.md）

> 任何人（包括 AI 维护者）在本仓库提新需求或修 Bug 前，必须先阅读并严格遵守本文件。

## 1. 项目基本结构

- 本仓库部署在 GitHub Pages 上，核心是一个纯静态单文件网页 `index.html`（无后端服务器、无 Node/Webpack 构建流程，修改后推送 `main` 分支即可自动上线）。
- 网页定位是全学科“通用刷题工具”，严禁在代码里写死任何特定科目的题库内容、个人题目数据或个人隐私信息。

## 2. 绝对不能触碰的 4 条安全与兼容红线

1. **严禁提交密钥**：绝对不能把 GitHub Token、Gist ID 等敏感信息硬编码写进 `index.html` 或仓库的任何文件里。Token 与 Gist ID 只能由用户在网页前端输入并保存在浏览器 `localStorage` 中。
2. **数据结构向后兼容**：
   - 本地存储键名：`universal_quiz_studio_v1`（题库与进度）、`universal_quiz_sync_cfg_v1`（云同步配置）。
   - 云端 Gist 备份文件名：`universal_quiz_studio_backup.json`。
   - 新增任何字段或功能时，必须对旧版 JSON 数据提供安全的默认值兼容（不得随意更改已有键名和数据结构），保证以前备份在 GitHub Gist 里的旧数据拉取下来依然能正常使用、不会丢失进度或错题。
3. **防吞字与防 XSS（极其重要）**：
   - 题干、选项、答案、解析、章节名、题库名里经常含有数学不等号（如 `<`、`>`）或代码片段，渲染到页面时必须继续使用 `.textContent` 或安全的 DOM 节点构建，严禁直接拼接进 `.innerHTML`。
   - 渲染完题目后，需按当前题库的 `enableLatex` 开关决定是否调用 `MathJax.typesetClear` + `MathJax.typesetPromise` 重新排版公式。
4. **移动端与多题型兼容**：
   - 所有界面改动必须同时适配手机触屏端（无横向溢屏，长公式通过 `mjx-container` 横向滚动）与电脑端（支持方向键切题）。
   - 任何涉及题库增删改查、解析导入或刷题模式的功能，必须同时兼容全部 5 种题型：`single`（单选）、`multi`（多选）、`judge`（判断）、`fill`（填空）、`short`（简答）。

## 3. 每次维护的标准工作流

1. 修改前先完整通读 `index.html` 相关模块，做精准、最小化的改动，不要误删现有功能（包括四大刷题模式、选项乱序、自动下一题、章节管理、AI 提示词生成器、`parseBankText` 解析器、JSON/TXT 导出以及 GitHub Gist 云同步）。
2. 检查 JS 语法、DOM ID 绑定和边界情况，确保离线状态（MathJax 未加载时）网页也能正常运作不报错。
3. 提交（Commit）并推送到 `main` 分支，等待 GitHub Pages 部署后，简洁说明：改了什么、线上大概何时生效、以及是否需要刷新浏览器或注意什么。

## 附：实现备注

- `index.html` 使用 CRLF 换行，修改时保持 CRLF，避免整文件 diff。
- 现有 `.innerHTML = ''` 仅用于清空容器，不属于拼接用户内容，可保留。
