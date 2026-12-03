# Risk Boundary Lab

<p align="center">
  <a href="README.md">简体中文</a> | <a href="README_EN.md">English</a>
</p>

<p align="center">
  <img alt="Python 3.11+" src="https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white">
  <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-1.7%2B-F7931E?logo=scikitlearn&logoColor=white">
  <img alt="Jupyter Notebook" src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white">
  <img alt="Binary Classification" src="https://img.shields.io/badge/Task-Binary%20Classification-2F6690">
  <img alt="LaTeX Report" src="https://img.shields.io/badge/Report-LaTeX-008080?logo=latex&logoColor=white">
</p>

**基于逻辑回归与 SVM 的高风险事件二分类实验（机器学习课程作业！）**

本项目是一份完整的二分类课程实验，围绕数据审计、缺失值处理、特征标准化、控制变量实验、模型比较、超参数搜索和误差分析展开。项目重点不是追求单一测试分数，而是说明每一步实验决策的依据，并保证结果能够复现。

## 项目内容

- 对训练集、验证集和私测集进行数据审计
- 建立多数类基线和最简逻辑回归基线
- 比较 A/B/C 三种预处理方案
- 比较逻辑回归、线性 SVM 和 RBF SVM
- 使用 3 个随机种子搜索 RBF SVM 的 `C` 和 `gamma`
- 分析高置信度错误、低置信度样本和模型预测不一致样本
- 使用逻辑回归输出 3,000 条私测正类概率

## 数据概况

| 数据集 | 样本数 | 标签 |
|---|---:|---|
| `train.csv` | 7,000 | 有 |
| `validation.csv` | 2,000 | 有 |
| `private_test.csv` | 3,000 | 无 |

目标变量 `label` 中，1 表示高风险，0 表示低风险。`sample_id` 仅用于识别样本，不参与模型训练。

数据为课程模拟数据，不对应真实个人或机构，仅用于机器学习实验。

## 实验流程

1. 检查缺失值、重复记录、类别比例、偏态、异常值和特征相关性。
2. 使用训练集中位数填补缺失值，避免验证信息泄漏。
3. 建立多数类基线和未标准化的逻辑回归基线。
4. 完成 A/B/C 预处理控制实验：
   - A：中位数填补，不标准化
   - B：中位数填补 + `StandardScaler`
   - C：中位数填补 + 右偏特征 `log1p` + `StandardScaler`
5. 在条件 B 下比较逻辑回归、线性 SVM 和 RBF SVM。
6. 固定 `gamma="scale"`，搜索 RBF SVM 的 `C`。
7. 固定最优 `C`，搜索 `gamma`。
8. 根据验证集 ROC-AUC、log loss、稳定性和模型复杂度选择最终模型。
9. 分析 12 个代表性错误或分歧样本。
10. 合并训练集和验证集，重新训练最终模型并预测私测集。

## 核心结果

最终模型为标准化逻辑回归：

```text
缺失值处理：中位数填补
特征处理：StandardScaler
模型：LogisticRegression
C：1.0
分类阈值：0.5
```

| 指标 | 验证集结果 |
|---|---:|
| ROC-AUC | 0.6754 |
| Log loss | 0.6269 |
| Balanced accuracy | 0.6033 |
| Accuracy | 0.6495 |
| F1 | 0.4595 |

RBF SVM 的最优候选参数为 `C=0.1`、`gamma=0.01`，三种子平均 ROC-AUC 为 0.6735。调参后 RBF SVM 仍略低于逻辑回归，因此最终选择更简单、概率解释更直接的逻辑回归。

## 项目结构

```text
作业说明/
├── README.md
├── 任务说明.md
├── 字段说明.md
├── train.csv
├── validation.csv
├── private_test.csv
├── sample_submission.csv
├── experiment_log_template.csv
└── 实验报告_LaTeX/
    ├── 实验报告.tex
    ├── 实验报告.pdf
    ├── experiment.ipynb
    ├── experiment_log.csv
    ├── predictions.csv
    ├── error_analysis.csv
    └── figures/
```

`实验报告_LaTeX/.texbuild/` 是 LaTeX 编译产生的中间目录，不需要提交到 Git。

## 主要输出

- `实验报告_LaTeX/experiment.ipynb`：完整实验代码、输出和图表
- `实验报告_LaTeX/experiment_log.csv`：30 条实验记录
- `实验报告_LaTeX/predictions.csv`：3,000 条私测正类概率
- `实验报告_LaTeX/error_analysis.csv`：12 条代表性误差样本
- `实验报告_LaTeX/实验报告.pdf`：实验报告
- `实验报告_LaTeX/实验报告.tex`：可编辑的 LaTeX 源文件

## 运行环境

主要依赖：

```text
Python 3.11+
numpy
pandas
scikit-learn
matplotlib
jupyter
```

启动 notebook：

```bash
jupyter notebook 实验报告_LaTeX/experiment.ipynb
```

编译 LaTeX 报告：

```bash
cd 实验报告_LaTeX
xelatex -interaction=nonstopmode 实验报告.tex
xelatex -interaction=nonstopmode 实验报告.tex
```

报告使用 `ctexart`，需要安装支持中文的 XeLaTeX 环境。

## 实验说明

本项目的重点是比较过程的可解释性和可复现性。单次验证集分数很小的差异不应直接解释为模型优劣；报告同时记录了 ROC-AUC、log loss、balanced accuracy、accuracy 和 F1，并说明了各指标的适用场景和局限。

AI 工具使用情况已在实验报告附录中说明。所有数值均来自 notebook 的实际运行结果。

## GitHub Topics

建议在仓库设置中添加：

```text
machine-learning
binary-classification
scikit-learn
logistic-regression
support-vector-machine
model-evaluation
jupyter-notebook
latex
```
