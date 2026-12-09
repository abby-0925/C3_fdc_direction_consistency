# C3 4S156 的 ABS、POS、NEG FDC–NT 回归

把 `C3_fdc_directions_fixed9.zip` 上传到服务器的 `C3_CV/supplement_TH/three-nt/`。解压包带有运行代码和依赖的 C3 脚本，患者级数据从原 C3 路径读取。

```bash
cd /data02/linzhenzong/GB2/Pan-neuro/C3_CV/supplement_TH/three-nt
conda activate r2sn
unzip -n C3_fdc_directions_fixed9.zip
cd fdc_directions_fixed9
python -u 21_compare_fdc_directions_fixed9.py --check-only &&
python -u 21_compare_fdc_directions_fixed9.py
```

## 输入

默认在 `/data02/linzhenzong/GB2/Pan-neuro/C3/FDC_NT_ABS_POS_NEG/4S156/` 读取下面三张患者级宽表。

- `FDC_ABS_NT_FisherZ_4S156.csv`
- `FDC_POS_NT_FisherZ_4S156.csv`
- `FDC_NEG_NT_FisherZ_4S156.csv`

可用 `--fdc-dir` 改目录，或用 `--abs-fisher-z`、`--pos-fisher-z`、`--neg-fisher-z` 指定单个文件。`--abs-from-visits` 可改用原 C3 的 ABS 分时点表作为 ABS Fisher Z 来源。NEG 表源于负向 FDC 的强度，其 Fisher Z 符号由空间相关决定。三张表中的 Fisher Z 均按原值进入分析。

随访名册和共同的 `mean_fdc` 来自 `tableone_outputs/s156/FDNT_absFDC_FisherZ_4S156_s156_m{3,6,12}.csv`。临床、CST、基线 SAS 和患者编号沿用 C3 的三模板分析设置。换路径时可用 `--tableone-root`、`--m3-fdnt`、`--m6-fdnt`、`--m12-fdnt`、`--clinical-csv1`、`--clinical-csv2`、`--cst-load-csv` 和 `--baseline-sas`。当临床 CSV 已包含高血压、糖尿病和血脂异常病史时，可用 `--no-baseline-sas`。

## 分析与结果

沿用上一轮的固定九图谱方案，剔除 D1、D2、DAT、VAChT，保留 5HT1A、5HT1B、5HT2A、5HT4、5HT6、5HTT、A4B2、GABAA_BZ 和 mGluR5。合并三个随访名册并按患者去重，选择三种方向共 27 项 Fisher Z 均完整的患者。三个方向分别标准化和拟合 PCA，PC1 按等权正向载荷参考向量定向。

在 3、6、12 个月分别拟合 mRS 0–6 的比例优势有序逻辑回归。同一时点的三个模型使用相同完整病例和同一个基础模型。基础模型调整 9 项临床协变量、CST 病灶负荷及原 C3 ABS 的 `mean_fdc`，扩展模型各自加入一种方向的 PC1。OR 的单位为该 PC1 每升高 1 个共同 PCA 样本标准差。Wald 和似然比 P 值分别在九项检验内做 Holm 校正。

每次运行在当前代码目录的 `results_fdc_directions_fixed9/` 下生成一个带时间戳的目录。可用 `--out-root` 改变输出位置。正式运行会生成下列文件。

| 文件 | 内容 |
|---|---|
| `sample_counts.csv` | 每个时点、每个方向的特征覆盖和共同回归人数 |
| `pca_summary.csv` | 三个方向的 PCA 样本数和 PC1 解释方差比例 |
| `ABS/`、`POS/`、`NEG/` | 各方向的九图谱载荷、评分公式和患者级 PC1 |
| `pc1_mrs_ordinal.csv` | 九项 OR、95% CI、Wald 和似然比 P 值、Holm 校正 P、ΔAIC 及拟合状态 |
| `pc1_mrs_forest.png`、`.pdf`、`.svg` | 按随访时点汇总三个方向的 OR、95% CI 和共同样本量 |
| `run_manifest.json` | 输入路径、文件校验值、协变量、样本覆盖和运行状态 |
