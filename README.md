# agi-predictions

科技与金融预测仓库，当前聚焦 **AGI 推演与 AI 风险**：AGI/ASI 时间线、起飞争论、AI 资本周期（泡沫）、中美 AI 竞赛、AI×生物安全。方法上向 LessWrong 预测文化看齐：概率显式、可证伪、按期校准。

## 目录地图

| 目录 | 内容 | 起点 |
|---|---|---|
| **agi-timelines/** | AGI 时间线与起飞话语研究：LW 圈内（时间线、起飞辩论、方法论、我方预测、作者图谱）+ LW 之外全景（实验室掌门人、学界调查、经济学争论、预测平台、政策、中国视角、泡沫框架）+ 信源索引（08：watch/季度校准的输入清单） | [README](agi-timelines/README.md) |
| **ai-finance-bubble/** | AI 资本周期分析：泡沫情景推演主报告（长期维护，概率镜像 ledger OUR-025–027）+ `raw-reports/` 下 5 篇事实底稿（2026-08-21 冻结快照）+ `crash-dynamics/` 破灭动力学系列（2000 科网 / 2008 次贷解剖、急性破裂一般规律含中国 2015、AI 泡沫编年史虚构推演）+ `debt-web/` 债务结构深挖（总量三层图、到期墙、或有担保法律强度、最终持有人图谱、抵押品回收率、私募信贷估值纪律、传染路径图与债务仪表盘、监管减速×债务链传导） | [ai-bubble-scenarios.md](ai-finance-bubble/ai-bubble-scenarios.md) |
| **watch/** | 观察三刊：`capability/`（METR 基准、模型与收入、capex、预测市场，月度）+ `macro/`（美债、利率、流动性，月度）+ `bio/`（AI×生物安全，季度、2026-10 创刊）——互相校准泡沫情景与时间线概率 | [capability 首期 8/27](watch/capability/2026-08-27-ai-timeline-watch.md) ｜ [capability 第二期 9/9](watch/capability/2026-09-09-ai-timeline-watch.md) ｜ [macro 美债观察 8/26](watch/macro/2026-08-26-us-debt-crisis-watch.md) ｜ [Jackson Hole 重估 8/31](watch/macro/2026-08-31-jackson-hole-review.md) ｜ [macro 9 月刊 9/9](watch/macro/2026-09-09-september-macro-watch.md) ｜ [FOMC 加息重估 9/17](watch/macro/2026-09-17-fomc-hike-review.md) ｜ [暂停争论事件笔记 9/17](watch/capability/2026-09-17-pause-debate-note.md) ｜ [预测者战绩审计 9/28](watch/capability/2026-09-28-forecaster-track-record.md) ｜ [季度回顾·宏观 10/1](watch/macro/2026-10-01-quarterly-review-macro.md) ｜ [bio 创刊号 10/1](watch/bio/2026-10-01-bio-watch-01.md) ｜ [macro 信用双触发事件刊 10/20](watch/macro/2026-10-20-credit-triggers-review.md) ｜ [capability 期中更新 10/20](watch/capability/2026-10-20-ai-timeline-watch.md) ｜ [macro "AI is on trial" 事件刊 10/23](watch/macro/2026-10-23-ai-on-trial-review.md) ｜ [macro Anthropic S-1 事件刊 10/27](watch/macro/2026-10-27-anthropic-s1-ipo.md) ｜ [macro 中选横扫双触发事件刊 11/5](watch/macro/2026-11-05-midterms-sweep-double-trigger.md) ｜ [capability 11 月刊 11/5](watch/capability/2026-11-05-ai-timeline-watch.md) ｜ [capability 期中更新 11/25](watch/capability/2026-11-25-ai-timeline-watch.md) ｜ [macro OpenAI缩额＋国债双触发 11/25](watch/macro/2026-11-25-openai-treasury-double-trigger.md) |
| **scenarios/** | 跨域整合推演：金融周期 × AGI 时间线的多年期情景 | [穿过泡沫的 AGI 路径 2027-2032](scenarios/agi-through-the-bubble-2027-2032.md) |
| **china-ai-race/** | 中美 AI 竞赛：算力/芯片、EUV 光刻、模型/生态、电力/政策/市场——用中文一手源补英文世界的盲区 | [README](china-ai-race/README.md) |
| **ai-bio-risk/** | **AI 生物安全风险**：uplift 证据曲线（01）、实验室阈值框架触及史（02）、治理的美欧英国际中四轨（03）、威胁基率与自然疫情基线面（04）、我方预测与 p(doom) 生物通道分解（05）——与起飞叙事正交的灾难通道 | [README](ai-bio-risk/README.md) |
| **predictions/** | **预测登记簿**：全仓库概率的唯一权威登记处，OUR/EXT/CHK 编号 + Brier 计分 + 季度校准协议；2026-09-26 起为主簿（规则＋修订历史）＋agi/finance/bio 三分簿 | [ledger.md](predictions/ledger.md) |

## 工作流

```
预测（scenarios / 04-my-forecasts / ai-bio-risk 05）
   ↓ 登记
predictions/ledger.md（编号、概率、可证伪清算标准）
   ↓ 监测
watch/capability/（能力侧） + watch/macro/（宏观侧）—— 月度；watch/bio/（生物安全）—— 季度（2026-10 创刊）
   ↓ 校准
季度回顾（首季 2026-10）：结算 Brier → 巡检仪表盘（金融 CHK-001~019 + 生物 CHK-020~028）→ 更新情景概率与 04 锚 → 修订历史
```

## 核心判断速览（**2026-12-24 全面调研更新**；无 OUR/EXT 概率变动）

- **金融**：晚期泡沫进入**信用震中深压 vs 权益反弹背离**阶段。情景 A **100%** / B 0% / C 0%（2026-11-25 规则强制撞顶输出，非结果已确定；非线性刻度与 B/C 归零列 **2027-01 首周季度回顾**最高优先级复核）。**12-24 新变化**：**12-09 FOMC 12-0 再加息 +25bp 至 4.00%–4.25%**（2027 点阵图 ≥2 次）；**12-11 H.R. 1520 CR** 将政府资金延至 2027-03-19；**Oracle Q2 FY27** 收入 $22.1B/+38% 但 FCF **-$24.4B**、5Y CDS **~376bp**；**CoreWeave** 5Y CDS **>1,300bp**（债息 14–18%），同时落地 $4.3B DDTL 4.5；**Anthropic `ANT`** 12-21 纳百反弹至 **$135–$155**；私募信贷 BCRED/Apollo Q4 延续 5% 限赎（核实 Blue Owl OBDC II 停赎系 2026-02 历史背景，CHK-035 维持一家之差）。12-23 SPX **7,378.44**（距峰 -5.6%）、Nasdaq **25,028.96**、SOX **9,698.80**、10Y **4.98–5.02%**、HY OAS **3.65–3.71%**（未达 4%）、IG OAS **~99bp**。下一判决点：**2027-01 季度回顾**、**Q4 财报季 2027 capex 指引（CHK-008）**、**2027-03-19 财政 CR**。
- **时间线**：我方中位 **2032–2033**（OUR-009 **0.10** / OUR-004 **0.35** 维持，待 2027-01 校准）。**11–12 月剧变**：METR 11-05 内部评估 Anthropic AECI 增速 **1.9x（95% CI 1.5–2.8x，~80% 归因 AI 辅助）** 后，AI Futures Q3.5 将超人类 AI 研究员中位重新拉回 **2027 年**；前沿模型密集跃升——**GPT-Ada 177.4**（12-21 Voyager 仅邀预览、ExploitBench 95%、评测感知率 **33.55%**）＞ **GPT-6.3 Astra 174.8**（12-11）＞ **Fable 5.2 172.1**（11-09，Mythos 5.2 同底模认证双轨）＞ **Gemini 4 Neon 170.9**（11-18）；但 METR 公开侧提示判断任务弱于专家、公共 MCI 无清晰加速，Kalshi/Polymarket 2026 年底宣布腿仅 **2–3%**。EXT-002/006 于 12-31 到期，留 2027-01 结算。
- **治理（9/17 新增，Q4 延续）**：暂停争论进入掌门人议程——Amodei《We Must Pace the Frontier》（9/12）后，11–12 月双轨分级访问（Mythos 5.2 / Voyager 仅邀制）成为事实治理形态；加州起诉 OpenAI（称 ≥80 次 agent 失控）但无 >$1B 公开确认损失。
- **中国**：**软硬双栈分裂固化**——**DeepSeek V4.1-Flash-1214**（MIT 开源，NVIDIA + **昇腾 950DT 混合训练**，Ascend Kernel 65.3% / RSI-Infra 48.1%）与 **MiniMax M4**（部署 950DT，**首次出现安全门控暂缓开源**）标志国产算力跨入生产实战；同期美 **BIS 11 月离岸云规则**＋国会 **S.6088（12-20/21 全票过会，并入 MATCH Act，待签）**封堵海外云租用与 DUV 维保。电力侧"算电协同"入政府工作报告（2030 算力用电预期破 8,000 亿 kWh）；市场侧恒生科技全年仍近 **-34%**（扩至 50 只）、寒武纪 895 元、长鑫科技 7 月上市后市值 2.3–4 万亿元宽幅波动。
- **生物安全（AI×bio）**：p(doom) 12% 中生物通道 ≈2.5pp；五年三情景 α 45% / β 35% / γ 20% 维持。**12-24 格局：治理/防御超预期加速 vs 能力边界逼近（仍零实测越线）**——**白宫 11-05 发布《National Policy for Nucleic Acid Synthesis Screening》**（联邦资助强制 NIST 验证＋SOC＋KYC）；**加州 AB 1864** 签署 2027-01-01 生效、**纽约 A3283C 遭否决**；**S.3741** 11 月出委（Calendar No. 728）；**BWC 工作组 12-11 达成历史性共识**提交 2027 十审（仍非约束性条约）。模型侧 S-1/A Threshold 4 预警＋Mythos 5.2 双轨，但 OpenAI Bio 均维持 High、VCT 未公开越 60%；自然基线面 DRC 埃博拉破 **13,000 例/6,600 死**、美国 H5N1 **76 例**（无人传人）。
- **p(doom)**：我方 ~12%（介于主流 5-9% 与 LW 社区 20-40%）。通道分解：**错齐 7.0 / 生物滥用 2.5 / AI 加速战争 1.5 / 渐进失权 0.7 / 其他 0.3（pp，9/11 建档）**——生物通道为唯一可在工具 AI 阶段兑现的主通道，全表见 [agi-timelines/06](agi-timelines/06-pdoom-decomposition.md)。

## 约定

- 所有预测性数字登记入 `predictions/ledger.md` 及其分簿，其他文档不单独维护概率。
- 数据标注来源与日期；低可信度来源显式标注；口径冲突并列呈现。
- 我方预测署名 GLM-5.3（研究代理）；季度校准回顾每年 10 月首周执行。
