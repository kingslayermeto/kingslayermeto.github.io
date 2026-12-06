# 野蔷薇的呼吸

个人技术博客，主要记录 Linux 运维、Zabbix 监控、虚拟化和自托管应用的实践。网站使用 Hugo Extended 0.143.0 和 Stack 主题，通过 GitHub Pages 托管。 [访问博客](https://kingslayermeto.github.io/)

## 源码与发布

文章位于 Hugo 源码仓库的 `content/post/`，使用 Markdown 编写。本站的首页、文章页、RSS 和搜索索引由 Hugo 生成，存放在当前发布仓库。 [Hugo 源码仓库](https://github.com/kingslayermeto/blog)

在本机的 Codex 中，`kingslayermeto` 是源码项目，`blog` 对应发布目录 `C:\blog`。写文章和改模板时打开 `kingslayermeto`，检查发布文件时打开 `blog`。

## 本地预览

在 Hugo 源码目录启动预览。以下是当前 Windows 环境的命令。如果 Hugo 已加入 `PATH`，可将 `.\hugo.exe` 换成 `hugo`。

```powershell
Set-Location 'C:\hugo_extended_withdeploy_0.143.0_windows-amd64\kingslayermeto'
.\hugo.exe server -D
```

`-D` 会把草稿纳入预览。启动后可在 Codex 内置浏览器查看本地站点，按 `Ctrl+C` 停止服务。 [打开本地预览](http://localhost:1313/)

## 构建与发布

在源码目录运行 `.\hugo.exe` 可验证普通构建，产物默认写入源码目录下的 `public/`。

部分已上线文章在源码里仍标为 `draft: true`，所以重建当前发布版时使用 `-D`。运行发布构建前，核对文章清单，确认只包含已审核的内容。下面的命令会将生成文件直接写入 `C:\blog`，并为此次构建指定站点域名。

```powershell
.\hugo.exe -D --baseURL 'https://kingslayermeto.github.io/' --destination 'C:\blog'
```

构建后核对首页、文章链接和搜索索引，再到 `C:\blog` 查看 `git status` 和 `git diff`。发布仓库的更新通过 Git 提交和推送。 [查看写作和发布规范](AGENTS.md)
