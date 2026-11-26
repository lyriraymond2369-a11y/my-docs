# 我的技术文档（my-docs）

基于 MkDocs Material 的个人文档网站，使用 GitHub Actions 自动构建并部署到 GitHub Pages。

- 在线网站：<https://lyriraymond2369-a11y.github.io/my-docs/>
- 个人实验报告：[report/README.md](report/README.md)

## 本地预览

```bash
python -m venv .venv
# Windows PowerShell: .\.venv\Scripts\Activate.ps1
# Windows Git Bash:  source .venv/Scripts/activate
# macOS / Linux:     source .venv/bin/activate
python -m pip install -r requirements.txt
python -m mkdocs serve
```

构建（严格模式）：

```bash
python -m mkdocs build --strict
```

## 结构

- `docs/`：网站内容（四个页面）
- `mkdocs.yml`：站点配置
- `.github/workflows/deploy.yml`：自动构建与部署工作流
- `report/`：个人实验报告与截图
- `site/`：构建产物（自动生成，不提交）
