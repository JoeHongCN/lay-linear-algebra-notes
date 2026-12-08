# 线性代数笔记（Lay 6th，自学）

用 Obsidian 写的自学笔记，按《Linear Algebra and Its Applications》第 6 版（David C. Lay）的章节顺序整理。
正文是自己的推导与小结，配图是从教材对应页裁下来的原文。

建议顺序：先 `第一章/`，再 `第二章/`；`线代习题选.md` 是配套习题解答，`可逆矩阵定理-展开表.md` 是把 2.3 的定理摊到全书各章的完整版。

## 目录

### 第一章 线性方程组

| 文件 | 内容 |
|---|---|
| [1.5 Solution Sets of Linear Systems](<第一章/1.5 Solution Sets of Linear Systems.md>) | 齐次 / 非齐次方程组的解集，参数向量形式 |
| [1.6 Applications of Linear Systems](<第一章/1.6 Applications of Linear Systems.md>) | 经济均衡、化学方程式配平、网络流 |
| [1.7 Linear Independence](<第一章/1.7 Linear Independence.md>) | 线性无关的定义与判据 |
| [1.8 Introduction to Linear Transformations](<第一章/1.8 Introduction to Linear Transformations.md>) | 矩阵变换与线性变换 |
| [1.9 The Matrix of a Linear Transformation](<第一章/1.9 The Matrix of a Linear Transformation.md>) | 标准矩阵、存在唯一性、常见变换速查表 |
| [1.10 Linear Models](<第一章/1.10 Linear Models in Business, Science, and Engineering.md>) | 营养配比、基尔霍夫定律、线性差分方程 |
| [Chapter 01 Summary](<第一章/Chapter 01 Summary.md>) | 定理 1–12、基本方法、单箭头的等价说法 |

### 第二章 矩阵代数

| 文件 | 内容 |
|---|---|
| [Lead-in](<第二章/Lead-in.md>) | 为什么要学分块与矩阵分解 |
| [2.1 Matrix Operations](<第二章/2.1 Matrix Operations.md>) | 矩阵乘法、幂、转置 |
| [2.2 The inverse of a matrix](<第二章/2.2 The inverse of a matrix.md>) | 逆矩阵、初等矩阵、求逆算法 |
| [2.3 Characterization of Invertible Matrices](<第二章/2.3 Characterization of Invertible Matrices.md>) | 可逆矩阵定理（十二条等价命题） |
| [2.4 Partitioned Matrices](<第二章/2.4 Partitioned Matrices.md>) | 分块运算、列-行展开、分块求逆 |
| [2.5 Matrix Factorizations](<第二章/2.5 Matrix Factorizations.md>) | LU 分解及算法 |
| [2.6 The Leontief input-output model](<第二章/2.6 The Leontief input-output model.md>) | 列昂惕夫投入产出模型 |
| [2.7 Applications to Computer Graphics](<第二章/2.7 Applications to Computer Graphics.md>) | 计算机图形学：点的表示、齐次坐标 |
| [2.8 Subspaces](<第二章/2.8 Subspaces.md>) | 子空间、列空间与零空间、子空间的基 |
| [2.9 Dimension and Rank](<第二章/2.9 Dimension and Rank.md>) | 坐标系、维数、秩与可逆矩阵定理 |
| [Concepts from exercise](<第二章/Concepts from exercise.md>) | 习题里冒出来的概念：幂零矩阵、Pauli 自旋矩阵、Vandermonde 矩阵 |
| [Chapter 02 Summary](<第二章/Chapter 02 Summary.md>) | 第二章总结、等价说法、与第一章的接口 |
| [思考题](<第二章/思考题.md>) | 整理笔记时攒下的问题 |

### 第三章 行列式

| 文件 | 内容 |
|---|---|
| [Lead-in](<第三章/Lead-in.md>) | 这一章要解决什么问题 |
| [3.1 Introduction to Determinants](<第三章/3.1 Introduction to Determinants.md>) | 行列式的定义与余子式展开 |

### 单篇

| 文件 | 内容 |
|---|---|
| [线代习题选](线代习题选.md) | 1.5–2.4 的习题解答 |
| [可逆矩阵定理-展开表](可逆矩阵定理-展开表.md) | 定理 8 在 2.3 / 2.9 / 3.2 / 5.2 / 7.4 各章的追加，共 22 条 |
| [2.1 T34补充](<2.1 T34补充.md>) | 第 34 题的四种构造证法 |

## 进度

| 章节 | 已成稿 | 未写 |
|---|---|---|
| 第一章 | 1.5–1.10、总结 | 1.1–1.4 |
| 第二章 | 2.1–2.9、总结、思考题、习题概念 | — |
| 第三章 | Lead-in、3.1 | 3.2 及以后 |
| 第五章 | — | 全部 |

## 关于图片

`images/` 里 79 张图是教材对应页的裁切，命名是 `p页码-左上x_左上y_右下x_右下y.png`。
原书 PDF 有版权，不在本仓库内，只保留这些用于个人学习的截图。