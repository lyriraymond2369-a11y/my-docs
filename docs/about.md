# 关于本项目

## 项目目标

实现从 Markdown 文档到公开网站的自动化发布。

## 技术组成

| 工具 | 作用 |
| --- | --- |
| Markdown | 编写文档内容 |
| MkDocs Material | 将文档构建成静态网站 |
| GitHub Actions | 自动执行安装、构建和部署 |
| GitHub Pages | 托管并提供网站访问地址 |

## 工作原理

1. 我把内容写在 `docs/` 下的 Markdown 文件里。
2. 推送到 `main` 分支后，工作流自动安装依赖并执行 `mkdocs build`，把结果生成到 `site/`。
3. 构建产物被上传为 Pages artifact，再由官方部署任务发布到 GitHub Pages。
4. 访客通过 `https://<用户名>.github.io/my-docs/` 访问。

整个过程里，`site/` 是自动生成的产物，不需要手工编辑，也不应提交到仓库。
