# 「威胁狩猎来源 + Dashboard 优化」R1–R5 验证用例设计

> 被测对象：`TA-peak-llm-analyzer`（基线 commit `3cd2bd4`，app 版本 1.0.0）
> 输入依据：开发工程师「改动点评估」R1–R5（代码尚未合入，本文件仅为用例设计，**未执行**）
> 状态：设计稿 v1 / 待评审

---

## 0. 范围

| 维度 | 说明 |
|---|---|
| 纳入 | 事件契约 v2（4 类事件 + PEAK_Skip）、索引来源与校验、checkpoint 去重、Dashboard 索引参数化与判定逻辑、R3 明细/drilldown、R4 分阶段 token、R5 错误分级与健康度面板、打包与默认配置回归 |
| 不纳入 | Splunk 平台自身缺陷、LLM 模型回答质量（只验证解析/容错/降级）、AOB 生成文件（`bin/ta_peak_llm_analyzer/aob_py3/`、`bin/*_rh_*.py`、`bin/ta_peak_llm_analyzer_declare.py` 不允许手改，只做回归） |
| 交付形态 | 用例清单 + 需求追踪矩阵 + 执行顺序 + 环境标注 + 阻塞项（不含脚本、不含执行结果） |

---

## 1. 基线事实（用例断言的事实来源）

| 基线行为 | 位置 | 本次改动影响 |
|---|---|---|
| `validate_input()` 为 `pass`，任何保存都不校验 | [input_module_peak_hunter_task.py](file:///workspace/TA-peak-llm-analyzer-ya3hlinp/bin/input_module_peak_hunter_task.py#L144-L150) | R1 增加索引存在性校验，保存可被拦截 |
| 源索引取 `get_output_index() or "main"`，目标索引取 `get_arg("target_index") or "peaklog"` | [L180-L182](file:///workspace/TA-peak-llm-analyzer-ya3hlinp/bin/input_module_peak_hunter_task.py#L180-L182) | 源/目标索引要写入事件字段 `source_index` / `target_index` |
| 取日志 `search index=<src> \| head 5 \| table _raw`，6000 字符截断 | [L40-L66](file:///workspace/TA-peak-llm-analyzer-ya3hlinp/bin/input_module_peak_hunter_task.py#L40-L66) | R1 需要 `samples` / `payload_chars` / `truncated` / `time_window` |
| 无日志时直接 `return`，不落任何事件 | [L191-L193](file:///workspace/TA-peak-llm-analyzer-ya3hlinp/bin/input_module_peak_hunter_task.py#L191-L193) | R5 需写 `PEAK_Skip` |
| SPL 执行异常被吞掉返回 `[]` | [L32-L35](file:///workspace/TA-peak-llm-analyzer-ya3hlinp/bin/input_module_peak_hunter_task.py#L32-L35) | 与 R1「缺失显式报错/meta degraded」、R5「阶段错误归因」直接冲突，必测 |
| Plan/Evidence/Final/Error 事件字段仅 `session_id/event_type/timestamp/content`（Error 为 `error_message/agent_status`） | [L206-L210](file:///workspace/TA-peak-llm-analyzer-ya3hlinp/bin/input_module_peak_hunter_task.py#L206-L210)、[L242-L246](file:///workspace/TA-peak-llm-analyzer-ya3hlinp/bin/input_module_peak_hunter_task.py#L242-L246)、[L265-L269](file:///workspace/TA-peak-llm-analyzer-ya3hlinp/bin/input_module_peak_hunter_task.py#L265-L269)、[L282-L292](file:///workspace/TA-peak-llm-analyzer-ya3hlinp/bin/input_module_peak_hunter_task.py#L282-L292) | R1 统一 v2 契约，字段需 4 类事件齐全 |
| `total_tokens_used = prep_tokens + act_tokens` 写在 Final | [L268](file:///workspace/TA-peak-llm-analyzer-ya3hlinp/bin/input_module_peak_hunter_task.py#L268) | R4 拆阶段，`total` 只留 Final（防翻倍） |
| Act 阶段 JSON 失败回落 `risk_score: -1` | [L258-L262](file:///workspace/TA-peak-llm-analyzer-ya3hlinp/bin/input_module_peak_hunter_task.py#L258-L262) | R5 改为 `null` + `report_status=degraded` |
| `hypothesis_id` 取 `hyp.get("hypothesis_id", i+1)`，LLM 不返回时无稳定 ID | [L234](file:///workspace/TA-peak-llm-analyzer-ya3hlinp/bin/input_module_peak_hunter_task.py#L234) | R3 Plan 写入前回填 |
| Dashboard 7 处硬编码 `index=peaklog` | [peak_executive_dashboard.xml L9/23/36/48/62/77/95](file:///workspace/TA-peak-llm-analyzer-ya3hlinp/default/data/ui/views/peak_executive_dashboard.xml#L9-L95) | R2 改为可切换索引 token |
| 成败判定 `count=3` / `count<3 OR last_evt="PEAK_Error"` | [L62](file:///workspace/TA-peak-llm-analyzer-ya3hlinp/default/data/ui/views/peak_executive_dashboard.xml#L62-L62)、[L77](file:///workspace/TA-peak-llm-analyzer-ya3hlinp/default/data/ui/views/peak_executive_dashboard.xml#L77-L77) | R2 改按 `event_type` 序列判定 |
| 仓库残留：`nav/default.xml.bak`、`nav/default.xml.back`、`views/peak_executive_dashboard.xml.bak`、`appserver/static/js/build/globalConfig - Copy.json_Zone.Identifier` | 见 `git ls-files` | R2 要求删除，并且不得进 `.spl` |
| `README.md` 无字段契约表 | [README.md](file:///workspace/TA-peak-llm-analyzer-ya3hlinp/README.md) | R2 补契约表，需与代码逐字段比对 |
| `bin/` 下无任何单元测试/CI 配置 | `git ls-files` | 用例需新搭 pytest 脚手架（建议随批次 1 交付） |

---

## 2. 环境与标注

| 代号 | 环境 | 说明 |
|---|---|---|
| **M** | 离线 Mock | pytest + stub `helper` / `ew` / `splunklib.client.Service` / LLM HTTP，**不需要** Splunk 与 LLM |
| **S** | 真实 Splunk | Splunk Enterprise 9.x/10.x 开发 License，可建索引、可调 REST `/servicesNS/-/TA-peak-llm-analyzer/data/inputs/peak_hunter_task` |
| **L** | 真实 LLM | OpenAI 兼容端点 + 有效 Key（`base_url` / `model_name` / `api_key`） |
| **UI** | Dashboard 渲染 | Splunk Web + 浏览器（Simple XML 的 token 联动、空态、drilldown 只能在浏览器里确认） |
| **PKG** | 打包/合规 | `tar` 检查包内容 + `splunk-appinspect inspect --mode precert` |

**标注规则**：一条用例列多个代号表示需同时具备；`S+UI` 表示必须在真实 Splunk 的 Web 上验证。

---

## 3. 测试数据准备（TD）

| 编号 | 数据 | 用途 |
|---|---|---|
| TD-01 | 源索引 `lab_src`：5 条短事件（合计 ≈1200 字符） | 正常路径、`samples=5` |
| TD-02 | 源索引 `lab_src`：8000 字符超长事件 | 截断路径（`truncated=true`） |
| TD-03 | 源索引 `lab_src`：0 条（空索引） | `PEAK_Skip`、空态 |
| TD-04 | 目标索引 `peaklog` / `peaklog_alt` | 索引切换验证 |
| TD-05 | v1 旧数据：HEC 手工打点 3 会话 × 3 事件（无 `schema_version`，`risk_score` 含 `-1`） | 向下兼容 |
| TD-06 | Mock LLM 响应集：正常 JSON / 缺 `hypothesis_id` / `ABLE` 为字符串 / ```` ```json ```` 围栏包裹 / 残缺 JSON / `hypotheses: []` / 1 条与 3 条假设 / 500 / 读超时 | 契约与混沌 |
| TD-07 | 故障注入：`service.jobs.oneshot` 抛异常、`index` 不存在、`get_output_index()` 返回空 | 降级与校验 |
| TD-08 | checkpoint 操纵：删除 `.checkpoint` 文件、写入非法 JSON | 去重与容错 |

---

## 4. 契约待确认项（影响断言口径，需开发在批次 1 前书面确认）

| 编号 | 待确认点 | 本文件采用的临时假设 |
|---|---|---|
| D-01 | `payload_chars` 记录截断前还是截断后长度 | 记录**截断前原文长度**；截断后实际 payload = 6000 + 提示串 |
| D-02 | `samples` 是样本条数还是原文数组 | 条数（int）；若存原文，需满足 TC-G16 体积上限 |
| D-03 | `time_window` 结构 | `{earliest: epoch, latest: epoch}`，左闭右开 |
| D-04 | `PEAK_Evidence` 的 `hunt_phase` 取值 | `execute` |
| D-05 | 会话延迟字段名与单位 | 新增 `cycle_duration_ms`，用于 p95 |
| D-06 | `tokens_per_hit` 分母 | `round_1_hit_count + round_2_hit_count` 全会话合计 |
| D-07 | `schema_version` 字面量 | `"2"`（字符串），README 表格与代码一致 |
| D-08 | 源索引默认值 | `rh` 模型中 `index` 默认 `default`（[TA_peak_llm_analyzer_rh_peak_hunter_task.py L26-L35](file:///workspace/TA-peak-llm-analyzer-ya3hlinp/bin/TA_peak_llm_analyzer_rh_peak_hunter_task.py#L26-L35)），此时 `source_index` 不会是 `main`；需确认默认索引语义与报错文案 |
| D-09 | `report_status` 取值域 | `ok` / `degraded` |
| D-10 | 判定「成功」的定义 | 同一 `session_id` 同时出现 `PEAK_Plan`、`PEAK_Evidence`、`PEAK_Final_Report`（`PEAK_Skip` 不影响） |

> 以上任一项与实现不一致时，同步修订对应用例预期值，不修改判定逻辑本身。

---

## 5. 用例清单

共 **89 条**：P0 48 / P1 31 / P2 10；环境分布：离线 Mock 33、真实 Splunk 30、Splunk+UI 18、打包 5、纯 UI 1、Splunk+LLM 2。

### G1 · R1 事件契约 v2（4 类事件字段齐全）

| 编号 | 用例点 | 前置条件 | 步骤 | 预期结果 | 需求 | 级别 | 环境 |
|---|---|---|---|---|---|---|---|
| TC-C01 | Plan 事件 v2 字段齐全 | TD-01；mock `output_index=lab_src`、`target_index=peaklog_alt`、LLM 正常返回 2 条带 id 假设 | 1) 执行 `collect_events` 2) 捕获 `ew.write_event` 的 JSON | `event_type=PEAK_Plan`；存在 `schema_version`、`source_index=lab_src`、`target_index=peaklog_alt`、`samples=5`、`payload_chars=1200`、`truncated=false`、`time_window.earliest/latest`、`hunt_phase=prepare`；**无** `total_tokens_used` | R1/R4 | P0 | M |
| TC-C02 | Evidence 事件 v2 字段 | 同 C01 | 同上，取第 2 个事件 | 字段与 C01 同集合；`hunt_phase=execute`；`content` 为假设明细数组；无 `total_tokens_used` | R1/R4 | P0 | M |
| TC-C03 | Final 事件 v2 字段 | 同 C01 | 同上，取第 3 个事件 | 字段同集合；`hunt_phase=act`；`total_tokens_used=plan+act`；`report_status=ok` | R1/R4/R5 | P0 | M |
| TC-C04 | Error 事件 v2 字段 | 让 Act 阶段抛异常（TD-07） | 同上 | `event_type=PEAK_Error` 且具备 `schema_version`/`source_index`/`target_index`/`time_window`/`hunt_phase`/`error_type`；`session_id` 非空 | R1/R5 | P0 | M |
| TC-C05 | 4 类事件字段集合一致性 | C01–C04 事件 JSON 已捕获 | 用脚本对 4 类事件 key 集合做差集，白名单外差异必须为 0 | 差集为空（仅允许 `content`/`error_message`/`total_tokens_used` 等记录值差异，不允许元数据字段缺失） | R1 | P0 | M |
| TC-C06 | 截断场景 | TD-02（8000 字符） | 执行一次完整周期，检查 Plan 事件 | `truncated=true`；`payload_chars=8000`（按 D-01）；实际送 LLM 的 payload 长度 = 6000 + 提示串；日志含 truncation 记录 | R1 | P0 | M |
| TC-C07 | 截断边界 | 构造 5999 / 6000 / 6001 三组 | 分别执行 | 5999、6000 → `truncated=false`；6001 → `truncated=true`（边界口径与 README 一致） | R1 | P1 | M |
| TC-C08 | `samples=0` 场景 | TD-03（空索引） | 执行一次周期 | 不写 Plan/Evidence/Final；改写 `PEAK_Skip` 且 `samples=0`（与 TC-G01 联动） | R1/R5 | P0 | M |
| TC-C09 | 源索引查询失败 ≠ 无日志 | TD-07（`oneshot` 抛异常） | 执行一次周期 | 产生 `PEAK_Error(error_type=spl_error)` 且 `metadata_degraded=true`；**不得**静默按「无日志」返回 | R1/R5 | P0 | M |
| TC-C10 | 目标索引缺失 | mock 目标索引不存在（写入前探测失败） | 执行周期 | `metadata_degraded=true` + 显式错误事件（含索引名）；不得只打日志不落事件 | R1 | P1 | M |
| TC-C11 | v1/v2 混合兼容 | TD-05 + 新跑一版 v2 数据 | 跑 7 个看板查询 + 明细查询 | 查询不报错；v1 会话不因缺字段被丢弃或被算成 `-1` 风险分（口径以 README 为准） | R1 | P0 | S+UI |
| TC-C12 | 契约表与代码一致 | README 已补契约表 | 脚本抽取代码中 5 类事件的必填 key 与 README 表格比对 | 差异 = 0；`schema_version` 字面量一致（D-07） | R1/R2 | P0 | M |

### G2 · R1 checkpoint 去重

| 编号 | 用例点 | 前置条件 | 步骤 | 预期结果 | 需求 | 级别 | 环境 |
|---|---|---|---|---|---|---|---|
| TC-C13 | 无新数据不重复分析 | 已跑过一轮，源索引无新事件（TD-01 未追加） | 立即再触发一次 `collect_events` | 不产生 Plan/Evidence/Final；LLM 调用次数 = 0；日志/Skip 事件说明 `reason=no_new_data` | R1 | P0 | M |
| TC-C14 | 增量窗口正确 | 首轮 `latest=T0`，新增 2 条（`_time=T0+60`） | 第二轮执行 | 取日志 SPL 携带 `earliest >= T0`（或 `_time > last_latest`）；本次会话 `samples=2`，不重复分析旧 5 条 | R1 | P0 | M |
| TC-C15 | checkpoint 持久化 | 已完成一轮 | 1) disable→enable input 2) 重启 Splunk 3) 再触发 | 仍判定「无新数据」，不重复消耗 token | R1 | P1 | S |
| TC-C16 | checkpoint 缺失/损坏 | TD-08 | 触发一轮 | 退化为首轮全量分析，不崩溃，日志 warn 1 条 | R1 | P1 | M |
| TC-C17 | 多 stanza 隔离 | 建 2 个 input（不同源索引） | 交替触发 | 两者 checkpoint 互不影响，各自增量正确 | R1 | P2 | S |
| TC-C18 | checkpoint 与少量新数据 | 新增仅 1 条短事件 | 触发一轮 | 正常产出 Plan（`samples=1`），不因样本少而 Skip | R1 | P1 | M |

### G3 · R1 `validate_input` 索引存在性校验

| 编号 | 用例点 | 前置条件 | 步骤 | 预期结果 | 需求 | 级别 | 环境 |
|---|---|---|---|---|---|---|---|
| TC-C19 | 目标索引不存在被拦截 | `peaklog_missing` 未创建 | 通过 REST/UI 新建 input，`target_index=peaklog_missing` | 保存失败（HTTP 4xx），错误文案含索引名与「索引不存在」；`/data/inputs/peak_hunter_task` 下无该 stanza | R1 | P0 | S |
| TC-C20 | 源索引不存在被拦截 | `index=lab_none` 未创建 | 新建 input，`index=lab_none` | 同上，保存失败并指明源索引 | R1 | P0 | S |
| TC-C21 | 索引存在可保存 | `lab_src`、`peaklog` 均存在 | 正常保存 | 保存成功；REST 回读 `target_index` 一致 | R1 | P0 | S |
| TC-C22 | `target_index` 留空 | `peaklog` 存在 / 不存在两种 | 留空保存 | 落默认 `peaklog`；不存在时按 C19 拦截并提示「需先创建索引」，行为与 README 默认值描述一致（D-08） | R1/R2 | P1 | S |
| TC-C23 | 注入/通配防护 | — | `target_index` 依次填 `main \| delete`、`*`、`a b` | 全部拦截；错误信息中不回显执行结果；不得出现跨索引写入或删除 | R1 | P0 | S |
| TC-C24 | 编辑既有 input | 已存在合法 input | 改为不存在的索引并保存 | 保存失败且**原配置保持不变**（无半保存） | R1 | P1 | S |
| TC-C25 | 权限不足账号 | 非 admin、无索引列表权限 | 保存 input | 返回可读权限错误（非 500 堆栈） | R1 | P2 | S |

### G4 · R2 Dashboard 索引参数化与空态

| 编号 | 用例点 | 前置条件 | 步骤 | 预期结果 | 需求 | 级别 | 环境 |
|---|---|---|---|---|---|---|---|
| TC-D01 | 7 处查询全部 token 化 | 改动后 XML | `grep -n "index=peaklog"` XML；再核对 7 个 `<search>` 是否引用 token | 硬编码命中 = 0；7 处均引用同一 token；token 定义点 ≤ 2（init + 一处） | R2 | P0 | PKG |
| TC-D02 | 切换为非 peaklog 索引出数 | TD-04：数据写入 `peaklog_alt` | 切 token 为 `peaklog_alt`，刷新 | 7 个面板全部出数，数值与直接 SPL 结果一致 | R2 | P0 | S+UI |
| TC-D03 | 默认值回归 | 数据在 `peaklog` | 不切换 token 直接打开 | 数值/列结构与改造前一致（回归基线截图对比） | R2 | P0 | S+UI |
| TC-D04 | 空索引空态 | 新建空索引 `peaklog_empty` | 切到该索引 | 每个面板显示空态文案（`noresults`/自定义提示），**不是**白板，**不是** `Error in 'search'` | R2 | P0 | S+UI |
| TC-D05 | 索引不存在提示 | token 填 `not_exist_idx` | 刷新 | 面板显示明确无数据/错误提示，其余面板仍正常渲染，页面不整体崩溃 | R2 | P1 | S+UI |
| TC-D06 | 空索引与不存在可区分 | D04 + D05 | 对比两者提示 | 文案不同（空索引=「暂无数据」；不存在=「索引不存在/无权限」） | R2 | P1 | S+UI |
| TC-D07 | token 命名与传递链路 | README 契约表 | 比对 token 名；点击主表行观察 drilldown | token 名与 README 一致；drilldown 查询同样使用该 token（切换索引后 drilldown 跟着变） | R2/R3 | P1 | S+UI |
| TC-D08 | 刷新与前端无报错 | Chrome DevTools | 手动刷新 + 等 2m 自动刷新 | 数据更新；Console 无未捕获 JS 错误 | R2 | P2 | UI |
| TC-D09 | 时间范围与 token 组合 | — | 分别切 `@d` / `-7d`，再切索引 | 两者叠加生效，无查询语法错误 | R2 | P2 | S+UI |

### G5 · R2 成败判定（按 `event_type` 序列）

| 编号 | 用例点 | 前置条件 | 步骤 | 预期结果 | 需求 | 级别 | 环境 |
|---|---|---|---|---|---|---|---|
| TC-D10 | 完整闭环 | 造 1 个会话：Plan+Evidence+Final | 查「Successful Hunts」「Failed」 | 成功=1，异常=0 | R2 | P0 | S |
| TC-D11 | 缺 Final | 造 1 会话：Plan+Evidence | 同上 | 成功=0，异常=1（`PEAK_Skip` 口径见 D14） | R2 | P0 | S |
| TC-D12 | 事件数 >3 仍判成功 | 1 会话含 Plan×1、Evidence×2、Final×1（4 条） | 同上 | 成功=1，异常=0（不得因 `count≠3` 判失败） | R2 | P0 | S |
| TC-D13 | 会话中插入 PEAK_Skip | Plan+Evidence+Skip+Final | 同上 | 成功=1；`PEAK_Skip` 不破坏闭环判定 | R2/R5 | P0 | S |
| TC-D14 | 仅 PEAK_Skip | 会话只有 Skip 1 条 | 同上 | 不计成功；是否计入「异常」以 README 口径为准，且成功+异常+跳过=会话总数（与 D19 自洽） | R2/R5 | P1 | S |
| TC-D15 | 以 Error 结束 | Plan+Evidence+Error | 同上 | 异常=1，成功=0 | R2/R5 | P0 | S |
| TC-D16 | Error 后又 Final | Plan+Error+Evidence+Final | 同上 | 判成功（以是否出现 Final 为准），README 需明示该优先级 | R2 | P1 | S |
| TC-D17 | 时间戳乱序/相同 | Final 的 `_time` 早于 Evidence（时钟抖动） | 同上 | 判定不依赖 `latest(event_type)` 的字典序，仍判成功 | R2 | P1 | S |
| TC-D18 | 跨天会话 | Plan 23:59、Final 00:05 | 看「Today」面板与 7d 主表 | 统计口径与 README 一致，不双计/不漏计；口径改变需在 README 注明 | R2 | P2 | S |
| TC-D19 | 三类计数自洽 | 造成功 2、异常 2、跳过 1 共 5 会话 | 三个面板取数 | 成功 2 + 异常 2 + 跳过 1 = 5（含 v1 会话时也成立） | R2 | P1 | S |
| TC-D20 | v1 数据参与判定 | TD-05 | 同上 | 不报错、不丢会话；缺 `schema_version` 的会话按 v1 口径归入 | R2/R1 | P1 | S |

### G6 · R3 `hypothesis_id` 回填、Hypotheses 明细表与 drilldown

| 编号 | 用例点 | 前置条件 | 步骤 | 预期结果 | 需求 | 级别 | 环境 |
|---|---|---|---|---|---|---|---|
| TC-E01 | Plan 内 id 齐全唯一 | TD-06「缺 hypothesis_id」响应 | 执行一轮，检查 Plan `content.hypotheses[*].hypothesis_id` | 每条假设都有非空 id（回填），同会话内唯一 | R3 | P0 | M |
| TC-E02 | Plan↔Evidence 关联 | 正常一轮 | `join session_id` 后统计 Evidence 中 id 的匹配率 | 匹配率 100%，无孤儿/空 id | R3 | P0 | S |
| TC-E03 | Hypotheses 明细表 | 2 会话 × 2 假设 | 打开明细表 | 行数 = 4；列含 ABLE 四要素 + `round_1_hit_count`/`round_2_hit_count`，且与 Evidence 数值一致 | R3 | P0 | S+UI |
| TC-E04 | 主表 `recommended_alert_spl` | Final 含该字段 / 不含该字段（两条会话） | 查看主表 | 有值展示 SPL；缺失显示 `-`，不出现 `null` 文本、不报错 | R3 | P0 | S+UI |
| TC-E05 | drilldown 主从联动 | E03 的数据 | 点主表某会话行 | 明细表按该 `session_id` 过滤，仅显示该会话；展示 round_1/round_2 两条 SPL 原文 | R3 | P0 | S+UI |
| TC-E06 | drilldown 空匹配 | v1 会话（无明细） | 点击该行 | 显示空态文案，不空白不报错 | R3 | P1 | S+UI |
| TC-E07 | 回填幂等 | 同一 source 数据重复运行 2 次 | 对比两次 Plan 的 id | 不产生重复 id、不与其他会话冲突；重跑不导致明细表重复行 | R3 | P1 | M |
| TC-E08 | ABLE 结构异常 | TD-06「ABLE 为字符串」 | 执行一轮 | 明细表降级展示（Behavior=Unknown 或原文），不崩；Plan 仍落库 | R3 | P1 | M |
| TC-E09 | 假设数 ≠ 2 | TD-06「1 条」「3 条」 | 执行两轮 | 明细行数 = 1 / 3，主表正常，不硬编码 2 | R3 | P2 | M |

### G7 · R4 分阶段 token 与成本面板

| 编号 | 用例点 | 前置条件 | 步骤 | 预期结果 | 需求 | 级别 | 环境 |
|---|---|---|---|---|---|---|---|
| TC-F01 | Plan 阶段 token | mock LLM 返回 `usage.total_tokens=1000`（prepare） | 执行一轮 | Plan 事件 `hunt_phase=prepare` 且阶段 token 字段 = 1000 | R4 | P0 | M |
| TC-F02 | Act 阶段 token | mock usage=400（act） | 同上 | Final 事件 `hunt_phase=act`、`act_tokens=400` | R4 | P0 | M |
| TC-F03 | `total_tokens_used` 唯一性 | 同上 | 扫描 4 类 + Skip 事件 key | 仅 Final 有 `total_tokens_used`；Plan/Evidence/Error/Skip 均无 | R4 | P0 | M |
| TC-F04 | 总量守恒 | F01+F02 | 断言 | `total_tokens_used = plan_tokens + act_tokens`（误差 0） | R4 | P0 | M |
| TC-F05 | 月度不翻倍 | 3 会话 × 3 事件，每会话 total=1400 | 执行月度面板查询 | 结果 = 4200（不是 12600），事件级 `sum` 与会话级 `sum` 一致 | R4 | P0 | S |
| TC-F06 | 按天趋势 | 跨 2 天造数 | 打开趋势面板 | 两条曲线（plan/act）或堆叠柱；每日值 = 构造值 | R4 | P1 | S+UI |
| TC-F07 | `tokens_per_hit` | hits=10 / hits=0 两会话 | 查看面板 | hits>0：值 = tokens/hits；hits=0：显示 `N/A`，无除零、无 `Infinity`、无 `-1` | R4 | P1 | S+UI |
| TC-F08 | provider 不返回 usage | mock 响应无 `usage` 且无网关头 | 执行一轮 | token 记 0（或 N/A），不报错；面板显示 0/N/A，不出现负数 | R4 | P1 | M |
| TC-F09 | 时区与天界 | 用户时区 `Asia/Shanghai` 与 UTC | 跨天样本查看趋势 | 天界与 Splunk 用户时区一致，README 注明口径 | R4 | P2 | S+UI |

### G8 · R5 错误分级、降级与健康度面板

| 编号 | 用例点 | 前置条件 | 步骤 | 预期结果 | 需求 | 级别 | 环境 |
|---|---|---|---|---|---|---|---|
| TC-G01 | 无源日志写 Skip | TD-03 | 执行一轮 | 仅写 `PEAK_Skip`：`reason=no_samples`、`hunt_phase=prepare`、`samples=0`、`truncated=false` + 全量 v2 元数据；无 Plan/Evidence/Final | R5/R1 | P0 | M |
| TC-G02 | prepare 阶段 LLM 故障 | TD-06「500」/「超时」 | 执行一轮 | `PEAK_Error(hunt_phase=prepare, error_type=llm_http_error\|llm_timeout, session_id 非空)`；无 Plan 事件 | R5 | P0 | M |
| TC-G03 | execute 阶段 SPL 故障 | TD-07 | 执行一轮 | `error_type=spl_error`、`hunt_phase=execute`；不再被 `execute_ai_spl` 静默吞成 0 命中 | R5 | P0 | M |
| TC-G04 | act 阶段 JSON 残缺 | TD-06「残缺 JSON」 | 执行一轮 | `error_type=json_decode`、`hunt_phase=act`；或按 D-09 写 Final+`report_status=degraded`，二者取一但与 README 一致 | R5 | P0 | M |
| TC-G05 | 响应被 max_tokens 截断 | TD-06「超长/半截 JSON」 | 执行一轮 | `risk_score` 为 `null`（**不得**出现 `-1`）；`report_status=degraded` 或对应 `error_type` | R5 | P0 | M |
| TC-G06 | Latest/Average 不再显示 -1 | 数据含 `risk_score: null` 与 v1 的 `-1` | 打开两个 single 面板 | 不显示 `-1`；null 值为 `N/A` 或被过滤；v1 `-1` 按 README 口径处理（忽略或标注） | R5 | P0 | S+UI |
| TC-G07 | 均值正确性 | Final 三条：90 / null / 60 | 执行 avg 查询 | 结果 = 75（null 不参与分母）；三条全 null → `N/A`（不是 0、不是 null 文本崩溃） | R5 | P0 | S |
| TC-G08 | 健康度面板齐五项 | 有数据 | 查看面板 | 样本数、截断率、无样本跳过数、阶段错误分布、延迟 p95 五项均存在并出数 | R5 | P1 | S+UI |
| TC-G09 | 截断率算术 | 10 个 Plan，其中 3 个 `truncated=true` | 查看面板 | 30%（分母=Plan 事件数，README 注明） | R5 | P1 | S |
| TC-G10 | 阶段错误分布 | 造 prepare×2、execute×1、act×1 的 Error | 查看面板 | 分组计数 2/1/1，与构造一致 | R5 | P1 | S |
| TC-G11 | 延迟 p95 | 20 个会话，`cycle_duration_ms` 已知分布 | 查看面板 | p95 落在预期区间（容纳算法口径差异，README 注明近似或精确 p95） | R5 | P1 | S |
| TC-G12 | 空索引健康度 | 空索引 | 切到空索引 | 五项均为空态提示，无红字报错 | R5/R2 | P1 | S+UI |
| TC-G13 | `error_type` 枚举封闭 | 构造未定义异常（如 `KeyError`） | 执行一轮 | `error_type=unknown`/`internal`，事件不丢，健康度面板可归入 | R5 | P1 | M |
| TC-G14 | Error 与 Skip 路径互斥 | C09 与 G01 各跑一次 | 对比产出事件 | 「查询失败」只出 Error、「返回为空」只出 Skip，不混写 | R1/R5 | P1 | M |
| TC-G15 | Markdown 围栏容错 | TD-06 围栏包裹 JSON | 执行一轮 | 解析成功，不计 `json_decode` 错误；若实现不支持则必须走 G04 降级路径 | R5 | P2 | M |
| TC-G16 | 单事件体积上限 | `samples` 若存原文，5×8000 字符 | 检查写入事件大小 | 单事件 ≤ 10KB（或按实现声明的上限），不触发 Splunk 行截断导致 JSON 破损 | R1/R5 | P2 | S |

### G9 · 打包、默认配置与整体回归

| 编号 | 用例点 | 前置条件 | 步骤 | 预期结果 | 需求 | 级别 | 环境 |
|---|---|---|---|---|---|---|---|
| TC-H01 | 包内无残留文件 | 改动后构建 `.spl` | `tar -tf pkg.spl` 过滤 `.bak`/`.back`/`Copy`/`_Zone.Identifier`/`qa/` | 命中数 = 0 | R2 | P0 | PKG |
| TC-H02 | 仓库残留已删除 | 改动后 | `git ls-files` 过滤同类模式 | 命中数 = 0（基线 4 个文件全部消失） | R2 | P0 | PKG |
| TC-H03 | 默认输入配置 | 全新安装 | 新增 input 不填 `target_index` | 默认值 `peaklog`；`peaklog` 存在时直接可保存（与 C22 一致） | R1/R2 | P0 | S |
| TC-H04 | README 契约表覆盖 | README 已补表 | 脚本比对代码写出的 key 集合 vs 文档字段 | 差异 = 0（含 5 类事件：Plan/Evidence/Final/Error/Skip） | R1/R2 | P0 | M |
| TC-H05 | 版本号一致 | — | 比对 `app.conf` / `app.manifest` / README | 三处版本一致递增（基线 1.0.0） | R2 | P1 | PKG |
| TC-H06 | AppInspect 硬门槛 | 变更后的 app 目录 | `splunk-appinspect inspect --mode precert` | `failure` = 0；记录 `warning` 清单（Python 3 语法、XML 结构、openapi 一致性） | R2 | P0 | PKG |
| TC-H07 | 升级安装 | 先装 1.0.0 并跑过一轮 | 覆盖安装新版本 | `local/` 不被覆盖；Dashboard 默认 token 生效；旧 checkpoint 不导致崩溃（与 C16 联测） | R1/R2 | P1 | S |
| TC-H08 | 端到端链路回归 | 真实 Splunk + 真实 LLM + 源索引 | 采集→索引→狩猎→`peaklog` 落 5 类事件→7 面板 + 新增面板 | 链路全通，事件与面板数据一致，无 Error/Warning 级别插件日志 | R1–R5 | P0 | S+L+UI |
| TC-H09 | 未配置凭据 | 清空 `api_key`/`base_url` | 触发一轮 | 明确 Error/引导文案，不产生半截会话（无只有 Plan 无 Final 的脏数据） | R5 | P1 | S |
| TC-H10 | 成本与体积回归 | 基线 vs 新版同数据 | 对比会话 token、事件条数、单事件体积 | 事件条数 ≤ 5/会话（含 Skip）；单事件体积可控；token 统计与改造前同量级（偏差 < ±5%） | R4/R1 | P2 | S+L |

---

## 6. 需求追踪矩阵

| 需求 | 主用例 | 次用例 |
|---|---|---|
| R1 事件契约 v2 | C01–C05、C12 | C06–C11、G01、H04 |
| R1 索引缺失报错 / `metadata_degraded` | C09、C10 | C19–C22、G14 |
| R1 `validate_input` 索引校验 | C19–C23 | C24、C25、H03 |
| R1 checkpoint 去重 | C13、C14 | C15–C18 |
| R2 看板索引参数化 | D01、D02、D07 | D03–D09 |
| R2 空态 | D04、D06 | D05、G12 |
| R2 成败判定 | D10–D13、D15 | D14、D16–D20 |
| R2 README 契约表 / 残留文件 | H01、H02、H04 | C12、H05 |
| R3 `hypothesis_id` 回填 | E01、E02 | E07、E08 |
| R3 Hypotheses 明细 / 主表 SPL / drilldown | E03、E04、E05 | E06、E09 |
| R4 分阶段 token | F01–F04 | F08 |
| R4 趋势与 `tokens_per_hit` | F05、F06 | F07、F09 |
| R5 `PEAK_Error` 字段 / `PEAK_Skip` | G01、G02 | G03、G04、G14 |
| R5 `risk_score=null` + degraded | G05、G06、G07 | D20 |
| R5 健康度面板 | G08 | G09–G13 |

### 覆盖重点 → 用例对照

| # | 覆盖重点 | 用例 |
|---|---|---|
| 1 | 事件契约 v2 齐全 + v1 兼容 | C01–C05、C11、C12、D20 |
| 2 | 目标索引改非 peaklog 看板出数 | C01、D02、D07 |
| 3 | 索引不存在保存被拦截 | C19–C24 |
| 4 | 空索引空态 | D04、D06、G12 |
| 5 | 条数不足/超出/插入 Skip 的判定 | D10–D17、D19 |
| 6 | `hypothesis_id` 关联正确 | E01、E02、E07 |
| 7 | token 不重复计数、total 不翻倍 | F01–F05 |
| 8 | 分阶段错误归因 | G02–G05、G10、G13 |
| 9 | `risk_score` null 时均值正确 | G06、G07 |
| 10 | 默认输入配置与打包 | H01、H02、H03、H04、H06 |

---

## 7. 建议执行顺序（含门禁）

| 批次 | 内容 | 用例 | 环境 | 门禁 |
|---|---|---|---|---|
| **B0 冒烟（先跑，最快发现问题）** | 包内容/残留/契约静态比对/AppInspect | H01、H02、H04、H06、D01、C12 | PKG+M | 任一 P0 失败 → 直接退回开发，不进入后续批次 |
| **B1 离线契约（批次 1 代码改动交付后）** | 事件契约、token 拆分、错误分级、checkpoint（mock） | C01–C10、C13、C14、C16、C18、F01–F04、F08、G01–G05、G13–G15、E01、E07–E09 | M | P0 全绿 |
| **B2 真实 Splunk 校验与增量（依赖 B1）** | 索引存在性校验、checkpoint 持久化、v1 混合 | C19–C25、C15、C17、C11 | S | P0 全绿；C23 注入防护必须通过 |
| **B3 看板参数化与判定（批次 2 交付后）** | 7 面板切换/空态、成败判定 | D02–D20 | S+UI | P0 全绿（D12/D13 是本次最容易回归的点） |
| **B4 R3/R4 面板（批次 3/4 交付后）** | Hypotheses 明细、drilldown、token 趋势 | E02–E06、F05–F07、F09 | S+UI | P0 全绿 |
| **B5 R5 健康度** | 五项指标与降级 | G06–G12、G16 | S+UI | P0 全绿，P1 允许带缺陷单 |
| **B6 全链路与打包回归** | 端到端、升级安装、成本回归 | H03、H05、H07–H10 | S+L+UI | P0 全绿方可判定通过 |

**执行原则**

1. B0 是「硬门槛」：残留文件进包、AppInspect failure 属一票否决（与团队 AppInspect 硬门槛约定一致）。
2. P0 用例必须逐条有证据（事件 JSON / SPL 结果 / 截图）；P1 失败可转缺陷单继续，P2 仅记录。
3. 建议把 B1 用 pytest 参数化（矩阵：`索引存在性 × 数据量(0/1/5/超长) × LLM 响应形态 × event_type`），把 B1 的 30+ 条手工用例压缩成一次回归；`qa/` 目录须在打包白名单外（见 TC-H01）。
4. 真实 LLM 仅在 B6 与 TC-F0x 数值确认时使用；其余用 mock，避免成本不可控和结果不可复现。

---

## 8. 必须真实环境的用例

**必须真实 Splunk（S）**：C11、C15、C17、C19–C25、D10–D20、E02、F05、G07、G09–G11、G16、H03、H07、H08、H09
**必须真实 UI（浏览器）**：D02–D09、E03–E06、F06、F07、F09、G06、G08、G12、H08
**必须真实 LLM（L）**：H08、H10；TC-F0x 的**数值正确性**需至少一次真实 provider 校验（`usage` 结构与网关头差异），逻辑分支可用 mock
**打包/合规（PKG）**：D01、H01、H02、H05、H06

> 其余（C01–C10、C12–C14、C16、C18、E01、E07–E09、F01–F04、F08、G01–G05、G13–G15、H04）均为离线 Mock 可覆盖，建议做成 CI 常驻回归。

---

## 9. 阻塞项与风险

| 编号 | 类型 | 说明 | 影响用例 |
|---|---|---|---|
| BLK-01 | 环境 | 无 Splunk Enterprise 9.x/10.x 实例与开发 License（当前工作区仅有 app 源码，无运行实例） | 全部 S/UI 用例 |
| BLK-02 | 依赖 | 无 LLM `base_url`/`api_key` 可用凭据 | H08、H10、F0x 真实数值 |
| BLK-03 | 工具 | 未安装 `splunk-appinspect`（需 pip + 网络） | H06、B0 门禁 |
| BLK-04 | 脚手架 | 仓库无 `tests/`、无 CI；需先搭 pytest + stub 才能执行 B1 | B1 全部 |
| BLK-05 | 契约 | 第 4 节 D-01～D-10 未书面确认，断言口径可能与实现冲突 | C06、C07、G05、G11、F07 |
| BLK-06 | 实现 | `execute_ai_spl` 当前吞异常返回 `[]`，若批次 1 不改动，C09/G03/G14 必失败 | C09、G03、G14 |

**已识别风险**

- RISK-01：`rh` 模型里 `index` 默认 `default`（[L26-L35](file:///workspace/TA-peak-llm-analyzer-ya3hlinp/bin/TA_peak_llm_analyzer_rh_peak_hunter_task.py#L26-L35)），用户不选源索引时 `source_index` 可能不是 `main`，C19/C22 需按真实默认值断言。
- RISK-02：`| head 5` 使 `samples` 上限恒为 5，checkpoint 增量若同时限制 head 5，可能漏样本 —— C14 与 C18 组合覆盖。
- RISK-03：Dashboard 若把索引写成 `index=$tok$`，token 为空时会变成 `index=` 语法错误，D04/D05 需覆盖「空 token」场景。
- RISK-04：JSON 内嵌 `samples` 原文会让事件体积与 license 用量上升，G16/H10 兜底。
- RISK-05：本设计文档位于仓库内，若打包白名单未排除 `qa/`，会随 `.spl` 发布（TC-H01 已覆盖该场景）。

---

## 10. 缺陷单模板与严重级别

```
标题：[R?][模块] 现象一句话
环境：Splunk 版本 / app 版本 / commit / 索引与数据构造方式 / 是否真实 LLM
前置：用例编号 + 数据准备
复现步骤：1) 2) 3)
预期：引用本文件对应 TC 的预期结果
实际：粘贴事件 JSON / SPL 结果 / 截图
证据：`index=peaklog | spath` 输出、`splunkd.log` 片段
严重级别：S1/S2/S3/S4
```

| 级别 | 判定标准 | 举例 |
|---|---|---|
| S1 阻塞 | 数据错误、契约破坏、发布门槛失败 | `total_tokens_used` 翻倍；`risk_score=-1` 回归；`.bak` 进包；AppInspect failure；索引校验未生效 |
| S2 严重 | 看板错数或漏判，但有规避手段 | 4 条事件被判失败；drilldown 不出明细；p95 明显偏离 |
| S3 一般 | 空态/文案/兼容性问题 | 空索引白板；v1 会话被静默丢弃 |
| S4 轻微 | 文档、命名、可读性 | README 契约表少一个字段；token 命名不一致 |
