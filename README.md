# 齐书志的个人网站

使用 [Quarto](https://quarto.org) 构建的个人网站，自动部署到 [GitHub Pages](https://SHUZHIQI.github.io/my-website)。

## 项目结构

```
my-website/
├── _quarto.yml          # 网站配置文件
├── index.qmd            # 首页
├── about.qmd            # 关于我
├── projects.qmd         # 项目展示
├── styles.css           # 自定义样式
├── assets/              # 图片等资源文件
│   └── avatar.png       # 头像（请替换为您自己的）
└── .github/
    └── workflows/
        └── publish.yml  # GitHub Actions 自动部署配置
```

## 本地运行

1. 安装 [Quarto](https://quarto.org/docs/get-started/)

2. 克隆本仓库：
   ```bash
   git clone https://github.com/SHUZHIQI/my-website.git
   cd my-website
   ```

3. 本地预览：
   ```bash
   quarto preview
   ```

4. 渲染网站：
   ```bash
   quarto render
   ```

## 部署到 GitHub Pages

本项目使用 GitHub Actions 自动部署。每次推送到 `main` 分支时，会自动：
1. 渲染 Quarto 网站
2. 将生成的 HTML 文件部署到 GitHub Pages

**网站地址**：https://SHUZHIQI.github.io/my-website

## 自定义

- 修改 `_quarto.yml` 更改网站标题、导航等配置
- 编辑 `.qmd` 文件更新页面内容
- 修改 `styles.css` 自定义样式
- 将头像图片放到 `assets/avatar.png`
