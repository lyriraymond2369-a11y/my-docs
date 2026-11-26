# 使用指南

1. 修改 `docs` 目录中的 Markdown 文件。
2. 在本地预览并检查页面及链接。
3. 提交修改并推送到 `main` 分支。
4. 在 Actions 页面查看构建与部署状态。
5. 打开网站检查内容是否更新。

## 常用命令

- `python -m mkdocs serve`：本地预览（默认 <http://127.0.0.1:8000/>）。
- `python -m mkdocs build --strict`：构建网站并严格检查警告，警告也会被视为错误。

## 小贴士

- 页面之间的链接直接用相对文件名，例如 `[关于](about.md)`。
- 本地预览时修改文件会自动刷新，方便边写边看。
- 只修改 `report/` 或 `README.md` 不会触发部署，因为工作流只监听 `docs/**`、`mkdocs.yml`、`requirements.txt` 和工作流文件本身。
