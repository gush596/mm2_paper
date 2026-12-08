# mm2_paper - ICLR 投稿版 + ICML 修改版

本仓库包含论文的两个版本,已拆分到独立文件夹(各自自包含、可独立编译):

- `iclr/`:ICLR 投稿版(含 `iclr2027_conference` 样式、`iclr_aiused.tex` 等)。
- `icml/`:ICML 修改版(所有修改均在正文中用颜色标注,修改清单见下文)。
- 共享资源(`math_commands.tex`、`reference.bib`、通用样式、`Figs_new/`)在两个文件夹中各存一份,互不影响。

## 编译方法

```bash
cd icml          # 或 cd iclr
pdflatex *_main.tex
bibtex   *_main.tex
pdflatex *_main.tex
pdflatex *_main.tex
```

- 样式文件:ICML 2026 官方样式包(`icml2026.sty` / `icml2026.bst`,来源 `https://media.icml.cc/Conferences/ICML2026/Styles/icml2026.zip`)。
- 主文件:`icml/icml_main.tex`,章节文件:`icml_intro.tex`、`icml_relatedworks.tex`、`icml_method.tex`、`icml_experiments.tex`、`icml_conclusion.tex`、`icml_appendix.tex`(均位于 `icml/`)。

## 颜色标注图例(与正文首页图例一致)

| 标注 | 含义 |
|---|---|
| `\added{...}` 蓝色 | 新增内容 |
| `\moved{...}` 橙色 | 移位内容(从原位置移动到新位置) |
| `\movednote{...}` 橙色斜体 | 移位说明(写明从哪里移到哪里) |
| `\deleted{...}` 红色删除线 | 删除内容 |
| `\deletednote{...}` 红色斜体 | 删除说明 |

未着色的黑色文字 = 与原论文完全一致、未作修改的内容。

## 修改清单(结构级)

### 1. 格式:ICLR → ICML
- 文档类改为 ICML 2026 官方模板(双栏、`\icmltitle` / `\icmlauthorlist` / `\icmlkeywords` / `\printAffiliationsAndNotice`)。
- 摘要由两段合并为一段(ICML 要求单段摘要;内容未改,不作颜色标注)。
- 删除 ICLR 专属部分:*AI Use Disclosure*、*Ethics Statement*、*Reprocibility Statement*(`iclr_aiused.tex` 整体不再收录,属投稿系统要求差异,非正文内容删除)。
- 删除附录中的 `\addcontentsline` 调试语句(正文附录中以红色标注)。
- 图表浮动参数 `[H]` 改为 `[htbp]`(ICML 模板不加载 `float` 包,纯格式调整)。

### 2. 标题(红色删除 + 蓝色新增)
- 旧标题(红、删除线):*A New Perspective on ANN-to-SNN Conversion: Hardware-Aligned Multi-Threshold Neuron Dynamics for Neuromorphic Inference*
- 新标题(蓝、新增):**PRIME: Potential-Residual Integration for Multi-Threshold Encoding for Training-Free ANN-to-SNN Conversion**
- 新标题全部用词均取自原论文已有的英文词汇。

### 3. 误差分析/误差分布移入正文(对应要求:"误差分布部分也放在正文部分")
- 原附录 *Proof of Proposition 1* 的完整推导(rate coding 与 integration coding 两部分)**整体移位到正文 3.3 节 "Error Analysis"**(橙色),原附录位置保留移位说明(橙色斜体)。
- 正文 3.3 节新增逐步讲解(蓝色):误差来源、误差表达式中各项含义、残余膜电位的范围与误差界(即误差分布范围 `m_rest < θ`、优化初始化后 `< θ/2`,误差分布于 `θ/2T` 与 `θ/2^{T·D+1}` 之内)。
- 说明:按上下文,"误差分布"理解为转换误差的来源分解、取值范围(分布范围)与误差界推导;如另有专门的统计分布实验/图表需要放入正文,请指出,我再补充。

### 4. 公式部分详细讲解(对应要求:"将公式部分进行详细讲解")
- **3.1 Preliminary**(蓝色新增):量化误差公式 `ε = I^l - (1/T)ΣX^l[t]` 及其展开式(用词取自原稿注释中的英文草稿),并指路 3.3 节。
- **3.2 Integration Coding**:
  - 蓝色新增:对式 (θ^l = 2^p 选取与 soft reset)、式 (发放规则)、解码式的逐项解释(阈值取法、脉冲幅度 `θ^l/2^{i-1}`、`W·2^{p-(i-1)}` 可用移位实现等)。
  - 橙色移位:原附录 *RMPA Example* 的 1.4 数值算例整段移入正文(逐步计算过程),原附录位置保留移位说明。
  - 红色删除:原指向附录算例的句子(算例已移入正文)。
  - 红色删除:原 "The full proof is given in Appendix..." 句,替换为蓝色新增的指向 3.3 节的句子。
- Proposition 1 命题保留在 3.2 节原位置(未改)。

### 5. 硬件部分大幅简化、主要内容放附录(对应要求:"将硬件部分进行大幅简化,主要内容放在附录";2026-12-01 进一步调整)
- 正文 3.4 节只保留:FP16 数据表示式 Eq.(13) 及其字段定义句,随后直接接蓝色新增的**证明段**与结论句。
- 蓝色新增(2026-12-01):证明式 (3) 中的 `p = E-15`、式 (8) 中的 `s_i = M_{i-1}`--依次证明 `s_1 = 1`(隐含前导 1)、`s_2 = M_1`,略去其余 `i` 的计算过程,得 `s_i = M_{i-1}`;结论句为:PRIME 既可应用于神经拟态芯片,也可在当前主流二进制芯片上高效实现,具体实现与功耗估计见附录 A(`sec:hw_details`)与附录 D(`sec:energy`)。
- 2026-12-01 删除(直接删除,不再保留红色删除线):首周期隐含 1 发放、LOD 定位首 1、"免去 subtract-compare-update"、`T ≤ 2` 并行性、能耗节省等摘要段落;相关细节本就在附录 A/D 中。
- **移位到附录 A "Hardware-efficient Inference: Details"**(橙色):
  - Spike Generation via Direct FP16 Binary Parsing 全部细节(阈值 `θ_k = (-1)^S × 2^{E-15-k}`、D 位并发发射、进位/舍入、硬件读窗扩展,图 `figuers_1.pdf`);
  - Efficient Multiplication Under Spike Traces 全部细节(符号/指数处理、尾数分解式 Eq.(mantissa product)、移位加 Eq.(shift-add)、跨时间步对齐累加 Eq.(temporal accumulation),图 `figuers_2.pdf`)。
- 红色删除:原 3.4 中 "This temporal accumulation directly mirrors the dynamics of synaptic integration in SNNs..." 整句(解释性冗余句,未移入附录,直接删除)。
- 附录其余部分(能耗分析、`spike = 111` 特例、单步/多步执行模式、查询脉冲消融、各数据集完整结果、FP8/INT4、Limitations)内容保持不变。

### 6. 章节标题变动
- 正文新增小节标题:**3.3 Error Analysis**(蓝色标注为新增)。
- 附录新增小节标题:**A. Hardware-efficient Inference: Details**("Hardware-efficient Inference" 为原词移位 + "Details" 新增)。
- 附录 *Proof of Proposition 1*、*RMPA Example* 两节标题保留(橙色),内容替换为移位说明。

### 7. 附录 Table 5/6 合并(2026-12-01)
- 原 Table 5(能耗 + SNN/FP32 比率)与 Table 6(能耗 + SNN/FP16 比率,能耗栅格与表 5 重复)合并为一个表:能耗栅格保留一份,两个比率块合成一张表(行组 SNN/FP32 与 SNN/FP16)。
- 标注:标题中 "and FP16" 蓝色新增;FP16 比率块整体橙色(从原表 6 移入);表题下橙色斜体移位说明;原表 6 的重复能耗栅格随表删除。
- 附录后续表格编号自动顺移(原 Table 7 → Table 6 等),正文均用 `\ref` 无硬编码编号。

### 8. 3.4 末尾衔接 + 删除空附录(2026-12-01)
- 3.4 结尾在结论句后新增(蓝色)与 ANN 的比例句(沿用摘要写法):At $T = 2$ and $D = 3$, compared with the ANN, the proposed implementation incurs only 40.6\% of the FP32 bit-transmission cost (81.3\% of FP16) and 10.5\% of the FP32 multiplication energy consumption (35.5\% of FP16);再接"具体见附录"句(指向附录 A/B)。
- 删除两个只剩移位说明的空附录节:*Proof of Proposition*、*RMPA Example*(不再占用目录/书签与章节号;后续附录自动重编号,正文均用 `\ref`)。
- 顺带修正:正文移位说明与 \deleted 句中原先用 `\ref{sec:error}` / `\ref{sec:rmpa_example}` 指向这些空壳,渲染出的字母(B/C)与上一版(ICLR)实际位置(A/B)不符;现改为上一版的真实编号(Proof = Appendix A,RMPA Example = Appendix B)。

### 9. 全文协调性修改(2026-12-01,审查后统一调整,全部带标注)
- **硬件叙事降权**(编码为主、硬件为自然红利):摘要总起句改为双视角、b) 点减重并改"eliminating multi-threshold comparisons"(消除"消除膜电位-阈值比较"的过度声明);引言"共同根源"句改为"残差膜电位从未被主动利用"、硬件洞察压缩、推理层描述与贡献 2/4 细节收敛并指向附录;方法章开篇的 LOD/shift-add 详述压缩为附录指引;3.2 末尾与 3.4 结论重复的"神经拟态+二进制"句删除;结论末句改"residual-driven encoding principle"(去掉旧标题回声)。
- **逻辑衔接**:相关工作 "In contrast, PRIME belongs to..." 改 "As a training-free method";"all existing methods" 改 "most ... or"(消除与 DCGS 的矛盾);3.2 新增多阈值含义澄清句(multi-threshold 指解码端加权脉冲,存储/比较端单阈值);能耗数字明确为附录解析估计(非实验测量)。
- **记号清理**:D 单一定义(3.1 删除前向定义,3.2 合并"并发脉冲数"定义);放大次数 n → N(与阈值数 n 脱钩),删除悬空的 n_i,3.2 的 "amplified by 2^n" 改为 keeps being amplified;证明中的 s_i → S_i(对齐式 (8));式 (8) 排版 \mathbf{m}_{i-1}^\ell 修正;V 的措辞改"amplified residual"。
- **口径与表述**:"near-lossless at T ≤ 2" 改 "T = 2"(引言 2 处 + 结论);贡献 4 比例句统一为摘要措辞并标明解析估计;表 1 "Bits" 列定义改为含符号/指数/脉冲/trace 位;表 2 注明 "\_n" = normalized accuracy;4.1 加"各方法相对自身 ANN 基线"说明并去掉 DCGS 引用外层括号;4.2 语法修正(are performed);3.3 求和下标改 i: S_i = 1;附录小节标题改为 Evaluation of Bit-Transmission Cost Between Layers。
- 标注约定:黑字(与上一版一致)的改动 = \deleted 红删除线 + \added 蓝新增;已属 \added 的蓝字段落内部微调直接改写(保持蓝色);\moved 橙色移位内容内的改动用行内红删蓝增(如 n → N)。
- 已知小问题:\sout 内不能嵌 \cite(uLEM 限制),DCGS 引用处只标记括号;\deleted 内的文字在 PDF 中仍可见(红删除线),属修订标注预期效果。

### 10. 贡献 2/3 去重与措辞(2026-12-01)
- 贡献 2 末尾句原为 "PRIME can thus be applied on...",与贡献 3 的 "we propose PRIME" 重复(PRIME 被两次"介绍")且翻译腔重;改为以 scheme 为主语的自然表述:"the resulting scheme runs on neuromorphic chips and maps efficiently onto current mainstream binary hardware";PRIME 的命名只保留在贡献 3。

### 11. 摘要去 a/b + 硬件降权;方法开篇去 FP16 化(2026-12-02)
- 摘要:去掉 a) / b) 分项(红删标注);硬件描述压缩为 "spikes are decoded directly from the bit-level representation of data, replacing multiplications with lightweight bit-shift and accumulation operations",随后接标准句 "PRIME can be applied on neuromorphic chips and can also be efficiently implemented on current mainstream binary hardware.";数字句(40.6%/10.5%)保留。
- 方法开篇(3.1 之前):"bit-level structure of FP16 operands" → "bit-level representation of data"(红删蓝增);详设指引句去掉 "(Direct FP16 Binary Parsing and Spike-driven Multiplication)" 的 FP16 字眼,新增 "Other data formats such as FP8 and INT4 are also supported (Appendix C/K)."(引 sec:fp8_int4)。

### 12. 方法开篇改效率声明;3.4 开头改格式适配声明(2026-12-02)
- 方法开篇 inference 段:去掉 "this eliminates the usage of multipliers" 与格式支持句,改为 "this greatly improves the inference efficiency on current mainstream binary hardware architectures and reduces power consumption.";此处不再提 FP16 与多格式。
- 3.4 开头:原 "Here we describe how the spike generation process is bound to ... FP16 data..." 改为 "Our method adapts well to binary data storage formats; here we focus on the FP16 version, and support for more formats is given in Appendix~\ref{sec:fp8_int4}."(FP16 与多格式的提及移到 3.4)。

### 13. 引言双补充 + 能耗/格式/引用整理(2026-12-03)
- 引言 P2 末尾(任务1):补"其他工作也运用二进制芯片特点"(移位替代乘 2/除 2 引 ECMT、量化表示转换引 SpikeZIP-TF)+ "has greatly inspired us";P3 开头改 "Building on these observations"(两个观察 → 两个洞察,衔接顺)。
- 引言 P4(任务2):在 "At the encoding level" 前插入编码创新趋势句(差分编码 DCGS / 相位编码 Kim2018 / 基数编码 Wang2022,均复用已有条目)+ "We also improve the encoding:" 引入编码层。
- 附录 B 末(任务3):加 "Multiplications account for more than 99\% of the inference process",新增条目 hu2025mac(DATE 2025)、bouchakour2025analog(NEWCAS 2025),均经检索核实。
- 3.4(任务4):格式支持句尾加 "which also makes PRIME orthogonal to quantization algorithms"。
- 附录单步/多步节(任务5):加 ", originally proposed by \citet{jelly}"(SpikingJelly = 已有 jelly 条目)。
- **别名去重**:合并 6 对同文重复条目(dcgs/huang2025differential、ECMT/huang2024towards、spikeziptf/you2024spikezip、spikellm/xing2024spikellm、STA/jiang2024spatio、adaptive/jiangadaptive),保留短名条目(标题大小写规范),删除6 个 author-year 重复条目并统一引用键。
- 相关工作标签修正:"phase coding" 不再把基数编码算进去(拆为 phase coding + radix encoding,supports→support)。
- 注:\sout 内不能嵌 \cite 的坑又踩一次,已绕开(cite 放删除线外);huang2025differential 实为 ICML 2025 发表(条目暂保持 arXiv 形式与用户给法一致)。

### 14. 引言例子精简 + 综述句前移 + 附录稀疏度估算(2026-12-04)
- 引言 P2 末只保留"多阈值中移位替代乘以2/除以2"例子(引 ECMT;删量化表示例子);编码创新综述(差分/相位/基数)从 P4 移至 P2 末,顺序 root → 编码创新 → 芯片特点启发,与 P3 两洞察对应;P4 留 "We also improve the encoding:" 钩子。
- 附录 B.1 开头新增:常规稀疏度能耗估算法(仿 SpikeZIP-TF #MAC/#AC 计数协议)、我们的 1-脉冲数 T(1+(D-1)/2) 与 firing rate (D+1)/(2D)、该法缺点(忽略膜电位-阈值比较与重置功耗)→ 引出本文操作级估算。
- 乘法 99% 句移至 B.1 末尾并加衔接("The elimination of multiplication is the decisive source of these savings: ..."),B.2 末原句删除。

### 15. 稀疏度估算补全(2026-12-04)
- 附录 B.1 稀疏度段补全能量公式(仿 SpikeZIP-TF #MAC/#AC 协议):E_ANN = N·E_MAC、E_SNN(T,D) = N·T(1+(D-1)/2)·E_AC(E_MAC=4.6pJ、E_AC=0.06pJ,取自表4);新增 tab:sparsity_energy:各 (T,D) 的每-synop 能耗(0.06-0.36 pJ)与相对 FP32 ANN 比率(1.30%-7.83%);缺点句改为只覆盖累加、忽略比较/重置→低估,衔接操作级估算(同单位可比)。

### 16. 相关工作 Transformer 转换句改写(2026-12-07)
- "For Transformer conversion" 句:删 ECMT "but retains floating-point multiplication"(说法有误)与 STA "but requires hundreds of timesteps" 两个逐项缺点;逐项只保留贡献,句末接总体缺点(\added{"; however, these methods still require a considerable number of timesteps to achieve sufficient precision"})。行内红删蓝增标注(\cite 不进 \sout)。
- iclr/ 同句已同步(投稿干净版,直接改文本、不加标注)。

**item 15 更正备注(2026-12-07)**:稀疏度估算的 E_AC 当天晚些时候经用户指出已修正为 0.9 pJ(FP32 加法,与 SpikeZIP-TF 可比的文献标准常数),表格重算为 0.9-5.4 pJ/synop、比率 19.57%-117.39%(T=3,D=3 超 ANN);上文 item 15 中 0.06pJ/0.06-0.36pJ/1.30%-7.83% 为修正前数值。后续 T/D 方向两次修正(比率块/能耗块标签对齐)见 commit dad1f24、f4727a5。

### 17. 正文去"对比乘法"(2026-12-08)
- 原则(用户定):正文不与"乘法"对比;对比对象改为 ANN 或传统脉冲获取过程(膜电位累加/阈值比较/脉冲发放/膜电位重置)。逐条审核后执行(方案存 icml_mult_removal_plan_2026-12-08.md):
- 摘要:`replacing multiplications with...` → `replacing the conventional spike-acquisition process with a direct readout, and requiring only lightweight bit-shift and accumulation operations`(用户要求摘要简版、不展开四操作);数字句 `10.5% of the FP32 multiplication energy (35.5% of FP16)` → `8.5% of the FP32 ANN energy consumption (26.0% of the FP16 ANN)`(红删蓝增)。
- 引言:P2 ECMT 句 "bit shifts replace multiplication and division by 2" → "bit shifts replace scaling by 2";P4 "with multiplications replaced by shift-and-add operations" → ", where only lightweight bit-shift and accumulation operations are required";贡献 2 同摘要简版(replace conventional spike-acquisition process with a direct readout + shift-and-add);贡献 4 数字句同摘要口径。
- 方法:开篇 "co-designs spike generation and multiplication" → "spike-driven computation"(行内红删蓝增);3.2 "...bit-shifting, eliminating the need for explicit multiplication" → "...bit-shifting alone";3.4 末数字句同摘要口径。
- 结论:补全四操作 "eliminating the membrane-potential accumulation, threshold comparison, and reset of conventional spike acquisition"(红删蓝增)。
- **能量口径（用户两轮后最终定）：改为 MAC 级**——用户先只要措辞改动（曾要求回退数值），后经仔细考虑确认改为 MAC 基准。最终：正文三处数字句 `8.5% of the FP32 ANN energy consumption (26.0% of the FP16 ANN)`；附录表 6 基准 FP16(ANN) 1.500 / FP32(ANN) 4.600（mult+add），比率块重算（SNN/FP32：1.96/4.57/7.17、3.59/7.17/10.76、4.24/8.48/12.72；SNN/FP16：6/14/22、11/22/33、13/26/39）；表注保留；B.1 基准定义句与 "multiplications account for 99%+ of inference" 句（含 hu2025mac/bouchakour2025analog 两条 bib）经用户指示删除，B.1 以 "...is reported in Table 6" 收尾。
- **补 MAC 加法项（用户指出）**：表 6 能量计算原先漏了 MAC 中的那一次加法，且设置格式固定 FP16 → 每个 SNN 能量值补一次 FP16 加法（0.4 pJ，表 5 的 16-bit FAdd），B.1 新增 "Output Accumulation" 段说明；能量格全量 +0.4（D=1：0.490/0.610/0.730；D=2：0.565/0.730/0.895；D=3：0.595/0.790/0.985），比率块重算（SNN/FP32：10.65/13.26/15.87、12.28/15.87/19.46、12.93/17.17/21.41；SNN/FP16：32.67/40.67/48.67、37.67/48.67/59.67、39.67/52.67/65.67），正文三处数字句同步为 17.2%/52.7%。补后 SNN 侧（乘积流水线+输出累加）与 ANN 侧（mult+add）同为完整 MAC，边界对称。
- 不改项（用户确认）：相关工作 SpikedAttention "trace-driven matrix multiplication"（被引方法自身机制）、红删线内旧文字、图 1 图注。
- ICLR 版未同步（待用户指示）。

## 语言约束

按要求"尽量不引入原论文中没有的英语语句、尽量不用原本没有的单词":
- 所有移位内容均为原论文英文原句(逐字保留);
- 新增讲解句尽量复用原仓库中已有的英文语句(包括原 LaTeX 注释中作者遗留的英文草稿,如量化误差表达式、误差推导语句等),少量连接性词汇不可避免;
- 新标题的全部单词均来自原文已有词汇。

## 参考 PDF 说明

- `8974_Efficient_ANN_SNN_Convers.pdf`(ICML 2025, PMLR 267)已下载并用作 ICML 风格参考:其 3.1 节 "Conversion Error Analysis" 将误差分析与推导完整放在正文,本版 3.3 节即按此风格组织。
- `1.pdf` 下载失败:文件服务器返回 `Galaxy FDS Error: Signature Does Not Match`(该分享链接的签名串在传输中不完整),多种编码方式重试均失败。如需严格对照该 PDF 的行文风格,请重新上传一次;届时可在现有标注基础上继续微调。

## 图片

`Figs_new/` 目录自原仓库完整复制:
- `01-neuron.pdf`(正文 3.2,未移动)
- `figuers_1.pdf`、`figuers_2.pdf`(随硬件内容移至附录 A)
- `figuersappendix.pdf`、`cifar_accuracy.pdf`、`mmlu_comparison.pdf`(附录,未移动)
