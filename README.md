# 野蔷薇的呼吸

个人技术博客，记录 Linux 运维、Zabbix 监控、虚拟化和自托管应用的实践。网站使用 Hugo Extended 0.143.0 和 Stack 主题构建，由 GitHub Pages 托管。

## 源码与发布

文章以 Markdown 编写，存放在 Hugo 源码项目的 `content/post/`。本仓库存放构建后的静态网页、RSS 和搜索索引。更新文章或模板后，从源码重新构建发布文件。

## 本地预览

在 Hugo 源码目录运行：

```sh
hugo server -D
```

打开 [本地预览](http://localhost:1313/)。`-D` 会把草稿纳入预览，按 `Ctrl+C` 停止服务。

## 构建与发布

普通构建的产物默认写入源码目录下的 `public/`。

```sh
hugo
```

重建现有发布版前，先核对文章清单。部分已上线文章在源码中仍标为草稿，因此重建现有发布版时需要 `-D`。确认构建范围仅包含已审核内容，再用实际站点地址和发布目录替换下方示例。

```sh
hugo -D --baseURL 'https://example.com/' --destination './site-output'
```

构建完成后，检查首页、文章链接和搜索索引，并在发布仓库运行 `git status` 和 `git diff` 核对变更。
