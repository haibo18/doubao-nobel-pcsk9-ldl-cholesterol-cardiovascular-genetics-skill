# PCSK9 功能缺失遗传学：LDL 胆固醇与冠心病风险（Hobbs / Cohen）

- 日期 / date: 2026-12-08 02:08 (Asia/Shanghai)
- 学科 / field: 生理学或医学（Physiology or Medicine）
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved

## 研究背景

PCSK9（前蛋白转化酶枯草溶菌素/kexin 9 型）是一种主要在肝、肠、肾高表达的分泌型丝氨酸蛋白酶。它结合肝细胞膜上的低密度脂蛋白受体（LDLR）并促进受体进入溶酶体降解，减少肝细胞表面可清除循环 LDL 的受体数量，从而升高血浆低密度脂蛋白胆固醇（LDL-C）。PCSK9 功能获得突变升高 LDL-C 并导致常染色体显性家族性高胆固醇血症；功能缺失（loss-of-function, LoF）突变则带来终身偏低的 LDL-C，并显著降低冠心病风险。这一由人类自然变异提供的遗传学证据，使 PCSK9 成为一个被因果性验证的降脂与心血管保护靶点。

里程碑工作：

- Abifadel、Varret、Rabès、Seidah、Boileau 等将第三个常染色体显性高胆固醇血症位点 HCHOLA3 定位到 1p32，并在 PCSK9 中报告两个致病突变，确立 PCSK9 与胆固醇稳态的关联。Abifadel M. et al., “Mutations in PCSK9 cause autosomal dominant hypercholesterolemia”, Nature Genetics 34:154–156 (2003), DOI 10.1038/ng1161。
- Cohen、Pertsemlidis、Kotowski、Graham、Garcia、Hobbs 对 128 名低 LDL 受试者（约一半为非裔美国人）测序，发现 Y142X、C679X 两个无义突变；二者在非裔人群合并频率约 2%、在欧裔人群低于 0.1%，并与 LDL-C 降低约 40% 相关。Cohen J. et al., “Low LDL cholesterol in individuals of African descent resulting from frequent nonsense mutations in PCSK9”, Nature Genetics 37(2):161–165 (2005), DOI 10.1038/ng1509, PMID 15654334。
- Cohen、Boerwinkle、Mosley、Hobbs 在 ARIC 大队列中证明 PCSK9 序列变异携带者 LDL-C 显著更低、冠心病风险大幅降低；R46L 等变异在白种人中频率约 3.2%，与 LDL-C 降低约 21% 相关。Cohen J.C. et al., “Sequence Variations in PCSK9, Low LDL, and Protection against Coronary Heart Disease”, New England Journal of Medicine 354(12):1264–1272 (2006), DOI 10.1056/NEJMoa054013。

关键研究者：

- Helen H. Hobbs，医学博士，得克萨斯大学西南医学中心（UT Southwestern）内科与分子遗传学教授，霍华德·休斯医学研究所（HHMI）研究员，Dallas Heart Study 发起人；2007 年当选美国国家科学院（NAS）；获 2005 Heinrich Wieland 奖、2013 Pasarow 心血管研究奖、2015 Pearl Meister Greengard 奖。她与 Cohen 还鉴定出 PNPLA3 变异为代谢相关脂肪性肝病（MASLD）的重要遗传风险因子。
- Jonathan C. Cohen，博士，UT Southwestern 人类营养中心教授，C. Vincent Prothro 人类营养研究讲席；2022 年当选 NAS；2016 Passano 奖、2023 Ross 奖（均与 Hobbs 共享）。

认可情况：Hobbs 与 Cohen 为 2024 年 Clarivate 引文桂冠（生理学或医学）得主，授奖理由为“For research on the genetics of lipid metabolism, which has led to new drugs to treat cardiovascular diseases”。两人尚未获得诺贝尔奖。

转化与应用：基于上述人类遗传学证据，FDA 于 2015 年批准两款抗 PCSK9 单克隆抗体 alirocumab（Praluent）与 evolocumab（Repatha），后续另有小干扰 RNA（siRNA）沉默剂 inclisiran 上市。适用场景包括家族性高胆固醇血症，以及他汀不耐受或他汀治疗后 LDL-C 仍不达标的高胆固醇血症患者的强化降脂与心血管事件预防。药物工艺链路为：人遗传学靶点确证 → 结构生物学解析 PCSK9 与 LDLR 结合界面 → 抗体人源化与 CHO 细胞表达纯化（Protein A 层析、制剂灌装）或 siRNA 的 GalNAc 偶联/递送制剂 → 三期心血管结局试验 → 获批上市。

## 待解命题

核心开放问题：在控制其他脂代谢位点与环境风险因素的条件下，PCSK9 功能缺失变异对终身 LDL-C 水平与冠心病发生风险的因果效应大小、跨人群一致性，以及药理学抑制 PCSK9 能否在不同遗传背景下复现这种长期保护且保持安全。本仓库以 Lean 4 开放命题占位，当前命题以 True 表示，证明目标尚未完成。

## 预期贡献

若相关遗传学因果估计与药理学转化路径得到进一步验证，预期可支撑：面向高风险人群的精准降脂与心血管风险分层；以人类遗传学证据先行评估新靶点安全性与效应方向的药物研发范式；以及在不同族裔背景下对 PCSK9 及其他血脂基因变异的差异化解读。

## 局限与风险

- 群体频率差异：Y142X、C679X 在非裔人群富集，相关频率与效应大小跨人群外推需谨慎；变异—风险关联可能受其他血脂位点与混杂因素影响。
- 靶点安全性：PCSK9 抑制的长期多效性（认知、肝脏、神经等）仍在持续观察；人类 LoF 遗传学证据不等于每一种药理学抑制形式都等效且安全。
- 归属争议：本方向处于人类遗传学、心血管代谢与分子医学交界处；诺奖归属以及是否纳入 Boileau、Seidah 等早期发现者，存在不确定性。
- 与已获奖工作区分：1985 年诺贝尔生理学或医学奖授予 Brown 与 Goldstein 对胆固醇代谢与 LDL 受体机制的发现；本课题聚焦 PCSK9 支线，以及人类遗传学—药物转化路径，不重复该历史获奖成果。

## 关键资料 References

- Abifadel M. et al., Mutations in PCSK9 cause autosomal dominant hypercholesterolemia, Nature Genetics 34:154–156 (2003): https://www.nature.com/articles/ng1161
- Cohen J. et al., Low LDL cholesterol in individuals of African descent resulting from frequent nonsense mutations in PCSK9, Nature Genetics 37(2):161–165 (2005): https://pubmed.ncbi.nlm.nih.gov/15654334/
- Cohen J.C. et al., Sequence Variations in PCSK9, Low LDL, and Protection against Coronary Heart Disease, NEJM 354(12):1264–1272 (2006): https://www.nejm.org/doi/10.1056/NEJMoa054013
- Clarivate, Citation Laureates 2024 (Physiology or Medicine): https://hipther.com/artificial-intelligence/2024/09/19/78754/clarivate-reveals-citation-laureates-2024/
- PNAS, Profile of Jonathan C. Cohen: https://www.pnas.org/doi/full/10.1073/pnas.2410922121
- UT Southwestern, Helen H. Hobbs honored for innovation in cardiovascular science: https://www.utswphysicianconnect.org/newsroom/articles/year-2026/march-hobbs-innovation-in-cardiovascular-science.html
- Hobbs H.H., Cohen J.C., Horton J.D., PCSK9: From Nature’s Loss to Patient’s Gain, Circulation 149(3):171–173 (2024): https://pmc.ncbi.nlm.nih.gov/articles/PMC10874118/

## 仓库结构

- README.md：本中文摘要。
- README.en.md：与中文章节逐条对齐的英文摘要。
- Topic.lean：Lean 4 开放命题占位（namespace NobelDaily）。
- lakefile.toml：Lake 工程配置，默认目标与 lean_lib 名为 NobelDaily。
- lean-toolchain：Lean 工具链版本 leanprover/lean4:v4.37.0-rc1。
- .gitignore：忽略 Lake 构建产物。
- CHANGELOG.md：版本变更记录（中英双语）。

## 诚实边界

“有望获奖”是基于公开研究热度、引文影响力、里程碑论文与既有荣誉作出的选题判断，不构成获奖预测，也不代表本仓库包含原创科研成果。云端运行环境未安装 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；Topic.lean 中的 sorry 表示开放目标，不代表已完成证明。本仓库不存储、不提交任何凭证、令牌或密码。

## 许可 License

本仓库以 Apache-2.0 许可证发布，详见仓库内许可条款。
