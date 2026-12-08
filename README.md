# Beihang Beamer Template

基于 Metropolis 的 Beamer 模板，使用北航蓝和 16:9 页面，包含封面、章节目录、进度条和页码。

## 文件

- `beihang-slides.sty`：共用主题。
- `demo.tex`：中文 Demo，使用 ctex + XeLaTeX。
- `assets/beihang-logo.pdf`：封面 Logo。
- `.latexmkrc`：默认使用 XeLaTeX，输出到 `build/`。

## 编译

安装 TeX Live 和 LaTeXMK，在仓库根目录执行：

```sh
latexmk
```

PDF 生成在 `build/demo.pdf`。

编译其他文件时运行 `latexmk your-slides.tex`，或修改 `.latexmkrc` 中的默认文件名。

中文直接使用 `\usepackage{ctex}`，不传字体选项，沿用默认字体配置。

## 使用

复制 `demo.tex`，修改标题、作者和正文即可。保留主题文件及 `assets/` 目录。

Demo 包含两个章节：项目结构与使用、排版示例。排版示例展示多级列表、公式、三线表、图片分栏、TikZ 流程图和代码片段。

## 致谢

基于 Metropolis 主题，使用 Fira 字体。上游主题、字体和北航 Logo 的权利归各自所有者。
