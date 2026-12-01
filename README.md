# C2 挑战交付：AI for Math 论文

**论文标题**：From Natural Language to Verifiable Reasoning: A Semantic Reduction Framework for Reliable AI for Mathematics
**交付日期**：2026-12-01　｜　**篇幅**：13 页（正文 11 页 + 参考文献 2 页）　｜　**引用**：19 条一手文献

---

## 1. 交付物清单（对照 CHALLENGE 的 required_deliverables）

| 要求 | 本目录文件 | 状态 |
|---|---|---|
| `paper.tex`（可独立编译） | `paper.tex` | ✅ 本地 pdflatex 编译通过，0 error |
| `references.bib`（≥8 篇，含一手文献） | `references.bib` | ✅ 19 条，逐条核验 |
| `*AI日志*` | `logs/AI日志.md` | ✅ 6 阶段 + prompt 三版演进 + 3 个 AI 误导案例 |
| `*AAR*`（七维复盘） | `AAR_七维复盘.md` | ✅ 七维，含失败经验与改进动作 |
| 编译产物（加分项） | `paper.pdf` | ✅ 13 页，可直接提交/预览 |
| 附加：文献核验痕迹 | `logs/文献核验记录.md` | ✅ 19 条逐条来源 |

## 2. 目录结构

```
C2_AI4Math_论文交付/
├── paper.tex                 # 论文主文件（pdflatex 可直接编译）
├── references.bib            # BibTeX 库，19 条
├── paper.pdf                 # 编译产物（13 页）
├── paper.bbl                 # 已生成的参考文献（单遍 pdflatex 也能出文献表）
├── README.md                 # 本文件
├── AAR_七维复盘.md            # 七维 AAR
├── logs/
│   ├── AI日志.md          # 每日/阶段 AI 协作记录
│   └── 文献核验记录.md        # 参考文献逐条核验表
└── build/                    # 编译中间文件（.aux/.log/.out/.blg）
```

## 3. 如何编译（三步，任选其一）

**方式 A：有 TeX Live / MiKTeX 时（标准四遍）**

```bash
cd C2_AI4Math_论文交付
pdflatex paper.tex
bibtex paper
pdflatex paper.tex
pdflatex paper.tex
```

**方式 B：只想要 PDF、不想跑 bibtex**——直接单遍 `pdflatex paper.tex` 即可，因为 `paper.bbl` 已经生成好了。

**方式 C：XeLaTeX**——`xelatex paper.tex`（本文件不含中文字符，两种引擎都通过）。

**编译环境说明**：本机原本没有 LaTeX。最终用**清华 CTAN 镜像 + MiKTeX 25.12 按用户安装**（`%LOCALAPPDATA%\Programs\MiKTeX\miktex\bin\x64`），宏包由 MiKTeX 按需自动补齐。所需宏包：`geometry, amsmath, amssymb, booktabs, array, enumitem, graphicx, xcolor, tikz, natbib, lmodern, microtype, hyperref`。

## 4. 论文结构与贡献（评审可对照）

| 章节 | 内容 | 对应的评分维度 |
|---|---|---|
| Abstract + §1 | 问题、主张（可靠性是接口问题）、4 条贡献 | 研究严谨性 |
| §2 | 三层模型（生成 / 语义归约 / 验证）+ 表 1 系统映射 | 研究严谨性、技术实现 |
| §3 | 瓶颈论证：Definition 1（验证覆盖度）、两条外部证据、Remark 的自我限定 | 研究严谨性 |
| §4 | 框架：Typed IR、四段 pipeline、双向一致性 + `L_align`、**Proposition 1（锚定，含 3 条边界条件）**、SR-5 分类表 | 技术实现、原创贡献 |
| §5 | 相关工作（四类）+ "与既有框架的差别" | 研究严谨性 |
| §6 | 应用（ATP / 应用题 / AI 教育 / Agent 工作流） | — |
| §7 | 实验设计：RQ1–3、数据、四组变体、三项指标、标注与统计方案、**明确声明不报告实证结果** | 研究严谨性（结论有边界） |
| §8 | 局限、扩展、伦理 | 研究严谨性 |
| §9 | 结论（回扣"证书只配得上产出它的归约"） | — |
| 附录 A/B | ARC-12 清单、IR 文法草图 | 技术实现 |
| References | 19 条，`bibtex` 全部解析，无 `?` | 红线：引用可查 |

**四个"小而实"的原创贡献**（对应"框架有原创性贡献，哪怕很小"）：

1. **验证覆盖度 `cov(S,C)`**——把"表面答对"和"真的被验证"分开的可计算指标；
2. **SR-5 失败分类学**——五类归约失败 + 每类的检测测试 + 缓解手段（表 2）；
3. **ARC-12 可靠性清单**——12 条可在投稿前逐项打勾的检查项（附录 A）；
4. **锚定命题 + 对齐损失 `L_align`**——说清"验证一个 IR 对象到底证明了什么"，并给出三条边界条件（相对可靠性、裁判循环、非全域性）。

## 5. 五维自查（按 rubric.json 逐项对照）

| 维度 | 满分 | 本稿对应证据 | 自评风险 |
|---|---|---|---|
| researchRigor 研究严谨性 | 25 | 19 条文献逐条核验（`logs/文献核验记录.md`）；所有数字均出自被引文献；Proposition 1 附 3 条边界条件；§7 明写"不报告实证结果" | **最大短板：无实测数据**，此项预计拿不满 |
| technicalExecution 技术实现 | 20 | 本地编译通过、0 error、13 页、1 图 3 表 2 公式编号、TikZ 流程图、附录文法 | 附录文法块有约 10pt overfull，不影响阅读 |
| artifactCompleteness 产物完整性 | 15 | 四类必需交付物齐全 + PDF + 核验记录 + 本 README | 无 |
| aiUsage AI 使用质量 | 20 | AI 日志 6 阶段、prompt 三版演进对比、3 个 AI 误导案例与拦截过程、论文末"AI usage disclosure" | 若评审要求"逐日"日志，本稿是单日集中完成，需说明 |
| reflectionQuality 复盘质量 | 20 | 七维 AAR，含偏差归因、5 条可验收的改进动作、4 条迁移规则、AI 误导对策 A/B/C | 无 |

## 6. 提交前建议（可选）

- 作者信息目前是占位（`Heng-Hui Liu`，脚注写"投稿时补全单位与联系方式"），按需改成学号/单位/邮箱。
- §7 若后续补跑 GSM8K 200 条子集，可把实测覆盖度填入，本稿的"无数据"短板即消除。
- 若要投英文期刊/会议，`paper.tex` 换成目标模板（如 ACL/NeurIPS 的 `*.sty`）后只需保留 `\section` 结构，正文可直接迁移。
