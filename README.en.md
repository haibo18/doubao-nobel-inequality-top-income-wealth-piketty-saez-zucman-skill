# Income and Wealth Inequality Measurement: Long-Run Top Income/Wealth Share Series (Piketty–Saez–Zucman)

- Date: 2026-12-08 23:10 (Asia/Shanghai)
- Field: Economics
- Status: Open — formal statement, NOT proved

## Background

This topic follows the inequality-measurement economics line of Thomas Piketty, Emmanuel Saez and Gabriel Zucman: using individual tax records, capitalized income tax data and household surveys to reconstruct long-run homogeneous series of top income and wealth shares since the twentieth century, characterizing the historical trajectory of inequality, its driving mechanisms, and their links to taxation, globalization and technological change.

**Thomas Piketty**: Professor of Economics and Economic History at the Ecole des Hautes Etudes en Sciences Sociales (EHESS) and the Paris School of Economics, and co-director of the World Inequality Lab and the World Inequality Database (WID). His research sits at the intersection of historical political economy and socio-economic history, examining the interplay between economic development, the distribution of income and wealth, and political conflict, as well as the role of political, social and fiscal institutions in the historical evolution of distribution. Representative books include *Capital in the Twenty-First Century* (2014, Harvard University Press; French original *Le Capital au XXIe siècle*, Seuil, 2013), *Capital and Ideology* (2020), *A Brief History of Equality* (2022), and *A History of Political Conflict* (2025, with Julia Cagé); he received the 2002 Young Economist Prize of France.

**Emmanuel Saez**: Professor of Economics at the University of California, Berkeley (Chancellor's Professorship of Tax Policy and Public Finance), and director of the Berkeley James M. and Cathleen D. Stone Center on Wealth and Income Inequality; PhD in economics from the Massachusetts Institute of Technology in 1999, Assistant Professor at Harvard University from 1999 to 2002, and joined Berkeley in 2002. His research centers on behavioral responses to taxation, optimal income taxation, social insurance and the dynamics of income inequality. Honors include the 2009 John Bates Clark Medal of the American Economic Association, a 2010 MacArthur Foundation Fellowship, the 2010 Young Economist Prize of France (Le Monde and Cercle des Economistes), the 2014 John von Neumann Award from the Rajk Laszlo College in Budapest, the 2014 H.C. Recktenwald Prize in Economics from the University of Erlangen-Nuremberg, and the 2023 Wihuri International Prize.

**Gabriel Zucman**: born 30 October 1986 in Paris; Professor of Economics at the Paris School of Economics and Ecole Normale Superieure-PSL from 2023, Summer Research Professor in the UC Berkeley Department of Economics from 2024, and founding Director of the International Tax Observatory (formerly the EU Tax Observatory). His research focuses on the accumulation, distribution and taxation of global wealth; he developed methods to measure wealth held in tax havens and authored *The Hidden Wealth of Nations*, finding that about 8 percent of world household financial wealth is held in tax havens, with large cross-country variation. Honors include the 2023 John Bates Clark Medal of the American Economic Association, 2024 Fellow of the Econometric Society, the 2019 Bernacer Prize and Alfred P. Sloan Research Fellowship, the 2018 Young Economist Prize of France, and the 2017 Excellence Award in Global Economic Affairs of the Kiel Institute for the World Economy.

Landmark studies:

- **Piketty and Saez (2003)**, *Quarterly Journal of Economics* 118(1): 1–41, DOI 10.1162/00335530360535135. Using individual tax returns, the paper reconstructs homogeneous top income and wage share series for the United States from 1913 to 1998; the top income and wage shares display a U-shaped pattern over the century. It argues that the large shocks capital owners experienced during the Great Depression and World War II had a permanent effect on top capital incomes, and that steep progressive income and estate taxation may have prevented large fortunes from fully recovering; top wage shares were flat before World War II, dropped precipitously during the war, did not start to recover before the late 1960s, and are now higher than before the war; the working rich have replaced the rentiers at the top of the income distribution.
- **Saez and Zucman (2016)**, *Quarterly Journal of Economics* 131(2): 519–578, DOI 10.1093/qje/qjw004. Using capitalized income tax data, the paper measures wealth inequality in the United States since 1913, converting income-side records into wealth-holding estimates.
- **Atkinson, Piketty and Saez (2013)**, *Journal of Economic Perspectives* 27(3): 3–20, "The Top 1 Percent in International and Historical Perspective", placing multi-country top share series in a comparative historical perspective.
- **Alvaredo, Chancel, Piketty, Saez and Zucman, eds. (2018)**, *World Inequality Report 2018*, Harvard University Press; the accompanying World Inequality Database (WID.world) compiles long-run income and wealth distribution series across countries.

Methodologically, this line inherits the empirical social-science tradition from Gregory King and William Petty, and in the twentieth century Richard Stone and Simon Kuznets, of shedding light on core economic and political issues by building new measurement systems. Compared with neoclassical frameworks centered on a representative-agent equilibrium, inequality measurement emphasizes the reconstruction of distributional data, internationally comparable definitions, and how institutions, tax systems and globalization shape distributional outcomes.

Major honors and recognition: Saez and Zucman received the John Bates Clark Medal (2009 and 2023); Zucman is a Fellow of the Econometric Society (2024); Piketty, Saez and Zucman together advanced the World Inequality Lab and the global distributional database. As of this survey, none of the three has yet received the Sveriges Riksbank Prize in Economic Sciences in Memory of Alfred Nobel.

## Proposition

The open goal recorded here is not to recompute existing inequality series, but to formalize the core measurement and comparison relations of this line as propositions to be checked later:

1. **Data-to-share consistency**: under stated data sources (tax returns, capitalized income tax data, household surveys) and a fixed income/wealth definition, the top (decile/percentile) share series computed from micro tax data are internally consistent across calibration choices. The open question that can be formalized is under which income aggregation, capitalization rate and missing-value imputation rules the top-share estimates are robust to method choice, and under which rules the conclusion reverses.
2. **Long-run cross-country comparison**: after harmonization of definitions, the long-run trends of national top income and wealth shares can be compared within one framework. The open question that can be formalized is how far definitional differences (capital-gains treatment, household versus individual unit, non-tax-benefit coverage) change cross-country rankings and trend judgments.

The Topic.lean file records these propositions only as a stub; the proof goal is marked sorry and is not proved.

## Expected Contribution

- Theoretical level: placing distributional outcomes on top of reconstructable long-run data series provides a measurement basis for understanding how growth gains are distributed across income groups, shifts in capital versus labor income shares, and the distributional effects of taxation and globalization.
- Applied level: inequality measurement is used in fiscal and redistribution policy evaluation, wealth and capital tax design, globalization and labor-market policy debates, and in comparative international reports and database construction.
- Formalization level: if a later Lean 4 / Mathlib treatment gives a rigorous statement and proof of the consistency of the data-to-share mapping, or of comparable monotonicity after cross-country harmonization, it can serve as a demonstration case for formalizing propositions in distributional economics.

## Limitations and Risks

- Selection nature: "likely to be awarded" is a judgment based on public research visibility, citation impact and established milestones (John Bates Clark Medals, Econometric Society Fellowship, MacArthur Fellowship, Wihuri International Prize, the World Inequality Report and database, etc.); it is not a prize prediction and does not claim original research for this repository.
- Evidence boundary: top-share estimates rely on tax and survey data and face measurement problems such as underreporting of tax avoidance and capital gains, assumptions on capitalization rates, and insufficient high-end coverage of household samples; different definitions (income versus wealth, pre-tax versus post-tax, household versus individual) yield share levels and trends that are not fully consistent. The causes of inequality remain debated within economics, and a measurement series by itself is not causal identification.
- Overlap and avoidance: 2026 Hall/Woodford (microeconomic foundations of macroeconomic stabilization), 2025 Aghion/Howitt (sustained growth through creative destruction), 2024 Acemoglu/Johnson/Robinson (institutions and prosperity), 2023 Goldin (gender and the labor market), 2022 Bernanke/Diamond/Dybvig (banks and financial crises), 2021 Card/Angrist/Imbens (labor economics and causal identification), 2019 Banerjee/Duflo/Kremer (development-economics field experiments), 2018 Romer (endogenous growth), 2015 Deaton (consumption, poverty and welfare), and 2001 Akerlof/Spence/Stiglitz (information economics) are already awarded and are not listed as candidates; this topic focuses on inequality measurement and distributional series themselves, and is distinguished in problem setting from those labor, institutional, growth and information-economics lines.
- Toolchain boundary: the cloud runtime has no Lean toolchain or Mathlib cache installed; passing lake build is not guaranteed, and the sorry in Topic.lean does not mean a completed proof.

## References

1. Piketty, T., and Saez, E. (2003). Income Inequality in the United States, 1913–1998. *Quarterly Journal of Economics*, 118(1), 1–41. DOI 10.1162/00335530360535135. — https://academic.oup.com/qje/article-abstract/118/1/1/1917000
2. Saez, E., and Zucman, G. (2016). Wealth Inequality in the United States since 1913: Evidence from Capitalized Income Tax Data. *Quarterly Journal of Economics*, 131(2), 519–578. DOI 10.1093/qje/qjw004. — https://doi.org/10.1093/qje/qjw004
3. UC Berkeley Department of Economics: Emmanuel Saez faculty profile (PhD MIT 1999, Stone Center director, research fields). — https://econ.berkeley.edu/profile/emmanuel-saez
4. NBER: Saez Receives John Bates Clark Medal (2009; citation on optimal tax theory, behavioral responses, income distribution, retirement plans). — https://www.nber.org/news/saez-receives-john-bates-clark-medal
5. Thomas Piketty CV (EHESS and Paris School of Economics, World Inequality Lab / WID co-director, books and awards). — http://piketty.pse.ens.fr/en/cv-en
6. Gabriel Zucman biography (PSE/ENS-PSL professor, International Tax Observatory director, Hidden Wealth of Nations, about 8 percent of world household financial wealth in tax havens). — https://gabriel-zucman.eu/bio/
7. American Economic Association, Journal of Economic Perspectives: Gabriel Zucman, Winner of the 2023 Clark Medal (fundamental contributions to inequality and taxation). — https://pubs.aeaweb.org/doi/pdf/10.1257/jep.38.2.227
8. Berkeley News: Berkeley economist Gabriel Zucman wins prestigious Clark Medal (2 May 2023). — https://news.berkeley.edu/2023/05/02/berkeley-economist-gabriel-zucman-wins-prestigious-clark-medal
9. Alvaredo, F., Chancel, L., Piketty, T., Saez, E., and Zucman, G. (Eds.) (2018). *World Inequality Report 2018*. Cambridge, MA: Harvard University Press.

## Repository Structure

- README.md: Chinese summary (this file's counterpart).
- README.en.md: English summary, section-aligned with the Chinese version.
- Topic.lean: Lean 4 open-problem stub (namespace NobelDaily; candidateStatement and theorem candidate, sorry as the open goal).
- lakefile.toml: Lake project configuration, with defaultTargets and lean_lib named NobelDaily.
- lean-toolchain: pinned toolchain version leanprover/lean4:v4.37.0-rc1.
- .gitignore: ignores the .lake build directory, olean/ilean intermediate files and lake-manifest.json.
- CHANGELOG.md: version changelog (bilingual).

## License

The code and documentation in this repository are licensed under Apache-2.0; copyright of the papers and books listed in References remains with their authors and publishers.
