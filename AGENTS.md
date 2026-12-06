# 项目说明

这是一个使用 Hugo 构建的个人技术博客，使用 Git 管理版本，通过 GitHub Pages 托管。

- Hugo 源码目录为 `C:\hugo_extended_withdeploy_0.143.0_windows-amd64\kingslayermeto`，对应 GitHub 仓库 `kingslayermeto/blog`。文章、模板和站点配置在这里维护。
- 当前目录 `C:\blog` 是发布仓库，对应 `kingslayermeto/kingslayermeto.github.io`，存放生成的静态网页。修改博客内容时，先改源码，再用 Hugo 生成发布文件。

## 基本原则

- 优先使用中文交流和撰写文章。
- 保持现有博客风格、目录结构和文章链接。
- 未经用户许可，不修改主题、站点配置或历史文章，也不升级 Hugo 和相关依赖。

## 文章写作规范

- 使用 Markdown，遵循已有文章的 Front Matter 格式。新文章默认设置 `draft: true`。
- 分类和标签优先复用现有值。图片遵循博客现有的存储和引用方式。
- 技术文章应包含必要的步骤和代码示例。核对命令、参数和技术结论，不虚构测试结果或个人经历。

## 开发规范

- 优先采用最小修改。需要调整模板时，优先通过站点自身的 `layouts/` 覆盖主题模板。
- 保持现有 URL 和历史文章链接有效，尤其是文章的 `slug` 和永久链接。
- 不提交账号密码、Token 或其他敏感信息。

## 本地预览与构建

在 PowerShell 中进入 Hugo 源码目录，用项目附带的 `hugo.exe` 预览，包括草稿。

```powershell
Set-Location 'C:\hugo_extended_withdeploy_0.143.0_windows-amd64\kingslayermeto'
.\hugo.exe server -D
```

启动后打开 [本地预览](http://localhost:1313/)，按 `Ctrl+C` 停止服务。

在同一目录执行普通构建，检查 Hugo 输出和改动涉及的页面。默认输出到源码目录下的 `public/`。

```powershell
.\hugo.exe
```

## Git 规范

- 修改前检查相关仓库的 `git status`。修改后检查 `git diff` 和 `git status`，核对新增文件和生成文件是否符合预期。
- 保留用户尚未提交的改动。未经用户许可，不执行 `git commit`、`git push` 或破坏性 Git 操作。

## 发布规范

- 新文章经用户审核后才取消草稿状态。发布前通过 Hugo 构建测试，并核对首页、文章链接和搜索索引。
- 部分已发布文章的源码仍标为草稿。重建包含这些文章的发布版时使用 `-D`，并先核对生成的文章清单，确认发布范围只包含已审核的内容。
- 在 Hugo 源码目录执行下面的命令，可按当前博客的发布范围构建，显式指定 GitHub Pages 域名和本地发布目录。

```powershell
.\hugo.exe -D --baseURL 'https://kingslayermeto.github.io/' --destination 'C:\blog'
```

- 本地构建完成后，检查 `C:\blog` 的差异。提交和推送按上面的 Git 规范执行。
- 如仓库已配置 GitHub Actions，以项目现有工作流为准。
