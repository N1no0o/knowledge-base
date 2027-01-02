# 索引

> 本文件由 `tools/build_index.py` 自动生成，**请勿手改**。
> 最后更新:2027-01-03 · 共 118 篇

## 业务与立项(`business`) · 44 篇

- [AWS Agent Toolkit · 安装与验证记录（2026-09-26）](notes/business/AWS-Agent-Toolkit-安装记录.md) — --- `evergreen`
- [AWS Countdown / IDR / AMS 深度分析 v2 · 新旧模型质量对照与三条实质结论](notes/business/aws-countdown-idr-ams-deep-dive-v2.md) — 一句话结论：用新模型把 09-27（v1 旧模型）对同一批冻结语料的深度分析完整重做，三份报告评级 B/B/C → A/A/B、缺陷总数 21（P0 3）→ 1… `growing`
- [AWS 支持工具能力普查 v3 · 交付包与支撑件索引](notes/business/aws-support-tooling-probe-v3-deck-index.md) — 一句话结论：v3 真实调用轮交付件 = 1 份 HTML 报告（48.5 KB）+ 1 份同名 Markdown（24.1 KB），支撑件为工作区 aws-su… `growing`
- [AWS 支持工具能力普查 · A/B/C/D 交叉审计结论](notes/business/aws-support-tooling-probe-audit.md) — 一句话结论：A（真伪）未发现伪造、C（越界）0 越界、D（面覆盖）抓出 2 个真实缺漏，但 B（可复现）因宿主 shell 崩溃而根本没执行——本轮验收的「可证… `growing`
- [AWS 支持工具能力普查 · v3 真实调用轮结论](notes/business/aws-support-tooling-probe-v3-realrun.md) — 一句话结论：v3 把 09-28 离线版里 6 项「本轮未做」全部补上，首次拿到真实 API 调用数据 —— 工具面 13 个命名空间 / 407 op / 2… `growing`
- [AWS 支持工具能力普查 · 两路真值源逐命名空间差异](notes/business/aws-support-tooling-probe-inventory-diff.md) — 一句话结论：CLI 侧（aws <ns> help）与模型侧（botocore service-2.json）逐命名空间比对，12 个正向命名空间里 9 个一致… `growing`
- [AWS 支持工具能力普查 · 两轮缺陷审计与修复判定（D-1…D-22）](notes/business/aws-support-tooling-probe-defects.md) — 一句话结论：独立验证方两轮共登记 22 条缺陷（第一轮 D-1…D-12，第二轮 D-13…D-22），第二轮对第一轮逐项复审、撤回 1 条误判、确认 4 项修… `growing`
- [AWS 支持工具能力普查 · 探测设计与契约（2026-09-27）](notes/business/aws-support-tooling-probe-design.md) — 一句话结论：这次探测把「某云厂商支持工具能不能用」做成了可证伪的工程题——办法是「一份契约 + 两路互相独立的服务清单真值源 + 每个操作原始响应全量落盘 + … `growing`
- [AWS 支持工具能力普查 · 补参重跑与真实可达性](notes/business/aws-support-tooling-probe-param-fill.md) — 一句话结论：对 130 条「只读且必填参数 >0」的操作自动补参后重跑，「实际被调用」从 3 条跃升到 124 条、service_error 从 2 条增到 … `growing`
- [AWS 支持工具面实测与竞品分析 · 三堵墙与六家工具面全景](notes/business/competitive-analysis-aws-support-tooling.md) — 一句话结论：AWS 支持工具面的真实边界不在「有没有 API」，而在三堵墙 —— ①档位墙（核心工具卡 Business+ 起）②组织墙（14+ 条 Acces… `growing`
- [AWS 支持服务全套重做 · 09-28 总览（凭据卡死轮次）](notes/business/aws-support-full-rerun-overview.md) — 一句话结论：用新模型（gpt-6-astra）把 AWS 支持服务全套 4 条线重做，2 条跑通、2 条被 AWS 凭据卡死；跑通的两条各抓到 v1 一个真实错… `growing`
- [AWS 支持服务全套重做 · 09-29 真实调用轮总览](notes/business/aws-support-real-run-overview.md) — 一句话结论：凭据恢复后把 09-28 被卡死的 A / C 两条线真跑通了 —— v1 的 4 条运行期结论首次被真跑证实、0 条被推翻；唯一负面项是 A 线 … `growing`
- [AWS 支持服务工具 · API 实测报告（两轮：2026-09-25 / 09-26）](notes/business/AWS支持服务工具-API实测报告.md) — --- `evergreen`
- [AWS 支持服务工具 · AWS Health](notes/business/AWS支持服务工具-AWS-Health.md) — AWS Health 的事件（Event）用于告知服务与资源变更如何影响你的应用。 `growing`
- [AWS 支持服务工具 · IDR 与 AI 增强层](notes/business/AWS支持服务工具-IDR与AI增强.md) — --- `growing`
- [AWS 支持服务工具 · SAW 与 Slack](notes/business/AWS支持服务工具-SAW与Slack.md) `growing`
- [AWS 支持服务工具 · Support API 与工单](notes/business/AWS支持服务工具-Support-API与工单.md) — 见 AWS支持服务工具-Trusted-Advisor。 `growing`
- [AWS 支持服务工具 · Trusted Advisor](notes/business/AWS支持服务工具-Trusted-Advisor.md) — Priority 是什么：由你的 AWS 账户团队提供的情境驱动、按优先级排序的建议 —— `growing`
- [AWS 支持服务配套工具 · 体验报告（2026-09-25）](notes/business/AWS支持服务配套工具-体验报告.md) — 报告日期：2026-09-25 `evergreen`
- [AWS 支持服务配套工具体系 · 手册总览](notes/business/AWS支持服务工具-手册总览.md) — AWS 的支持服务不是「一个工单系统」，而是「数据层 + 服务层 + AI 层」三层叠加的工具体系 —— `evergreen`
- [AWS 支持计划 33 张单能力 BA 卡片（交付主体视角）](notes/business/aws-support-plans-ba-cards.md) — 结论：把 BA 六视图下钻到每一项能力（33 张卡片），四档形态表填的是「由谁交付」而不是「有没有」；汇总结构数据显示 —— 33 项里有 16 项在 BS+ … `growing`
- [AWS 支持计划 33 项能力 × 四档逐项取值](notes/business/aws-support-plans-33-capabilities.md) — 结论：四档的分档轴不是「支持量大小」而是「工作负载的失效后果等级」（Default → Production → Business-critical → Mis… `growing`
- [AWS 支持计划 BA 业务架构逆向（六视图）](notes/business/aws-support-plans-ba-architecture.md) — 结论：用华为 4A 的 BA（业务架构）视角对 AWS 支持计划做逆向工程，得到一条可迁移的核心范式 —— 「档位 = 交付主体等级的封装包」，价格差异不是按「… `growing`
- [AWS 支持计划能力基线与实测证据（Business Support+）](notes/business/aws-support-plans-baseline.md) — 结论：AWS 支持计划已于 re:Invent 2025 重构为四档（Basic / Business Support+ / Enterprise / Unif… `growing`
- [EDR 立项汇报 PPT 索引（33 页 deck）](notes/business/edr-proposal-deck-index.md) — 结论：EDR（事件检测与响应）立项汇报 deck 已成稿，33 页，用 slidep DSL 生产，源为 slides/01–33.slide；大二进制不进 G… `growing`
- [EDR 立项资料包 / 汇报 PPT 包 · 打包索引（6 个 zip）](notes/business/edr-proposal-bundles-index.md) — 一句话结论：EDR 立项在 2026-09-21 一天内打了 6 个 zip，属于两个家族（材料/资料全包 与 汇报 PPT 包），每个家族只有最新一版是有效版… `growing`
- [EDR立项 · 云厂商支持服务文档库索引](notes/business/EDR立项-AWS竞品分析资料包索引.md) — 本地 Markdown 合计 6.4 MB，PDF 存档合计 39.4 MB。 `growing`
- [华为云支持服务「三级梯度 × 四项立项」汇报交付包索引](notes/business/huawei-support-four-proposals-deck.md) — 结论：本批立项汇报的战略视野从「单产品 EDR」提升到「三级梯度 × 四项立项」，deck 定稿 27 页（正文 26 + 备份 1）、汇报 30–35 分钟；… `growing`
- [华为云支持服务立项 · AWS 竞品对标](notes/business/华为云支持服务立项-AWS竞品对标.md) — 不是一个产品，是三层叠起来的体系： `growing`
- [华为云支持服务立项 · EDR 产品定义](notes/business/华为云支持服务立项-EDR产品定义.md) — 管理面（平台运维事件、计划内变更、群障/区域故障）数据链路已验证连通（2026-09-21 确认）。 `growing`
- [华为云支持服务立项 · 与企业优护计划的关系](notes/business/huawei-support-enterprise-care-plan.md) — 一句话结论：答案不是"增强它 / 调整它 / 取代它"三选一，而是给它做「能力注入 + 从人力模式升级为平台化模式」——因为官网资料显示，企业优护计划已经就是"… `growing`
- [华为云支持服务立项 · 与公司内部实际方案的衔接](notes/business/huawei-support-internal-alignment.md) — 一句话结论：立项评审上最尴尬的场景是"你这套和 XX 团队在推的方案什么关系？"——答不上来就变成「信息不同步、闭门造车」；解法是在技术方案里预留衔接章节 + … `growing`
- [华为云支持服务立项 · 产品序列与收入路径](notes/business/华为云支持服务立项-产品序列与收入路径.md) — ⇒ 官网最高等级「企业级」SLA 是 ＜10 分钟；内部规划的「尊享级」要求 ＜5 分钟。 `growing`
- [华为云支持服务立项 · 合规、数据与风险](notes/business/huawei-support-compliance-risk.md) — 一句话结论：这个产品的"一票否决区"是数据合规与技术差可改不同 —— 合规出问题直接毙；而风险的头号位置在立项期内已两次转移：从"数据拿不到"→"数据质量不足"… `growing`
- [华为云支持服务立项 · 商业计划与成本模型](notes/business/huawei-support-business-case.md) — 一句话结论：收入侧不需要发明新收费机制 —— 只须在既有「云服务收入 × 拆分比例」的三级梯度计费之上，决定哪些能力进哪个梯度、哪些做成梯度内加购；真正的风险全… `growing`
- [华为云支持服务立项 · 总览](notes/business/华为云支持服务立项-总览.md) — 一套支持服务（Support Service）产品的立项组合，核心是把华为公有云的 `growing`
- [华为云支持服务立项 · 技术方案与架构](notes/business/huawei-support-tech-architecture.md) — 一句话结论：技术论证的目标不是"我们会造轮子"，而是"能做、成本可控、不重复造轮子"——所以核心自研只保留三处（统一事件模型 / 聚合与路由引擎 / AI 场景… `growing`
- [华为云支持服务立项 · 材料清单与路线图](notes/business/华为云支持服务立项-材料清单与路线图.md) — 理由：12 号给出全貌（三级梯度 × 四项立项），先立框架，再填内容， `growing`
- [华为云支持服务立项 · 立项二三（VIP TAC 与 昇腾950）](notes/business/华为云支持服务立项-立项二三产品定义.md) — AWS Unified Operations（$50,000/月起）/ AWS IDR（$7,000/月起） `growing`
- [华为云支持服务立项 · 试点成效与证据（美团/顺丰）](notes/business/huawei-support-pilot-evidence.md) — 一句话结论：04 号材料是整套立项里说服力最强的一份，但截至 2026-09-21 美团/顺丰双方数据全部为待补（⬜）——能立即拿出的唯一硬证据是《管理面数据链… `growing`
- [华为云支持计划三产品 BA 汇报 PPT 索引（32 页 deck）](notes/business/huawei-support-three-product-ba-deck-index.md) — 结论：三产品 BA 差距分析与 TO BE 高阶方案设计 deck 已成稿，正文 31 页 + 备份 1 页 = 32 页，用 slidep DSL 生产（源为… `growing`
- [华为云支持计划三产品 · BA 差距分析与 TO BE 高阶方案设计](notes/business/huawei-support-three-product-ba-gap-tobe.md) — 一句话结论：三个产品不是三个独立产品，而是同一套底座的三个切面 —— EDR 负责「让事找到人」、通知能力负责「把话送到」、智算支持服务负责「在算力场景里把事办… `growing`
- [昇腾950立项 · 官方语料索引](notes/business/昇腾950立项-官方语料索引.md) — 已归档位置：D:/AI/my_project/cloud-support-docs/huawei/ `growing`
- [竞品语料库 cloud-support-docs（打包快照索引）](notes/business/cloud-support-docs-corpus.md) — 一句话结论：cloud-support-docs/ 是立项竞品分析的一手语料库（AWS + 阿里云官方文档与产品页的全量抓取），因体量大而明确排除在知识库 Gi… `growing`

## 基础设施与网络(`infra`) · 2 篇

- [Windows 本机崩溃持续跟踪：NVIDIA 621.24 0x116 TDR 三次 → 12-19/12-20 累计 9 次无转储硬挂（Event 41 瞬时掉电判据 · 风扇狂转/无信号）](notes/infra/windows-tdr-bugcheck-0x116-20261124.md) — 一句话结论：11-24 的"无蓝屏自动重启"已定案为 NVIDIA 621.24 驱动 TDR 恢复失败触发 BugCheck 0x116（参数 3 = 0xC… `growing`
- [代理节点轮换技能（proxy-node-rotation）打包索引](notes/infra/proxy-node-rotation-bundle.md) — 一句话结论：这是一份可复用的 WorkBuddy 技能包——把「阿里云 ECS 上 v2rayN/xray 节点轮换」的整套流程（SKILL.md + 配置样例… `growing`

## 工具链与自动化(`tooling`) · 12 篇

- [AWS CLI root 长期登录态保活方案（2026-10-11 实测定案）](notes/tooling/aws-cli-root-session-keepalive.md) — 一句话结论：aws login 拿到的 root 登录态不需要任何"保活进程"——它的 accessToken 15 分钟过期是 STS 设计，CLI 会用长效… `growing`
- [DeepSeek Harness Desktop 安装记录 · v0.1.7-rc.2](notes/tooling/deepseek-harness-desktop-install.md) — 一句话结论：装成功了，但整个过程最值得记住的不是产品本身，而是那个反直觉的坑 —— 在 Git Bash 里给 NSIS 安装器传 /D= 会被 MSYS 篡改… `growing`
- [GitHub 初始化知识库的方案对比](notes/tooling/github-knowledge-base-options.md) — 最值得抄的不是某个笔记软件，而是 TIL（Today I Learned）范式——直接把 GitHub 仓库当知识库，因为 GitHub 已免费提供文件系统、M… `growing`
- [REA（Reverse Engineer Anything）技能调研与安全审计（2026-10-13）](notes/tooling/reverse-engineer-anything-skill-audit.md) — 一句话结论：morluto/rea（npm rea-agents 6.4.0，MIT）技术侧是真货、热度侧是造假 ⇒ 评级 CAUTION 而非 DANGER；… `growing`
- [Raven（Windows 原生）安装与卸载记录 · v0.2.3](notes/tooling/raven-install-windows-native.md) — 一句话结论：Raven v0.2.3 在 Windows 上用 uv tool install 装成功、四个内置插件全部 activated；真正的坑不在 Ra… `growing`
- [Windows 断链快捷方式与「应用栏鬼影」清理指南](notes/tooling/windows-shortcut-ghost-cleanup.md) — 一句话结论：点图标没反应 / 报"找不到文件"、以及"设置→应用里卸不掉"，根因都不是"隐藏属性"，而是两类残留——快捷方式指着已不存在的路径、卸载器删了文件却… `growing`
- [dsh 插件体系 · 版本兼容闸门与可安装清单](notes/tooling/dsh-plugin-ecosystem.md) — 一句话结论：桌面版 dsh（0.2.0-rc.2）装插件只能走「设置 → 插件」（Electron 进程级独占 profile，CLI 会被回滚）；插件锚定的是… `growing`
- [剪映路线（当前态 v2）—— 解除版本锁，只剩「导出」这一步必须人工](notes/tooling/jianying-draft-automation-route.md) — 一句话结论：原方案「必须把剪映锁在 6.8」的前提已经不成立——社区自维护分支 aoguai/pyJianYingDraft 已实现高版本草稿可逆读写（READ… `growing`
- [大疆 Osmo Action 5 Pro 徒步素材 · 自动化剪辑与发布方案](notes/tooling/video-pipeline-action5pro-douyin-automation.md) — 一句话结论：整条链路拆四段，① 素材导入 / ② 自动粗剪 / ③ 配乐旁白前三段可全自动无人值守；第四段「发布抖音」对个人号做不到全自动——抖音官方视频发布能… `growing`
- [开工前素材盘点（preaudit）· 口径与四次实跑数据](notes/tooling/vp-preaudit-material-inventory.md) — 一句话结论：vp/preaudit.py 能在约 2 分钟内把一批原片压成「可测事实表 + 人眼待确认清单」，但统计量只能决定"能不能剪"，决定不了"凭什么好看… `growing`
- [技能一致性体检 · 把技能里的「实测」断言逐条真跑（2026-09-27）](notes/tooling/skill-env-consistency-audit-20260927.md) — 一句话结论：体检方法是「把 SKILL.md 里每一条『实测』断言拆出来、逐条对本机真跑一次」；结果是自建的 multi-agent-cli-orchestra… `growing`
- [达芬奇 Resolve 免费版 · 脚本自动化能力边界（P0/P1/P2 实测）](notes/tooling/davinci-resolve-free-edition-automation.md) — 一句话结论：达芬奇免费版的外部脚本接口（scriptapp）封死，但「工作区 → 脚本」内部脚本可用，能全自动渲染出片；代价是码率不可控、调色 API 不可用，… `growing`

## 视频创作方法(`video`) · 48 篇

- [案例拆解 · 10 分钟 Serpent Trail 走路 vlog（150–180 段素材 → 初剪 15 min → 终版 10 min + 每 10 分钟约 50 处音频缝合）](notes/video/case-serpent-trail-walkvlog-10min-20261114.md) — 一句话结论：这条 10 分钟走路 vlog 真正值得抄的不是节奏，是「工序」——素材 150–180 段先花一整天看完，剪到 15 分钟，再砍到 10 分钟；而… `growing`
- [案例拆解 · 14 分 20 秒土耳其黑海徒步片（9 版迭代 / 373 个画面片段 / 音乐覆盖率从 1/5 升到 4/5 后刀数 +76%）](notes/video/case-turkiye-blacksea-14min-20261117.md) — 一句话结论：同一批素材、同一位作者，只把音乐覆盖率从「1/5」提到「4/5」，画面片段就从 247 个涨到 373 个、片长反而从 16:40 缩到 14:20… `growing`
- [案例拆解 · 17 秒 / 7 镜「砼核巨构」抖音短片（全片等长 2.2–2.7 s + 切点跟声音起音）](notes/video/case-giant-machine-7shots-17s-20261110.md) — 一句话结论：这条 16.7 秒的抖音片用 7 个镜头、6 次硬切、每镜 2.2–2.7 秒（极差仅 0.5 秒），全片没有一处"明显更长"的对比镜，也没有变速和… `growing`
- [案例拆解 · 19:57《Dawn till Dusk》苏格兰国家步道 864 km / 13 天 19 小时 35 分单人自补给 FKT 纪录短片（Matt Girvan 自拍自剪 / 8 h 素材 → 19:57 / 单机 DJI Osmo Action / 22:9 超宽 / 10 首曲目 / 公益筹款 £5,250）](notes/video/case-dawntilldusk-scottish-national-trail-20min-20270102.md) — 一句话结论：一位全职机械工程师用两周年假把 864 km 苏格兰国家步道走成 13 天 19 小时 35 分的自补给 FKT，全程一台 DJI Osmo Act… `growing`
- [案例拆解 · 22 分钟雨崩徒步跟拍（卡运动顶点切 + 主体自遮挡 + 音效补缝）](notes/video/case-yubeng-followcam-22min-20261111.md) — 一句话结论：一条 4 小时素材压到 22 分钟的徒步跟拍片，剪法不是"剪得顺"，而是把每一刀锚在「抬脚落脚的瞬间」——运动顶点/停止点，不是运动半程；景别可以中… `growing`
- [案例拆解 · 226 秒 / 93 镜「OPC 能不能做」视频号访谈片（剪气口节奏 + 28% 举证画面）](notes/video/case-opc-93-shots-226s-20261109.md) — 一句话结论：这条 226 秒的访谈型片子用 93 个镜头（平均 2.43 s/刀）证明——口播/访谈型内容的节奏不靠 BGM 卡点，靠「剪气口」：33% 的切点… `growing`
- [案例拆解 · 333 秒阿帕拉契亚小径徒步片（曲式先行脚本 + 86.5:1 压缩 + 被判"平淡"）](notes/video/case-at-thruhike-333s-20261112.md) — 一句话结论：一条把 8 小时徒步素材压到 5 分 33 秒的长线穿越片，方法是"先定一首歌 → 按曲式写卡到每秒的脚本 → 再按 5 类固定母题去拍"。它同时证… `growing`
- [案例拆解 · 4 分半《金針花海》金針山一日微旅篇（約 1 小時檔案 → 4.5 min / 下載+剪輯+配樂+旁白+特效共 3.5 h / 原聲忘了關）](notes/video/case-jinzhenshan-4min-20261227.md) — 一句话结论：一位自称「新手上路」的山友，把一日行程拍下的「約1小時的檔案」用 3.5 小时跑完「檔案下載 → 剪輯 → 下音樂 → 旁白 → 特效」五道工序，剪… `growing`
- [案例拆解 · 40 分钟 PCT 穿越纪录片《Only The Essential》（40 小时素材 → 40 分钟，压缩比 60:1，5 个月跨度）](notes/video/case-pct-thruhike-40min-20261115.md) — 一句话结论：这条片子把「压缩比」这条规则从单变量改成了双变量——同样是"先全录、后拣选"的模式，单次行程是 11–13:1，而这条 5 个月、40 小时素材压成… `growing`
- [案例拆解 · 5 分 41 秒大屯山日出登山片（71 分钟素材剪四版 + 量测驱动 review + 淡入淡出反例）](notes/video/case-datunshan-4versions-20261113.md) — 一句话结论：一条 71 分钟的登山素材剪到 5 分 41 秒，真正的杠杆不是"第一版剪得多好"，而是"改一版有多便宜"——四版里三个关键改动全部不是艺术判断，而… `growing`
- [案例拆解 · 58 秒"一个人上山"竖屏徒步 vlog（纯字幕驱动 / 2 秒切点）](notes/video/case-solo-hike-vlog-58s.md) — 一句话结论：这条片子把「钩子」从地理换成了情绪（6:00 天天失眠 → 与其内耗不如出发），用 27 个镜头 / 平均 2.1 秒的碎切维持信息密度，全程零口播… `growing`
- [案例拆解 · 88 分钟珠峰登山纪录电影《喜马拉雅天梯》（700 小时素材 → 88 分钟，压缩比 ≈477:1，4 年跨度）](notes/video/case-himalaya-ladder-88min-20261116.md) — 一句话结论：这条片子把「压缩比」从两档扩成三档，并给出一个可统一核算的算式——压缩比 ≈ 日均素材量 × 拍摄天数 ÷ 成片时长；它同时暴露了此前八个样本全都没… `growing`
- [案例拆解 · HAYDUKE 四集徒步纪录片（20TB / 4 机位 / 首剪长片后把时长翻倍 / 生死段 60 秒不切）](notes/video/case-hayduke-thruhike-4part-20261118.md) — 一句话结论：在「观众等结果」的段落里，最长的一刀可以到 60 秒、且不加音乐——密度是开场段与信息段的工具，不是全片的工具；片长也不是目标，而是结构定完之后的余… `growing`
- [案例拆解 · Tyler Fox《The Pacific Crest Trail in Three Minutes》（142 天 / 每天 1 秒 / 3 分钟）](notes/video/case-pct-onesec-3min-20261123.md) — 一句话结论：这条片把「密度」和「切点数」拆成了两个可以分开拧的旋钮——两版成片切点总数一模一样（≈142 刀，一天一刀），片长从 7:06 砍到 3:00，密度… `growing`
- [案例拆解 · 《1小时体验336小时的新疆之旅》（新疆旅行 Vlog ≥1:16:45 / 400+ GB 视频+照片 / 多剪辑者 / 一站一歌 / 推近转场）](notes/video/case-shenzhuy-xinjiang-1h17-20261222.md) — 一句话结论：一条约 77 分钟（≥1:16:45）的新疆团体旅行 Vlog，把「一站一歌」当成剪辑骨架（全片至少 5 首配乐按站点切换），片头 31 s 单列一… `growing`
- [案例拆解 · 《2600 Miles in 4 Minutes》PCT 每英里一张自拍（4 分钟 / 2,660 帧 / 5 个月 / 采样锚＝里程标）](notes/video/case-pct-selfie-mile-4min-20261210.md) — 一句话结论：本库第二个「逐格 / 等间隔采样」样本，但采样锚从"时间"换成了"物证"——每走完一整个英里就在步道上拍一张自拍，2,660 英里 = 2,660 … `growing`
- [案例拆解 · 《500 Days in the Wild》加拿大 Trans Canada Trail 24,000 km / 2,223 天单人自拍纪录长片（124 min / 800 h 素材 / 5 位剪辑 / 剪辑室 1 年 × 12 h/天）](notes/video/case-500daysinthewild-124min-20261230.md) — 一句话结论：Dianne Whelan 用一台相机自拍 2,223 天、把 24,000 km 的加拿大横贯步道（徒步／骑行／独木舟／雪鞋／越野滑雪五种走法）压… `growing`
- [案例拆解 · 《Ghosts of Superior: Ep1》Lake Superior 三日徒步拆四集（31 分 14 秒 / 4–12 小时素材 / 12–30 小时剪辑）](notes/video/case-bushtreck-historyhike-31min-20261128.md) — 一句话结论：这条片子给的不是节奏参数，而是三件"口径"上的事——① 日落／营地用多机位定点延时补段落，延时是机内压缩，它让压缩比的分子（素材秒数）失去可比性，报… `growing`
- [案例拆解 · 《Highline》犹他 Uinta Highline Trail 104 mi / 10 天 / 5 人纪录长片（117 min / 2 机 11 镜 75 电池 / 15 个月剪辑 / ≈200 条 2.5D 视差旧照动画）](notes/video/case-highline-uinta-117min-20270101.md) — 一句话结论：Chris Smead（Outmersive Films）与联合导演／摄影 Gordon Gurley 跟着 5 位长线老手，2018 年 7 月用… `growing`
- [案例拆解 · 《Iluminado》El Camino de Santiago 四部曲（45:52 / >15 h 素材全序铺线 / 15 min 单片目标被改判成 4 部 / 原创配乐）](notes/video/case-iluminado-camino-4part-20261221.md) — 一句话结论：一条素材只有「>15 小时」的 Camino 徒步纪录片，作者仍然先做全序铺线（b-roll 与访谈全部按时间顺序排成 2.5 h 长版）、再靠地上… `growing`
- [案例拆解 · 《Into Wild Ecuador》厄瓜多尔四座火山 46 分 41 秒（12 h 素材 / 无旁白 / 多目的地单片）](notes/video/case-ecuador-wild-hoek-46min-20261205.md) — 一句话结论：这是本库第一个「多目的地单片」样本——四段（1 座独攀 + 3 座跟团）各自有独立终点，段长却被压成几乎等长（9:26 / 11:12 / 12:1… `growing`
- [案例拆解 · 《Losing Light》Long Trail FKT 徒步纪录片（13 分 39 秒 / 5 天自拍 / 360 全景一条出多镜）](notes/video/case-losinglight-longtrail-13min-20261201.md) — 一句话结论：这是本库第一条「素材余量不在时间维、而在取景维」的样本——同一段 360 全景素材，剪辑端可以取"正脸 / 正前方所见 / 脚下"三个景别，剪辑师的… `growing`
- [案例拆解 · 《Mile… Mile & a Half》JMT 徒步长片（87 分钟 / 25 天 / ≈30–32 h 素材 / 压缩比 21–22:1）](notes/video/case-mile-mile-half-87min-20261202.md) — 一句话结论：这是本库第一个「日均素材量几乎相同、压缩比却差 15 倍」的对照样本——本案 72–77 min/天 的日均素材只产出 20.7–22.1:1，而总… `growing`
- [案例拆解 · 《One Foot in Front of the Other》新西兰 Te Araroa 3,000 km 单人徒步短片（23:57 / 8 h 素材 / 其中 ≈3 h 是走回去取相机 / 出发前 1 小时电话两条采集纪律）](notes/video/case-onefoot-teararoa-24min-20261226.md) — 一句话结论：一个此前从未拍过片的人，出发前一天才被朋友用一小时电话「劝拍」，只带走两条采集纪律（不停换视角、每天对镜头说话哪怕很短），用一台出发当天在机场买的 … `growing`
- [案例拆解 · 《PACK & SOUL》阿帕拉契亚小径 7 集纪录片（原定 90 分钟单片 → 被路线断点改判为 7×30 min，总长 ×2.33，剪辑一年）](notes/video/case-pack-and-soul-7ep-20261219.md) — 一句话结论：一条原打算剪成 90 分钟单片的长线片，剪到一半被"素材自带的路线断点"改判成 7 集 × 30 分钟（总长 210 分钟，×2.33）——集边界不… `growing`
- [案例拆解 · 《SILENCE》瑞士阿尔卑斯 2 周独行穿越（8 分 56 秒 / 7 小时素材 / 压缩比 47:1）](notes/video/case-dreamduo-silence-9min-20261126.md) — 一句话结论：这条片子给的不是节奏参数，而是"首镜到底有多贵"和"压缩比到底由谁决定"——2 周 100 英里的素材（7 小时）剪成 8 分 56 秒（47:1）… `growing`
- [案例拆解 · 《Solace》(On | Solace – Running the Alps in 30 days) 阿尔卑斯 Via Alpina 2,650 km / 30 天 FKT 纪录片（45 min / 100+ h 素材 / 2 人 crew 跟拍 5 周 / 8 周硬截止 / 原定 20 min）](notes/video/case-solace-viaalpina-45min-20261228.md) — 一句话结论：On Running 出资、HillTON 制作的 45 分钟 FKT 纪录片，2 人 crew（导演兼摄影 + 摄影助理）住面包车跟拍 5 周，带… `growing`
- [案例拆解 · 《The Climb to Katahdin》阿帕拉契亚小径 2,100 mi / 6.5 个月纪录长片（98 min / 100+ h 素材＝80 h 手持＋20 h 狗背机 / 8 个月剪辑 / 一池三交付）](notes/video/case-climb-to-katahdin-98min-20261231.md) — 一句话结论：Coltin Calloway 2012-04-01 从 Springer Mountain 北向出发，用「胸带手持＋狗背 action cam」两… `growing`
- [案例拆解 · 《The Green Tunnel》阿帕拉契亚小径 4–5 分钟逐格片（每天 24 张 / 4,000+ 张 / 6 个月）](notes/video/case-green-tunnel-stopmotion-5min-20261208.md) — 一句话结论：这是本库第一个「逐格 / 等间隔采样」样本——6 个月每天固定拍 24 张（连续 24 步），攒下 4,000+ 张反转片，按约 13–17 fps… `growing`
- [案例拆解 · 《Walk Pro》云南 1800 km 旅行短片（80 镜 / 每镜 4 拍 / 切点全落在运动模糊处）](notes/video/case-yunnan-walkpro-1800km-20261121.md) — 一句话结论：这条片子把「节奏」整个前移到了拍摄端——不是先拍再按音乐切，而是开机前就定好"每镜 4 拍、按左旋/左甩/右甩/上甩/下甩依次运动"，80 个镜头的… `growing`
- [案例拆解 · 《出塞·徒步黔西》45 分 38 秒（300 分钟素材 / 40 余小时剪辑 / 8 天全周期 / 系列片长模板）](notes/video/case-chusai-qianxi-45min-20261207.md) — 一句话结论：这是本库第一条「系列化产出」样本——它的片长不是素材剪完剩下的余量，而是同系列前几集已经跑通的「槽位」（6 集里 5 集落在 41–53 分钟，带宽… `growing`
- [案例拆解 · 《前进，珠穆朗玛》珠峰北坡一镜到底航拍（4 分 31 秒 / 0 切点 / 单镜 271 秒）](notes/video/case-everest-onetake-271s-20261203.md) — 一句话结论：本库第一个「0 切点」样本——它证明剪辑手法可以一条刀都没有，但代价是把全部剪辑决策换成拍摄端的三个数字（起飞时刻、飞行路径、每块电池的任务）。由此… `growing`
- [案例拆解 · 《奔跑吧大叔》新疆旅行记录（12 集 × 5–6 分钟 / 单集 8 小时素材 / 四级压缩）](notes/video/case-paodabashu-xinjiang-6min-20261124.md) — 一句话结论：这是一条「成片被平台锁死、素材按天累积」的样本——单集 8 小时素材压成 5–6 分钟，压缩比 67–96:1，和 11-12 那条徒步集锦的 86… `growing`
- [案例拆解 · 《屠步環島中 #1》台湾徒步环岛 Day 1（16:11 / 10 个章节 / 段级结构反解）](notes/video/case-tujie-huanisland-16min-20261209.md) — 一句话结论：这是本库第一条「段级结构可被免费、秒级、精确测量」的样本——用平台章节时间戳反解出 16:11 一集被切成 10 段、段长 41–235 s（极差 … `growing`
- [案例拆解 · 《徒步K2BC》巴基斯坦 K2 大本营徒步纪录片（下集 37 min / 两天剪完 / 主角第 3 天退出 / 磁盘不够拆上下集）](notes/video/case-k2bc-2part-37min-20261225.md) — 一句话结论：一条 37 分钟（仅下集）的 K2 大本营徒步纪录片，把「结构」这件事的三种常规剧本全走了一遍——开拍时「完全没有任何构思，只打算记录一下沿途风光」… `growing`
- [案例拆解 · 《烟火归心》南疆单人旅行记录（142 秒 / 116 镜 / 49 刀每分 / 全现场原声）](notes/video/case-nanjiang-yanhuo-142s-20261130.md) — 一句话结论：这是本库第一个「片长与自家 150–180 s 几乎重合、且带着完整逐镜数据」的叙事型旅行记录样本——142 秒塞了 116 个镜头（49.0 刀/… `growing`
- [案例拆解 · 《百日大横断》横断山脉 128 天千公里徒步 12 集（单人拍摄+剪辑 / 片长 16:45→69:24 上行 4.14× / 边走边剪边播）](notes/video/case-bairi-hengduan-12ep-20261211.md) — 一句话结论：这是本库第一条「片长随集数单调上行」的系列样本——12 集不是等长槽位，而是 16:45 → 69:24（4.14×）的成长型片长序列，且与作者自述… `growing`
- [案例拆解 · 《看不见的顶峰》珠峰盲人登顶纪录电影（89 分钟 / 360+ 小时素材 / 登顶段零素材 → 48 秒黑场）](notes/video/case-invisible-summit-89min-20261129.md) — 一句话结论：这条片子补上的是本库一直缺的一块——"该拍的没拍到"怎么办。登顶过程一帧素材都没有（摄影师为让氧气下撤了，只剩夏尔巴手机拍的 10 秒），导演没有用… `growing`
- [案例拆解 · 《穿越贝加尔湖》贝加尔湖冰面 23 天 700 km 徒步（32 min / 单卡 64 G 把日均素材锁在 ≈6 min / 压缩比区间 4.3–18.75:1 / 补拍只补结尾）](notes/video/case-baikal-ice-32min-20261220.md) — 一句话结论：一条 23 天 700 km 的冰面独行片，成片 32 min 能剪成什么样，开拍前就被一张 64 G 卡和 10 块 GoPro 电池锁死——每天… `growing`
- [案例拆解 · 《赤心巔峰》中央山脈大縱走 8 天 16 小時越野紀錄（108 min / 3 年籌備 / 麻花捲雙時間軸 / 單束旁白 + 手術框架 / 缺素材以意象鏡頭 + 動畫補位）](notes/video/case-chixindianfeng-108min-20261229.md) — 一句話結論：導演楊守義用「麻花捲」把兩條時間尺度編成一部 108 分鐘紀錄長片——縱軸是 8 天 16 小時 54 分的中央山脈大縱走，橫軸是 3 年籌備訓練的… `growing`
- [案例拆解 · 《香港四徑大步走》户外步道赛事纪录（101 分钟 / 200 小时素材 / 全序 assembly 24 小时）](notes/video/case-hk-fourtrails-101min-20261125.md) — 一句话结论：这条样本给的不是节奏参数，而是"筛选发生在哪一步"——导演先把 200 小时素材按事件先后铺成一条 24 小时的全序时间线（占素材 12%），再从这… `growing`
- [案例拆解 · 两步路「留白~」雪山嶂徒步 Vlog（4–5 min / 配音话痨 / 十几小时剪辑 / 同场景多角度重拍）](notes/video/case-xueshanzhang-5min-20261224.md) — 一句话结论：一条 4–5 分钟的登山「话痨」配音 Vlog，作者自述「拍 n 多素材，对同一个场景拍用不同角度拍个几遍，再花个十几小时去剪辑」——它给本库补三条… `growing`
- [案例拆解 · 山人物近（香港行山频道）37 分 40 秒嘉明湖片：行山 7 小时 → 剪片 70–100 小时](notes/video/case-shanren-tommi-37min-20261206.md) — 一句话结论：这是一条只有「工时」和「覆盖」两层能拿的样本——作者自报「行山 7 小时、剪片 70–100 小时」，折成 10–14 倍的「剪辑工时 ÷ 拍摄时长… `growing`
- [案例拆解 · 微信视频号「憨熊」香山/植物园徒步路线片（4 h 素材→12 min / 剪映仅 5% 功能 / 挂脖全程滚录）](notes/video/case-hanxiong-xiangshan-4h-12min-20261223.md) — 一句话结论：一条 12 分钟的香山—植物园徒步路线片，用「挂脖自动拍、全程不关机」把 4 小时（240 分钟）登山素材整池滚录下来，再用剪映仅 5% 的功能（文… `growing`
- [案例拆解 · 沙坡头沙漠旅拍 3 分钟成片（3 min / 100 镜 / 500+ 段素材 / 前 10 秒黄金窗口）](notes/video/case-ningxia-desert-travelfilm-3min-20261120.md) — 一句话结论：一条 3 分钟的旅拍成片，职业旅拍师给的是「100 个镜头 + 500 多段素材」——也就是 1.8 秒/镜、33 刀/分、5 条素材出 1 镜；这… `growing`
- [案例拆解 · 阿鼻貓ABCat《山系玩樂誌》20 分钟行山综艺片（4–6 h 素材 / 数十个分镜 / 2 天一条）](notes/video/case-abcat-hiking-20min-20261122.md) — 一句话结论：这条 20 分钟的行山片，4–6 小时素材压到 20 分钟（9–18:1，落在拣选型中位），却只花 2 天剪完——比同为 10 分钟量级的 case… `growing`
- [案例拆解 · 香港行山频道 Joyee Walker（3–5 分钟路线片 / 4 小时全程单镜被判「不可剪」/ 开机点即切点）](notes/video/case-joyee-hk-hiking-3to5min-20261119.md) — 一句话结论：素材能不能剪，不取决于拍了多少，取决于每段素材内部有没有「事件边界」——同一个人、同一座山，全程开着 GoPro 录满 4 小时，被作者自己判定「压… `growing`
- [短视频爆款套路 · 徒步户外类（选题/结构/节奏/声音/标题）](notes/video/short-video-viral-patterns.md) — 一句话结论：决定播放量的不是画质而是「选题有没有冲突」——流量只认三类选题（冲突 / 反差 / 实用价值），"我的一天"式流水记录在拆解口径里是最弱一类；技术上… `growing`

## 阅读摘录(`reading`) · 3 篇

- [《高性价比人生指南》· 精华结论（HowToLiveBetter 结构化整理）](notes/reading/howtolivebetter-high-value-life-guide.md) — 一句话结论：一本把人生拆成「成本 — 收益 — 证据等级」的循证决策手册 —— 34 章 654 条按性价比（不花钱 × 不花时间 × 不需毅力 × 收益落在自… `growing`
- [《高性价比人生指南》交付包索引（合订本 / 精华版 / 速查表 / HTML）](notes/reading/howtolivebetter-kit-index.md) — 一句话结论：这是一套从开源书 eternity4719/HowToLiveBetter 结构化整理出来的「三件套 + 网页版」，共 4 个文件约 2.52 Mi… `growing`
- [解决方案架构师修炼之道（原书第2版）· 书目卡](notes/reading/solutions-architects-handbook-2e.md) — 一句话结论：Packt《Solutions Architect's Handbook》第 2 版中译（机工社 2025-03，ISBN 978-7-111-76… `seedling`

## 生活与资料(`life`) · 9 篇

- [A 股日频多因子回测 · 实测结论（亏损主因是换手成本，不是因子无效）](notes/life/ashare-quant-backtest-findings.md) — 一句话结论：这套纯量价多因子在 12 只蓝筹上没有预测力（ICIR 仅 0.036，远低于 0.3 可用阈值）——但真正的杀手不是因子弱，而是换手成本：同样因子… `growing`
- [A 股量化回测框架 · 交付包与产物索引](notes/life/ashare-quant-backtest-kit-index.md) — 一句话结论：这是一套约 700 行、不依赖重量级框架的 A 股日频多因子回测系统（4 个源码模块 + 自检探针 + 4 张图 + HTML 报告）；结论见 as… `growing`
- [CS2 蝴蝶刀价格走势（2026-10-14）：7 月起持续回落，近 7 天全线下跌](notes/life/cs2-butterfly-knife-price-trend-2026-10-14.md) — 本页为公开行情整理，不构成投资建议；饰品价格受 Valve 政策变动影响极大，可能单日剧烈波动。 `growing`
- [《徒步中国》50 条路线 · 公开轨迹包（结论篇）](notes/life/hiking-china-50-routes-gpx-pack.md) — 一句话结论：拿一本徒步书（《徒步中国》西苑出版社 2026-01，ISBN 9787515110578）的 50 条公开路线名，去匹配公开开源轨迹，最终 20 … `growing`
- [《徒步中国》50 条路线轨迹包 · 交付包与产物索引](notes/life/hiking-china-50-routes-kit-index.md) — 一句话结论：这是一个「路线索引页 + 轨迹文件 + 打包 zip」三件式交付包（合计约 7.7 MB，zip 1.0 MB / 52 条目）；结论见 hikin… `growing`
- [从化桂峰山 11-01 成片：28 段分镜与发布文案（含「无柿子镜头」交付口径）](notes/life/guifengshan-hike-1101-video-copy.md) — 一句话结论：11-01 桂峰山素材已切出 28 段可用分镜、文案已定稿，但整批原片里没有任何柿子镜头——标题主打「爬完下山吃柿子」写的是行程事实（老板口述）而非… `seedling`
- [惠州罗四线（罗浮山—四方山）12-06 成片修订版：39 镜 / 182.8 s 与发布文案（爬升三口径、标牌刻度、文案不能凭缩略图猜）](notes/life/luofushan-hike-1206-video-copy.md) — 一句话结论：12-06 罗四线（17.20 km / 累计爬升 1627 m 设备读数 / 8h22m，全程大雾）成片于 12-19 修订为 39 镜 / 18… `seedling`
- [深圳大鹏排牙山 11-15 成片：29 段分镜（v3）与发布文案（含爬升双口径未闭合项）](notes/life/paiyashan-hike-1115-video-copy.md) — 一句话结论：11-15 排牙山成片已迭代到第 3 版——29 镜 / 157.58 s / 4K60 81 Mbps（1526 MB），比上一版 27 镜多切 … `seedling`
- [贵州茅台 600519 · 基本面与估值单维度分析（2026-09-30）](notes/life/sh600519-fundamentals-2026-09-30.md) — 一句话结论：质地优质 · 估值低估 —— 属"高质量、低增长型的类债券资产"，但低估是对成长性转负的合理定价，修复需基本面企稳确认；成长性是唯一显著短板（五维评… `seedling`

> 空领域(待填充):`ai`
