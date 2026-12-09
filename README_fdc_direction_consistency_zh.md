# C3 4S156 三方向一致性补充分析

## 服务器运行

将 `C3_fdc_direction_consistency.zip` 上传至 `/data02/linzhenzong/GB2/Pan-neuro/C3_CV/supplement_TH/`。代码包使用原 C3 患者级输入，无需复制患者数据。

```bash
cd /data02/linzhenzong/GB2/Pan-neuro/C3_CV/supplement_TH
conda activate r2sn
unzip -n C3_fdc_direction_consistency.zip
cd fdc_direction_consistency
python -u 22_fdc_direction_consistency.py --check-only &&
python -u 22_fdc_direction_consistency.py --n-bootstrap 2000 --jobs 4
```

默认读取脚本 21 的同一批临床、CST、基线 SAS、随访和三方向 Fisher Z 文件。若原分析覆盖了输入路径或使用了 `--abs-from-visits`，运行补充脚本时应使用相同参数。可将原脚本 21 的正式结果目录传给 `--reference-run`，核对三种方向的样本数以及 ABS、POS 在三个时点的 log OR。

```bash
python -u 22_fdc_direction_consistency.py \
  --reference-run /path/to/fdc_directions_fixed9_正式结果目录 \
  --n-bootstrap 2000 --jobs 4 --equivalence-ratio 1.10
```

等效范围由 `--equivalence-ratio` 给定。默认 `1.10` 对应 OR 比值范围 `1/1.10` 到 `1.10`，属于探索性示例。正式报告时应说明界值的科学依据和选定时机。运行会打印 bootstrap 进度，耗时取决于样本量、重复次数和并行配置。

## ABS 与 POS 的效应等效

按照脚本 21 的固定九图谱方案和共同病例设置，在合并的 PCA 样本中对患者有放回重抽。每次把同一患者的 ABS、POS、NEG 特征、全部可用 mRS 随访及协变量一同带入重抽样。分别重拟合三种 PCA，再用相应 Bootstrap 样本内的 PC1 标准差定标。在三个随访时点重拟合 ABS 和 POS 的比例优势模型，保留原有临床、CST 及 ABS mean FDC 协变量。

每个时点计算 `log(OR_ABS) − log(OR_POS)`，用配对重抽的第 5 和第 95 百分位形成 90% CI，指数变换后即为 OR 比值区间。两个端点均严格落在指定的临床等效范围内时，该时点通过等效判据。三个时点均通过时，才报告在指定界值下各时点均等效。数值失败的重抽按对置信区间最不利的尾部处理，并报告可用重抽次数。尾部分位数无法界定时，状态为 `interval_unavailable`。

## NEG 的 PC1 空间模式

以共同 PCA 样本对齐患者，比较 ABS–POS、ABS–NEG、POS–NEG 各对的患者 PC1 得分 Pearson 相关、Spearman 相关，以及九项标准化 PCA 载荷的余弦相似度。95% CI 由同一批患者级重抽得到，PC1 统一沿用原等权正向参考向量定向。得分相关回答患者排序或线性变化的一致性，载荷相似度回答哪些 PET 图谱构成了相近的分子模式。原始 NEG 的轴方向保留，可依据两个指标共同解释是否存在反向对应。

## 输出文件

每次运行在 `results_fdc_direction_consistency/` 下创建一个带时间戳的目录。以终端显示的 `Results:` 为准。

| 文件 | 内容 |
|---|---|
| `sample_counts.csv` | 各时点共同回归样本量及三种方向的特征覆盖 |
| `abs_pos_equivalence.csv` | 各时点 ABS/POS OR 比值、90% CI、界值及是否达到等效判据 |
| `pc1_spatial_agreement.csv` | 三对方向的患者得分相关、载荷余弦相似度及 95% CI |
| `pca_loadings.csv` | 三个方向在原九张 PET 图谱上的 PC1 载荷 |
| `paired_bootstrap_draws.csv` | 每次重抽的配对回归系数、相似度和数值状态 |
| `fdc_direction_consistency.png`、`.pdf` | 等效性与 PC1 空间模式的汇总图 |
| `run_manifest.json` | 分析参数、输入、可用重抽次数及跨时点等效判据结果 |
