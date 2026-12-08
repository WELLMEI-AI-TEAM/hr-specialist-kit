# Qoder 单 Skill 发布说明

版本 **2.1.1**；唯一标识 `hr-specialist`。此分支将 13 个业务技能整合为内部指南，只注册一个 Skill。源版本见 [suite.json](../suite.json)。

## 准备上传材料

在仓库根目录运行：

```powershell
python -B -m unittest discover -s tests -v
python -B scripts/package_skill.py
```

产物位于 `dist/qoder/`：

| 文件 | 用途 |
|---|---|
| hr-specialist-2.1.1.zip | Skill 上传文件，根目录直接为 SKILL.md，无外层文件夹 |
| hr-specialist-2.1.1.zip.sha256 | 核对 ZIP 完整性，不作技能上传 |
| hr-specialist-2.1.1.manifest.json | 文件与 SHA256 清单，不作技能上传 |
| icon.png / icon.jpg | 512 × 512 市场图标，任选一个单独上传 |
| SELF_TEST.md | 自测报告草稿；补齐 Qoder 实机证据后作为审核附件上传 |

固定白名单构建包含入口、13 个模块指南、规则、脚本、模板、虚构样例与回归测试，排除密钥、隐藏文件、缓存、运行结果及其他发布物。仓库 LICENSE 原字节导出为 LICENSE.txt，包内链接同步修正。文件时间固定以支持可复现构建。

Qoder 官方要求：Skill ZIP 不超过 **20 MB**；SKILL.md 前置元数据必有 name 和 description；完整包含所引用的 scripts、references、assets。图标 PNG/JPG/GIF/WebP/SVG 不超过 **1 MB**；可选截图最多 6 张、16:9、每张不超过 1 MB。本项目提供 PNG 和 JPG 图标，不提供伪造的宿主截图。自测报告可为 Markdown、PDF 或 DOCX。

## 填写发布表单

1. 登录 [Qoder 发布中心](https://qoder.com/account/apphub-publications)，进入“我的扩展”→“开始发布”。
2. 选择 **技能（Skill）**，上传 ZIP，检查解析结果为 `hr-specialist`、根目录一个 SKILL.md，且所有引用资源齐全。
3. 填写展示名、图标、分类、简介、详情、版本和作者；分类从当时页面的办公/人力相关选项中选择。作者填写真实发布账号或团队，不编造认证信息。
4. 依 [自测报告](SELF_TEST.md) 在实际 Qoder 中测试安装、自然语言触发、资源加载和脚本执行，记录客户端版本与对话证据。真实企业数据未联调须保留说明。不要把报告的“待验证”项目改为通过而不实际执行。
5. 上传补齐的自测报告与可选截图，预览信息无误后提交审核。生成包、提交审核、审核通过、可搜索是不同状态；当前修订包需重新提交审核，状态以 Qoder 发布中心为准。

独立 Skill 无需填写 MCP 服务配置。若页面要求 `.qoder-plugin/plugin.json`，先检查是否错选“插件（Plugin）”类型；不要为本单技能虚构插件清单。若确为 Skill 类型仍报错，保留报错与 ZIP 目录清单向平台反馈。

## 可复制的市场信息

- 展示名：HR专家
- 标识：hr-specialist
- 版本：2.1.1
- 简介：一个 Skill 覆盖员工自助与招聘协作，提供授权只读查询、敏感字段脱敏、可信办理入口，以及无需联网的人事模板和本地计算。
- 标签建议：人力资源、员工自助、招聘协作、考勤假期、HRBP。

详情建议：

> HR专家适用于普通员工、HR/HRBP 和用人经理。一个入口包含档案、考勤、组织、审批、制度、办事入口及招聘需求、职位、人才、应聘者、待办、洞察等 13 个内部模块。离线可使用人事模板、用户文件检查与计算；真实查询需企业提供用户绑定 API Key 与符合契约的适配接口。结果受当前用户权限约束，敏感字段脱敏；仅只读和入口引导，不替代正式审批、发薪或录用。102 个场景是客户端覆盖，不代表各厂商原生接口全部接通。
>
> 输入：自然语言需求、查询范围；本地处理时提供 CSV 和明确规则。
> 输出：结构化查询结果、来源和范围说明、Markdown 报告、业务入口或 HR 文稿。
> 依赖：Python 3.10+（标准库），Qoder 可读技能文件与执行脚本。真实查询另需网络和企业授权服务。

可复制提示词：

1. 使用 HR专家运行虚构年假余额演示，并明确标注非真实数据，输出报告到当前工作区的新目录。
2. 使用 HR专家查询我当前的待办审批；未连接时说明配置缺口，不用演示数据代替。
3. 使用 HR专家根据我提供的岗位要求起草面试评价表，列出评分依据和待核实信息。

## 官方依据

以下页面于 **2026-12-08** 核对，后续以 Qoder 当时发布页面为准：

- [技能发布](https://docs.qoder.com/zh/developers/publishing/skills)：ZIP、图标、附件和 Skill/Plugin 类型区别。
- [发布总览](https://docs.qoder.com/zh/developers/publishing/overview)：发布入口、目录要求与审核流程。
- [Qoder CLI Skills](https://docs.qoder.com/cli/Skills)：技能目录、前置元数据、自动触发和命令加载。
- [自测报告](https://docs.qoder.com/zh/developers/publishing/self-test-report)：自然语言触发、资源与脚本验证及边界用例。
