# 收入与财富不平等度量：顶层收入/财富份额长期序列（Piketty–Saez–Zucman）

- 日期 / date: 2026-12-08 23:10 (Asia/Shanghai)
- 学科 / field: Economics（经济学）
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved

## 研究背景

本课题以 Thomas Piketty、Emmanuel Saez 与 Gabriel Zucman 一脉的不平等度量经济学为主线：利用个人报税记录、资本化所得税数据与住户调查，重构二十世纪以来顶层收入份额与财富份额的长期同质序列，刻画不平等的历史轨迹、驱动机制及其与税收、全球化和技术变革的关联。

**Thomas Piketty**：法国社会科学高等研究院（EHESS）与巴黎经济学院（Paris School of Economics）经济学与经济史教授，世界不平等实验室（World Inequality Lab）与世界不平等数据库（WID）共同主任。研究处于历史政治经济学与社会经济史的交叉地带，关注经济发展、收入与财富分配、政治冲突之间的相互作用，以及政治、社会与财政制度在分配格局历史演变中的角色。代表性著作包括《Capital in the Twenty-First Century》（2014，哈佛大学出版社；法文原版 *Le Capital au XXIe siècle*，Seuil 出版社，2013）、《Capital and Ideology》（2020）、《A Brief History of Equality》（2022）以及与 Julia Cagé 合著的《A History of Political Conflict》（2025）；2002 年获法国最佳青年经济学家奖。

**Emmanuel Saez**：加州大学伯克利分校经济学教授（税收政策与公共财政讲席教授），伯克利 James M. and Cathleen D. Stone 财富与收入不平等中心主任；1999 年获麻省理工学院经济学博士，1999–2002 年任哈佛大学助理教授，2002 年加入伯克利。研究集中于税收的行为反应、最优所得税、社会保险与收入不平等的动态演变。荣誉包括：2009 年美国经济学会 John Bates Clark 奖章、2010 年麦克阿瑟基金会奖学金、2010 年法国最佳青年经济学家奖（Le Monde 与经济学家俱乐部）、2014 年布达佩斯 Rajk László 学院 John von Neumann 奖、2014 年埃尔兰根-纽伦堡大学 H.C. Recktenwald 经济学奖、2023 年 Wihuri 国际奖。

**Gabriel Zucman**：1986 年 10 月 30 日生于巴黎；2023 年起任巴黎经济学院与巴黎高师（ENS-PSL）经济学教授，2024 年起任伯克利经济系夏季研究教授，国际税务观察站（International Tax Observatory，前身为 EU Tax Observatory）创始主任。研究聚焦全球财富的积累、分配与征税，发展了度量避税天堂持有财富的方法，著有《The Hidden Wealth of Nations》；其测算发现全球约 8% 的家庭金融财富藏匿于避税天堂，国别差异显著。荣誉包括：2023 年美国经济学会 John Bates Clark 奖章、2024 年计量经济学会会士、2019 年 Bernácer 奖与 Alfred P. Sloan 研究奖学金、2018 年法国最佳青年经济学家奖、2017 年基尔世界经济研究所全球经济事务卓越奖。

里程碑研究：

- **Piketty & Saez (2003)**，*Quarterly Journal of Economics* 118(1): 1–41，DOI 10.1162/00335530360535135。利用个人报税数据重构美国 1913–1998 年顶层收入与工资份额的同质序列；顶层收入与工资份额在整个世纪呈 U 型曲线序列。研究认为大萧条与第二次世界大战给资本所有者带来的冲击对顶层资本收入产生了永久影响，累进所得税与遗产税可能阻碍了巨额财富从这些冲击中完全恢复；顶层工资份额在二战前平稳、战时骤降、1960 年代末才开始回升，且当前已高于战前；顶层收入构成由食利者（rentiers）转向工作富裕阶层（working rich）。
- **Saez & Zucman (2016)**，*Quarterly Journal of Economics* 131(2): 519–578，DOI 10.1093/qje/qjw004。采用资本化所得税数据（capitalized income tax data）测算美国 1913 年以来的财富不平等，把收入侧记录转换为财富持有估计。
- **Atkinson, Piketty & Saez (2013)**，*Journal of Economic Perspectives* 27(3): 3–20，《The Top 1 Percent in International and Historical Perspective》，将多国顶层份额序列纳入比较历史视角。
- **Alvaredo, Chancel, Piketty, Saez & Zucman 编（2018）**，《World Inequality Report 2018》，哈佛大学出版社；配套世界不平等数据库（WID.world）汇总各国收入与财富分配长期序列。

方法脉络上，该传统继承了 Gregory King、William Petty 以降，以及二十世纪 Richard Stone、Simon Kuznets 通过建立新度量体系揭示核心经济政治议题的经验社会科学传统；与侧重代表性主体均衡的新古典框架相比，不平等度量强调分配数据的重建、跨国可比口径，以及制度、税制与全球化对分布结果的塑造。

主要荣誉与认可：Saez 与 Zucman 先后获 John Bates Clark 奖章（2009、2023）；Zucman 为计量经济学会会士（2024）；Piketty、Saez、Zucman 共同推动世界不平等实验室与全球分配数据库建设。截至本轮调研，三人均尚未获得瑞典央行纪念阿尔弗雷德·诺贝尔经济学奖。

## 待解命题

本仓库记录的开放目标不是重算既有不平等序列，而是把该主线中的核心度量与比较关系形式化为待核验命题：

1. **数据—份额一致性**：在给定数据来源（报税记录、资本化所得税数据、住户调查）与固定的收入/财富定义下，由微观税收数据计算出的顶层（十分位/百分位）份额序列在不同校准选择下内部一致；可形式化的开放问题是：在何种收入归集、资本化回报率与缺失值补全规则下，顶层份额估计对方法选择稳健，在何种规则下结论反转。
2. **跨国长期比较**：在口径协调之后，各国顶层收入与财富份额的长期趋势可在同一框架内比较；可形式化的开放问题是：哪些定义差异（资本利得处理、家庭 vs 个人单位、非税福利口径）在多大程度上改变跨国排序与趋势判断。

仓库内 Topic.lean 仅以 stub 形式记录上述命题，证明目标以 sorry 标记，未完成证明。

## 预期贡献

- 理论层面：把分配结果置于可重建的长期数据序列之上，为理解增长成果在各收入组间的分配、资本收入与劳动收入份额变化、税收与全球化的分配效应提供度量基础。
- 应用层面：不平等度量被用于财政与再分配政策评估、财富税与资本税设计、全球化与劳动力市场政策辩论，以及国际比较报告与数据库建设。
- 形式化层面：若后续在 Lean 4 / Mathlib 中对数据—份额映射的一致性、或跨国口径协调后的可比单调性给出严格陈述与证明，可作为分配经济学命题形式化的示范案例。

## 局限与风险

- 选题性质：「有望获奖」是基于公开研究热度、引文影响力与既有里程碑（John Bates Clark 奖章、计量经济学会会士、麦克阿瑟奖学金、Wihuri 国际奖、世界不平等报告与数据库等）的判断，不构成获奖预测，也不代表本仓库拥有原创科研成果。
- 证据边界：顶层份额估计依赖税收与调查数据，存在避税与资本利得漏报、资本化回报率假设、住户样本高端覆盖不足等测量问题；不同口径（收入 vs 财富、税前 vs 税后、家庭 vs 个人）给出的份额水平与趋势并不完全一致。不平等的成因在经济学内部仍有争论，度量序列本身不等同于因果识别。
- 重叠与避让：2026 年 Hall/Woodford（宏观稳定政策的微观基础）、2025 年 Aghion/Howitt（创造性破坏驱动的持续增长）、2024 年 Acemoglu/Johnson/Robinson（制度与繁荣）、2023 年 Goldin（性别与劳动力市场）、2022 年 Bernanke/Diamond/Dybvig（银行与金融危机）、2021 年 Card/Angrist/Imbens（劳动经济学与因果识别）、2019 年 Banerjee/Duflo/Kremer（发展经济学实地实验）、2018 年 Romer（内生增长）、2015 年 Deaton（消费、贫困与福利）、2001 年 Akerlof/Spence/Stiglitz（信息经济学）均已获奖，本课题不将其列为候选；本课题聚焦不平等度量与分配序列本身，与上述劳动、制度、增长和信息经济学路线在问题设定上相区别。
- 工具链边界：云端运行环境未安装 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；Topic.lean 中的 sorry 不代表已完成证明。

## 关键资料 References

1. Piketty, T., & Saez, E. (2003). Income Inequality in the United States, 1913–1998. *Quarterly Journal of Economics*, 118(1), 1–41. DOI 10.1162/00335530360535135. — https://academic.oup.com/qje/article-abstract/118/1/1/1917000
2. Saez, E., & Zucman, G. (2016). Wealth Inequality in the United States since 1913: Evidence from Capitalized Income Tax Data. *Quarterly Journal of Economics*, 131(2), 519–578. DOI 10.1093/qje/qjw004. — https://doi.org/10.1093/qje/qjw004
3. UC Berkeley Department of Economics: Emmanuel Saez faculty profile (PhD MIT 1999, Stone Center director, research fields). — https://econ.berkeley.edu/profile/emmanuel-saez
4. NBER: Saez Receives John Bates Clark Medal (2009; citation on optimal tax theory, behavioral responses, income distribution, retirement plans). — https://www.nber.org/news/saez-receives-john-bates-clark-medal
5. Thomas Piketty CV (EHESS & Paris School of Economics, World Inequality Lab / WID co-director, books and awards). — http://piketty.pse.ens.fr/en/cv-en
6. Gabriel Zucman biography (PSE/ENS-PSL professor, International Tax Observatory director, Hidden Wealth of Nations, about 8% of world household financial wealth in tax havens). — https://gabriel-zucman.eu/bio/
7. American Economic Association, Journal of Economic Perspectives: Gabriel Zucman, Winner of the 2023 Clark Medal (fundamental contributions to inequality and taxation). — https://pubs.aeaweb.org/doi/pdf/10.1257/jep.38.2.227
8. Berkeley News: Berkeley economist Gabriel Zucman wins prestigious Clark Medal (2 May 2023). — https://news.berkeley.edu/2023/05/02/berkeley-economist-gabriel-zucman-wins-prestigious-clark-medal
9. Alvaredo, F., Chancel, L., Piketty, T., Saez, E., & Zucman, G. (Eds.) (2018). *World Inequality Report 2018*. Cambridge, MA: Harvard University Press.

## 仓库结构

- README.md：中文摘要（本文件）。
- README.en.md：英文摘要，与中文章节逐条对齐。
- Topic.lean：Lean 4 开放命题 stub（namespace NobelDaily；candidateStatement 与 theorem candidate，sorry 为开放目标）。
- lakefile.toml：Lake 项目配置，defaultTargets 与 lean_lib 名为 NobelDaily。
- lean-toolchain：固定工具链版本 leanprover/lean4:v4.37.0-rc1。
- .gitignore：忽略 .lake 构建目录、olean/ilean 中间文件与 lake-manifest.json。
- CHANGELOG.md：版本变更记录（中英双语）。

## 许可 / License

本仓库代码与文档采用 Apache-2.0 许可；References 节所列论文与著作版权归原作者与出版方所有。
