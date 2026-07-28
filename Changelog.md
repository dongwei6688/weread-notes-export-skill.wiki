# 📋 更新日志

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
