## v1.2.4 (2026-07-28)

### Changed
- 决策表前置 + 错误处理具体化 + 路径修正

## v1.2.3 (2026-07-28)

### Changed
- YAML 精简至 3 字段，对齐 anthropics 标准
- 标题纯英文 + 新增 Overview 节

# 📋 更新日志

## v1.2.2 (2026-07-28)

### Changed
- **对标 anthropics docx skill**：操作规范改为可执行算法代码（API 分页回退、章节树构建、评论 4 策略匹配、同名书合并）
- **新增错误处理表**：5 种常见错误原因与处理方式

## v1.2.1 (2026-07-28)

### Fixed
- **开发产物清理**：删除 crontab 节中的路径占位符 `/path/to/weread-notes-export`

## v1.2.0 (2026-07-28)

### Changed
- **去除冗余节**：删除"依赖"（无外部依赖）、"获取 API Key"用户指引（Agent 不需要）、"脚本说明"表格（与 Decision Guide 重复）
- **精简配置**：API Key 获取方式合并为一行说明
- **整体压缩**：SKILL.md 从 118 行精简至 82 行，保留 Agent 必需信息

## v1.1.0 (2026-07-28)

### Added

- **npx skills add 支持**：已上架 [skills.sh](https://www.skills.sh) 生态，支持跨平台一键安装
  ```bash
  npx skills add dongwei6688/weread-notes-export-skill
  ```
- Hermes metadata：tags + related_skills

### Changed

- SKILL.md 全面重构：安装说明优先推荐 npx skills add
- README.md 全面更新：去掉硬编码路径，使用相对路径
- Wiki：Quick-Start 新增 npx skills add 安装方式

---

## v1.0.0 (2026-07-22)

### Added

- 核心导出引擎 `export_weread_notes.py`：按章节树组织划线/评论
- 每日增量同步脚本 `daily_sync_weread.py`
- 批量格式整理脚本 `format_notes.py`
- 同名书合并策略（同作者合并，不同作者分别保存）
- 安全文件名处理（`:`、`|`、`/`、`\` 自动替换）
- 条目间分隔线格式
- 评论与划线关联匹配
- 跨平台 SKILL.md 格式（Hermes / OpenClaw / Workbuddy / Claude Code 等）

### Notes

- 纯 Python 3 标准库，零外部依赖
- 本仓库于 2026-07-28 完成首次发布

### Changed
- YAML 精简至 3 字段，对齐 anthropics 标准
- 标题纯英文 + 新增 Overview 节

# 📋 更新日志

## v1.2.2 (2026-07-28)

### Changed
- **对标 anthropics docx skill**：操作规范改为可执行算法代码（API 分页回退、章节树构建、评论 4 策略匹配、同名书合并）
- **新增错误处理表**：5 种常见错误原因与处理方式

## v1.2.1 (2026-07-28)

### Fixed
- **开发产物清理**：删除 crontab 节中的路径占位符 `/path/to/weread-notes-export`

## v1.2.0 (2026-07-28)

### Changed
- **去除冗余节**：删除"依赖"（无外部依赖）、"获取 API Key"用户指引（Agent 不需要）、"脚本说明"表格（与 Decision Guide 重复）
- **精简配置**：API Key 获取方式合并为一行说明
- **整体压缩**：SKILL.md 从 118 行精简至 82 行，保留 Agent 必需信息

## v1.1.0 (2026-07-28)

### Added

- **npx skills add 支持**：已上架 [skills.sh](https://www.skills.sh) 生态，支持跨平台一键安装
  ```bash
  npx skills add dongwei6688/weread-notes-export-skill
  ```
- Hermes metadata：tags + related_skills

### Changed

- SKILL.md 全面重构：安装说明优先推荐 npx skills add
- README.md 全面更新：去掉硬编码路径，使用相对路径
- Wiki：Quick-Start 新增 npx skills add 安装方式

---

## v1.0.0 (2026-07-22)

### Added

- 核心导出引擎 `export_weread_notes.py`：按章节树组织划线/评论
- 每日增量同步脚本 `daily_sync_weread.py`
- 批量格式整理脚本 `format_notes.py`
- 同名书合并策略（同作者合并，不同作者分别保存）
- 安全文件名处理（`:`、`|`、`/`、`\` 自动替换）
- 条目间分隔线格式
- 评论与划线关联匹配
- 跨平台 SKILL.md 格式（Hermes / OpenClaw / Workbuddy / Claude Code 等）

### Notes

- 纯 Python 3 标准库，零外部依赖
- 本仓库于 2026-07-28 完成首次发布
