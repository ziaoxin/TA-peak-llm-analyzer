# 威胁狩猎来源与 Dashboard 优化 · 需求清单

- 仓库：TA-peak-llm-analyzer（当前工作区）
- 依据：`bin/input_module_peak_hunter_task.py`、`bin/peak_hunter_task.py`、`default/data/ui/views/peak_executive_dashboard.xml`、`default/ta_peak_llm_analyzer_settings.conf`、`README/inputs.conf.spec`
- 用途：作为交给开发评估的输入，不作为实现方案

---

## 一、战报字段与狩猎来源

### 1.1 产出结构：三阶段事件，全部写索引，无本地落盘

模块化输入每轮生成一个 `session_id`（L162），PEAK 三步各写一条事件，落点统一为 `target_index`（默认 `peaklog`，L182），`sourcetype="_json"`，`source=input_type`。没有 checkpoint、没有本地文件；战报的唯一落盘位置就是 Splunk 索引。

| event_type | 产生阶段 | 代码位置 | 落点 | 粒度 |
|---|---|---|---|---|
| `PEAK_Plan` | Prepare | L206-L210 | `target_index` | 1 条/轮，含 2 条假设 |
| `PEAK_Evidence` | Execute | L242-L246 | `target_index` | 1 条/轮，`content` 为数组，含 N 条假设命中 |
| `PEAK_Final_Report` | Act | L265-L269 | `target_index` | 1 条/轮 |
| `PEAK_Error` | 异常兜底 | L282-L292 | `target_index`（未初始化时回落 `main`） | 1 条/异常 |

### 1.2 关键字段

| 字段 | 阶段 | 位置 | 含义 | Dashboard 是否使用 |
|---|---|---|---|---|
| `session_id` | Prepare 生成，贯穿三阶段 | L162 | 一轮狩猎的唯一标识，Dashboard 唯一的关联键 | 是（分组） |
| `timestamp` | 三阶段各自写入 | L209/L245/L268 | 事件内 epoch 秒（保留 3 位），表格 Duration 依赖它 | 是 |
| `event_type` | 三阶段 | 同上 | 阶段标识，Dashboard 过滤条件 | 是 |
| `content.analysis` | Prepare | L195-L202 | LLM 对源日志的总体分析 | 否 |
| `content.hypotheses{}.ABLE` | Prepare | L195 | ABLE 四要素（Actor/Behavior/Location/Evidence），`response_format=json_object` 由 LLM 生成 | 否 |
| `content.hypotheses{}.spl_round_1_validation` | Prepare | L195/L220 | 第一轮验证 SPL 文本 | 否（且未落 Evidence） |
| `content.hypotheses{}.spl_round_2_drilldown` | Prepare | L195/L221 | 第二轮下钻 SPL 文本 | 否（且未落 Evidence） |
| `content.hypotheses[].hypothesis_id` | Prepare | L234 | 假设编号，缺省回落循环序号 `i+1` | 否 |
| `content{}.threat_behavior` | Execute | L227-L239 | 仅从 `ABLE.Behavior` 提取，取不到记 `Unknown` | 否 |
| `content{}.round_1_hit_count` / `round_2_hit_count` | Execute | L223-L237 | 两轮 SPL 的命中条数 | 否 |
| `content{}.execution_duration_sec` | Execute | L238 | 单条假设的执行耗时 | 否 |
| `total_tokens_used` | Act | L268 | `prep_tokens + act_tokens`，两阶段合并后的总数 | 是（求和） |
| `content.executive_summary` | Act | L252-L256 | 执行摘要，提示词要求 30 词内 | 是 |
| `content.threat_qualification` | Act | L252 | 威胁定性结论 | 是 |
| `content.risk_score` | Act | L252 | 风险分；JSON 解析失败时写 `-1` 占位（L262） | 是 |
| `content.recommended_alert_spl` | Act | L252 | 建议落地的告警 SPL | 否（战报核心产物未展示） |
| `error_message` | Error | L289 | 异常原文，无阶段、无 HTTP 状态、无耗时 | 是 |
| `agent_status` | Error | L290 | 固定 `CRITICAL_FAILURE` | 否 |

> 补充：`content` 为数组的对象（Plan 的 `hypotheses`、Evidence 的命中列表）在 Splunk 中展开为 `content{}.xxx` 形态，当前 Dashboard 均未引用，属于"写了但没人看"的数据。

### 1.3 狩猎来源：当前链路与三个事实

```
inputs stanza(target_index)
  → source_index = get_output_index() or "main"          L180
  → search index=<source_index> | head 5 | table _raw    L46
  → 6000 字符截断（超出追加 TRUNCATED 标记）             L58-L61
  → 拼入 Prepare 提示词，要求 SPL 以 source 索引开头      L197
  → LLM 返回 SPL，{source_index} 变量做兜底替换          L220-L221
  → oneshot 执行，只取 len() 作为命中数                  L223-L224
  → 只把"行为+命中数+耗时"写入 Evidence                  L233-L239
```

由此得到三个必须在需求里解决的现状：

1. **来源"看起来能配，实际被忽略"。** `source_index` 取自 `get_output_index()`（`base_modinput.py` L441-L447，读的是 stanza 的 `index` 参数）。UI 上确实有 "Source Index" 字段并绑定 `index`（`globalConfig.json` L206-L215），REST 模型也持久化它（`TA_peak_llm_analyzer_rh_peak_hunter_task.py` L26-L35），但 `get_scheme` 只声明了 `name` 和 `target_index`（`bin/peak_hunter_task.py` L41-L56），未声明 `index`。splunkd 只把 scheme 声明的参数传给脚本，因此 `get_output_index()` 恒为空、静默回落 `main`——用户配了也不生效，且无任何提示。
2. **样本不是"稀有日志"。** 函数名叫 `fetch_rare_logs`，实际查询是不排序的 `head 5`，即最近 5 条原始日志，且无时间窗、无异常度筛选。
3. **来源信息不入战报。** `source_index`、抽样条数、是否截断、时间窗都只存在于运行时内存与日志里，没有任何一条战报事件记录它们。战报读出来无法回答"这份结论基于哪个索引、哪段时间、多少条样本"。

---

## 二、当前 Dashboard 的展示缺口

### 2.1 现有视图（`peak_executive_dashboard.xml`，共 6 个单值 + 1 张表）

| 面板 | 行号 | 取数逻辑 | 观察 |
|---|---|---|---|
| Latest Risk Score | L9 | `event_type="PEAK_Final_Report"` 取 `latest(content.risk_score)`，24h | 直接取最新，`-1` 降级值会原样显示为绿色区间 |
| Average Risk Score (Today) | L23 | `avg(content.risk_score)`，`earliest=@d` | `-1` 参与平均，均值失真 |
| Total Token Usage (Month) | L36 | `sum(total_tokens_used)`，`earliest=@mon` | 只有 token 数，无金额 |
| Token Usage (Today) | L48 | `sum(total_tokens_used)`，`earliest=@d` | 同上，且无分阶段/分模型 |
| Successful Hunts (Today) | L62 | 按 `session_id` 计数，`count=3` 判为闭环 | 重复/重试事件会打破 `=3` 假设 |
| Anomalous/Failed Hunts (Today) | L77 | `count<3` 或 `last_evt=PEAK_Error` | 与上一面板口径互补，但无法定位原因 |
| Recent AI Hunting Reports Summary | L95-L109 | 按 `session_id` 汇总时间、定性、分数、token、耗时、摘要、错误 | 表格字段是全 Dashboard 唯一接近"战报"的视图 |

全局特征：所有查询硬编码 `index=peaklog`（L9/L23/L36/L48/L62/L77/L95），表格 `drilldown` 被关闭（L114），刷新统一 2 分钟。

### 2.2 缺口

| 编号 | 缺口 | 影响 |
|---|---|---|
| G1 | 来源索引、样本量、时间窗、截断状态均不可见 | 无法判断结论的数据基础，审计与复盘不成立 |
| G2 | `index=peaklog` 硬编码，`target_index` 改了 Dashboard 即全空，且无空态提示 | 部署即失效，排障成本高 |
| G3 | ABLE 假设、两轮 SPL 原文、命中数、建议告警 SPL 全部未展示 | 战报只剩"分数 + 一句话"，LLM 结论不可复核 |
| G4 | Token 只有一个总数，无分阶段、无按模型、无单价 | FinOps 只能看量，不能看钱，也无法定位消耗异常 |
| G5 | 错误只有一个计数，无阶段、无原因明细；`risk_score=-1` 污染均值与最新值 | 失败无法归因，降级报告被当成真实低风险 |
| G6 | 缺 sourcetype/props 契约（`default/` 下无 `props.conf`），字段展开依赖系统内置 `_json` | 跨环境字段路径可能不一致，面板静默空值 |
| G7 | 无输入健康度：不显示最近一次成功狩猎时间、间隔、是否在跑；无源日志时静默 `return`（L191-L193）不写任何事件 | 输入挂掉无人感知 |
| G8 | 无时间趋势：全部是"最新/今日/本月"快照，没有按天的风险分数与命中数走势 | 看不到狩猎活动节奏与威胁演变 |
| G9 | `peaklog` 索引是否已创建、是否可写没有前置检查，写入失败会被 catch 成 `PEAK_Error` 或二次崩溃（L294-L295） | 首次安装大概率无声失败 |

---

## 三、优化需求清单（5 条，按优先级）

优先级口径：P0 = 战报数据可信与可部署；P1 = 战报可解释与成本可控；P2 = 运维可观测。

### R1【P0】狩猎来源可配置，并把来源信息写进战报

- **目标**：用户能在输入配置里指定狩猎来源索引；每条战报自带"数据来源"元数据，脱离代码即可回答"基于什么数据得出"。
- **实施口径（已定）**：复用现有 `index`（UI 标签 "Source Index"），不新增 `source_index` 参数，避免重编译前端；`get_scheme` 仅补声明。该文件为 AOB 生成产物，已批准手改并在 `default/addon_builder.conf` 记录 `builder_build = 1`。
- **涉及范围**：
  - `bin/peak_hunter_task.py` L53-L56：`get_scheme` 增加 `smi.Argument("index", title="Source Index", ...)`，`required_on_create=False`。
  - `bin/input_module_peak_hunter_task.py` L190-L195：来源解析改为"只取一次 getter + 区分 configured/default"，未配置时打 `WARNING`。
  - `bin/input_module_peak_hunter_task.py` L53-L70、L205-L218、L233/L269/L292、L313-L314：三阶段事件与错误事件统一补充 `source_index`、`source_origin`、`sample_log_count`、`sample_window`、`context_truncated`。
  - `README/inputs.conf.spec`、`default/addon_builder.conf` 同步说明与留痕。
- **验收标准**：
  1. 在输入页把 Source Index 设为 `aws_cloudtrail` 并保存后，同轮 `PEAK_Plan` 事件中 `source_index=aws_cloudtrail`、`source_origin=configured`。
  2. 生成的两轮 SPL 均以 `search index=aws_cloudtrail` 开头（可用 `PEAK_Evidence` 中记录的实际 SPL 验证，见 R3）。
  3. 不填该字段时回落 `main`，`source_origin=default`，且日志中有 WARNING 提示。
  4. 源日志超过 6000 字符被截断时，`context_truncated=true` 可被检索到；`sample_log_count` 为截断前命中条数。
- **已实现状态**：未实现。实施口径已锁定（复用 `index`、手改 `get_scheme`、`builder_build` 置 1 留痕），待排期开发；验收需真机 Splunk 覆盖正常+截断、回落默认、LLM 异常、无源日志四条路径。

### R2【P0】Dashboard 索引参数化与空态提示

- **目标**：`target_index` 一旦变更，Dashboard 只改一处即可全站生效；索引不存在时给出明确提示而不是空白/0。
- **涉及范围**：
  - 新增 `default/macros.conf`，定义 `peak_index` 宏，替换 XML 中 7 处硬编码 `index=peaklog`（L9/L23/L36/L48/L62/L77/L95）。
  - `peak_executive_dashboard.xml`：增加"顶级狩猎来源"面板（按 `source_index` 计会话数）；为各面板补 `<option name="nullValue">`/空态文案。
  - 新增 `default/props.conf`：显式声明 `_json` 的 `KV_MODE=json`（或明确采用 Splunk 内置定义），固定 `content.*`、`content{}.*` 字段路径契约。
  - `.bak` 文件保持不动，不纳入改动。
- **验收标准**：
  1. 仅修改 `macros.conf` 中 `peak_index` 一处，全部面板切到新索引后无残留 `peaklog`（`grep -r "index=peaklog" default/` 为空）。
  2. `target_index` 指向不存在的索引时，各面板显示"索引未创建/无数据"提示，且不显示误导性的 0 或绿色。
  3. 新面板能按 `source_index` 列出近 7 天会话数，未配置来源的历史事件归入 `main`。
  4. 事件按约定的 `sourcetype` 入库后，`content.risk_score` 等字段在字段选择器中可见。

### R3【P1】战报可解释性：ABLE 假设、生成 SPL、命中数上屏

- **目标**：把战报从"结论数字"补成"证据链"，支持人工复核、复盘与告警落地。
- **涉及范围**：
  - `bin/input_module_peak_hunter_task.py` L217-L246：`PEAK_Evidence` 每条记录补充 `able_actor`、`able_behavior`、`able_location`、`able_evidence`、`spl_round_1`、`spl_round_2`、`spl_executed_index`（即替换后的真实索引）；命中样本可选保留前 3 条 `_raw` 摘要（截断至固定长度）。
  - `peak_executive_dashboard.xml`：新增"假设明细"表（session → 假设 → ABLE → 两轮 SPL → 命中数 → 耗时），并打开主表 `drilldown`（L114）支持按 `session_id` 下钻；新增"建议告警 SPL"展示区（`content.recommended_alert_spl`）。
- **验收标准**：
  1. 给定任一 `session_id`，可在同一视图看到该轮 2 条假设的 ABLE 四要素、两轮 SPL 原文、各自命中数与耗时。
  2. `PEAK_Evidence` 中可检索到 `spl_round_1`、`spl_round_2`，且文本内的索引与 `source_index` 一致。
  3. 主表点击某行可下钻到该 `session_id` 的明细视图（不再 `drilldown=none`）。
  4. `content.recommended_alert_spl` 可被复制；空值时不报错。
- **说明**：本期只做"展示 + 可复制"，不自动创建 saved search / 告警动作。

### R4【P1】FinOps 成本口径与消耗趋势

- **目标**：token 可拆、可算钱、可看趋势，能定位异常消耗的会话。
- **涉及范围**：
  - `bin/input_module_peak_hunter_task.py` L71-L96、L133、L200、L256、L268：写入 `tokens_plan`、`tokens_act`、`prompt_tokens`、`completion_tokens`（可得则写）、`model_name`、`llm_endpoint_host`。
  - `bin/TA_peak_llm_analyzer_rh_settings.py` L28-L59、`bin/input_module_peak_hunter_task.py`：新增可选配置"每千 token 单价"（非加密），用于估算金额。
  - `peak_executive_dashboard.xml`：Token 面板改为按天堆叠柱状图（plan/act 两段）+ 单次平均 token 单值 + 支持按 `model_name` 分组。
- **验收标准**：
  1. 任一 `session_id` 的 token 可按 Prepare/Act 拆分，且两段之和等于 `total_tokens_used`。
  2. 配置单价后 Dashboard 显示估算金额；未配置时显示"未配置单价"而非 0。
  3. 近 7 天 token 有按天的堆叠趋势图，可切换按 `model_name` 分组。
  4. 单次会话 token 超过预设阈值时可被筛出（阈值可配或有默认值）。
- **外部依赖**：单价口径与币种需业务确认；部分网关不返回 usage（代码已回落为 0，L96），需在验收中接受"0 = 未采集"。

### R5【P2】错误归因、降级识别与输入健康度

- **目标**：让"狩猎是否还在跑、为什么失败、哪些结论是降级的"在 Dashboard 上一眼可见。
- **涉及范围**：
  - `bin/input_module_peak_hunter_task.py` L191-L193：无源日志时不再静默 `return`，写 `PEAK_Skip` 事件（含 `source_index`、原因）。
  - L258-L262、L274-L292：`PEAK_Error` 补充 `phase`（prepare/execute/act）、`error_type`、`http_status`（可得则写）、`elapsed_sec`；降级生成的报告标记 `degraded=true`。
  - `peak_executive_dashboard.xml`：新增错误明细表（时间/阶段/错误/session 链接）、"最近一次成功狩猎时间"单值、近 7 天成功率；风险分面板与均值过滤 `content.risk_score>=0`。
  - 成功/失败判定由 `count=3` 改为按 `distinct event_type` 计数（L62、L77）。
- **验收标准**：
  1. Dashboard 显示"最近成功狩猎时间"与距今天数，可据此判断输入是否存活。
  2. 人为制造 API 失败后，错误表能显示 `phase`、`error_type`、`http_status`（若网关返回）与耗时。
  3. `risk_score=-1` 的降级报告不再进入"最新风险分"与"今日均分"，并在表格中标记为"降级"。
  4. 源索引无数据时产生 `PEAK_Skip` 事件，且不再计入"异常/失败"统计。
  5. 同一会话出现重复事件（重试）时，成功判定仍正确。

---

## 四、外部依赖与待确认

| 事项 | 说明 |
|---|---|
| LLM 凭证与预算 | 各阶段 `max_tokens` 分别 1500 / 800（L200、L256），R4 的阈值与单价依赖业务给出预算口径 |
| 索引权限 | `target_index` 需可写且已创建；缺失时当前会落到 `PEAK_Error` 或二次失败（L294-L295），R2 需前置检查 |
| 字段契约 | `sourcetype="_json"` 依赖系统内置定义，R2 需明确是随包提供 `props.conf` 还是接受内置 |
| AOB 生成文件 | `peak_hunter_task.py` 标注"不得手改"；R1 已获准手改，`builder_build` 由 0 升为 1 并在 `default/addon_builder.conf` 留痕，AOB 重导出后需重新应用该补丁 |
| **Target Index 默认值不一致（R2 前置问题）** | UI 的 "Target Index" `defaultValue` 为 `main`（`globalConfig.json` L223-L226），REST 模型默认 `peaklog`，代码回落 `peaklog`，Dashboard 又硬编码 `index=peaklog`。用户按 UI 默认保存时战报会写进 `main`、Dashboard 全空。R2 需把三方默认值统一，否则"索引参数化"验收不成立 |

**Q1（已决）**：`bin/peak_hunter_task.py` 属 AOB 生成文件，团队已确认允许手改并记录 `builder_build`。实现上复用既有 `index` 参数（UI 标签 Source Index），不新增 `source_index`；`builder_build` 实施时由 0 置为 1 并附注释留痕。风险：用 Add-on Builder 重新构建回写时会覆盖该声明，需重新打补丁。
