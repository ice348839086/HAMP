# HAMP Paper

基于HTML的Agent媒介协议（HAMP）论文 LaTeX 项目。

## 编译

```bash
xelatex main
bibtex main
xelatex main
xelatex main
```

需要安装 TeX Live 2023+ 或 MiKTeX，并确保 SimSun/SimHei/KaiTi/FangSong 字体可用。
参考文献样式使用 ACL 官方 `acl_natbib.bst`。

## 结构

- `main.tex` — 主入口
- `sections/` — 各章节内容
- `figures/` — 图表源文件
- `tables/` — 数据表格
- `glossary.tex` — 核心术语表
- `hamp.bib` — 参考文献
- `acl.sty` — ACL 样式文件
