<div align="center">

![Chuan Check project banner](assets/chuan-check-banner.png)

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/Type-Codex%20Skill-6f42c1.svg" alt="Type: Codex Skill">
  <img src="https://img.shields.io/badge/Method-Evidence--first-159957.svg" alt="Method: Evidence-first">
</p>

# Chuan Check

**简体中文** · [English](./README.en.md)

**投稿前自检或复核一篇已发表的论文。** 提供论文 PDF、DOI 或稿件，指定要检查的图表、数据、方法或引用。Chuan Check 会区分可复核的事实、需要作者说明的问题和暂时没有证据支持的推测。

[一分钟开始](#一分钟开始) · [核查清单](references/investigation-checklist.md) · [证据账本](references/evidence-ledger.md)

</div>

姓名、单位与合作关系只用于核对身份和查找材料。对论文的判断应以原文、数据和可核实的记录为依据。

## 一分钟开始

先把仓库安装为 skill：

```text
请帮我安装这个 skill：
https://github.com/Rimagination/chuan-check
```

提供你有权分享的论文 PDF 或已脱敏稿件，先试一次样本量核对。可将示例中的图表号换成实际编号。

```text
用 Chuan Check 核对表 1、图 2 和方法部分的样本量。
逐项标出原文页码，检查排除标准或缺失值能否解释差异，列明仍需确认的信息。
```

**预期结果**是一组能回到原文复查的记录。样本量不同可能来自入组标准或分析子集，一处差异不足以认定学术不端。

## 使用案例

然后提供论文 PDF、DOI、期刊页面或待自检稿件。可以说明重点和输出形式；未说明用途时，skill 会先做中性论文级核查：

```text
请用 Chuan Check 审查这篇论文，重点检查数据、方法、图表和引用，输出带页码和证据等级的中文报告。
```

作者自检可以说：

```text
请用 Chuan Check 自检这篇稿件，核对源数据、公式和代码，列出可复现的问题、影响范围与修订动作。
```

### 它能做什么

- 逐页核对研究对象、地点、时间、样本量、变量定义和结论是否一致
- 检查公式、统计量、标准误、p 值、样本数、图表和正文之间的内部一致性
- 勾稽源数据与图表总量，检查类别覆盖、分母、单位及舍入
- 区分方法来源问题、实际计算错误和未经重算的潜在数值影响
- 追踪异常数字、图题、表题、坐标、连续短语和参考文献中的潜在来源
- 建立“目标论文—候选来源—官方数据—期刊记录”的证据账本
- 核对 DOI、作者单位、ORCID、引用关系和期刊后续通知
- 区分论文原文硬证据、网络线索、合理替代解释和待核查问题
- 输出快速核查、作者自检修订清单、调查备忘录、编辑部材料或后续追踪

## 输出内容

输出按任务选择。完整调查或自检可包括：

- 前情与审查对象
- 硬证据发现
- 原文来源与逐项定位
- 数值、表格和公式复核
- 图像或文本来源核对
- 作者与引用网络线索
- 出版流程和官方后续记录
- 风险分级、局限和下一步核查请求
- 已确认问题的修订动作、重算范围和修订后验证（作者自检）

## 核心原则

Chuan Check 默认遵循一条证据链：

```text
论文原文 → 结构化证据 → 必要的来源核对 → 作者/期刊官方记录 → 分级结论
```

审查时优先使用出版方正式 PDF、补充材料、勘误/撤稿通知、数据提供者页面和 DOI 记录。搜索摘要、社交媒体和 AI 报告只作为线索，不替代原文或官方证据。

每个重要发现尽量保留：

- 目标页码、图表号、公式号或段落
- 直接观察到的事实
- 复核方法和必要的计算
- 替代解释
- 证据等级与当前状态

### 证据等级

| 等级 | 含义 |
| --- | --- |
| A | 论文原文、原始 PDF、官方通知或可重复计算直接证明 |
| B | 多个独立材料一致支持，但仍存在合理替代解释 |
| C | 网络关系、模式异常或身份线索，适合继续调查 |
| D | 传闻、AI 推测或无法核实的身份判断，不进入最终定性 |

最终结论可使用“未发现实质异常”“材料不足，暂不能判断”“存在需要解释的问题”“达到正式编辑部调查门槛”或“官方已确认部分/全部问题”等状态。官方通知只证明其明确陈述的事项；数值影响需另行核算。

## 默认工作流

1. 根据任务确定外部调查或作者自检；用途不明时先做中性核查。
2. 固定稿件或论文版本、可证伪问题、材料来源和公开状态。
3. 核对原文、补充材料、源数据和代码，复算可检查的关键中间量。
4. 分开记录论文声明、实际方法来源、直接涉及的输出和已证实的数值影响。
5. 将正反证据、替代解释及未决材料写入同一证据账本。
6. 关键发现再做独立视角复核；按需扩展作者、引用网络和出版流程。
7. 给每项发现分级，并为作者自检列出修订与修订后验证。

### 线索扩展与证据收口

调查会主动利用以下信息扩大筛查：

- 姓名、姓名拼写变体、国籍、机构和邮箱域名，用于同名消歧与身份时间线核对；
- 合作者、共同编辑、特刊、引用群和单位变动，用于寻找直接或间接关联；
- 产出时间、主题跨度、图表模板和异常措辞，用于检索潜在来源与重复模式；
- 审稿周期、作者变更、关注声明、撤稿和期刊公告，用于核对出版流程与官方后续。

这些信息先进入线索表，再通过 DOI、ORCID、机构邮箱、单位时间线、稳定合作关系、具体页表对应或官方通知逐步确认。报告会清楚标记哪些是观察事实、调查推断、继续追查的线索，以及尚未解决的问题；证据不足时保留开放结论，而不是提前替材料作出定性。

详细模板见：

- [`SKILL.md`](SKILL.md)：完整工作流和审查边界
- [`references/investigation-checklist.md`](references/investigation-checklist.md)：调查清单
- [`references/evidence-ledger.md`](references/evidence-ledger.md)：证据账本字段
- [`references/field-protocols.md`](references/field-protocols.md)：数值、图像、数据源和网络核查协议
- [`references/report-templates.md`](references/report-templates.md)：报告结构
- [`references/writing-guide.md`](references/writing-guide.md)：公开写作与措辞边界

## 许可

代码与 skill 文档采用 [MIT License](LICENSE)。论文 PDF、截图、图表和其他外部材料不随本仓库发布；使用时请遵守其来源和版权许可。

## 作者名片

<p align="center">
  <a href="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp"><img src="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp" width="800" alt="川柏同学的名片，含 GitHub 账号 Rimagination 和微信二维码。点击查看原图。"></a>
</p>

## Star History

<p align="center">
  <a href="https://www.star-history.com/?repos=Rimagination%2Fchuan-check&amp;type=date&amp;legend=top-left">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Rimagination%2Fchuan-check&amp;type=date&amp;legend=top-left&amp;theme=dark">
      <img src="https://api.star-history.com/svg?repos=Rimagination%2Fchuan-check&amp;type=date&amp;legend=top-left&amp;theme=light" width="720" alt="GitHub Star 变化曲线 · Rimagination/chuan-check">
    </picture>
  </a>
</p>

[查看交互版 Star History](https://www.star-history.com/?repos=Rimagination%2Fchuan-check&type=date&legend=top-left)
