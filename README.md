# GDUFS\_Latex

广东外语外贸大学本科毕业论文 LaTeX 模板。

## 环境要求

- TeX 发行版：TeX Live / MiKTeX / TinyTeX
- 编译器：**XeLaTeX**（必须，用于 `ctex` 与 `fontspec` 中文支持）

## 编译方法

### 完整论文

```bash
# 两次编译以解析目录与交叉引用
xelatex 论文.tex
xelatex 论文.tex
```

或使用 `latexmk` 一键自动编译：

```bash
latexmk -xelatex 论文.tex
```

### 

## 完整编译链（含参考文献）

如需处理 BibTeX 参考文献：

```bash
xelatex 论文.tex        # 第 1 遍：生成 .aux
bibtex 论文.aux          # 处理参考文献数据库
xelatex 论文.tex        # 第 2 遍：插入参考文献
xelatex 论文.tex        # 第 3 遍：解析最终引用编号
```

## 项目结构

```
├── 论文.tex              # 主文档入口
├── main_body/            # 各章正文
│   ├── ch1.tex
│   ├── ch2.tex
│   ├── ch3.tex
│   ├── ch4.tex
│   └── ch5.tex
├── figures/              # 插图资源
├── cover/                # 封面资源（校徽、背景图等）
├── others/               # 参考文献与附录
│   ├── refs.tex
│   └── app_a.tex
└── README.md
```

## 注意事项

- 必须使用 **XeLaTeX** 编译，`pdflatex` 无法处理中文。
- 编译产生的 `.aux`、`.log`、`.out`、`.toc` 等中间文件已加入 `.gitignore`。
- 封面页支持两种使用方式：直接编译 `封面页_独立.tex`，或通过 `\input{封面页_填充}` 嵌入主文档。
