# 项目结构说明

## 目录结构
├── code/
│ ├── data_process.html
│ ├── data_process.ipynb
│ └── data_process.pdf
├── commit(mk&html&pdf)/
│ ├── appendix.html
│ ├── appendix.ipynb
│ ├── appendix.pdf
│ ├── HW2_JINGJINGBAI_2401212366.html
│ ├── HW2_JINGJINGBAI_2401212366.ipynb
│ └── HW2_JINGJINGBAI_2401212366.pdf
├── dataset/
│ ├── 25_Portfolios_5x5_clean.csv
│ ├── 25_portfolios_excess_returns.csv
│ ├── managed_portfolios_anom_55.csv
│ └── rf.csv
├── metadata_and_reference/
│ ├── 25_Portfolios_5x5.csv
│ ├── F-F_Research_Data_Factors.csv
│ ├── HW2_25portfolios_JointFactorSelection.pdf
│ └── SCS_managed_portfolios-monthly-05FEB2020/
│ ├── anom_doc.pdf
│ ├── managed_portfolios_anom_55.csv
│ ├── readme.txt
│ └── tidy_finance.sqlite
└── output/
├── 25_portfolios_excess_returns.png
├── constract.png
├── heatmap.png
└── top_15_factor.png

## 文件说明

### code/
- `data_process.*`: 所有数据处理，结果及分析初稿

### commit(mk&html&pdf)/
- `appendix.*`: 附录相关如T检验的结果
- `HW2_JINGJINGBAI_2401212366.*`: 主要作业文件（最终版本）

### dataset/
- `25_Portfolios_5x5_clean.csv`: 清理后的25个投资组合数据（5x5分类）
- `25_portfolios_excess_returns.csv`: 25个投资组合的超额收益率数据
- `managed_portfolios_anom_55.csv`:异常数据
- `rf.csv`: 无风险收益率数据

### metadata_and_reference/
- `25_Portfolios_5x5.csv`: 原始25个投资组合数据
- `F-F_Research_Data_Factors.csv`: 原始Fama-French研究数据因子（rf来源）
- `HW2_25portfolios_JointFactorSelection.pdf`: 作业2内容
- `SCS_managed_portfolios-monthly-05FEB2020/`

### output/
- `25_portfolios_excess_returns.png`: 25个投资组合超额收益率可视化图表
- `constract.png`: 对比分析图表
- `heatmap.png`: 热力图
- `top_15_factor.png`: 前15个因子可视化
