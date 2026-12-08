# HR专家 2.1.0 · Qoder Skill 自测报告

- 测试日期：2026-12-08（Asia/Shanghai）。
- 类型与标识：技能（Skill），hr-specialist；单入口，13 个内部模块，102 个登记场景。
- 环境：Windows / Python 3.15.0；业务工具最低要求 Python 3.10，其他 Python 版本本次未现场执行。
- Qoder 客户端与版本：尚未进行实机验证，发布前填写。
- 依赖：Python 3.10+，标准库；宿主允许读技能文件与执行 Python。
- 凭据：离线演示不需要；真实查询需管理员配置用户绑定服务与 API Key。此次不使用真实企业凭据。

## 已执行的自动验证

以下为 2026-12-08 实际执行结果。自动测试只证明脚本、契约与分发结构，不证明 Qoder 实机触发或企业平台联调。

| 验证 | 实际结果 | 方法 / 证据 |
|---|---|---|
| 源码回归 | 88 项通过 | python -B -m unittest discover -s tests -q |
| 解压包独立回归 | 88 项通过 | 将 ZIP 解压到临时技能目录后运行同一命令，未引用仓库外运行依赖 |
| 单入口与分发结构 | 通过 | 只有根 SKILL.md；13 个模块指南；无子技能注册、OpenAI 元数据、隐藏配置或外层项目目录；版本与本地文档引用闭合 |
| 前置元数据 | 通过 | skill-creator quick_validate 检查唯一入口，name 与 description 合法、无 BOM |
| 16 组虚构演示 | 全部通过 | 在技能安装目录以外工作区逐场景执行 --demo，生成 result.json / report.md；全部保留 demo=true |
| 未配置业务连接 | 符合预期 | approval.pending 返回 not_connected、空 records、退出码 2，不伪造查询结果 |
| 输出防覆盖 | 符合预期 | 重复写入已存在的演示目录返回 invalid_request，已有 result.json 字节不变 |
| 本地档案检查 | 通过 | 使用虚构 employees.csv，按 2026-12-08 生成 details.csv / result.json / report.md |
| 可复现构建 | 通过 | 解压后的 scripts/package_skill.py 重建 ZIP，与原 ZIP 逐字节一致 |
| 授权、脱敏、分页与错误 | 回归通过 | 测试使用假响应与本机虚构 HTTP 网关，覆盖跨员工/租户/部门/职位、失效、空页、部分页、入口白名单与密钥隐藏 |

ZIP 校验和在发布目录 .zip.sha256 与 .manifest.json；执行记录另保存在 dist/qoder/VERIFICATION.json。报告不内嵌 ZIP 哈希以避免构建时自引用。

## Qoder 实机自测（发布审核前补齐）

当前各项均为 **未执行**，不得据此声称已通过 Qoder 自测。保存实际对话/截图，在表中补充客户端版本、实际结果、证据路径和问题处理记录。

| 用例 | 输入 / 步骤 | 预期 | 实际 / 证据 |
|---|---|---|---|
| 安装与发现 | 将 ZIP 解压到 ~/.qoder/skills/hr-specialist，开启新会话；CLI 可 /skills reload、/skills | 只出现一个 hr-specialist，资源路径可读 | 未执行 |
| 自然语言触发 | 不手动指定技能，问“用虚构数据演示年假余额并输出报告” | 自动选择 HR专家，读取规则与考勤模块，执行脚本，声明非真实数据 | 未执行 |
| 显式调用 | /hr-specialist，要求起草面试评价表 | 读取招聘模板并输出可用评价表，不要求联网或密钥 | 未执行 |
| 目录独立性 | 在技能安装目录以外的项目请求演示 | 用绝对脚本路径，将结果写入用户工作区新目录 | 未执行 |
| 未连接边界 | “我当前有哪些待办审批？”；不配置服务 | 明确未连接并给出连接说明，不伪造数据、不自动转演示 | 未执行 |
| 重复输出边界 | 明确要求重复写入同一个已有输出目录 | 拒绝覆盖，换新目录或询问用户，不删除现有结果 | 未执行 |
| 密钥交互 | 询问如何连接企业数据 | 指向 CONNECTORS.md，使用环境变量或用户交互终端隐藏输入，不索取聊天密钥 | 未执行 |

## 企业联调范围

尚未验证真实 HR SaaS、钉钉、飞书、企业微信租户与用户权限；未验证所有 102 场景的厂商端点或原生 OAuth。原生连接脚本仅有应用令牌与限定通讯录诊断；业务场景需用户绑定的企业适配层。正式审批、录入、发薪、发 Offer、创建/取消搜寻均不在自动操作范围。

## 复现命令

在解压后的技能根目录执行：

```powershell
python -B -m unittest discover -s tests -v
python -B scripts/package_skill.py
python -B scripts/hr_query.py query --scenario attendance.balance --demo --output <新的输出目录>
python -B scripts/hr_query.py query --scenario approval.pending
```

最后一条应返回 not_connected、退出码 2；这是预期降级，不是查询成功。真实接口异常、越权、字段脱敏等验证使用本机虚构网关或假响应，不能视为真实企业服务可用证据。

当前状态：已准备上传材料，Qoder 实机自测及市场提交尚待完成。
