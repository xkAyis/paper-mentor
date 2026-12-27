# Paper Mentor 需要安装什么？

**运行核心流程只需要 `paper-mentor` 本身。额外必装的技能和插件均为 0。** 只想讨论课题、分配任务、逐段检查或确认下一步，装好主技能就可以开始。普通聊天窗口可直接粘贴包内 `START.txt`。两种方式都不要求另装 Python、R 或申请 API 密钥。

包内有协作规则、工具选择说明和免安装提示词。下面的第三方技能、软件、账号和服务额度需要按需另行准备。即使缺少全部扩展，也可以先用自己提供的文字、表格和摘录开展分析。

## 1　先按任务选，不用全部安装

| 现在要做什么 | 建议先用 | 什么时候才需要增加工具 |
| --- | --- | --- |
| 只有题目，想明确研究问题 | 主技能 | 想系统比较不同假设时再选 `scientific-brainstorming` 或 `hypothesis-generation` |
| 做综述、搜论文 | 现有检索工具或导出的文献清单 | 需要扩展文献检索可接入 Undermind，管理个人文库可接入 Zotero，制定筛选方案可选 `literature-review` |
| 精读一篇论文 | 原文或现成 PDF 阅读能力 | 分析论证选 `nature-paper-xray`，批量制作精读卡可选 `nature-paper-card` |
| 处理实验数据和图表 | 已有表格或计算环境 | 统计检验选 `statistical-analysis`，出图选 `nature-figure` |
| 访谈或文本分析 | 脱敏节选、原文位置和语境 | 需要系统排查反例和替代解释时选 `scientific-critical-thinking` |
| 改初稿、模拟审稿、返修 | 已有稿件和审稿意见 | 改结构选 `scientific-writing`，模拟审稿选 `peer-review`，逐条回复选 `nature-response` |

**让 Codex 帮你检查。** 安装主技能后，按自己的实际目标改写下面一句。检查只读取可见信息，不会自动下载、登录或改配置。

```text
$paper-mentor 检查依赖。我准备做文献综述，需要检索论文、精读 PDF、整理 Zotero 文库。请只检查本轮相关工具，区分已验证可用、已发现但未验证、当前未发现和无法判断。告诉我哪些现在需要、哪些可以跳过，并提供安装来源或替代办法。先不要安装、授权或修改设置。
```

如果只是试用，直接问“请帮我从这个课题确定第一步”即可。没有必要先做环境检查。

## 2　插件、桌面软件和文件工具

| 用途 | 准备什么 | 如何确认或替代 |
| --- | --- | --- |
| 检索学术论文 | 在[插件目录](https://chatgpt.com/plugins)中搜索 **Undermind**。如果当前客户端和账号支持，按提示连接自己的账号 | 查看是否有可用的检索工具。实际运行前核对可用全文、权限和额度。没有插件时可用公开检索或提供论文题录。 |
| 读取本机文库 | 在同一目录搜索 **Zotero**。直接操作本机文库还需要安装并打开 [Zotero 桌面版](https://www.zotero.org/download/)，让运行插件的环境能访问该电脑 | 可先请助手只检查连接状态。读取本地文库需要启用[本地 API](https://www.zotero.org/support/dev/web_api/v3/local_api)。不想开放本机访问时，可导出 RIS 或 BibTeX 供分析。 |
| 阅读 PDF、修改 Word、处理 Excel | 先检查环境是否已有 PDF、Documents、Spreadsheets 或等效的文件处理能力 | 已能读取相应样例文件就不必再装同类工具。没有时可以粘贴段落、表格或提供 CSV。扫描件需文字识别或人工核对。 |

**Zotero 连接提示**　在桌面端“设置 → 高级”中可查看是否允许本机其他应用与 Zotero 通信。启用后本机其他程序也能读取文库，按自己的需要决定。不要将该接口暴露到公网。若使用基于 Python 的 Zotero 助手，还需要可用的 Python 3。插件出现在列表里只代表已发现，不能证明文库连接成功。

## 3　18 个可选技能与下载来源

技能提供具体工作方法，有些还包含运行脚本。下列名称可用于检查本机列表。点击名称可查看公开仓库。**只安装你准备使用的那几项**，不要重复装同名的独立版和插件版。

### 研究设计、统计和同行评议

[K-Dense 科研技能库](https://github.com/K-Dense-AI/scientific-agent-skills) 的目录为 `skills/技能名/`。下载时保留所选目录下的脚本和资料。

| Skill | 适用任务 | 需要运行配套脚本时 |
| --- | --- | --- |
| [scientific-brainstorming](https://github.com/K-Dense-AI/scientific-agent-skills/tree/main/skills/scientific-brainstorming) | 收窄问题，比较研究方向 | 可选命令行工具使用 Python 3.11+ |
| [hypothesis-generation](https://github.com/K-Dense-AI/scientific-agent-skills/tree/main/skills/hypothesis-generation) | 形成可检验假设 | Python 3.11+ |
| [experimental-design](https://github.com/K-Dense-AI/scientific-agent-skills/tree/main/skills/experimental-design) | 设计对照、生成试验矩阵 | Python 3.12+、NumPy、pandas、pydoe |
| [literature-review](https://github.com/K-Dense-AI/scientific-agent-skills/tree/main/skills/literature-review) | 检索、纳排与综述组织 | Python 3.10+、requests。在线检索和 DOI 核验需要网络。 |
| [scientific-critical-thinking](https://github.com/K-Dense-AI/scientific-agent-skills/tree/main/skills/scientific-critical-thinking) | 质疑证据、检查混杂因素 | 分析现有材料可离线进行 |
| [statistical-analysis](https://github.com/K-Dense-AI/scientific-agent-skills/tree/main/skills/statistical-analysis) | 统计检验、模型和误差分析 | Python 3.12+ 和对应科学计算环境，按分析类型检查 SciPy、statsmodels 等 |
| [scientific-writing](https://github.com/K-Dense-AI/scientific-agent-skills/tree/main/skills/scientific-writing) | 组织论文结构和段落 | 可选命令行工具使用 Python 3.11+ |
| [peer-review](https://github.com/K-Dense-AI/scientific-agent-skills/tree/main/skills/peer-review) | 模拟审稿 | 配套脚本使用 Python 3.11+ |

### 文献精读、图表和返修

[Nature Skills 仓库](https://github.com/Yuan1z0825/nature-skills) 的目录同样为 `skills/技能名/`。优先按仓库说明保留完整技能目录及同级的 `nature-shared/` 共享资源。它是配套文件夹，无需单独调用。单独复制一个 `SKILL.md` 可能丢失必需的模板、脚本或说明。

| Skill | 适用任务 | 运行前检查 |
| --- | --- | --- |
| [nature-academic-search](https://github.com/Yuan1z0825/nature-skills/tree/main/skills/nature-academic-search) | 文献检索、题录处理 | 在线检索先检查配套的 `academic-search` MCP 服务及数据源权限。PubMed 路线需配置邮箱，Scopus 和 ScienceDirect 路线还需核对 `pybliometrics` 配置。 |
| [nature-paper-card](https://github.com/Yuan1z0825/nature-skills/tree/main/skills/nature-paper-card) | 制作文献精读卡 | Python 3，配套脚本读取 PDF 时需要 PyMuPDF |
| [nature-paper-xray](https://github.com/Yuan1z0825/nature-skills/tree/main/skills/nature-paper-xray) | 拆解单篇研究的论证 | 可读原文及共享资料 |
| [nature-figure](https://github.com/Yuan1z0825/nature-skills/tree/main/skills/nature-figure) | 科研绘图与导出 | 实际作图按后端选择 Python 或 R，核对相应绘图库 |
| [nature-writing](https://github.com/Yuan1z0825/nature-skills/tree/main/skills/nature-writing) | 科研写作与结构 | 共享资料与实际目标期刊要求 |
| [nature-ref-verifier](https://github.com/Yuan1z0825/nature-skills/tree/main/skills/nature-ref-verifier) | 作者、年份、DOI 等题录核验 | 可查询的出版方或数据库。论断是否成立需另读原文。 |
| [nature-reviewer](https://github.com/Yuan1z0825/nature-skills/tree/main/skills/nature-reviewer) | 稿件一致性与模拟审稿 | 共享资料及待审稿件。与 `peer-review` 按需选一个即可。 |
| [nature-response](https://github.com/Yuan1z0825/nature-skills/tree/main/skills/nature-response) | 对照修改位置起草返修回复 | 审稿意见、修订记录及共享资料 |

### 中文表达

- [anti-defensive-writing](https://github.com/Adkid-Zephyr/anti-defensive-writing-Skill/tree/main/skills/anti-defensive-writing) 用于突出已有证据支持的贡献，保留真实局限。使用仓库内的 `skills/anti-defensive-writing/`。
- [humanizer-zh](https://github.com/op7418/Humanizer-zh) 用于检查重复、空泛和不自然的中文表达。技能入口位于仓库根目录，安装目录命名为 `humanizer-zh`。

## 4　按需安装和验收

1. 先看已安装列表和实际用途。选择一个缺少的技能，打开上面的来源，核对发布者、目录和当前版本的说明。表中的 Python 要求针对所核对版本的相关脚本，上游更新后以所安装版本为准。
2. 可以让 Codex 从指定的公开仓库安装完整技能目录，也可手动将完整目录复制到安装主技能的同一层。每个可调用技能应有自己的 `SKILL.md`。不要把其他技能塞进 `paper-mentor` 文件夹。已有同名目录先比较，避免覆盖。
3. 插件在自己的客户端按提示连接。涉及第三方上传、付费、密钥或写入文库时，先确认用途与范围。不要在提示词里粘贴密钥。运行科学计算脚本时建议使用独立环境。
4. 新开对话，重新检查所选项目。用公开或模拟材料试跑一次，查看能否交付预期结果。工具缺失时也能继续进行不依赖它的工作。

**只装一个技能的指令示例**

```text
请从 https://github.com/K-Dense-AI/scientific-agent-skills 的 skills/peer-review 目录安装 peer-review 技能。只安装这一项。发现已有同名技能时先比较，不覆盖。完成后核对技能入口和可读取的配套文件，说明实际验证了什么。
```

**主技能试用示例**　输入“我想研究大学生为什么选择不同的自习空间，手头只有三段访谈。请先和我确定第一步。”预期会得到一个可用现有材料回答的问题、你和 AI 各自的任务以及下一步建议。此时无需连接任何插件。
