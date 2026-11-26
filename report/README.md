# 实践项目2：个人实验报告

## 1. 基本信息

- GitHub 登录名：lyriraymond2369-a11y
- 姓名拼音：zhangwentao
- 个人仓库地址：https://github.com/wentao-2333/my-docs
- 最终网站地址：https://wentao-2333.github.io/my-docs/

## 2. 实践过程与关键截图

> 说明：把截图保存到本目录下的 `images/`，用相对路径嵌入，例如 `![个人仓库](images/01-repository.png)`。
> 每个步骤写清“做了什么、为什么这样做、结果是什么”。

### 2.1 仓库创建

（填写：在本人 GitHub 账号下新建公开仓库 my-docs 的过程）

![个人仓库](images/01-repository.png)

### 2.2 项目结构与 MkDocs 配置

（填写：目录结构、`docs/` 放内容、`nav` 决定导航、`site/` 是构建产物且不提交）

### 2.3 本地构建或预览

（填写：虚拟环境、安装依赖、`mkdocs build --strict` 与 `mkdocs serve`，检查了哪些页面/表格/代码块）

### 2.4 Pages 设置

（填写：Settings → Pages → Source 选择 GitHub Actions）

![Pages 设置](images/04-pages-source.png)

### 2.5 Actions 首次构建和部署

（填写：push 后工作流自动运行，build 与 deploy 均成功）

![Actions 成功](images/05-actions-success.png)

### 2.6 网站访问与四页导航检查

（填写：访问 https://wentao-2333.github.io/my-docs/，逐一打开首页、关于、使用指南、API 参考）

![网站效果](images/06-site.png)

### 2.7 第二次推送与自动更新验证

（填写：修改 docs/index.md 增加一句话，push 后自动触发新运行，刷新网站确认更新）

- 对应提交链接：
- 对应 Actions 运行链接：

![二次更新](images/07-second-deploy.png)

## 3. 问题与解决

（记录实际遇到的问题：现象、关键日志、原因、解决办法。若没遇到错误，说明你核对过哪些日志与配置。）

## 4. 原理理解

1. `docs/` 和 `site/` 各保存什么？为什么不用手工修改 `site/`？
2. 本次工作流在什么情况下自动运行？
3. `build` 与 `deploy` 两个任务有什么区别？
4. 只修改 `report/README.md` 会触发部署吗？为什么？
5. 本次方案为何无需创建 `gh-pages` 分支？

### 参考要点（请用自己的话改写）

1. `docs/` 是手写的源内容；`site/` 是 MkDocs 构建出的静态网站产物。`site/` 每次由构建自动生成，手工改会被下次构建覆盖，且它被 `.gitignore` 排除、由工作流上传为 artifact 发布，所以不需要也不应该手工改。
2. 当推送到 `main` 分支且改动命中 `docs/**`、`mkdocs.yml`、`requirements.txt`、`.github/workflows/deploy.yml` 时自动运行；也可在 Actions 页面用 `workflow_dispatch` 手动运行。
3. `build` 负责取源码、装 Python、装依赖、`mkdocs build` 并上传 `site/` 产物；`deploy` 依赖 `build`（`needs: build`），在 build 成功后才把产物发布到 Pages，并拥有 `pages: write`/`id-token: write` 权限。
4. 不会。工作流的 `paths` 只监听 `docs/**`、`mkdocs.yml`、`requirements.txt` 和工作流文件本身，改 `report/README.md` 不在触发范围内，因此不会触发部署（这是预期行为）。
5. 因为采用官方 Pages Actions 工作流：直接上传 `site/` 构建产物并发布到 Pages，由平台托管，不需要像旧方案那样把构建结果推到 `gh-pages` 分支再发布。
