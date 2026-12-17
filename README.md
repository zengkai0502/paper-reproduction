# 论文复现代码库

用于存放论文复现相关的代码、数据与图表产出。按“每篇论文一个子目录”组织，保证从原始数据到最终图表可追溯。

## 目录结构

```
paper-reproduction/
├── data/
│   ├── raw/          # 原始数据（只读，默认不纳入版本控制）
│   └── processed/    # 清洗后的数据（由脚本生成）
├── code/
│   ├── 01_cleaning/  # 数据清洗与整理
│   ├── 02_analysis/  # 统计分析与模型
│   └── 03_figures/   # 图表生成
├── figures/          # 图片输出
├── tables/           # 表格输出
├── docs/             # 方法说明、论文草稿
└── environment.yml   # 运行环境配置
```

## 使用约定

1. **按论文分目录**：在 `code/02_analysis/` 下以论文关键词建子目录，例如 `code/02_analysis/litter-decomposition/`。
2. **脚本编号**：文件名加 `01_`、`02_`、`03_` 前缀，表示执行顺序。
3. **输入输出对应**：`code/03_figures/fig1_xxx.R` 的输出放 `figures/fig1_xxx.pdf`。
4. **原始数据不入 Git**：放入 `data/raw/`，通过外部存储（网盘/机构库）获取；`data/processed/` 中的小文件可纳入版本控制。

## 运行环境

见 `environment.yml`。用 `conda env create -f environment.yml` 创建环境；R 用户建议在各自项目目录用 `renv::init()` 锁版本。

## 复现步骤模板（每篇论文补充一节）

- 数据与代码版本：
- 运行命令：
- 预期输出：

## 论文清单

| 论文 | 关键词 | 状态 | 备注 |
| --- | --- | --- | --- |
| （待补充） | | | |
