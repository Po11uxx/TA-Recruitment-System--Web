# BioSci TA Application System — Project Closing Checklist

审查日期为 2026-12-02。审查基线为本地 `XinyiXu` 分支的 `4187a61` 及当前未提交的 README 和侧栏排序改动。

## 结项判断

核心申请、审核和分配流程已有实现。当前仍有最终名单导出、空缺统计、敏感配置清理和操作手册一致性方面的未闭环事项，因此本次自检结论为 **具备 MVP 演示基础，业务验收与生产接管待完成**。

本报告对照项目书的 15 项 Expected Deliverables，同时纳入本会话中已确认的 Admin 全局管理、Teacher 只审自己课程、直接分配和正式发布后邮件通知等流程。项目书中的 discovery areas 需要由 BioSci 确认，本报告不替代其决策。

- **已检查** 表示当前源码或本次自动检查支持该项。
- **部分完成** 表示已有实现，但存在确定缺口或验证范围不足。
- **待确认** 表示需要 BioSci、IT 或接管方决定并留存验收证据。
- 下方复选框仅在交付结果与证据齐全时勾选。源码通过检查不等于用户验收签字。

项目书来源为仓库根目录的 [Capstone Proposal](../Capstone%20Proposal%20TA%20Application%20Management%20System%20-%20Christine%20Hsieh.pdf)。已核对其 SHA-256 与用户指定原文件一致。

## 1. 优先处理的功能问题

| 编号 | 优先级与自检 | 当前证据与影响 | 关闭条件 |
| --- | --- | --- | --- |
| F01 | P1，已复现 | CSV selections 导出从 Applications 遍历，直接分配的 applicationId 为 null，无法进入导出。合成案例中有 1 笔已接受的直接分配，导出数据行数为 0。 | 从正式分配台账生成最终 roster，覆盖直接分配和申请录用。 |
| F02 | P1，源码确认 | selections CSV 同时包含 Proposed、Alternate、Rejected 等审核结果，assignment 回退行标为 Selected，没有反映 draft、published、accepted、declined、cancelled。该导出不具备明确的最终名单口径。 | 区分审核记录导出和最终 roster，明确是否仅包含已接受的有效分配。取消、拒绝和历史记录有明确筛选规则。 |
| F03 | P1，已复现 | Admin Overview 的 systemAlerts 按 Job.positions 减去 Offer 数量计算，未按 Section/周期/有效分配计算。直接分配已接受后，同课程仍显示原空缺。 | Overview 和 TA Assignments 使用相同的周期与 Section 台账，列出 requested、proposed/reserved、accepted/filled、available 的定义与数值。 |
| F04 | P1，源码确认 | 旧 EmailService 内有硬编码 SMTP 凭据，并设置 trust-all、关闭服务端身份校验。AuthServlet 初始化仍引用该类。凭据有效性未验证。 | 凭据持有人撤销或轮换已暴露值，清理源码配置并恢复正常 TLS 校验。后续邮件接入遵循 IT 交接方案。敏感值不写入文档。 |
| F05 | P2，已复现 | createModule 接受不存在的 organiserId，新增课程不验证有效 Teacher。编辑课程已有验证，新建和编辑不一致。 | 新建课程也校验 Teacher 存在、角色与有效状态，姓名由服务器解析，保留允许暂不分配教师的明确规则。 |
| F06 | P2，源码确认 | Course 的 term 和 organiserId 是单一当前值，课程代码全局唯一。Section 按周期保存，但课程负责人跨周期共享。下学期转交教师会转移对旧课程申请的当前访问范围。 | 确认此模型能否满足跨 quarter 的历史访问。如需每学期独立教师，建立 course offering 或按周期归属模型。 |
| F07 | P2，源码确认，需求待确认 | 项目书要求人员可 override/disregard 推荐，并对冲突给出 warnings。目前缺资格可人工批准，但明确排期冲突和分配重叠直接拒绝，缺资料才可人工确认。 | BioSci 明确硬性冲突规则。若要求例外处理，定义有理由、有权限、有审计的例外流程。 |
| F08 | P2，源码确认 | weekly availability 固定为周一至周五 08:00–20:00，新的编辑操作不能表达窗口外可用时间。此限制是用户已确认的设计，项目书未规定该窗口。 | BioSci 确认课程只需该窗口，或增加可配置窗口并保留旧数据边界。 |
| F09 | P2，源码确认 | review.read 与写权限分别检查，内部 records 的显示按全局 note/recommend/approve 权限判断。Teacher 页面只提供决定操作，但默认仍能读取内部记录。 | 签署角色与敏感字段矩阵，特别确认内部备注、DSC/住宿需求和导出可见范围。 |
| F10 | P2，源码确认 | Forgot password 当前链接为 #。现有本地账户依赖 admin 重设密码，SSO 尚未接入。 | 在操作指南写明账户恢复流程。确认接管时由 SSO 或本地恢复方案负责。 |
| F11 | P2，源码确认 | 原手册仍包含 Teacher 发职位、Messages、AI 工时等旧说明。交接主文也仍把 Section 和分配交给 Organiser。 | 对齐当前源码、截图、README、手册、演示脚本和 API，标记历史版本文档。 |

证据位置包括 [CSV 导出](../backend/src/main/java/com/tamo/service/SponsorCsvService.java)、[Overview 与课程创建](../backend/src/main/java/com/tamo/service/AdminService.java)、[分配校验](../backend/src/main/java/com/tamo/service/SectionAssignmentService.java)、[访问控制](../backend/src/main/java/com/tamo/service/ReviewAccess.java) 和 [旧邮件服务](../backend/src/main/java/com/tamo/service/EmailService.java)。

P1 表示影响核心交付正确性或发布安全，应在业务签收或对外部署前关闭。P2 表示需要明确需求、统一行为或完善交接。此排序为本次审查建议。

## 2. 对照项目书的 15 项交付物

| 项目书交付物 | 自检结果 | 当前证据与剩余事项 |
| --- | --- | --- |
| 1. Functional web system | 部分完成 | 主链已实现，F01–F03 阻碍完整最终名单和 staffing 状态闭环。 |
| 2. Student interface | 已检查，UAT 待完成 | TA Profile、可用时间、Find Jobs、My Applications 和学生回复已有实现。需要手机和辅助技术验收。 |
| 3. Admin period/applicant/course/section/skill/position management | 部分完成 | Admin 页面齐全。技能来自默认目录和课程 criteria，可在课程配置中维护。需关闭 F05 并验证非技术人员操作。 |
| 4. Search/filter/sort/schedule comparison | 已检查，端到端待完成 | ReviewService 提供周期、课程、层级、技能、兴趣、经验、资格和排序。SectionMatchingService 输出冲突解释。 |
| 5. Explainable matching | 已检查，权重待签收 | 必需条件权重 2，偏好权重 1，按提交快照解释。不是自动分配。需签收规则和词汇表。 |
| 6. Recommendations/selections/assignments/statuses | 部分完成 | ReviewRecord 与 SectionAssignment 分开保存，有 actor 与理由。Teacher 决定、Admin 分配是本会话确认的变更。需写最终状态机及例外规则。 |
| 7. Proposed/filled/unfilled dashboard | 部分完成 | TA Assignments 有 reserved/requested 和 accepted。Overview 的 Job/Offer 统计需按 F03 统一。 |
| 8. Controlled roles | 部分完成 | Applicant、admin、Teacher 和高级审核角色已有权限逻辑。最终授权与内部备注范围需由 BioSci 签收。 |
| 9. Final Excel or CSV roster | 部分完成 | CSV 已实现，项目书允许 CSV 或 Excel。F01、F02 关闭后才可称最终 roster 完成。无需仅为格式再增加 XLSX。 |
| 10. Application/database source | 已检查，发布待完成 | 源码、SQL V1–V17 和 MIT LICENSE 存在。需完成敏感配置清理及确定交付 tag。 |
| 11. Testing documentation/known limitations | 部分完成 | 已有测试文档和自动测试。需汇总本报告问题、环境、实际结果和未测范围。 |
| 12. Technical/deployment documents | 部分完成 | JDBC、数据库备份和本地启动文档存在。仍需当前架构、数据字典及迁移/API 交接。 |
| 13. Nontechnical admin guide | 部分完成 | 已有手册但流程过期，见 F11。应以当前 Admin 专属管理流程重做。 |
| 14. Hosting/security/maintenance/future recommendations | 部分完成 | 邮件 IT 交接与部分生产限制已记录。长期维护人、保留策略、恢复目标和安全验收待明确。 |
| 15. Final demo/knowledge transfer | 待确认 | 有演示脚本，未找到已完成知识转移、培训签到和 sponsor 签收记录。 |

## 3. 与原项目书的差异应如何处理

- **已确认的流程收敛**。Admin 全局管理，Teacher 审核自己课程。项目书允许 discovery 后决定角色，需将用户确认整理为 sponsor 可签收的变更记录。
- **直接分配**。这是后续确认的业务补充。学生可以没有申请，系统仍应保留分配来源、理由、操作者、时间、学生回复，并纳入最终 roster。
- **正式发布后的即时邮件**。这是后续确认的通知要求。数据库 outbox 已实现，真正发送、失败重试和时效验收仍是 IT 待办。必须持续保留 [IT handoff](offer-email-it-handoff.md)。
- **硬性阻止排期冲突、固定可用时间窗口**。属于规则选择，需确认与真实排课及例外流程一致。
- **跨学期复用**。当前支持复制 Section 到新 cycle，但 Course 负责人未按周期独立。应向 sponsor 明确这一限制。
- **SSO**。项目书为优先选择并允许测试认证过渡。正式接入取决于学校，可作为有负责人和接管路径的后续事项。
- **Interview 与 Messages UI 移除、无回复截止**。属于此前已确认的简化，项目书未将其列为 MVP 必需功能。
- **HR、工资、正式聘书、自动 AI 最终选人和复杂 UCI 集成**。项目书明确排除，不应作为结项缺失功能。
- **Application 内 issue**。目前仅为讨论过的想法，未作为本期已批准需求。

## 4. 除测试场景、部署教程和项目介绍外，还需补充的文档

| 优先级 | 文档或交付内容 | 建议承载位置 | 本次检查 |
| --- | --- | --- | --- |
| P1 | Requirements Traceability Matrix 与验收结果 | 本报告第 2 节作为起点，补需求 ID、验收人、证据、通过日期 | 已建立初版，待业务验收 |
| P1 | 当前流程、状态机和角色矩阵 | 更新 handoff 与管理员手册，统一 approve/offer/draft/published/accepted | 已有材料，内容需更新 |
| P1 | 最终 roster 数据契约 | CSV guide 增加字段、状态口径、过滤、直接分配、取消记录、周期和负责人的定义 | 待补 |
| P1 | Known Issues 与 scope/change log | 本报告 F01–F11，加负责人、处理提交和延期批准 | 已建立问题清单，待关闭 |
| P1 | 非技术管理员 SOP | 按周期→课程→Section→criteria→posting→审核→分配→发布→导出编写，含密码重设和错误恢复 | 旧手册待同步 |
| P1 | IT 集成交接与验收清单 | 扩充 offer-email-it-handoff，含业务发布事件、base URL、账号接管、邮件 SLA | 邮件文档已有，IT 验收仍开放 |
| P1 | 数据字典与 ERD | Course、Section、Period、Application snapshots、ReviewRecord、Assignment、OfferEmail 关系及 null/唯一约束 | 当前集中数据字典待补 |
| P1 | 数据访问、保留和隐私说明 | 敏感字段可见性、导出权限、留存期限、删除/匿名化、日志留存 | 待 BioSci/IT 确认 |
| P1 | 项目验收及接管记录 | deliverable inventory、版本、已知问题、签字人、接管仓库和负责人 | 待补 |
| P2 | API 与邮件事件契约 | 实际路由、认证、请求/响应、错误码、幂等、权限 | TEST_DOCUMENT 存在，需与 V16/V17 对齐 |
| P2 | 运维维护与恢复 runbook | 备份频率、附件备份、恢复演练、升级回滚、依赖更新和告警 | 数据库备份指令已有，责任和演练待补 |
| P2 | 安全与可访问性检查记录 | 凭据清理、TLS/session/CSRF 审查、键盘/读屏/对比度证据 | 回归测试提供局部证据，正式审查待完成 |
| P2 | 许可证和第三方素材清单 | 保留原 MIT 版权，记录依赖、CDN、Unsplash 和 UCI 标识来源 | LICENSE 与图片来源已有，集中清单待补 |
| P2 | 培训和知识转移记录 | 录屏、培训资料、常见操作、接管联系人、问答 | 脚本已有，完成记录待补 |

可将相关内容合并成少量权威文档，并为历史文档加状态标记。以上是需补齐的信息，不要求每一项单独新建文件。

## 5. 可执行 closing checklist

### 业务功能

- [x] 检查学生申请字段、资料快照和可用时间入口。
- [x] 检查 Admin 开关/重开周期、课程/Section/criteria/posting 入口。
- [x] 检查 Teacher 当前课程审核、Admin 正式发布及学生接受/拒绝链条。
- [x] 检查直接分配、名额、重复和排期冲突校验。
- [x] 检查匹配评分与解释，确认人工决定路径存在。
- [ ] 关闭 F01、F02，验收完整最终名单导出。
- [ ] 关闭 F03，统一 proposed/filled/unfilled 和工时统计口径。
- [ ] 关闭 F05，统一课程创建/编辑的负责人校验。
- [ ] 确认跨 quarter 教师归属、排期例外、时间窗口和 eligibility。
- [ ] 由 BioSci 使用合成数据完成一轮业务 UAT 并签收。

### 生产与安全交接

- [ ] 关闭 F04，轮换暴露凭据、清理硬编码配置并恢复邮件 TLS 验证。
- [ ] IT 接入正式发布邮件的发送 worker，完成时效、重试和去重验收。
- [ ] 确认校方账号/SSO 与本地密码恢复的接管安排。
- [ ] 完成 HTTPS、cookie/session、CSRF、导出与敏感字段访问检查。
- [ ] 确认数据保留和删除策略、附件和数据库备份、恢复目标及负责人。
- [ ] 留存正式可访问性检查证据。
- [ ] 接管方完成恢复演练和升级/回滚演练。

### 文档与项目收尾

- [x] 建立本报告的需求对照、已知问题和结项清单。
- [x] 保留 IT 邮件待办，链接到独立交接文档。
- [ ] 更新管理员指南、旧手册截图与流程，消除 F11。
- [ ] 补数据字典、当前 ERD、状态与权限矩阵、API/CSV 契约。
- [ ] 记录 sponsor 对范围变更、已知限制及延期项的批准。
- [ ] 选定交付 commit/tag，发布当前 README 和侧栏改动，核对两个 remote。
- [ ] 完成第三方许可证/素材记录、维护责任和长期支持安排。
- [ ] 完成最终演示、培训和知识转移。
- [ ] 签署交付清单、验收记录与接管确认。

## 6. 本次自检方法与边界

已读取项目书全文，核对当前源码、路由、数据库迁移、角色和文档。使用 TestDataFactory 合成内存数据复现 F01、F03 和 F05，未读取或修改真实学生数据。复现结果为 direct export rows = 0、accepted ledger rows = 1、Overview 仍按 Job.positions 报原空缺、invalid course owner accepted = true。

本次重新执行的结果如下。

| 检查 | 结果 | 证据 |
| --- | --- | --- |
| 非 PostgreSQL Java 回归 | 417 通过，失败/错误/跳过均为 0 | Maven test，排除 PostgresStoreTest |
| PostgreSQL 集成 | 24 通过，失败/错误/跳过均为 0 | 独立 tamo_closing_audit_test 数据库，每项隔离 schema |
| 前端回归 | 54 通过，失败/跳过均为 0 | Node test 与真实 Chromium 页面夹具 |
| 问题复现 | F01/F03/F05 复现成功 | 合成内存数据，正式分配 1 条而 selections CSV 为 0 行 |
| Git diff 空白检查 | 通过 | git diff --check |

命令如下。

```bash
mvn -o -f backend/pom.xml '-Dtest=*,!PostgresStoreTest' test
TAMO_TEST_DB_URL=jdbc:postgresql://127.0.0.1:5433/tamo_closing_audit_test   mvn -o -f backend/pom.xml -Dtest=PostgresStoreTest test
# 使用当前环境的 Playwright 模块和 Chromium 路径设置后运行
node --test tests/frontend/*.test.cjs
```

测试结果为本次本地版本的证据。此前测试套件未覆盖 F01/F03/F05 的这组输入，所以测试全部通过与这些缺口同时存在。自动测试不替代 sponsor UAT、真实邮件送达、实际生产恢复或全站可访问性验收。本次仅交付审查与 checklist，业务修复仍需按问题清单落实。
