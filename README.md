# HR专家 · Qoder Skill

一个入口，覆盖员工自助与招聘协作。安装后通过 `/hr-specialist` 或自然语言查询授权范围内的人事信息、检索企业制度、查找办理入口，也可使用本地模板和计算工具。

**v2.1.1 · 1 个 Skill · 13 个业务模块 · 102 个登记场景 · Python 3.10+ 标准库**

> 无需第三方服务即可使用本地模板、用户提供文件的计算和明确标注的虚构演示。真实企业数据查询需企业管理员配置接口与当前用户授权，并由用户提供 API Key。场景数量代表客户端契约覆盖范围，实际可用能力取决于企业接口与权限。

[技能入口](SKILL.md) · [连接配置](CONNECTORS.md) · [Qoder 上架步骤](docs/PUBLISHING.md) · [自测报告](docs/SELF_TEST.md) · [Apache-2.0 许可证](LICENSE)

## 适用角色与能力

普通员工可查本人档案、考勤假期、审批及制度；HR / HRBP 可跟进招聘、候选人与招聘洞察；用人经理可按管理权限查看团队编制、负责职位和招聘待办。

下面是同一 Skill 的内部模块，只安装、注册一个 `hr-specialist`，无需逐个安装。

| 模块 | 能力与范围 |
|---|---|
| [数据查询](references/modules/hr-data-query.md) | 将自然语言人事查询映射为已登记场景，提取参数，执行身份权限校验和只读查询，统一输出结构化结果及降级状态。 |
| [员工档案](references/modules/hr-employee-profile.md) | 查询本人基本信息、任职、教育、技能、项目、履历、考核、证书、奖励与晋升；不查询其他员工档案。 |
| [考勤休假](references/modules/hr-attendance-leave.md) | 查询本人假期余额、打卡、排班、加班、公出出差、休假和调休；不替代考勤审批。 |
| [组织架构](references/modules/hr-organization.md) | 为具备管理权限的用户查询部门负责人、HRBP、领导、行政助理、组织层级和编制；须有明确管理用途和部门范围。 |
| [审批查询](references/modules/hr-approvals.md) | 查询本人待办、已办、在途、结束审批及流程节点与审批人；不审批或提交申请。 |
| [企业知识库](references/modules/hr-knowledge.md) | 按关键词、分类和时间检索有权访问的制度、政策、流程与手册，回答须引用版本和来源。 |
| [办事入口](references/modules/hr-service-entry.md) | 按意图匹配HR办事菜单，给出可信链接及导航路径；只提供入口，不正式录入或提交业务。 |
| [招聘需求管理](references/modules/hr-requisition.md) | 按状态、名称、编号和提出人查看招聘需求、HC、负责人、到岗时间及需求级进展。 |
| [职位管理](references/modules/hr-position.md) | 搜索有权访问的招聘职位，查看JD、职责、任职资格、人数、脱敏薪资范围、地点和申请量。 |
| [人才搜寻](references/modules/hr-talent-search.md) | 按岗位条件查询人才库、AI推荐与批量推荐结果，查看异步搜寻状态；发起或取消任务仅引导到系统入口。 |
| [应聘者跟进](references/modules/hr-applicant-tracking.md) | 查询应聘者当前阶段、职位申请列表、待处理简历、面试中、待发Offer及待入职核对，不代做录用决定。 |
| [招聘待办](references/modules/hr-recruiting-todos.md) | 汇总我的待筛选简历、待评价面试、待参加面试和近期日程，按当前用户的招聘职责过滤。 |
| [招聘洞察](references/modules/hr-recruitment-insights.md) | 查看招聘整体进展、流程卡点、重点岗位、阶段量、Offer到岗转化；分析任务仅给入口，部分数据不推断全局结论。 |

共享规则见 [HR 共享规则](references/hr-shared-rules.md)，模块清单见 [suite.json](suite.json)。人才搜寻的发起/取消、面试质量与竞品分析的发起均提供源系统入口，正式操作在源系统完成。

## 在 Qoder 中安装

从市场安装：在 Qoder 技能市场搜索并安装本技能。**本次为重新提交准备的修订包，实际上架与可搜索状态以 Qoder 发布中心为准。**

本地验证：创建以下任一目录，将 ZIP 内容直接解压到其中，确保该目录下直接是 `SKILL.md`，不要再多套一层项目文件夹：

- 用户级：`~/.qoder/skills/hr-specialist/`（Windows：`%USERPROFILE%\.qoder\skills\hr-specialist\`）。
- 项目级：`<项目目录>/.qoder/skills/hr-specialist/`。

启动新会话以发现技能；Qoder CLI 可用 `/skills reload` 重新加载，用 `/skills` 检查。输入 `/hr-specialist` 调用，或直接描述人事需求。自然语言选场景由 Qoder Agent 完成，脚本负责确定性的参数、权限和结果检查。

运行脚本需要 **Python 3.10+**，无需 `pip install` 业务依赖。Qoder 须允许读取技能目录、运行 Python 及写入用户工作区。只有访问真实服务时才需要网络。

## 三个可直接使用的提示词

1. `使用 HR专家，运行虚构年假余额演示。请标明非真实数据，列出单位和截止日期，并将报告保存到当前工作区的新目录。`
2. `使用 HR专家，查询我当前的待办审批；如果尚未配置服务或授权，请说明缺口并给出配置指引，不使用演示数据替代。`
3. `使用 HR专家，根据我提供的招聘岗位要求起草面试评价表，包含岗位证据、待核实事项和评分口径。`

连接服务后也可问：“我上个月有没有迟到或漏卡？”、“公积金提取政策是什么？请附制度版本与出处”、“我负责的在招职位有哪些卡点？”、“今天几场面试？”或“查找 3–5 年经验、本科及以上、有 B 端产品经验的候选人”。

## 无需密钥的快速体验

以下 PowerShell 命令将技能安装路径与用户工作区分开；按实际路径设置 `$skillRoot`，在自己的工作区执行。输出目录不得已存在，重复运行请换一个新名字。

```powershell
$skillRoot = Join-Path $env:USERPROFILE '.qoder/skills/hr-specialist'
python "$skillRoot/scripts/hr_query.py" catalog --module hr-attendance-leave
python "$skillRoot/scripts/hr_query.py" query --scenario attendance.balance --demo --output ./outputs/demo-balance-01
python "$skillRoot/scripts/hr_local.py" audit --input "$skillRoot/examples/local/employees.csv" --as-of 2026-12-08 --output ./outputs/local-audit-01
```

查询生成 `result.json` 和 `report.md`；所有演示标注 `demo: true`。样例为虚构资料，无真实员工数据；不能用来回答真实的个人假期或工资问题。完整模板见 [模板目录](assets/templates/index.md)，本地计算口径见 [数据规则](references/data-rules.md)。本地工资复核需明确规则，示例保留 `simulation`，不构成正式发薪。

## 可选接入：HR SaaS、钉钉、飞书、企业微信

| 方式 | 当前实现 | 必要条件 |
|---|---|---|
| 企业 HR SaaS / 查询适配层 | 用户身份、102 场景查询契约、服务端权限证据、脱敏展示 | 用户绑定的 API Key、真实身份端点及业务路由 |
| 钉钉 / 飞书 / 企业微信原生应用 | 应用令牌获取和限定通讯录接口的只读诊断 | 平台应用身份、应用密钥、平台授权 |
| 本地材料 | 档案检查、指标、工资复核、绩效计分、HR 文稿模板 | 用户提供的文件与口径；不需连接 |

**应用密钥不能代替员工身份和业务权限。** 审批、招聘、绩效、假期等完整业务查询需要企业适配层对接实际厂商接口；原生应用诊断不代表这些模块已接通。

连接步骤：阅读 [CONNECTORS.md](CONNECTORS.md)，把 [禁用的配置示例](assets/configs/query-connector.example.json) 复制到工作区 `my-query-connector.json`，由管理员配置 HTTPS 主机、用户身份接口、场景路由和入口白名单。示例没有可直接调用的企业服务地址。

密钥通过配置指定的环境变量注入，或在用户交互终端使用隐藏输入：

```powershell
python "$skillRoot/scripts/hr_query.py" query --scenario approval.pending --config ./my-query-connector.json --prompt-key --output ./outputs/my-approvals-01
```

Agent 的非交互终端不支持隐藏输入时，由用户在交互终端完成配置；不要把密钥粘贴到聊天、明文参数或上传文件。当前无通用 OAuth 回调服务器，也不会自动拉起企业授权登录。

## 权限与返回结果

- 员工自助限本人；用户身份与租户由已授权服务确认，不接受口述提权或本地身份覆盖。
- 组织查询需明确管理用途及管理部门；用人经理的招聘数据限负责职位；招聘待办限当前用户。
- 按字段白名单与分级策略隐藏联系方式、证件、银行卡、薪酬明细等敏感信息；企业端仍须执行行级与字段权限、自由文本净化。
- 在线能力限只读和可信入口引导，不正式提交、审批、录入、发薪或发 Offer。不会把“找到入口”表述为“已办理”。

| 状态 | 对用户的说明 |
|---|---|
| 未连接 / 未授权 | 说明缺口与配置入口，不猜测数据 |
| 授权过期 | 提示重新授权后重试，停止本次查询 |
| 权限不足 / 模块未开通 | 保留实际原因，不解释为无记录 |
| 查询成功但无记录 | 明确授权范围及查询条件 |
| 部分页 | 提示仍有后续页，不据此推断整体 |
| 服务异常 / 契约错误 | 停止展示无效数据，附安全的服务追踪 ID；缺少时标为客户端生成 ID |

## 项目与发布结构

```text
hr-specialist-kit/
├── SKILL.md                   唯一技能入口
├── README.md / CONNECTORS.md   使用与连接说明
├── suite.json                 版本与内部模块清单（项目自用）
├── LICENSE                    仓库许可证，ZIP 内导出为 LICENSE.txt
├── references/
│   ├── modules/               13 个按需加载的业务指南，无子 SKILL.md
│   └── *.md                   共享规则、查询契约、工作法
├── assets/                    场景目录、禁用配置、模板、市场图标
├── examples/                  本地与查询虚构样例
├── scripts/                   查询、计算、脱敏、打包工具
├── tests/                     回归与查询契约测试
├── docs/                      上架说明和自测报告
└── dist/qoder/                生成的 ZIP、SHA256、清单及上架附件（不入库）
```

构建与验证：

```powershell
python -B -m unittest discover -s tests -v
python -B scripts/package_skill.py
```

上传 `dist/qoder/hr-specialist-2.1.1.zip`，选择 **技能（Skill）** 类型。ZIP 根目录只有一个技能入口，保留所有运行依赖，排除本地凭据、缓存、IDE/Git 元数据、运行结果和其他发布包。无外层目录，无子技能注册，不需要 MCP 服务或 `.qoder-plugin/plugin.json`。

同目录 `.zip.sha256` 和 `.manifest.json` 用于核验；`icon.png` / `icon.jpg` 与 `SELF_TEST.md` 是单独填写发布表单的附件。许可证内容保持原样导出为 `LICENSE.txt`。

官方依据与逐步上架流程见 [Qoder 发布说明](docs/PUBLISHING.md)。自动验证不等同于 Qoder 安装、自然语言触发、市场审核或真实企业接口联调，实际完成范围以 [自测报告](docs/SELF_TEST.md) 为准。
