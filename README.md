# 刘辉芃个人技术博客

这是一个适用于 Java 后端实习求职的个人技术博客与作品集网站，纯静态实现，可直接部署到 GitHub Pages。

## 目录结构

```text
.
├── index.html
├── styles.css
├── script.js
├── assets
│   ├── docs
│   │   └── liu-huipeng-resume.pdf
│   └── images
└── README.md
```

## 本地运行

方式一：直接双击打开 `index.html`。

方式二：使用本地静态服务预览：

```bash
node serve-local.cjs 8090
```

然后访问：

```text
http://localhost:8090
```

## GitHub Pages 部署步骤

1. 新建 GitHub 仓库，例如 `LiuHuipeng16.github.io` 或 `personal-blog`。
2. 将本项目文件提交到仓库根目录。
3. 进入仓库 `Settings` -> `Pages`。
4. 在 `Build and deployment` 中选择 `Deploy from a branch`。
5. 分支选择 `main`，目录选择 `/root`，保存。
6. 等待 GitHub Pages 构建完成。

如果仓库名是 `LiuHuipeng16.github.io`，访问地址通常是：

```text
https://LiuHuipeng16.github.io
```

如果仓库名是 `personal-blog`，访问地址通常是：

```text
https://LiuHuipeng16.github.io/personal-blog/
```

## 后续新增项目

在 `index.html` 中找到 `id="projects"` 的项目展示区域，复制一个 `<article class="project-card">...</article>`，修改：

- 项目名称
- 项目简介
- 技术栈标签
- 项目亮点
- GitHub 或在线演示链接

如果是重点项目，可以给卡片加上 `featured` 类：

```html
<article class="project-card featured">
  ...
</article>
```

## 后续新增博客

在 `index.html` 中找到 `id="blog"` 的博客区域，复制一个 `<article class="blog-card">...</article>`，修改分类、标题、摘要和文章链接即可。

```html
<article class="blog-card">
  <span>分类</span>
  <h3>文章标题</h3>
  <p>文章摘要。</p>
  <a href="文章链接" target="_blank" rel="noreferrer">查看文章</a>
</article>
```

当前博客卡片已链接到具体 CSDN 文章。后续新增文章时，建议继续使用单篇文章链接，而不是统一跳转到博客主页。

## 更新简历

替换以下文件即可保持下载按钮不变：

```text
assets/docs/liu-huipeng-resume.pdf
```

## 已实现功能

- 首页
- 关于我
- 技术栈
- 项目展示
- 博客文章卡片
- 联系方式
- GitHub 链接
- 简历下载按钮
- 返回顶部按钮
- 深色模式切换
- 响应式布局
