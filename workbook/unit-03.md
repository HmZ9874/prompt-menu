<a id="toc"></a>

# 分区练习与选词 · Unit exercises and term picker　3 / 20

[项目 · Labs](LABS.md)　·　[总索引 · Index](LAB-INDEX.md)　·　[上一卷 · Previous](unit-02.md)　·　[下一卷 · Next](unit-04.md)

[代码审查与重构 · Code reviews and refactoring](#k06-11)　·　[测试设计与回归用例 · Test planning and regression suites](#k06-12)　·　[Git 协作与版本发布 · Git workflows and releases](#k06-13)　·　[开发文档与接口示例 · Developer docs and API examples](#k06-14)　·　[多文件数据清洗 · Cleaning data across files](#k06-15)　·　[电子表格自动化 · Spreadsheet automation](#k06-16)　·　[旧系统升级与兼容性 · Legacy modernization and compatibility](#k06-17)　·　[个人日程与时间分配 · Personal scheduling](#k07-01)　·　[目标拆解与习惯跟踪 · Goals and habit tracking](#k07-02)　·　[重大选择与取舍 · Personal decision trade-offs](#k07-03)　·　[出行行李与行前核对 · Packing and departure checks](#k07-04)　·　[亲子与无障碍旅行 · Family and accessible trips](#k07-05)　·　[自驾路线与停靠计划 · Road trips and stops](#k07-06)　·　[证件与办事材料整理 · Personal paperwork checklists](#k07-07)　·　[搬家与物品清单 · Moving inventories](#k07-08)　·　[维修还是换新 · Repair or replace](#k07-09)　·　[二手物品交易 · Secondhand buying and selling](#k07-10)　·　[退换货与消费申诉 · Returns and complaints](#k07-11)　·　[礼物挑选与祝福 · Gift selection and notes](#k07-12)　·　[个人纪念日安排 · Celebrations and anniversaries](#k07-13)　·　[家庭物资盘点 · Household supplies](#k07-14)　·　[照片与家庭档案整理 · Family photos and archives](#k07-15)　·　[数字订阅与续费管理 · Subscriptions and renewals](#k07-16)　·　[让 AI 反问并帮我选 · Guided prompting through questions](#k08-01)　·　[模糊需求变任务说明 · Turning vague goals into briefs](#k08-02)　·　[按任务选择模型与工具 · Matching tools to tasks](#k08-03)　·　[准备背景与参考材料 · Context and reference packs](#k08-04)　·　[指定受众与角色边界 · Audience and role boundaries](#k08-05)　·　[用示例和反例描述标准 · Examples and counterexamples](#k08-06)　·　[拆解长任务与检查点 · Task breakdown and checkpoints](#k08-07)　·　[处理互相冲突的要求 · Resolving conflicting constraints](#k08-08)　·　[指定表格、清单与 JSON 输出 · Tables, checklists and JSON output](#k08-09)　·　[对比两版结果与修改 · Comparing and revising outputs](#k08-10)　·　[分析提示词失效原因 · Diagnosing failed prompts](#k08-11)　·　[多轮对话与上下文交接 · Conversation handoffs](#k08-12)　·　[提示词模板与版本管理 · Prompt templates and versioning](#k08-13)　·　[识别不确定回答与编造 · Detecting unsupported answers](#k08-14)　·　[隐私脱敏与上传前检查 · Redaction before upload](#k08-15)　·　[带出处的专题调研 · Sourced research briefs](#k09-01)　·　[关键词扩展与检索策略 · Search query design](#k09-02)　·　[追溯原始出处 · Tracing original sources](#k09-03)　·　[交叉核验多个来源 · Cross-checking sources](#k09-04)　·　[时效、版本与地域核查 · Date, version and region checks](#k09-05)　·　[统计口径冲突排查 · Reconciling conflicting metrics](#k09-06)　·　[引文与上下文核对 · Verifying quotations in context](#k09-07)　·　[图片与视频来源核对 · Media provenance checks](#k09-08)　·　[拆分观点、证据与推断 · Claims, evidence and inferences](#k09-09)　·　[行业动态追踪 · Industry monitoring](#k09-10)

<a id="k06-11"></a>

## 06.11　代码审查与重构 · Code reviews and refactoring

[原课示范 · Original exercise](studio-06.md#t06-11)　·　[本卷目录 · Contents](#toc)

对超过阈值的函数拆成小函数降低分支

Split functions exceeding thresholds into smaller ones

**检查材料 · Evidence**　新增独立判断分支数 · new independent branches

**本题重点 · Key decision**　[圈复杂度 · Cyclomatic complexity](atlas-13.md#k06-11)

**同组术语 · Related terms**　[入口点 · Entry point](atlas-13.md#k06-01)　·　[时间复杂度 · Time complexity](atlas-13.md#k06-02)　·　[幂等性 · Idempotency](atlas-13.md#k06-04)　·　[外键约束 · Foreign key constraint](atlas-13.md#k06-08)　·　[边界条件 · Edge case](atlas-13.md#k06-12)　·　[脏数据标记 · Dirty flag](atlas-13.md#k06-15)　·　[语义化版本 · Semantic versioning](atlas-13.md#k06-13)　·　[契约测试 · Contract test](atlas-13.md#k06-14)　·　[向后兼容 · Backward compatibility](atlas-13.md#k06-17)

**术语辨析 · Compare terms**　[闭包 · Closure](atlas-21.md#kx06-2a)　·　[柯里化 · Currying](atlas-21.md#kx06-2b)　·　[尾沿防抖 · Trailing debounce](atlas-21.md#kx06-3a)　·　[节流 · Throttle](atlas-21.md#kx06-3b)　·　[乐观锁 · Optimistic locking](atlas-21.md#kx06-4a)　·　[悲观锁 · Pessimistic locking](atlas-21.md#kx06-4b)　·　[左连接 · Left join](atlas-21.md#kx06-5a)　·　[反连接 · Anti-join](atlas-21.md#kx06-5b)

**工程交付 · Software delivery**　[纵向切片 · Vertical slice](atlas-07.md#ko16-4)　·　[可撤销操作 · Undoable action](atlas-07.md#ko16-9)　·　[验收测试 · Acceptance testing](atlas-07.md#ko16-10)　·　[范围裁剪 · Scope reduction](atlas-07.md#ko16-11)　·　[降级方案 · Graceful degradation](atlas-07.md#ko16-16)　·　[状态一致性 · State consistency](atlas-07.md#ko16-17)　·　[边界值分析 · Boundary value analysis](atlas-07.md#ko16-18)　·　[最小可行产品 · Minimum viable product · MVP](atlas-07.md#ko16-21)　·　[测试用例 · Test case](atlas-07.md#ko16-27)　·　[纯函数 · Pure function](atlas-07.md#ko16-28)　·　[幂等性 · Idempotence](atlas-07.md#ko16-29)　·　[时间复杂度 · Time complexity](atlas-07.md#ko16-32)　·　[用户故事 · User story](atlas-07.md#ko16-33)　·　[状态机 · State machine](atlas-07.md#ko16-64)　·　[异常传播 · Error propagation](atlas-07.md#ko16-65)　·　[单元测试 · Unit test](atlas-07.md#ko16-66)　·　[集成测试 · Integration test](atlas-07.md#ko16-67)　·　[端到端测试 · End-to-end test](atlas-07.md#ko16-68)　·　[测试替身 · Test double](atlas-07.md#ko16-69)　·　[依赖注入 · Dependency injection](atlas-07.md#ko16-70)　·　[重构 · Refactoring](atlas-07.md#ko16-71)　·　[空间复杂度 · Space complexity](atlas-07.md#ko16-72)　·　[回归测试 · Regression testing](atlas-07.md#ko17-9)　·　[测试夹具 · Test fixture](atlas-07.md#ko17-26)　·　[回滚 · Rollback](atlas-07.md#ko17-27)　·　[前置条件 · Precondition](atlas-07.md#ko17-28)　·　[清理阶段 · Teardown](atlas-08.md#ko17-71)　·　[取余 · Remainder](atlas-07.md#ko16-24)

**复现与验证 · Reproducible tests**　[逻辑错误 · Logic error](atlas-07.md#ko17-3)　·　[实际行为 · Actual behavior](atlas-07.md#ko17-4)　·　[最小可复现示例 · Minimal reproducible example · MRE](atlas-07.md#ko17-6)　·　[输入歧义 · Ambiguous input](atlas-07.md#ko17-7)　·　[输入校验 · Input validation](atlas-07.md#ko17-8)　·　[复现步骤 · Steps to reproduce](atlas-07.md#ko17-10)　·　[假设检验 · Hypothesis testing in debugging](atlas-07.md#ko17-11)　·　[堆栈回溯 · Traceback](atlas-07.md#ko17-12)　·　[快速失败 · Fail fast](atlas-07.md#ko17-16)　·　[不变量 · Invariant](atlas-07.md#ko17-20)　·　[断言 · Assertion](atlas-07.md#ko17-31)　·　[二分定位 · Bisection](atlas-08.md#ko17-63)　·　[差分测试 · Differential testing](atlas-08.md#ko17-64)　·　[最小失败输入 · Minimal failing input](atlas-08.md#ko17-65)　·　[偏一错误 · Off-by-one error](atlas-08.md#ko17-66)　·　[橡皮鸭调试 · Rubber duck debugging](atlas-08.md#ko17-67)　·　[偶发失败 · Flaky test](atlas-08.md#ko17-68)　·　[共享可变状态 · Shared mutable state](atlas-08.md#ko17-69)　·　[测试隔离 · Test isolation](atlas-08.md#ko17-70)　·　[版本锁定 · Version pinning](atlas-08.md#ko17-72)　·　[随机种子 · Random seed](atlas-08.md#ko17-73)　·　[超时 · Timeout](atlas-08.md#ko17-74)　·　[根因分析 · Root cause analysis](atlas-08.md#ko17-75)

**数据结构 · Data structures**　[类型转换 · Type conversion](atlas-07.md#ko16-3)　·　[本地持久化 · Local persistence](atlas-07.md#ko16-15)　·　[内存状态 · In-memory state](atlas-07.md#ko16-25)　·　[数据模型 · Data model](atlas-07.md#ko16-45)　·　[唯一标识符 · Unique identifier](atlas-07.md#ko16-46)　·　[数组 · Array](atlas-07.md#ko16-47)　·　[对象 · Object](atlas-07.md#ko16-48)　·　[映射表 · Map](atlas-07.md#ko16-49)　·　[集合 · Set](atlas-07.md#ko16-50)　·　[不可变更新 · Immutable update](atlas-07.md#ko16-51)　·　[派生状态 · Derived state](atlas-07.md#ko16-52)　·　[序列化 · Serialization](atlas-07.md#ko16-53)　·　[反序列化 · Deserialization](atlas-07.md#ko16-54)

<a id="k06-12"></a>

## 06.12　测试设计与回归用例 · Test planning and regression suites

[原课示范 · Original exercise](studio-06.md#t06-12)　·　[本卷目录 · Contents](#toc)

为空列表和单元素各写一条断言

Write assertions for empty list and single element

**检查材料 · Evidence**　空输入的预期返回值 · expected empty result

**本题重点 · Key decision**　[边界条件 · Edge case](atlas-13.md#k06-12)

**同组术语 · Related terms**　[入口点 · Entry point](atlas-13.md#k06-01)　·　[时间复杂度 · Time complexity](atlas-13.md#k06-02)　·　[幂等性 · Idempotency](atlas-13.md#k06-04)　·　[外键约束 · Foreign key constraint](atlas-13.md#k06-08)　·　[圈复杂度 · Cyclomatic complexity](atlas-13.md#k06-11)　·　[脏数据标记 · Dirty flag](atlas-13.md#k06-15)　·　[语义化版本 · Semantic versioning](atlas-13.md#k06-13)　·　[契约测试 · Contract test](atlas-13.md#k06-14)　·　[向后兼容 · Backward compatibility](atlas-13.md#k06-17)

**术语辨析 · Compare terms**　[闭包 · Closure](atlas-21.md#kx06-2a)　·　[柯里化 · Currying](atlas-21.md#kx06-2b)　·　[尾沿防抖 · Trailing debounce](atlas-21.md#kx06-3a)　·　[节流 · Throttle](atlas-21.md#kx06-3b)　·　[乐观锁 · Optimistic locking](atlas-21.md#kx06-4a)　·　[悲观锁 · Pessimistic locking](atlas-21.md#kx06-4b)　·　[左连接 · Left join](atlas-21.md#kx06-5a)　·　[反连接 · Anti-join](atlas-21.md#kx06-5b)

**复现与验证 · Reproducible tests**　[逻辑错误 · Logic error](atlas-07.md#ko17-3)　·　[实际行为 · Actual behavior](atlas-07.md#ko17-4)　·　[最小可复现示例 · Minimal reproducible example · MRE](atlas-07.md#ko17-6)　·　[输入歧义 · Ambiguous input](atlas-07.md#ko17-7)　·　[输入校验 · Input validation](atlas-07.md#ko17-8)　·　[回归测试 · Regression testing](atlas-07.md#ko17-9)　·　[复现步骤 · Steps to reproduce](atlas-07.md#ko17-10)　·　[假设检验 · Hypothesis testing in debugging](atlas-07.md#ko17-11)　·　[堆栈回溯 · Traceback](atlas-07.md#ko17-12)　·　[快速失败 · Fail fast](atlas-07.md#ko17-16)　·　[不变量 · Invariant](atlas-07.md#ko17-20)　·　[测试夹具 · Test fixture](atlas-07.md#ko17-26)　·　[回滚 · Rollback](atlas-07.md#ko17-27)　·　[前置条件 · Precondition](atlas-07.md#ko17-28)　·　[断言 · Assertion](atlas-07.md#ko17-31)　·　[二分定位 · Bisection](atlas-08.md#ko17-63)　·　[差分测试 · Differential testing](atlas-08.md#ko17-64)　·　[最小失败输入 · Minimal failing input](atlas-08.md#ko17-65)　·　[偏一错误 · Off-by-one error](atlas-08.md#ko17-66)　·　[橡皮鸭调试 · Rubber duck debugging](atlas-08.md#ko17-67)　·　[偶发失败 · Flaky test](atlas-08.md#ko17-68)　·　[共享可变状态 · Shared mutable state](atlas-08.md#ko17-69)　·　[测试隔离 · Test isolation](atlas-08.md#ko17-70)　·　[清理阶段 · Teardown](atlas-08.md#ko17-71)　·　[版本锁定 · Version pinning](atlas-08.md#ko17-72)　·　[随机种子 · Random seed](atlas-08.md#ko17-73)　·　[超时 · Timeout](atlas-08.md#ko17-74)　·　[根因分析 · Root cause analysis](atlas-08.md#ko17-75)　·　[验收测试 · Acceptance testing](atlas-07.md#ko16-10)　·　[边界值分析 · Boundary value analysis](atlas-07.md#ko16-18)　·　[测试用例 · Test case](atlas-07.md#ko16-27)　·　[单元测试 · Unit test](atlas-07.md#ko16-66)　·　[集成测试 · Integration test](atlas-07.md#ko16-67)　·　[端到端测试 · End-to-end test](atlas-07.md#ko16-68)　·　[测试替身 · Test double](atlas-07.md#ko16-69)

**报错定位 · Debugging**　[运行环境 · Runtime environment](atlas-07.md#ko17-1)　·　[异常 · Exception](atlas-07.md#ko17-2)　·　[调用栈 · Call stack](atlas-07.md#ko17-5)　·　[路径解析 · Path resolution](atlas-07.md#ko17-13)　·　[文件扩展名 · File extension](atlas-07.md#ko17-14)　·　[显式参数 · Explicit argument](atlas-07.md#ko17-15)　·　[生命周期 · Lifecycle](atlas-07.md#ko17-18)　·　[事件监听器 · Event listener](atlas-07.md#ko17-19)　·　[错误消息 · Error message](atlas-07.md#ko17-21)　·　[调用点 · Call site](atlas-07.md#ko17-22)　·　[相对路径 · Relative path](atlas-07.md#ko17-23)　·　[异常处理 · Exception handling](atlas-07.md#ko17-25)　·　[资源释放 · Resource cleanup](atlas-07.md#ko17-32)　·　[断点 · Breakpoint](atlas-08.md#ko17-56)　·　[条件断点 · Conditional breakpoint](atlas-08.md#ko17-57)　·　[单步进入 · Step into](atlas-08.md#ko17-58)　·　[单步跳过 · Step over](atlas-08.md#ko17-59)　·　[监视表达式 · Watch expression](atlas-08.md#ko17-60)　·　[日志级别 · Log level](atlas-08.md#ko17-61)　·　[结构化日志 · Structured logging](atlas-08.md#ko17-62)　·　[工作目录 · Working directory](atlas-07.md#ko17-17)

**工程交付 · Software delivery**　[纵向切片 · Vertical slice](atlas-07.md#ko16-4)　·　[可撤销操作 · Undoable action](atlas-07.md#ko16-9)　·　[范围裁剪 · Scope reduction](atlas-07.md#ko16-11)　·　[降级方案 · Graceful degradation](atlas-07.md#ko16-16)　·　[状态一致性 · State consistency](atlas-07.md#ko16-17)　·　[最小可行产品 · Minimum viable product · MVP](atlas-07.md#ko16-21)　·　[纯函数 · Pure function](atlas-07.md#ko16-28)　·　[幂等性 · Idempotence](atlas-07.md#ko16-29)　·　[时间复杂度 · Time complexity](atlas-07.md#ko16-32)　·　[用户故事 · User story](atlas-07.md#ko16-33)　·　[状态机 · State machine](atlas-07.md#ko16-64)　·　[异常传播 · Error propagation](atlas-07.md#ko16-65)　·　[依赖注入 · Dependency injection](atlas-07.md#ko16-70)　·　[重构 · Refactoring](atlas-07.md#ko16-71)　·　[空间复杂度 · Space complexity](atlas-07.md#ko16-72)　·　[取余 · Remainder](atlas-07.md#ko16-24)

<a id="k06-13"></a>

## 06.13　Git 协作与版本发布 · Git workflows and releases

[原课示范 · Original exercise](studio-06.md#t06-13)　·　[本卷目录 · Contents](#toc)

破坏 API 时升主版本号并更新 CHANGELOG

Bump major version and update CHANGELOG on breaking API

**检查材料 · Evidence**　受影响的调用方字段 · affected client field

**本题重点 · Key decision**　[语义化版本 · Semantic versioning](atlas-13.md#k06-13)

**同组术语 · Related terms**　[响应式断点 · Responsive breakpoint](atlas-13.md#k06-03)　·　[幂等性 · Idempotency](atlas-13.md#k06-04)　·　[生命周期钩子 · Lifecycle hook](atlas-13.md#k06-05)　·　[运行时依赖 · Runtime dependency](atlas-13.md#k06-06)　·　[最小权限原则 · Least privilege](atlas-13.md#k06-07)　·　[契约测试 · Contract test](atlas-13.md#k06-14)　·　[向后兼容 · Backward compatibility](atlas-13.md#k06-17)　·　[圈复杂度 · Cyclomatic complexity](atlas-13.md#k06-11)　·　[边界条件 · Edge case](atlas-13.md#k06-12)

**术语辨析 · Compare terms**　[闭包 · Closure](atlas-21.md#kx06-2a)　·　[柯里化 · Currying](atlas-21.md#kx06-2b)　·　[尾沿防抖 · Trailing debounce](atlas-21.md#kx06-3a)　·　[节流 · Throttle](atlas-21.md#kx06-3b)　·　[乐观锁 · Optimistic locking](atlas-21.md#kx06-4a)　·　[悲观锁 · Pessimistic locking](atlas-21.md#kx06-4b)　·　[左连接 · Left join](atlas-21.md#kx06-5a)　·　[反连接 · Anti-join](atlas-21.md#kx06-5b)

**工程交付 · Software delivery**　[纵向切片 · Vertical slice](atlas-07.md#ko16-4)　·　[可撤销操作 · Undoable action](atlas-07.md#ko16-9)　·　[验收测试 · Acceptance testing](atlas-07.md#ko16-10)　·　[范围裁剪 · Scope reduction](atlas-07.md#ko16-11)　·　[降级方案 · Graceful degradation](atlas-07.md#ko16-16)　·　[状态一致性 · State consistency](atlas-07.md#ko16-17)　·　[边界值分析 · Boundary value analysis](atlas-07.md#ko16-18)　·　[最小可行产品 · Minimum viable product · MVP](atlas-07.md#ko16-21)　·　[测试用例 · Test case](atlas-07.md#ko16-27)　·　[纯函数 · Pure function](atlas-07.md#ko16-28)　·　[幂等性 · Idempotence](atlas-07.md#ko16-29)　·　[时间复杂度 · Time complexity](atlas-07.md#ko16-32)　·　[用户故事 · User story](atlas-07.md#ko16-33)　·　[状态机 · State machine](atlas-07.md#ko16-64)　·　[异常传播 · Error propagation](atlas-07.md#ko16-65)　·　[单元测试 · Unit test](atlas-07.md#ko16-66)　·　[集成测试 · Integration test](atlas-07.md#ko16-67)　·　[端到端测试 · End-to-end test](atlas-07.md#ko16-68)　·　[测试替身 · Test double](atlas-07.md#ko16-69)　·　[依赖注入 · Dependency injection](atlas-07.md#ko16-70)　·　[重构 · Refactoring](atlas-07.md#ko16-71)　·　[空间复杂度 · Space complexity](atlas-07.md#ko16-72)　·　[回归测试 · Regression testing](atlas-07.md#ko17-9)　·　[测试夹具 · Test fixture](atlas-07.md#ko17-26)　·　[回滚 · Rollback](atlas-07.md#ko17-27)　·　[前置条件 · Precondition](atlas-07.md#ko17-28)　·　[清理阶段 · Teardown](atlas-08.md#ko17-71)　·　[取余 · Remainder](atlas-07.md#ko16-24)

**交接与责任 · Handoffs**　[交接记录 · Handoff note](atlas-03.md#ko7-1)　·　[完成定义 · Definition of done](atlas-03.md#ko7-5)　·　[授权范围 · Scope of authority](atlas-03.md#ko7-9)　·　[可追溯性 · Traceability](atlas-03.md#ko7-10)　·　[状态更新 · Status update](atlas-03.md#ko7-11)　·　[外部依赖 · External dependency](atlas-03.md#ko7-17)　·　[阻塞项 · Blocker](atlas-03.md#ko7-19)　·　[变更记录 · Change log](atlas-03.md#ko7-20)　·　[利益相关方 · Stakeholder](atlas-03.md#ko7-21)　·　[交付物 · Deliverable](atlas-03.md#ko7-22)　·　[决策人 · Decision maker](atlas-03.md#ko7-26)　·　[行动项 · Action item](atlas-03.md#ko7-27)　·　[里程碑 · Milestone](atlas-03.md#ko7-30)　·　[剩余工作量 · Remaining work](atlas-03.md#ko7-31)　·　[升级机制 · Escalation path](atlas-03.md#ko7-32)　·　[问题日志 · Issue log](atlas-03.md#ko7-54)　·　[决策日志 · Decision log](atlas-03.md#ko7-59)　·　[责任分配矩阵 · RACI matrix](atlas-03.md#ko7-60)　·　[关键依赖 · Critical dependency](atlas-03.md#ko7-61)　·　[上下文恢复 · Context recap](atlas-04.md#ko9-56)　·　[闭环沟通 · Closed-loop communication](atlas-04.md#ko9-57)　·　[行动摘要 · Action recap](atlas-04.md#ko9-58)　·　[响应时限 · Response time](atlas-04.md#ko9-59)　·　[升级沟通 · Escalation](atlas-04.md#ko9-60)

**复现与验证 · Reproducible tests**　[逻辑错误 · Logic error](atlas-07.md#ko17-3)　·　[实际行为 · Actual behavior](atlas-07.md#ko17-4)　·　[最小可复现示例 · Minimal reproducible example · MRE](atlas-07.md#ko17-6)　·　[输入歧义 · Ambiguous input](atlas-07.md#ko17-7)　·　[输入校验 · Input validation](atlas-07.md#ko17-8)　·　[复现步骤 · Steps to reproduce](atlas-07.md#ko17-10)　·　[假设检验 · Hypothesis testing in debugging](atlas-07.md#ko17-11)　·　[堆栈回溯 · Traceback](atlas-07.md#ko17-12)　·　[快速失败 · Fail fast](atlas-07.md#ko17-16)　·　[不变量 · Invariant](atlas-07.md#ko17-20)　·　[断言 · Assertion](atlas-07.md#ko17-31)　·　[二分定位 · Bisection](atlas-08.md#ko17-63)　·　[差分测试 · Differential testing](atlas-08.md#ko17-64)　·　[最小失败输入 · Minimal failing input](atlas-08.md#ko17-65)　·　[偏一错误 · Off-by-one error](atlas-08.md#ko17-66)　·　[橡皮鸭调试 · Rubber duck debugging](atlas-08.md#ko17-67)　·　[偶发失败 · Flaky test](atlas-08.md#ko17-68)　·　[共享可变状态 · Shared mutable state](atlas-08.md#ko17-69)　·　[测试隔离 · Test isolation](atlas-08.md#ko17-70)　·　[版本锁定 · Version pinning](atlas-08.md#ko17-72)　·　[随机种子 · Random seed](atlas-08.md#ko17-73)　·　[超时 · Timeout](atlas-08.md#ko17-74)　·　[根因分析 · Root cause analysis](atlas-08.md#ko17-75)

<a id="k06-14"></a>

## 06.14　开发文档与接口示例 · Developer docs and API examples

[原课示范 · Original exercise](studio-06.md#t06-14)　·　[本卷目录 · Contents](#toc)

用 OpenAPI 规范生成客户端桩做集成校验

Generate client stubs from OpenAPI spec for integration checks

**检查材料 · Evidence**　空值下消费方预期 · consumer expectation for null

**本题重点 · Key decision**　[契约测试 · Contract test](atlas-13.md#k06-14)

**同组术语 · Related terms**　[响应式断点 · Responsive breakpoint](atlas-13.md#k06-03)　·　[幂等性 · Idempotency](atlas-13.md#k06-04)　·　[生命周期钩子 · Lifecycle hook](atlas-13.md#k06-05)　·　[运行时依赖 · Runtime dependency](atlas-13.md#k06-06)　·　[最小权限原则 · Least privilege](atlas-13.md#k06-07)　·　[语义化版本 · Semantic versioning](atlas-13.md#k06-13)　·　[向后兼容 · Backward compatibility](atlas-13.md#k06-17)　·　[圈复杂度 · Cyclomatic complexity](atlas-13.md#k06-11)　·　[边界条件 · Edge case](atlas-13.md#k06-12)

**术语辨析 · Compare terms**　[闭包 · Closure](atlas-21.md#kx06-2a)　·　[柯里化 · Currying](atlas-21.md#kx06-2b)　·　[尾沿防抖 · Trailing debounce](atlas-21.md#kx06-3a)　·　[节流 · Throttle](atlas-21.md#kx06-3b)　·　[乐观锁 · Optimistic locking](atlas-21.md#kx06-4a)　·　[悲观锁 · Pessimistic locking](atlas-21.md#kx06-4b)　·　[左连接 · Left join](atlas-21.md#kx06-5a)　·　[反连接 · Anti-join](atlas-21.md#kx06-5b)

**写作结构 · Writing structure**　[说明文 · Expository writing](atlas-01.md#ko4-1)　·　[读者分析 · Audience analysis](atlas-01.md#ko4-4)　·　[中心论点 · Thesis statement](atlas-01.md#ko4-5)　·　[导语 · Lead · lede](atlas-01.md#ko4-6)　·　[过渡句 · Transition](atlas-01.md#ko4-7)　·　[句子节奏 · Sentence rhythm](atlas-01.md#ko4-9)　·　[反向提纲 · Reverse outline](atlas-01.md#ko4-10)　·　[受众转换 · Audience adaptation](atlas-01.md#ko4-11)　·　[价值主张 · Value proposition](atlas-01.md#ko4-12)　·　[删冗 · Trimming redundancy](atlas-01.md#ko4-13)　·　[倒金字塔 · Inverted pyramid](atlas-01.md#ko4-14)　·　[标题准确性 · Headline accuracy](atlas-02.md#ko4-18)　·　[目标读者 · Target audience](atlas-02.md#ko4-21)　·　[悬念式开头 · Curiosity lead](atlas-02.md#ko4-23)　·　[主题句 · Topic sentence](atlas-02.md#ko4-24)　·　[首尾呼应 · Circular structure](atlas-02.md#ko4-27)　·　[平行结构 · Parallelism](atlas-02.md#ko4-31)　·　[小标题 · Subheading](atlas-02.md#ko4-32)

**工程交付 · Software delivery**　[纵向切片 · Vertical slice](atlas-07.md#ko16-4)　·　[可撤销操作 · Undoable action](atlas-07.md#ko16-9)　·　[验收测试 · Acceptance testing](atlas-07.md#ko16-10)　·　[范围裁剪 · Scope reduction](atlas-07.md#ko16-11)　·　[降级方案 · Graceful degradation](atlas-07.md#ko16-16)　·　[状态一致性 · State consistency](atlas-07.md#ko16-17)　·　[边界值分析 · Boundary value analysis](atlas-07.md#ko16-18)　·　[最小可行产品 · Minimum viable product · MVP](atlas-07.md#ko16-21)　·　[测试用例 · Test case](atlas-07.md#ko16-27)　·　[纯函数 · Pure function](atlas-07.md#ko16-28)　·　[幂等性 · Idempotence](atlas-07.md#ko16-29)　·　[时间复杂度 · Time complexity](atlas-07.md#ko16-32)　·　[用户故事 · User story](atlas-07.md#ko16-33)　·　[状态机 · State machine](atlas-07.md#ko16-64)　·　[异常传播 · Error propagation](atlas-07.md#ko16-65)　·　[单元测试 · Unit test](atlas-07.md#ko16-66)　·　[集成测试 · Integration test](atlas-07.md#ko16-67)　·　[端到端测试 · End-to-end test](atlas-07.md#ko16-68)　·　[测试替身 · Test double](atlas-07.md#ko16-69)　·　[依赖注入 · Dependency injection](atlas-07.md#ko16-70)　·　[重构 · Refactoring](atlas-07.md#ko16-71)　·　[空间复杂度 · Space complexity](atlas-07.md#ko16-72)　·　[回归测试 · Regression testing](atlas-07.md#ko17-9)　·　[测试夹具 · Test fixture](atlas-07.md#ko17-26)　·　[回滚 · Rollback](atlas-07.md#ko17-27)　·　[前置条件 · Precondition](atlas-07.md#ko17-28)　·　[清理阶段 · Teardown](atlas-08.md#ko17-71)　·　[取余 · Remainder](atlas-07.md#ko16-24)

**输入与校验 · Input validation**　[表单重置 · Form reset](atlas-07.md#ko16-1)　·　[输入规范化 · Input normalization](atlas-07.md#ko16-2)　·　[类型转换 · Type conversion](atlas-07.md#ko16-3)　·　[换行符 · Line ending](atlas-07.md#ko16-5)　·　[数据最小化 · Data minimization](atlas-07.md#ko16-8)　·　[分隔符 · Delimiter](atlas-07.md#ko16-12)　·　[前导零填充 · Zero padding](atlas-07.md#ko16-14)　·　[空值校验 · Missing input validation](atlas-07.md#ko16-19)　·　[空白字符 · Whitespace](atlas-07.md#ko16-22)　·　[数据模型 · Data model](atlas-07.md#ko16-45)　·　[唯一标识符 · Unique identifier](atlas-07.md#ko16-46)　·　[序列化 · Serialization](atlas-07.md#ko16-53)　·　[反序列化 · Deserialization](atlas-07.md#ko16-54)　·　[输入歧义 · Ambiguous input](atlas-07.md#ko17-7)　·　[输入校验 · Input validation](atlas-07.md#ko17-8)　·　[路径解析 · Path resolution](atlas-07.md#ko17-13)　·　[文件扩展名 · File extension](atlas-07.md#ko17-14)　·　[显式参数 · Explicit argument](atlas-07.md#ko17-15)　·　[快速失败 · Fail fast](atlas-07.md#ko17-16)　·　[文件编码 · File encoding](atlas-07.md#ko17-30)

<a id="k06-15"></a>

## 06.15　多文件数据清洗 · Cleaning data across files

[原课示范 · Original exercise](studio-06.md#t06-15)　·　[本卷目录 · Contents](#toc)

按列定义有效范围，保留原值，把超出范围的记录单列复核

Define a valid range per field and preserve original values while flagging exceptions

**检查材料 · Evidence**　原始空白和真零计数 · original blanks and actual zeros

**本题重点 · Key decision**　[脏数据标记 · Dirty flag](atlas-13.md#k06-15)

**同组术语 · Related terms**　[入口点 · Entry point](atlas-13.md#k06-01)　·　[时间复杂度 · Time complexity](atlas-13.md#k06-02)　·　[幂等性 · Idempotency](atlas-13.md#k06-04)　·　[外键约束 · Foreign key constraint](atlas-13.md#k06-08)　·　[圈复杂度 · Cyclomatic complexity](atlas-13.md#k06-11)　·　[边界条件 · Edge case](atlas-13.md#k06-12)　·　[关联基数 · Join cardinality](atlas-13.md#k06-09)　·　[原子写入 · Atomic write](atlas-13.md#k06-10)　·　[宏录制回放 · Macro replay](atlas-13.md#k06-16)

**术语辨析 · Compare terms**　[闭包 · Closure](atlas-21.md#kx06-2a)　·　[柯里化 · Currying](atlas-21.md#kx06-2b)　·　[尾沿防抖 · Trailing debounce](atlas-21.md#kx06-3a)　·　[节流 · Throttle](atlas-21.md#kx06-3b)　·　[乐观锁 · Optimistic locking](atlas-21.md#kx06-4a)　·　[悲观锁 · Pessimistic locking](atlas-21.md#kx06-4b)　·　[左连接 · Left join](atlas-21.md#kx06-5a)　·　[反连接 · Anti-join](atlas-21.md#kx06-5b)

**数据清洗 · Data cleaning**　[统计粒度 · Granularity](atlas-08.md#ko18-21)　·　[唯一键 · Unique key](atlas-08.md#ko18-22)　·　[长表 · Long format](atlas-08.md#ko18-32)　·　[去除多余空格 · TRIM](atlas-08.md#ko18-75)　·　[清除控制字符 · CLEAN](atlas-08.md#ko18-76)　·　[文本长度 · LEN](atlas-08.md#ko18-77)　·　[左侧截取 · LEFT](atlas-08.md#ko18-78)　·　[右侧截取 · RIGHT](atlas-08.md#ko18-79)　·　[中段截取 · MID](atlas-08.md#ko18-80)　·　[区分大小写定位 · FIND](atlas-08.md#ko18-81)　·　[忽略大小写定位 · SEARCH](atlas-08.md#ko18-82)　·　[按内容替换 · SUBSTITUTE](atlas-08.md#ko18-83)　·　[分列 · TEXTSPLIT](atlas-08.md#ko18-84)　·　[文本合并 · TEXTJOIN](atlas-08.md#ko18-85)　·　[统一大写 · UPPER](atlas-08.md#ko18-86)　·　[精确文本比较 · EXACT](atlas-08.md#ko18-87)　·　[文本转数值 · VALUE](atlas-08.md#ko18-88)　·　[数字格式化 · TEXT](atlas-08.md#ko18-89)　·　[四舍五入 · ROUND](atlas-08.md#ko18-90)　·　[向外舍入 · ROUNDUP](atlas-08.md#ko18-91)　·　[向内舍入 · ROUNDDOWN](atlas-08.md#ko18-92)　·　[条件判断 · IF](atlas-08.md#ko18-93)　·　[多分支判断 · IFS](atlas-08.md#ko18-94)　·　[逻辑与 · AND](atlas-08.md#ko18-95)　·　[逻辑或 · OR](atlas-08.md#ko18-96)　·　[错误处理 · IFERROR](atlas-08.md#ko18-97)　·　[局部命名 · LET](atlas-08.md#ko18-98)　·　[自定义函数 · LAMBDA](atlas-08.md#ko18-99)　·　[数据字典 · Data dictionary](atlas-08.md#ko18-119)　·　[缺失值填补 · Imputation](atlas-08.md#ko18-120)　·　[数据血缘 · Data lineage](atlas-08.md#ko18-121)　·　[宽表 · Wide format](atlas-08.md#ko18-122)　·　[逆透视 · Unpivot](atlas-08.md#ko18-123)　·　[去重 · Deduplication](atlas-03.md#ko7-13)　·　[互斥分类 · Mutually exclusive categories](atlas-03.md#ko7-18)

**数据核对 · Reconciliation**　[对账 · Reconciliation](atlas-08.md#ko18-3)　·　[包含关系 · Subset relationship](atlas-08.md#ko18-5)　·　[零分母 · Zero denominator](atlas-08.md#ko18-6)　·　[分层分析 · Stratified analysis](atlas-08.md#ko18-17)　·　[账面结存 · Book inventory](atlas-08.md#ko18-18)　·　[盘点差异 · Inventory variance](atlas-08.md#ko18-19)　·　[截止测试 · Cutoff testing](atlas-08.md#ko18-20)　·　[列联表 · Contingency table](atlas-08.md#ko18-29)　·　[边际合计 · Marginal total](atlas-08.md#ko18-30)　·　[透视表 · Pivot table](atlas-08.md#ko18-31)　·　[内连接 · Inner join](atlas-08.md#ko18-112)　·　[左连接 · Left join](atlas-08.md#ko18-113)　·　[全外连接 · Full outer join](atlas-08.md#ko18-114)　·　[反连接 · Anti join](atlas-08.md#ko18-115)　·　[一对多 · One-to-many](atlas-08.md#ko18-116)　·　[多对多 · Many-to-many](atlas-08.md#ko18-117)　·　[复合键 · Composite key](atlas-08.md#ko18-118)　·　[行完整性 · Row integrity](atlas-04.md#ko11-12)　·　[冲突消解 · Conflict resolution](atlas-04.md#ko11-13)　·　[缺失值 · Missing value](atlas-05.md#ko11-15)

**查找与匹配 · Lookup and matching**　[横向或纵向查找 · XLOOKUP](atlas-08.md#ko18-59)　·　[纵向查找 · VLOOKUP](atlas-08.md#ko18-60)　·　[索引取值 · INDEX](atlas-08.md#ko18-61)　·　[位置匹配 · MATCH](atlas-08.md#ko18-62)　·　[扩展位置匹配 · XMATCH](atlas-08.md#ko18-63)　·　[筛选函数 · FILTER](atlas-08.md#ko18-64)　·　[去重函数 · UNIQUE](atlas-08.md#ko18-65)　·　[排序函数 · SORT](atlas-08.md#ko18-66)　·　[按数组排序 · SORTBY](atlas-08.md#ko18-67)　·　[选列 · CHOOSECOLS](atlas-08.md#ko18-68)　·　[取行 · TAKE](atlas-08.md#ko18-69)　·　[舍弃行列 · DROP](atlas-08.md#ko18-70)　·　[纵向堆叠 · VSTACK](atlas-08.md#ko18-71)　·　[横向堆叠 · HSTACK](atlas-08.md#ko18-72)　·　[计行 · ROWS](atlas-08.md#ko18-73)　·　[查无匹配处理 · IFNA](atlas-08.md#ko18-74)

**输入与校验 · Input validation**　[表单重置 · Form reset](atlas-07.md#ko16-1)　·　[输入规范化 · Input normalization](atlas-07.md#ko16-2)　·　[类型转换 · Type conversion](atlas-07.md#ko16-3)　·　[换行符 · Line ending](atlas-07.md#ko16-5)　·　[数据最小化 · Data minimization](atlas-07.md#ko16-8)　·　[分隔符 · Delimiter](atlas-07.md#ko16-12)　·　[前导零填充 · Zero padding](atlas-07.md#ko16-14)　·　[边界值分析 · Boundary value analysis](atlas-07.md#ko16-18)　·　[空值校验 · Missing input validation](atlas-07.md#ko16-19)　·　[空白字符 · Whitespace](atlas-07.md#ko16-22)　·　[测试用例 · Test case](atlas-07.md#ko16-27)　·　[数据模型 · Data model](atlas-07.md#ko16-45)　·　[唯一标识符 · Unique identifier](atlas-07.md#ko16-46)　·　[序列化 · Serialization](atlas-07.md#ko16-53)　·　[反序列化 · Deserialization](atlas-07.md#ko16-54)　·　[输入歧义 · Ambiguous input](atlas-07.md#ko17-7)　·　[输入校验 · Input validation](atlas-07.md#ko17-8)　·　[路径解析 · Path resolution](atlas-07.md#ko17-13)　·　[文件扩展名 · File extension](atlas-07.md#ko17-14)　·　[显式参数 · Explicit argument](atlas-07.md#ko17-15)　·　[快速失败 · Fail fast](atlas-07.md#ko17-16)　·　[文件编码 · File encoding](atlas-07.md#ko17-30)

<a id="k06-16"></a>

## 06.16　电子表格自动化 · Spreadsheet automation

[原课示范 · Original exercise](studio-06.md#t06-16)　·　[本卷目录 · Contents](#toc)

在练习副本中记录排序和筛选步骤，检查范围是否覆盖新增行

Record sorting and filtering in a practice copy and verify that new rows are included

**检查材料 · Evidence**　回放后写入的列名 · column names written on replay

**本题重点 · Key decision**　[宏录制回放 · Macro replay](atlas-13.md#k06-16)

**同组术语 · Related terms**　[外键约束 · Foreign key constraint](atlas-13.md#k06-08)　·　[关联基数 · Join cardinality](atlas-13.md#k06-09)　·　[原子写入 · Atomic write](atlas-13.md#k06-10)　·　[脏数据标记 · Dirty flag](atlas-13.md#k06-15)

**术语辨析 · Compare terms**　[闭包 · Closure](atlas-21.md#kx06-2a)　·　[柯里化 · Currying](atlas-21.md#kx06-2b)　·　[尾沿防抖 · Trailing debounce](atlas-21.md#kx06-3a)　·　[节流 · Throttle](atlas-21.md#kx06-3b)　·　[乐观锁 · Optimistic locking](atlas-21.md#kx06-4a)　·　[悲观锁 · Pessimistic locking](atlas-21.md#kx06-4b)　·　[左连接 · Left join](atlas-21.md#kx06-5a)　·　[反连接 · Anti-join](atlas-21.md#kx06-5b)

**电子表格计算 · Spreadsheet formulas**　[零分母 · Zero denominator](atlas-08.md#ko18-6)　·　[加权合并率 · Pooled rate](atlas-08.md#ko18-8)　·　[简单平均 · Simple mean](atlas-08.md#ko18-15)　·　[加权平均 · Weighted average](atlas-08.md#ko18-25)　·　[透视表 · Pivot table](atlas-08.md#ko18-31)　·　[求和 · SUM](atlas-08.md#ko18-33)　·　[均值 · AVERAGE](atlas-08.md#ko18-34)　·　[计数 · COUNT](atlas-08.md#ko18-35)　·　[非空计数 · COUNTA](atlas-08.md#ko18-36)　·　[空白计数 · COUNTBLANK](atlas-08.md#ko18-37)　·　[最大值 · MAX](atlas-08.md#ko18-38)　·　[最小值 · MIN](atlas-08.md#ko18-39)　·　[第K大值 · LARGE](atlas-08.md#ko18-40)　·　[第K小值 · SMALL](atlas-08.md#ko18-41)　·　[中位数函数 · MEDIAN](atlas-08.md#ko18-42)　·　[单众数 · MODE.SNGL](atlas-08.md#ko18-43)　·　[样本标准差 · STDEV.S](atlas-08.md#ko18-44)　·　[总体标准差 · STDEV.P](atlas-08.md#ko18-45)　·　[包含端点的分位数 · PERCENTILE.INC](atlas-08.md#ko18-46)　·　[包含端点的四分位数 · QUARTILE.INC](atlas-08.md#ko18-47)　·　[并列排名 · RANK.EQ](atlas-08.md#ko18-48)　·　[乘积求和 · SUMPRODUCT](atlas-08.md#ko18-49)　·　[条件计数 · COUNTIF](atlas-08.md#ko18-50)　·　[多条件计数 · COUNTIFS](atlas-08.md#ko18-51)　·　[条件求和 · SUMIF](atlas-08.md#ko18-52)　·　[多条件求和 · SUMIFS](atlas-08.md#ko18-53)　·　[条件平均 · AVERAGEIF](atlas-08.md#ko18-54)　·　[多条件平均 · AVERAGEIFS](atlas-08.md#ko18-55)　·　[条件最大值 · MAXIFS](atlas-08.md#ko18-56)　·　[条件最小值 · MINIFS](atlas-08.md#ko18-57)　·　[分类汇总 · SUBTOTAL](atlas-08.md#ko18-58)

**查找与匹配 · Lookup and matching**　[统计粒度 · Granularity](atlas-08.md#ko18-21)　·　[唯一键 · Unique key](atlas-08.md#ko18-22)　·　[横向或纵向查找 · XLOOKUP](atlas-08.md#ko18-59)　·　[纵向查找 · VLOOKUP](atlas-08.md#ko18-60)　·　[索引取值 · INDEX](atlas-08.md#ko18-61)　·　[位置匹配 · MATCH](atlas-08.md#ko18-62)　·　[扩展位置匹配 · XMATCH](atlas-08.md#ko18-63)　·　[筛选函数 · FILTER](atlas-08.md#ko18-64)　·　[去重函数 · UNIQUE](atlas-08.md#ko18-65)　·　[排序函数 · SORT](atlas-08.md#ko18-66)　·　[按数组排序 · SORTBY](atlas-08.md#ko18-67)　·　[选列 · CHOOSECOLS](atlas-08.md#ko18-68)　·　[取行 · TAKE](atlas-08.md#ko18-69)　·　[舍弃行列 · DROP](atlas-08.md#ko18-70)　·　[纵向堆叠 · VSTACK](atlas-08.md#ko18-71)　·　[横向堆叠 · HSTACK](atlas-08.md#ko18-72)　·　[计行 · ROWS](atlas-08.md#ko18-73)　·　[查无匹配处理 · IFNA](atlas-08.md#ko18-74)　·　[内连接 · Inner join](atlas-08.md#ko18-112)　·　[左连接 · Left join](atlas-08.md#ko18-113)　·　[全外连接 · Full outer join](atlas-08.md#ko18-114)　·　[反连接 · Anti join](atlas-08.md#ko18-115)　·　[一对多 · One-to-many](atlas-08.md#ko18-116)　·　[多对多 · Many-to-many](atlas-08.md#ko18-117)　·　[复合键 · Composite key](atlas-08.md#ko18-118)　·　[数据字典 · Data dictionary](atlas-08.md#ko18-119)

**数据清洗 · Data cleaning**　[长表 · Long format](atlas-08.md#ko18-32)　·　[去除多余空格 · TRIM](atlas-08.md#ko18-75)　·　[清除控制字符 · CLEAN](atlas-08.md#ko18-76)　·　[文本长度 · LEN](atlas-08.md#ko18-77)　·　[左侧截取 · LEFT](atlas-08.md#ko18-78)　·　[右侧截取 · RIGHT](atlas-08.md#ko18-79)　·　[中段截取 · MID](atlas-08.md#ko18-80)　·　[区分大小写定位 · FIND](atlas-08.md#ko18-81)　·　[忽略大小写定位 · SEARCH](atlas-08.md#ko18-82)　·　[按内容替换 · SUBSTITUTE](atlas-08.md#ko18-83)　·　[分列 · TEXTSPLIT](atlas-08.md#ko18-84)　·　[文本合并 · TEXTJOIN](atlas-08.md#ko18-85)　·　[统一大写 · UPPER](atlas-08.md#ko18-86)　·　[精确文本比较 · EXACT](atlas-08.md#ko18-87)　·　[文本转数值 · VALUE](atlas-08.md#ko18-88)　·　[数字格式化 · TEXT](atlas-08.md#ko18-89)　·　[四舍五入 · ROUND](atlas-08.md#ko18-90)　·　[向外舍入 · ROUNDUP](atlas-08.md#ko18-91)　·　[向内舍入 · ROUNDDOWN](atlas-08.md#ko18-92)　·　[条件判断 · IF](atlas-08.md#ko18-93)　·　[多分支判断 · IFS](atlas-08.md#ko18-94)　·　[逻辑与 · AND](atlas-08.md#ko18-95)　·　[逻辑或 · OR](atlas-08.md#ko18-96)　·　[错误处理 · IFERROR](atlas-08.md#ko18-97)　·　[局部命名 · LET](atlas-08.md#ko18-98)　·　[自定义函数 · LAMBDA](atlas-08.md#ko18-99)　·　[缺失值填补 · Imputation](atlas-08.md#ko18-120)　·　[数据血缘 · Data lineage](atlas-08.md#ko18-121)　·　[宽表 · Wide format](atlas-08.md#ko18-122)　·　[逆透视 · Unpivot](atlas-08.md#ko18-123)　·　[去重 · Deduplication](atlas-03.md#ko7-13)　·　[互斥分类 · Mutually exclusive categories](atlas-03.md#ko7-18)

**日期与时间 · Date calculations**　[构造日期 · DATE](atlas-08.md#ko18-100)　·　[提取年份 · YEAR](atlas-08.md#ko18-101)　·　[提取月份 · MONTH](atlas-08.md#ko18-102)　·　[提取日号 · DAY](atlas-08.md#ko18-103)　·　[星期序号 · WEEKDAY](atlas-08.md#ko18-104)　·　[月末日期 · EOMONTH](atlas-08.md#ko18-105)　·　[整月偏移 · EDATE](atlas-08.md#ko18-106)　·　[工作日计数 · NETWORKDAYS](atlas-08.md#ko18-107)　·　[工作日平移 · WORKDAY](atlas-08.md#ko18-108)　·　[相对引用 · Relative reference](atlas-08.md#ko18-109)　·　[绝对引用 · Absolute reference](atlas-08.md#ko18-110)　·　[混合引用 · Mixed reference](atlas-08.md#ko18-111)　·　[时间窗 · Time window](atlas-08.md#ko19-3)　·　[行程时间估算 · Travel time estimation](atlas-08.md#ko19-6)　·　[共同时间窗 · Overlapping availability](atlas-09.md#ko19-11)　·　[逆向排程 · Backward scheduling](atlas-09.md#ko19-17)　·　[时间缓冲 · Time buffer](atlas-09.md#ko19-23)　·　[最迟出发时间 · Latest departure](atlas-09.md#ko19-27)

<a id="k06-17"></a>

## 06.17　旧系统升级与兼容性 · Legacy modernization and compatibility

[原课示范 · Original exercise](studio-06.md#t06-17)　·　[本卷目录 · Contents](#toc)

升级前备份旧配置并跑一遍旧数据导入

Backup old config and rerun legacy data import before upgrade

**检查材料 · Evidence**　旧版载入时的默认行为 · legacy loading defaults

**本题重点 · Key decision**　[向后兼容 · Backward compatibility](atlas-13.md#k06-17)

**同组术语 · Related terms**　[响应式断点 · Responsive breakpoint](atlas-13.md#k06-03)　·　[幂等性 · Idempotency](atlas-13.md#k06-04)　·　[生命周期钩子 · Lifecycle hook](atlas-13.md#k06-05)　·　[运行时依赖 · Runtime dependency](atlas-13.md#k06-06)　·　[最小权限原则 · Least privilege](atlas-13.md#k06-07)　·　[语义化版本 · Semantic versioning](atlas-13.md#k06-13)　·　[契约测试 · Contract test](atlas-13.md#k06-14)　·　[圈复杂度 · Cyclomatic complexity](atlas-13.md#k06-11)　·　[边界条件 · Edge case](atlas-13.md#k06-12)

**术语辨析 · Compare terms**　[闭包 · Closure](atlas-21.md#kx06-2a)　·　[柯里化 · Currying](atlas-21.md#kx06-2b)　·　[尾沿防抖 · Trailing debounce](atlas-21.md#kx06-3a)　·　[节流 · Throttle](atlas-21.md#kx06-3b)　·　[乐观锁 · Optimistic locking](atlas-21.md#kx06-4a)　·　[悲观锁 · Pessimistic locking](atlas-21.md#kx06-4b)　·　[左连接 · Left join](atlas-21.md#kx06-5a)　·　[反连接 · Anti-join](atlas-21.md#kx06-5b)

**工程交付 · Software delivery**　[纵向切片 · Vertical slice](atlas-07.md#ko16-4)　·　[可撤销操作 · Undoable action](atlas-07.md#ko16-9)　·　[验收测试 · Acceptance testing](atlas-07.md#ko16-10)　·　[范围裁剪 · Scope reduction](atlas-07.md#ko16-11)　·　[降级方案 · Graceful degradation](atlas-07.md#ko16-16)　·　[状态一致性 · State consistency](atlas-07.md#ko16-17)　·　[边界值分析 · Boundary value analysis](atlas-07.md#ko16-18)　·　[最小可行产品 · Minimum viable product · MVP](atlas-07.md#ko16-21)　·　[测试用例 · Test case](atlas-07.md#ko16-27)　·　[纯函数 · Pure function](atlas-07.md#ko16-28)　·　[幂等性 · Idempotence](atlas-07.md#ko16-29)　·　[时间复杂度 · Time complexity](atlas-07.md#ko16-32)　·　[用户故事 · User story](atlas-07.md#ko16-33)　·　[状态机 · State machine](atlas-07.md#ko16-64)　·　[异常传播 · Error propagation](atlas-07.md#ko16-65)　·　[单元测试 · Unit test](atlas-07.md#ko16-66)　·　[集成测试 · Integration test](atlas-07.md#ko16-67)　·　[端到端测试 · End-to-end test](atlas-07.md#ko16-68)　·　[测试替身 · Test double](atlas-07.md#ko16-69)　·　[依赖注入 · Dependency injection](atlas-07.md#ko16-70)　·　[重构 · Refactoring](atlas-07.md#ko16-71)　·　[空间复杂度 · Space complexity](atlas-07.md#ko16-72)　·　[回归测试 · Regression testing](atlas-07.md#ko17-9)　·　[测试夹具 · Test fixture](atlas-07.md#ko17-26)　·　[回滚 · Rollback](atlas-07.md#ko17-27)　·　[前置条件 · Precondition](atlas-07.md#ko17-28)　·　[清理阶段 · Teardown](atlas-08.md#ko17-71)　·　[取余 · Remainder](atlas-07.md#ko16-24)

**复现与验证 · Reproducible tests**　[逻辑错误 · Logic error](atlas-07.md#ko17-3)　·　[实际行为 · Actual behavior](atlas-07.md#ko17-4)　·　[最小可复现示例 · Minimal reproducible example · MRE](atlas-07.md#ko17-6)　·　[输入歧义 · Ambiguous input](atlas-07.md#ko17-7)　·　[输入校验 · Input validation](atlas-07.md#ko17-8)　·　[复现步骤 · Steps to reproduce](atlas-07.md#ko17-10)　·　[假设检验 · Hypothesis testing in debugging](atlas-07.md#ko17-11)　·　[堆栈回溯 · Traceback](atlas-07.md#ko17-12)　·　[快速失败 · Fail fast](atlas-07.md#ko17-16)　·　[不变量 · Invariant](atlas-07.md#ko17-20)　·　[断言 · Assertion](atlas-07.md#ko17-31)　·　[二分定位 · Bisection](atlas-08.md#ko17-63)　·　[差分测试 · Differential testing](atlas-08.md#ko17-64)　·　[最小失败输入 · Minimal failing input](atlas-08.md#ko17-65)　·　[偏一错误 · Off-by-one error](atlas-08.md#ko17-66)　·　[橡皮鸭调试 · Rubber duck debugging](atlas-08.md#ko17-67)　·　[偶发失败 · Flaky test](atlas-08.md#ko17-68)　·　[共享可变状态 · Shared mutable state](atlas-08.md#ko17-69)　·　[测试隔离 · Test isolation](atlas-08.md#ko17-70)　·　[版本锁定 · Version pinning](atlas-08.md#ko17-72)　·　[随机种子 · Random seed](atlas-08.md#ko17-73)　·　[超时 · Timeout](atlas-08.md#ko17-74)　·　[根因分析 · Root cause analysis](atlas-08.md#ko17-75)

**交接与责任 · Handoffs**　[交接记录 · Handoff note](atlas-03.md#ko7-1)　·　[完成定义 · Definition of done](atlas-03.md#ko7-5)　·　[授权范围 · Scope of authority](atlas-03.md#ko7-9)　·　[可追溯性 · Traceability](atlas-03.md#ko7-10)　·　[状态更新 · Status update](atlas-03.md#ko7-11)　·　[外部依赖 · External dependency](atlas-03.md#ko7-17)　·　[阻塞项 · Blocker](atlas-03.md#ko7-19)　·　[变更记录 · Change log](atlas-03.md#ko7-20)　·　[利益相关方 · Stakeholder](atlas-03.md#ko7-21)　·　[交付物 · Deliverable](atlas-03.md#ko7-22)　·　[决策人 · Decision maker](atlas-03.md#ko7-26)　·　[行动项 · Action item](atlas-03.md#ko7-27)　·　[里程碑 · Milestone](atlas-03.md#ko7-30)　·　[剩余工作量 · Remaining work](atlas-03.md#ko7-31)　·　[升级机制 · Escalation path](atlas-03.md#ko7-32)　·　[问题日志 · Issue log](atlas-03.md#ko7-54)　·　[决策日志 · Decision log](atlas-03.md#ko7-59)　·　[责任分配矩阵 · RACI matrix](atlas-03.md#ko7-60)　·　[关键依赖 · Critical dependency](atlas-03.md#ko7-61)　·　[上下文恢复 · Context recap](atlas-04.md#ko9-56)　·　[闭环沟通 · Closed-loop communication](atlas-04.md#ko9-57)　·　[行动摘要 · Action recap](atlas-04.md#ko9-58)　·　[响应时限 · Response time](atlas-04.md#ko9-59)　·　[升级沟通 · Escalation](atlas-04.md#ko9-60)

**风险管理 · Risk management**　[预警阈值 · Warning threshold](atlas-03.md#ko7-7)　·　[应急方案 · Contingency plan](atlas-03.md#ko7-8)　·　[可用容量 · Available capacity](atlas-03.md#ko7-14)　·　[风险敞口 · Risk exposure](atlas-03.md#ko7-24)　·　[风险登记册 · Risk register](atlas-03.md#ko7-55)　·　[风险责任人 · Risk owner](atlas-03.md#ko7-56)　·　[触发条件 · Trigger](atlas-03.md#ko7-57)　·　[缓解措施 · Mitigation](atlas-03.md#ko7-58)　·　[纠正措施 · Corrective action](atlas-03.md#ko7-62)　·　[经验教训 · Lessons learned](atlas-03.md#ko7-63)

<a id="k07-01"></a>

## 07.01　个人日程与时间分配 · Personal scheduling

[原课示范 · Original exercise](studio-07.md#t07-01)　·　[本卷目录 · Contents](#toc)

在会议之间插入十分钟的空白

Insert a ten-minute blank between meetings

**检查材料 · Evidence**　下次会议前剩余或不足的分钟数 · minutes available or missing before the next meeting

**本题重点 · Key decision**　[缓冲时段 · Buffer time](atlas-13.md#k07-01)

**同组术语 · Related terms**　[最小行动 · Smallest step](atlas-13.md#k07-02)　·　[机会成本 · Opportunity cost](atlas-13.md#k07-03)　·　[续费日历 · Renewal calendar](atlas-13.md#k07-16)

**术语辨析 · Compare terms**　[时间块 · Time blocking](atlas-21.md#kx07-1a)　·　[碎片时间 · Fragmented time](atlas-21.md#kx07-1b)　·　[长期目标 · Long-term goal](atlas-21.md#kx07-2a)　·　[短期目标 · Short-term goal](atlas-21.md#kx07-2b)　·　[习惯触发器 · Habit trigger](atlas-21.md#kx07-3a)　·　[习惯奖励 · Habit reward](atlas-21.md#kx07-3b)　·　[备选路线 · Alternative route](atlas-21.md#kx07-6a)　·　[必经停靠点 · Mandatory stopover](atlas-21.md#kx07-6b)　·　[二手成色 · Second-hand condition](atlas-21.md#kx07-9a)　·　[二手功能状态 · Functional status](atlas-21.md#kx07-9b)

**日期与时间 · Date calculations**　[构造日期 · DATE](atlas-08.md#ko18-100)　·　[提取年份 · YEAR](atlas-08.md#ko18-101)　·　[提取月份 · MONTH](atlas-08.md#ko18-102)　·　[提取日号 · DAY](atlas-08.md#ko18-103)　·　[星期序号 · WEEKDAY](atlas-08.md#ko18-104)　·　[月末日期 · EOMONTH](atlas-08.md#ko18-105)　·　[整月偏移 · EDATE](atlas-08.md#ko18-106)　·　[工作日计数 · NETWORKDAYS](atlas-08.md#ko18-107)　·　[工作日平移 · WORKDAY](atlas-08.md#ko18-108)　·　[相对引用 · Relative reference](atlas-08.md#ko18-109)　·　[绝对引用 · Absolute reference](atlas-08.md#ko18-110)　·　[混合引用 · Mixed reference](atlas-08.md#ko18-111)　·　[时间窗 · Time window](atlas-08.md#ko19-3)　·　[行程时间估算 · Travel time estimation](atlas-08.md#ko19-6)　·　[共同时间窗 · Overlapping availability](atlas-09.md#ko19-11)　·　[逆向排程 · Backward scheduling](atlas-09.md#ko19-17)　·　[时间缓冲 · Time buffer](atlas-09.md#ko19-23)　·　[最迟出发时间 · Latest departure](atlas-09.md#ko19-27)

**排程与产能 · Scheduling and capacity**　[完成定义 · Definition of done](atlas-03.md#ko7-5)　·　[完成率 · Completion rate](atlas-03.md#ko7-6)　·　[预警阈值 · Warning threshold](atlas-03.md#ko7-7)　·　[可用容量 · Available capacity](atlas-03.md#ko7-14)　·　[外部依赖 · External dependency](atlas-03.md#ko7-17)　·　[阻塞项 · Blocker](atlas-03.md#ko7-19)　·　[在制品 · Work in progress](atlas-03.md#ko7-28)　·　[瓶颈 · Bottleneck](atlas-03.md#ko7-29)　·　[里程碑 · Milestone](atlas-03.md#ko7-30)　·　[剩余工作量 · Remaining work](atlas-03.md#ko7-31)　·　[积压量 · Backlog size](atlas-03.md#ko7-33)　·　[吞吐量 · Throughput](atlas-03.md#ko7-34)　·　[周期时间 · Cycle time](atlas-03.md#ko7-35)　·　[前置时间 · Lead time](atlas-03.md#ko7-36)　·　[工作项年龄 · Work item age](atlas-03.md#ko7-37)　·　[在制品上限 · WIP limit](atlas-03.md#ko7-38)　·　[净消化量 · Net backlog reduction](atlas-03.md#ko7-39)　·　[返工率 · Rework rate](atlas-03.md#ko7-40)　·　[准时交付率 · On-time delivery rate](atlas-03.md#ko7-41)　·　[燃尽图 · Burndown](atlas-03.md#ko7-42)　·　[燃起图 · Burnup](atlas-03.md#ko7-43)　·　[关键依赖 · Critical dependency](atlas-03.md#ko7-61)　·　[并行工序 · Parallel tasks](atlas-10.md#ko21-14)　·　[关键路径 · Critical path](atlas-10.md#ko21-24)　·　[主动工时 · Active time](atlas-10.md#ko21-74)　·　[被动工时 · Passive time](atlas-10.md#ko21-75)　·　[工序依赖 · Task dependency](atlas-10.md#ko21-76)　·　[处理能力 · Processing capacity](atlas-05.md#ko13-14)　·　[容量上限 · Capacity](atlas-02.md#ko5-16)　·　[容量余量 · Spare capacity](atlas-03.md#ko8-15)

<a id="k07-02"></a>

## 07.02　目标拆解与习惯跟踪 · Goals and habit tracking

[原课示范 · Original exercise](studio-07.md#t07-02)　·　[本卷目录 · Contents](#toc)

把写报告拆成先打开文档

Break writing a report into opening the document first

**检查材料 · Evidence**　五分钟内的完成标记 · five-minute completion cue

**本题重点 · Key decision**　[最小行动 · Smallest step](atlas-13.md#k07-02)

**同组术语 · Related terms**　[缓冲时段 · Buffer time](atlas-13.md#k07-01)　·　[机会成本 · Opportunity cost](atlas-13.md#k07-03)　·　[续费日历 · Renewal calendar](atlas-13.md#k07-16)

**术语辨析 · Compare terms**　[时间块 · Time blocking](atlas-21.md#kx07-1a)　·　[碎片时间 · Fragmented time](atlas-21.md#kx07-1b)　·　[长期目标 · Long-term goal](atlas-21.md#kx07-2a)　·　[短期目标 · Short-term goal](atlas-21.md#kx07-2b)　·　[习惯触发器 · Habit trigger](atlas-21.md#kx07-3a)　·　[习惯奖励 · Habit reward](atlas-21.md#kx07-3b)　·　[备选路线 · Alternative route](atlas-21.md#kx07-6a)　·　[必经停靠点 · Mandatory stopover](atlas-21.md#kx07-6b)　·　[二手成色 · Second-hand condition](atlas-21.md#kx07-9a)　·　[二手功能状态 · Functional status](atlas-21.md#kx07-9b)

**学习任务设计 · Learning design**　[独立表现 · Independent performance](atlas-04.md#ko11-1)　·　[分解练习 · Part practice](atlas-04.md#ko11-2)　·　[模拟考核 · Mock assessment](atlas-04.md#ko11-3)　·　[学习成果 · Learning outcome](atlas-04.md#ko11-4)　·　[诊断性评价 · Diagnostic assessment](atlas-04.md#ko11-5)　·　[先备技能 · Prerequisite skill](atlas-04.md#ko11-6)　·　[刻意练习 · Deliberate practice](atlas-04.md#ko11-7)　·　[形成性反馈 · Formative feedback](atlas-04.md#ko11-8)　·　[间隔练习 · Spaced practice](atlas-04.md#ko11-9)　·　[任务分析 · Task analysis](atlas-04.md#ko11-11)　·　[单项练习 · Practice item](atlas-05.md#ko11-14)　·　[补救教学 · Remedial instruction](atlas-05.md#ko11-16)　·　[支架渐撤 · Scaffold fading](atlas-05.md#ko11-18)　·　[错误分析 · Error analysis](atlas-05.md#ko11-19)　·　[迁移测验 · Transfer test](atlas-05.md#ko11-20)　·　[达标标准 · Mastery criterion](atlas-05.md#ko11-21)　·　[起点水平 · Baseline performance](atlas-05.md#ko11-22)　·　[技能层级 · Skill hierarchy](atlas-05.md#ko11-23)　·　[评分量规 · Rubric](atlas-05.md#ko11-27)　·　[示范例题 · Worked example](atlas-05.md#ko11-28)　·　[交错练习 · Interleaving](atlas-05.md#ko11-29)　·　[自我解释 · Self-explanation](atlas-05.md#ko11-30)　·　[认知负荷 · Cognitive load](atlas-05.md#ko11-31)　·　[掌握学习 · Mastery learning](atlas-05.md#ko11-32)　·　[任务链 · Task chain](atlas-05.md#ko11-33)　·　[示范教学 · Modeling](atlas-05.md#ko11-35)　·　[出声思考 · Think-aloud](atlas-05.md#ko11-36)　·　[认知学徒制 · Cognitive apprenticeship](atlas-05.md#ko11-37)　·　[分块 · Chunking](atlas-05.md#ko11-38)　·　[整体练习 · Whole practice](atlas-05.md#ko11-39)　·　[集中练习 · Massed practice](atlas-05.md#ko11-40)　·　[变式练习 · Variable practice](atlas-05.md#ko11-41)　·　[过度学习 · Overlearning](atlas-05.md#ko11-42)　·　[行为塑造 · Shaping](atlas-05.md#ko11-34)

**练习与记忆 · Practice and recall**　[盲听测试 · Blind listening test](atlas-04.md#ko11-10)　·　[提取练习 · Retrieval practice](atlas-05.md#ko11-24)　·　[纠正性反馈 · Corrective feedback](atlas-05.md#ko11-25)　·　[保持测验 · Retention test](atlas-05.md#ko11-26)　·　[双重编码 · Dual coding](atlas-05.md#ko11-43)　·　[精细加工 · Elaboration](atlas-05.md#ko11-44)　·　[生成效应 · Generation effect](atlas-05.md#ko11-45)　·　[再认 · Recognition](atlas-05.md#ko11-46)　·　[自由回忆 · Free recall](atlas-05.md#ko11-47)　·　[线索回忆 · Cued recall](atlas-05.md#ko11-48)　·　[即时反馈 · Immediate feedback](atlas-05.md#ko11-49)　·　[延迟反馈 · Delayed feedback](atlas-05.md#ko11-50)　·　[结果反馈 · Knowledge of results](atlas-05.md#ko11-51)　·　[过程反馈 · Knowledge of performance](atlas-05.md#ko11-52)

**进度表达 · Progress updates**　[环比 · Period-over-period change](atlas-03.md#ko7-2)　·　[决策请求 · Decision request](atlas-03.md#ko7-3)　·　[结论先行 · Bottom line up front · BLUF](atlas-03.md#ko7-4)　·　[完成定义 · Definition of done](atlas-03.md#ko7-5)　·　[完成率 · Completion rate](atlas-03.md#ko7-6)　·　[预警阈值 · Warning threshold](atlas-03.md#ko7-7)　·　[可追溯性 · Traceability](atlas-03.md#ko7-10)　·　[状态更新 · Status update](atlas-03.md#ko7-11)　·　[基期 · Base period](atlas-03.md#ko7-12)　·　[可用容量 · Available capacity](atlas-03.md#ko7-14)　·　[预算约束 · Budget constraint](atlas-03.md#ko7-15)　·　[方案评估 · Options appraisal](atlas-03.md#ko7-16)　·　[外部依赖 · External dependency](atlas-03.md#ko7-17)　·　[阻塞项 · Blocker](atlas-03.md#ko7-19)　·　[变更记录 · Change log](atlas-03.md#ko7-20)　·　[交付物 · Deliverable](atlas-03.md#ko7-22)　·　[决策人 · Decision maker](atlas-03.md#ko7-26)　·　[行动项 · Action item](atlas-03.md#ko7-27)　·　[瓶颈 · Bottleneck](atlas-03.md#ko7-29)　·　[里程碑 · Milestone](atlas-03.md#ko7-30)　·　[剩余工作量 · Remaining work](atlas-03.md#ko7-31)　·　[升级机制 · Escalation path](atlas-03.md#ko7-32)

<a id="k07-03"></a>

## 07.03　重大选择与取舍 · Personal decision trade-offs

[原课示范 · Original exercise](studio-07.md#t07-03)　·　[本卷目录 · Contents](#toc)

比较两个方案各自放弃了什么

Compare what each option gives up

**检查材料 · Evidence**　多等一小时放弃的活动 · activity displaced by waiting

**本题重点 · Key decision**　[机会成本 · Opportunity cost](atlas-13.md#k07-03)

**同组术语 · Related terms**　[缓冲时段 · Buffer time](atlas-13.md#k07-01)　·　[最小行动 · Smallest step](atlas-13.md#k07-02)　·　[续费日历 · Renewal calendar](atlas-13.md#k07-16)

**术语辨析 · Compare terms**　[时间块 · Time blocking](atlas-21.md#kx07-1a)　·　[碎片时间 · Fragmented time](atlas-21.md#kx07-1b)　·　[长期目标 · Long-term goal](atlas-21.md#kx07-2a)　·　[短期目标 · Short-term goal](atlas-21.md#kx07-2b)　·　[习惯触发器 · Habit trigger](atlas-21.md#kx07-3a)　·　[习惯奖励 · Habit reward](atlas-21.md#kx07-3b)　·　[备选路线 · Alternative route](atlas-21.md#kx07-6a)　·　[必经停靠点 · Mandatory stopover](atlas-21.md#kx07-6b)　·　[二手成色 · Second-hand condition](atlas-21.md#kx07-9a)　·　[二手功能状态 · Functional status](atlas-21.md#kx07-9b)

**多方案选择 · Comparing options**　[最低要求 · Minimum requirement](atlas-09.md#ko20-2)　·　[需求规格 · Requirements specification](atlas-09.md#ko20-4)　·　[可比性 · Comparability](atlas-09.md#ko20-6)　·　[非补偿性规则 · Noncompensatory rule](atlas-09.md#ko20-7)　·　[可用性测试 · Usability test](atlas-09.md#ko20-8)　·　[条件推荐 · Conditional recommendation](atlas-09.md#ko20-10)　·　[权重 · Criterion weight](atlas-09.md#ko20-11)　·　[否决条件 · Veto criterion](atlas-09.md#ko20-14)　·　[配对比较 · Paired comparison](atlas-09.md#ko20-17)　·　[情景分析 · Scenario analysis](atlas-09.md#ko20-19)　·　[使用频率 · Usage frequency](atlas-09.md#ko20-21)　·　[标准化比较 · Like-for-like comparison](atlas-09.md#ko20-23)　·　[优先级排序 · Prioritization](atlas-09.md#ko20-24)　·　[决策反转 · Preference reversal](atlas-09.md#ko20-27)　·　[决策矩阵 · Decision matrix](atlas-09.md#ko20-33)　·　[效益型指标 · Benefit criterion](atlas-09.md#ko20-34)　·　[成本型指标 · Cost criterion](atlas-09.md#ko20-35)　·　[极差归一化 · Min-max scaling](atlas-09.md#ko20-36)　·　[加权评分 · Weighted scoring](atlas-09.md#ko20-37)　·　[等权法 · Equal weighting](atlas-09.md#ko20-38)　·　[支配关系 · Dominance](atlas-09.md#ko20-39)　·　[帕累托前沿 · Pareto frontier](atlas-09.md#ko20-40)　·　[字典序法 · Lexicographic rule](atlas-09.md#ko20-41)　·　[满意化决策 · Satisficing](atlas-09.md#ko20-42)　·　[敏感性分析 · Sensitivity analysis](atlas-09.md#ko20-43)　·　[权衡曲线 · Trade-off curve](atlas-09.md#ko20-44)　·　[单位性能成本 · Cost per performance unit](atlas-09.md#ko20-45)　·　[对比表 · Comparison table](atlas-02.md#ko5-2)　·　[风险提示 · Cautionary note](atlas-02.md#ko5-3)

**成本权衡 · Cost trade-offs**　[增量成本 · Incremental cost](atlas-09.md#ko20-1)　·　[可维护性 · Maintainability](atlas-09.md#ko20-3)　·　[到手总价 · Total purchase cost](atlas-09.md#ko20-9)　·　[可选费用 · Optional cost](atlas-09.md#ko20-16)　·　[总拥有成本 · Total cost of ownership · TCO](atlas-09.md#ko20-18)　·　[成本交叉点 · Cost crossover point](atlas-09.md#ko20-20)　·　[耗材成本 · Consumable cost](atlas-09.md#ko20-26)　·　[固定成本 · Fixed cost](atlas-09.md#ko20-28)　·　[边际成本 · Marginal cost](atlas-09.md#ko20-29)　·　[残值 · Residual value](atlas-09.md#ko20-30)　·　[沉没成本 · Sunk cost](atlas-09.md#ko20-31)　·　[有效产出成本 · Cost per usable unit](atlas-09.md#ko20-32)　·　[参考价格 · Reference price](atlas-09.md#ko20-56)　·　[锚定效应 · Anchoring effect](atlas-09.md#ko20-57)　·　[框架效应 · Framing effect](atlas-09.md#ko20-58)　·　[捆绑定价 · Bundle pricing](atlas-09.md#ko20-59)　·　[替代成本 · Replacement cost](atlas-09.md#ko20-60)　·　[盈亏平衡量 · Break-even quantity](atlas-09.md#ko20-61)　·　[确认偏误 · Confirmation bias](atlas-09.md#ko20-62)　·　[后悔值 · Regret](atlas-09.md#ko20-63)

**概念与边界 · Concepts and logic**　[空集 · Empty set](atlas-04.md#ko10-8)　·　[范围检验 · Range check](atlas-04.md#ko10-9)　·　[知识迁移 · Transfer of learning](atlas-04.md#ko10-10)　·　[置换不变性 · Permutation invariance](atlas-04.md#ko10-11)　·　[平移等变性 · Translation equivariance](atlas-04.md#ko10-12)　·　[反例法 · Disproof by counterexample](atlas-04.md#ko10-13)　·　[内涵 · Intension](atlas-04.md#ko10-33)　·　[外延 · Extension](atlas-04.md#ko10-34)　·　[上位概念 · Superordinate concept](atlas-04.md#ko10-35)　·　[种差 · Differentia](atlas-04.md#ko10-36)　·　[必要条件 · Necessary condition](atlas-04.md#ko10-37)　·　[充分条件 · Sufficient condition](atlas-04.md#ko10-38)　·　[充要条件 · Necessary and sufficient condition](atlas-04.md#ko10-39)　·　[全称命题 · Universal statement](atlas-04.md#ko10-40)　·　[存在命题 · Existential statement](atlas-04.md#ko10-41)　·　[逆命题 · Converse](atlas-04.md#ko10-42)　·　[逆否命题 · Contrapositive](atlas-04.md#ko10-43)　·　[交集 · Intersection](atlas-04.md#ko10-44)　·　[并集 · Union](atlas-04.md#ko10-45)　·　[补集 · Complement](atlas-04.md#ko10-46)

<a id="k07-04"></a>

## 07.04　出行行李与行前核对 · Packing and departure checks

[原课示范 · Original exercise](studio-07.md#t07-04)　·　[本卷目录 · Contents](#toc)

按清单逐件放入行李箱并打勾

Place items into the suitcase one by one and tick them off

**检查材料 · Evidence**　需重查的随身限制 · carry-on limits to verify

**本题重点 · Key decision**　[打包清单 · Packing list](atlas-13.md#k07-04)

**同组术语 · Related terms**　[无障碍路径 · Accessible route](atlas-13.md#k07-05)　·　[续航余量 · Range margin](atlas-13.md#k07-06)　·　[要件清单 · Document checklist](atlas-13.md#k07-07)　·　[物品分拣 · Item sorting](atlas-13.md#k07-08)　·　[纪念仪式 · Commemorative ritual](atlas-13.md#k07-13)

**术语辨析 · Compare terms**　[时间块 · Time blocking](atlas-21.md#kx07-1a)　·　[碎片时间 · Fragmented time](atlas-21.md#kx07-1b)　·　[长期目标 · Long-term goal](atlas-21.md#kx07-2a)　·　[短期目标 · Short-term goal](atlas-21.md#kx07-2b)　·　[习惯触发器 · Habit trigger](atlas-21.md#kx07-3a)　·　[习惯奖励 · Habit reward](atlas-21.md#kx07-3b)　·　[备选路线 · Alternative route](atlas-21.md#kx07-6a)　·　[必经停靠点 · Mandatory stopover](atlas-21.md#kx07-6b)　·　[二手成色 · Second-hand condition](atlas-21.md#kx07-9a)　·　[二手功能状态 · Functional status](atlas-21.md#kx07-9b)

**路线与约束 · Routing**　[边际路程 · Incremental distance](atlas-08.md#ko19-1)　·　[停留时间 · Dwell time](atlas-08.md#ko19-2)　·　[时间窗 · Time window](atlas-08.md#ko19-3)　·　[硬约束 · Hard constraint](atlas-08.md#ko19-4)　·　[往返距离 · Round-trip distance](atlas-08.md#ko19-5)　·　[行程时间估算 · Travel time estimation](atlas-08.md#ko19-6)　·　[剩余里程 · Remaining distance allowance](atlas-08.md#ko19-7)　·　[配速 · Pace](atlas-08.md#ko19-8)　·　[备选行程 · Contingency itinerary](atlas-08.md#ko19-9)　·　[折返时间 · Turnaround time](atlas-09.md#ko19-10)　·　[共同时间窗 · Overlapping availability](atlas-09.md#ko19-11)　·　[绕行距离 · Detour distance](atlas-09.md#ko19-12)　·　[单程上限 · One-way distance limit](atlas-09.md#ko19-14)　·　[动态重规划 · En-route replanning](atlas-09.md#ko19-15)　·　[可达性 · Reachability](atlas-09.md#ko19-16)　·　[逆向排程 · Backward scheduling](atlas-09.md#ko19-17)　·　[软约束 · Soft constraint](atlas-09.md#ko19-21)　·　[折返路线 · Out-and-back route](atlas-09.md#ko19-22)　·　[时间缓冲 · Time buffer](atlas-09.md#ko19-23)　·　[累计距离 · Cumulative distance](atlas-09.md#ko19-24)　·　[休息间隔 · Rest interval](atlas-09.md#ko19-25)　·　[替代点 · Fallback stop](atlas-09.md#ko19-26)　·　[最迟出发时间 · Latest departure](atlas-09.md#ko19-27)　·　[等时圈 · Isochrone](atlas-09.md#ko19-28)　·　[停留预算 · Dwell budget](atlas-09.md#ko19-29)　·　[异地返程 · Return from a different location](atlas-09.md#ko19-30)　·　[路径不对称 · Route asymmetry](atlas-09.md#ko19-31)　·　[时间检查点 · Time checkpoint](atlas-09.md#ko19-32)　·　[环线 · Loop route](atlas-09.md#ko19-43)　·　[放射式行程 · Hub and spoke](atlas-09.md#ko19-44)　·　[单向路线 · Point-to-point route](atlas-09.md#ko19-45)　·　[锚点行程 · Anchor activity](atlas-09.md#ko19-46)　·　[地理聚类 · Geographic clustering](atlas-09.md#ko19-47)　·　[路径成本 · Path cost](atlas-09.md#ko19-48)　·　[最短路径 · Shortest path](atlas-09.md#ko19-49)　·　[时间预算 · Time budget](atlas-09.md#ko19-50)　·　[替换成本 · Substitution cost](atlas-09.md#ko19-51)

**交通衔接 · Connections**　[排队时间 · Queue time](atlas-09.md#ko19-13)　·　[换乘余量 · Transfer slack](atlas-09.md#ko19-18)　·　[延误情景分析 · Delay scenario analysis](atlas-09.md#ko19-19)　·　[应变预案 · Contingency plan](atlas-09.md#ko19-20)　·　[首末段接驳 · First and last mile](atlas-09.md#ko19-33)　·　[班距 · Headway](atlas-09.md#ko19-34)　·　[候车时间 · Waiting time](atlas-09.md#ko19-35)　·　[站外换乘 · Out-of-station transfer](atlas-09.md#ko19-36)　·　[同台换乘 · Cross-platform transfer](atlas-09.md#ko19-37)　·　[最短衔接时间 · Minimum connection time](atlas-09.md#ko19-38)　·　[截载时间 · Boarding cutoff](atlas-09.md#ko19-39)　·　[误接 · Missed connection](atlas-09.md#ko19-40)　·　[末班车 · Last departure](atlas-09.md#ko19-41)　·　[门到门耗时 · Door-to-door time](atlas-09.md#ko19-42)

**预订与预算 · Reservations**　[间夜 · Room night](atlas-09.md#ko19-52)　·　[人夜 · Guest night](atlas-09.md#ko19-53)　·　[入住次数 · Stay count](atlas-09.md#ko19-54)　·　[房型 · Room type](atlas-09.md#ko19-55)　·　[床型 · Bed configuration](atlas-09.md#ko19-56)　·　[餐食计划 · Meal plan](atlas-09.md#ko19-57)　·　[取消窗口 · Cancellation window](atlas-09.md#ko19-58)　·　[不可退价 · Nonrefundable rate](atlas-09.md#ko19-59)　·　[预付 · Prepayment](atlas-09.md#ko19-60)　·　[预订凭证 · Booking confirmation](atlas-09.md#ko19-61)　·　[跨日 · Date rollover](atlas-09.md#ko19-62)

<a id="k07-05"></a>

## 07.05　亲子与无障碍旅行 · Family and accessible trips

[原课示范 · Original exercise](studio-07.md#t07-05)　·　[本卷目录 · Contents](#toc)

提前确认景点入口有无坡道

Confirm in advance whether the attraction entrance has a ramp

**检查材料 · Evidence**　替代路线的中断点 · gap in the alternative route

**本题重点 · Key decision**　[无障碍路径 · Accessible route](atlas-13.md#k07-05)

**同组术语 · Related terms**　[打包清单 · Packing list](atlas-13.md#k07-04)　·　[续航余量 · Range margin](atlas-13.md#k07-06)　·　[要件清单 · Document checklist](atlas-13.md#k07-07)　·　[物品分拣 · Item sorting](atlas-13.md#k07-08)　·　[纪念仪式 · Commemorative ritual](atlas-13.md#k07-13)

**术语辨析 · Compare terms**　[时间块 · Time blocking](atlas-21.md#kx07-1a)　·　[碎片时间 · Fragmented time](atlas-21.md#kx07-1b)　·　[长期目标 · Long-term goal](atlas-21.md#kx07-2a)　·　[短期目标 · Short-term goal](atlas-21.md#kx07-2b)　·　[习惯触发器 · Habit trigger](atlas-21.md#kx07-3a)　·　[习惯奖励 · Habit reward](atlas-21.md#kx07-3b)　·　[备选路线 · Alternative route](atlas-21.md#kx07-6a)　·　[必经停靠点 · Mandatory stopover](atlas-21.md#kx07-6b)　·　[二手成色 · Second-hand condition](atlas-21.md#kx07-9a)　·　[二手功能状态 · Functional status](atlas-21.md#kx07-9b)

**路线与约束 · Routing**　[边际路程 · Incremental distance](atlas-08.md#ko19-1)　·　[停留时间 · Dwell time](atlas-08.md#ko19-2)　·　[时间窗 · Time window](atlas-08.md#ko19-3)　·　[硬约束 · Hard constraint](atlas-08.md#ko19-4)　·　[往返距离 · Round-trip distance](atlas-08.md#ko19-5)　·　[行程时间估算 · Travel time estimation](atlas-08.md#ko19-6)　·　[剩余里程 · Remaining distance allowance](atlas-08.md#ko19-7)　·　[配速 · Pace](atlas-08.md#ko19-8)　·　[备选行程 · Contingency itinerary](atlas-08.md#ko19-9)　·　[折返时间 · Turnaround time](atlas-09.md#ko19-10)　·　[共同时间窗 · Overlapping availability](atlas-09.md#ko19-11)　·　[绕行距离 · Detour distance](atlas-09.md#ko19-12)　·　[单程上限 · One-way distance limit](atlas-09.md#ko19-14)　·　[动态重规划 · En-route replanning](atlas-09.md#ko19-15)　·　[可达性 · Reachability](atlas-09.md#ko19-16)　·　[逆向排程 · Backward scheduling](atlas-09.md#ko19-17)　·　[软约束 · Soft constraint](atlas-09.md#ko19-21)　·　[折返路线 · Out-and-back route](atlas-09.md#ko19-22)　·　[时间缓冲 · Time buffer](atlas-09.md#ko19-23)　·　[累计距离 · Cumulative distance](atlas-09.md#ko19-24)　·　[休息间隔 · Rest interval](atlas-09.md#ko19-25)　·　[替代点 · Fallback stop](atlas-09.md#ko19-26)　·　[最迟出发时间 · Latest departure](atlas-09.md#ko19-27)　·　[等时圈 · Isochrone](atlas-09.md#ko19-28)　·　[停留预算 · Dwell budget](atlas-09.md#ko19-29)　·　[异地返程 · Return from a different location](atlas-09.md#ko19-30)　·　[路径不对称 · Route asymmetry](atlas-09.md#ko19-31)　·　[时间检查点 · Time checkpoint](atlas-09.md#ko19-32)　·　[环线 · Loop route](atlas-09.md#ko19-43)　·　[放射式行程 · Hub and spoke](atlas-09.md#ko19-44)　·　[单向路线 · Point-to-point route](atlas-09.md#ko19-45)　·　[锚点行程 · Anchor activity](atlas-09.md#ko19-46)　·　[地理聚类 · Geographic clustering](atlas-09.md#ko19-47)　·　[路径成本 · Path cost](atlas-09.md#ko19-48)　·　[最短路径 · Shortest path](atlas-09.md#ko19-49)　·　[时间预算 · Time budget](atlas-09.md#ko19-50)　·　[替换成本 · Substitution cost](atlas-09.md#ko19-51)

**交通衔接 · Connections**　[排队时间 · Queue time](atlas-09.md#ko19-13)　·　[换乘余量 · Transfer slack](atlas-09.md#ko19-18)　·　[延误情景分析 · Delay scenario analysis](atlas-09.md#ko19-19)　·　[应变预案 · Contingency plan](atlas-09.md#ko19-20)　·　[首末段接驳 · First and last mile](atlas-09.md#ko19-33)　·　[班距 · Headway](atlas-09.md#ko19-34)　·　[候车时间 · Waiting time](atlas-09.md#ko19-35)　·　[站外换乘 · Out-of-station transfer](atlas-09.md#ko19-36)　·　[同台换乘 · Cross-platform transfer](atlas-09.md#ko19-37)　·　[最短衔接时间 · Minimum connection time](atlas-09.md#ko19-38)　·　[截载时间 · Boarding cutoff](atlas-09.md#ko19-39)　·　[误接 · Missed connection](atlas-09.md#ko19-40)　·　[末班车 · Last departure](atlas-09.md#ko19-41)　·　[门到门耗时 · Door-to-door time](atlas-09.md#ko19-42)

**无障碍体验 · Accessibility**　[无障碍访问 · Accessibility](atlas-07.md#ko16-20)　·　[空状态 · Empty state](atlas-07.md#ko16-23)　·　[语义化标记 · Semantic HTML](atlas-07.md#ko16-31)　·　[可发现性 · Discoverability](atlas-07.md#ko16-36)　·　[焦点管理 · Focus management](atlas-07.md#ko16-37)　·　[焦点指示器 · Focus indicator](atlas-07.md#ko16-38)　·　[可访问名称 · Accessible name](atlas-07.md#ko16-39)　·　[动态播报区 · ARIA live region](atlas-07.md#ko16-40)　·　[内联校验 · Inline validation](atlas-07.md#ko16-41)　·　[替代文本 · Alt text](atlas-02.md#ko5-30)　·　[远距可读性 · Distance legibility](atlas-01.md#ko2-1)　·　[明度对比 · Luminance contrast](atlas-01.md#ko2-8)　·　[对比度 · Contrast ratio](atlas-01.md#ko2-25)　·　[焦点顺序 · Focus order](atlas-04.md#ko8-57)　·　[阅读顺序 · Reading order](atlas-04.md#ko8-58)　·　[冗余编码 · Redundant encoding](atlas-04.md#ko8-59)　·　[导视测试 · Wayfinding test](atlas-01.md#ko2-20)

<a id="k07-06"></a>

## 07.06　自驾路线与停靠计划 · Road trips and stops

[原课示范 · Original exercise](studio-07.md#t07-06)　·　[本卷目录 · Contents](#toc)

用路线和车型资料估计到站剩余电量，单列绕路与天气情景

Use route and vehicle information to estimate arrival charge under detour and weather scenarios

**检查材料 · Evidence**　全程预算与剩余里程 · trip budget and remaining range

**本题重点 · Key decision**　[续航余量 · Range margin](atlas-13.md#k07-06)

**同组术语 · Related terms**　[打包清单 · Packing list](atlas-13.md#k07-04)　·　[无障碍路径 · Accessible route](atlas-13.md#k07-05)　·　[要件清单 · Document checklist](atlas-13.md#k07-07)　·　[物品分拣 · Item sorting](atlas-13.md#k07-08)　·　[纪念仪式 · Commemorative ritual](atlas-13.md#k07-13)

**术语辨析 · Compare terms**　[时间块 · Time blocking](atlas-21.md#kx07-1a)　·　[碎片时间 · Fragmented time](atlas-21.md#kx07-1b)　·　[长期目标 · Long-term goal](atlas-21.md#kx07-2a)　·　[短期目标 · Short-term goal](atlas-21.md#kx07-2b)　·　[习惯触发器 · Habit trigger](atlas-21.md#kx07-3a)　·　[习惯奖励 · Habit reward](atlas-21.md#kx07-3b)　·　[备选路线 · Alternative route](atlas-21.md#kx07-6a)　·　[必经停靠点 · Mandatory stopover](atlas-21.md#kx07-6b)　·　[二手成色 · Second-hand condition](atlas-21.md#kx07-9a)　·　[二手功能状态 · Functional status](atlas-21.md#kx07-9b)

**路线与约束 · Routing**　[边际路程 · Incremental distance](atlas-08.md#ko19-1)　·　[停留时间 · Dwell time](atlas-08.md#ko19-2)　·　[时间窗 · Time window](atlas-08.md#ko19-3)　·　[硬约束 · Hard constraint](atlas-08.md#ko19-4)　·　[往返距离 · Round-trip distance](atlas-08.md#ko19-5)　·　[行程时间估算 · Travel time estimation](atlas-08.md#ko19-6)　·　[剩余里程 · Remaining distance allowance](atlas-08.md#ko19-7)　·　[配速 · Pace](atlas-08.md#ko19-8)　·　[备选行程 · Contingency itinerary](atlas-08.md#ko19-9)　·　[折返时间 · Turnaround time](atlas-09.md#ko19-10)　·　[共同时间窗 · Overlapping availability](atlas-09.md#ko19-11)　·　[绕行距离 · Detour distance](atlas-09.md#ko19-12)　·　[单程上限 · One-way distance limit](atlas-09.md#ko19-14)　·　[动态重规划 · En-route replanning](atlas-09.md#ko19-15)　·　[可达性 · Reachability](atlas-09.md#ko19-16)　·　[逆向排程 · Backward scheduling](atlas-09.md#ko19-17)　·　[软约束 · Soft constraint](atlas-09.md#ko19-21)　·　[折返路线 · Out-and-back route](atlas-09.md#ko19-22)　·　[时间缓冲 · Time buffer](atlas-09.md#ko19-23)　·　[累计距离 · Cumulative distance](atlas-09.md#ko19-24)　·　[休息间隔 · Rest interval](atlas-09.md#ko19-25)　·　[替代点 · Fallback stop](atlas-09.md#ko19-26)　·　[最迟出发时间 · Latest departure](atlas-09.md#ko19-27)　·　[等时圈 · Isochrone](atlas-09.md#ko19-28)　·　[停留预算 · Dwell budget](atlas-09.md#ko19-29)　·　[异地返程 · Return from a different location](atlas-09.md#ko19-30)　·　[路径不对称 · Route asymmetry](atlas-09.md#ko19-31)　·　[时间检查点 · Time checkpoint](atlas-09.md#ko19-32)　·　[环线 · Loop route](atlas-09.md#ko19-43)　·　[放射式行程 · Hub and spoke](atlas-09.md#ko19-44)　·　[单向路线 · Point-to-point route](atlas-09.md#ko19-45)　·　[锚点行程 · Anchor activity](atlas-09.md#ko19-46)　·　[地理聚类 · Geographic clustering](atlas-09.md#ko19-47)　·　[路径成本 · Path cost](atlas-09.md#ko19-48)　·　[最短路径 · Shortest path](atlas-09.md#ko19-49)　·　[时间预算 · Time budget](atlas-09.md#ko19-50)　·　[替换成本 · Substitution cost](atlas-09.md#ko19-51)

**交通衔接 · Connections**　[排队时间 · Queue time](atlas-09.md#ko19-13)　·　[换乘余量 · Transfer slack](atlas-09.md#ko19-18)　·　[延误情景分析 · Delay scenario analysis](atlas-09.md#ko19-19)　·　[应变预案 · Contingency plan](atlas-09.md#ko19-20)　·　[首末段接驳 · First and last mile](atlas-09.md#ko19-33)　·　[班距 · Headway](atlas-09.md#ko19-34)　·　[候车时间 · Waiting time](atlas-09.md#ko19-35)　·　[站外换乘 · Out-of-station transfer](atlas-09.md#ko19-36)　·　[同台换乘 · Cross-platform transfer](atlas-09.md#ko19-37)　·　[最短衔接时间 · Minimum connection time](atlas-09.md#ko19-38)　·　[截载时间 · Boarding cutoff](atlas-09.md#ko19-39)　·　[误接 · Missed connection](atlas-09.md#ko19-40)　·　[末班车 · Last departure](atlas-09.md#ko19-41)　·　[门到门耗时 · Door-to-door time](atlas-09.md#ko19-42)

**成本权衡 · Cost trade-offs**　[增量成本 · Incremental cost](atlas-09.md#ko20-1)　·　[可维护性 · Maintainability](atlas-09.md#ko20-3)　·　[到手总价 · Total purchase cost](atlas-09.md#ko20-9)　·　[可选费用 · Optional cost](atlas-09.md#ko20-16)　·　[总拥有成本 · Total cost of ownership · TCO](atlas-09.md#ko20-18)　·　[情景分析 · Scenario analysis](atlas-09.md#ko20-19)　·　[成本交叉点 · Cost crossover point](atlas-09.md#ko20-20)　·　[使用频率 · Usage frequency](atlas-09.md#ko20-21)　·　[耗材成本 · Consumable cost](atlas-09.md#ko20-26)　·　[决策反转 · Preference reversal](atlas-09.md#ko20-27)　·　[固定成本 · Fixed cost](atlas-09.md#ko20-28)　·　[边际成本 · Marginal cost](atlas-09.md#ko20-29)　·　[残值 · Residual value](atlas-09.md#ko20-30)　·　[沉没成本 · Sunk cost](atlas-09.md#ko20-31)　·　[有效产出成本 · Cost per usable unit](atlas-09.md#ko20-32)　·　[参考价格 · Reference price](atlas-09.md#ko20-56)　·　[锚定效应 · Anchoring effect](atlas-09.md#ko20-57)　·　[框架效应 · Framing effect](atlas-09.md#ko20-58)　·　[捆绑定价 · Bundle pricing](atlas-09.md#ko20-59)　·　[替代成本 · Replacement cost](atlas-09.md#ko20-60)　·　[盈亏平衡量 · Break-even quantity](atlas-09.md#ko20-61)　·　[确认偏误 · Confirmation bias](atlas-09.md#ko20-62)　·　[后悔值 · Regret](atlas-09.md#ko20-63)

<a id="k07-07"></a>

## 07.07　证件与办事材料整理 · Personal paperwork checklists

[原课示范 · Original exercise](studio-07.md#t07-07)　·　[本卷目录 · Contents](#toc)

对照清单逐项核对复印件是否齐全

Cross-check the list to confirm all copies are complete

**检查材料 · Evidence**　缺件与可确认的补交途径 · missing copy and verified follow-up route

**本题重点 · Key decision**　[要件清单 · Document checklist](atlas-13.md#k07-07)

**同组术语 · Related terms**　[打包清单 · Packing list](atlas-13.md#k07-04)　·　[无障碍路径 · Accessible route](atlas-13.md#k07-05)　·　[续航余量 · Range margin](atlas-13.md#k07-06)　·　[物品分拣 · Item sorting](atlas-13.md#k07-08)　·　[纪念仪式 · Commemorative ritual](atlas-13.md#k07-13)

**术语辨析 · Compare terms**　[时间块 · Time blocking](atlas-21.md#kx07-1a)　·　[碎片时间 · Fragmented time](atlas-21.md#kx07-1b)　·　[长期目标 · Long-term goal](atlas-21.md#kx07-2a)　·　[短期目标 · Short-term goal](atlas-21.md#kx07-2b)　·　[习惯触发器 · Habit trigger](atlas-21.md#kx07-3a)　·　[习惯奖励 · Habit reward](atlas-21.md#kx07-3b)　·　[备选路线 · Alternative route](atlas-21.md#kx07-6a)　·　[必经停靠点 · Mandatory stopover](atlas-21.md#kx07-6b)　·　[二手成色 · Second-hand condition](atlas-21.md#kx07-9a)　·　[二手功能状态 · Functional status](atlas-21.md#kx07-9b)

**日期与时间 · Date calculations**　[构造日期 · DATE](atlas-08.md#ko18-100)　·　[提取年份 · YEAR](atlas-08.md#ko18-101)　·　[提取月份 · MONTH](atlas-08.md#ko18-102)　·　[提取日号 · DAY](atlas-08.md#ko18-103)　·　[星期序号 · WEEKDAY](atlas-08.md#ko18-104)　·　[月末日期 · EOMONTH](atlas-08.md#ko18-105)　·　[整月偏移 · EDATE](atlas-08.md#ko18-106)　·　[工作日计数 · NETWORKDAYS](atlas-08.md#ko18-107)　·　[工作日平移 · WORKDAY](atlas-08.md#ko18-108)　·　[相对引用 · Relative reference](atlas-08.md#ko18-109)　·　[绝对引用 · Absolute reference](atlas-08.md#ko18-110)　·　[混合引用 · Mixed reference](atlas-08.md#ko18-111)　·　[时间窗 · Time window](atlas-08.md#ko19-3)　·　[行程时间估算 · Travel time estimation](atlas-08.md#ko19-6)　·　[共同时间窗 · Overlapping availability](atlas-09.md#ko19-11)　·　[逆向排程 · Backward scheduling](atlas-09.md#ko19-17)　·　[时间缓冲 · Time buffer](atlas-09.md#ko19-23)　·　[最迟出发时间 · Latest departure](atlas-09.md#ko19-27)

**邮件与跟进 · Correspondence**　[回复期限 · Response deadline](atlas-04.md#ko9-2)　·　[澄清性问题 · Clarifying question](atlas-04.md#ko9-4)　·　[礼貌策略 · Politeness strategy](atlas-04.md#ko9-5)　·　[选择性披露 · Selective disclosure](atlas-04.md#ko9-6)　·　[工作范围 · Scope of work](atlas-04.md#ko9-7)　·　[条件承诺 · Conditional commitment](atlas-04.md#ko9-11)　·　[收件人分析 · Recipient analysis](atlas-04.md#ko9-12)　·　[最少必要信息 · Minimum necessary information](atlas-04.md#ko9-13)　·　[责任边界 · Responsibility boundaries](atlas-04.md#ko9-14)　·　[渠道选择 · Channel selection](atlas-04.md#ko9-15)　·　[结案通知 · Closure notice](atlas-04.md#ko9-20)　·　[称谓 · Form of address](atlas-04.md#ko9-22)　·　[承诺强度 · Degree of commitment](atlas-04.md#ko9-24)　·　[回执确认 · Acknowledgment](atlas-04.md#ko9-31)　·　[异步沟通 · Asynchronous communication](atlas-04.md#ko9-32)　·　[收件人栏 · To field](atlas-04.md#ko9-52)　·　[抄送 · CC](atlas-04.md#ko9-53)　·　[密送 · BCC](atlas-04.md#ko9-54)　·　[主题行 · Subject line](atlas-04.md#ko9-55)　·　[上下文恢复 · Context recap](atlas-04.md#ko9-56)　·　[闭环沟通 · Closed-loop communication](atlas-04.md#ko9-57)　·　[行动摘要 · Action recap](atlas-04.md#ko9-58)　·　[响应时限 · Response time](atlas-04.md#ko9-59)　·　[升级沟通 · Escalation](atlas-04.md#ko9-60)

**交接与责任 · Handoffs**　[交接记录 · Handoff note](atlas-03.md#ko7-1)　·　[完成定义 · Definition of done](atlas-03.md#ko7-5)　·　[授权范围 · Scope of authority](atlas-03.md#ko7-9)　·　[可追溯性 · Traceability](atlas-03.md#ko7-10)　·　[状态更新 · Status update](atlas-03.md#ko7-11)　·　[外部依赖 · External dependency](atlas-03.md#ko7-17)　·　[阻塞项 · Blocker](atlas-03.md#ko7-19)　·　[变更记录 · Change log](atlas-03.md#ko7-20)　·　[利益相关方 · Stakeholder](atlas-03.md#ko7-21)　·　[交付物 · Deliverable](atlas-03.md#ko7-22)　·　[决策人 · Decision maker](atlas-03.md#ko7-26)　·　[行动项 · Action item](atlas-03.md#ko7-27)　·　[里程碑 · Milestone](atlas-03.md#ko7-30)　·　[剩余工作量 · Remaining work](atlas-03.md#ko7-31)　·　[升级机制 · Escalation path](atlas-03.md#ko7-32)　·　[问题日志 · Issue log](atlas-03.md#ko7-54)　·　[决策日志 · Decision log](atlas-03.md#ko7-59)　·　[责任分配矩阵 · RACI matrix](atlas-03.md#ko7-60)　·　[关键依赖 · Critical dependency](atlas-03.md#ko7-61)

<a id="k07-08"></a>

## 07.08　搬家与物品清单 · Moving inventories

[原课示范 · Original exercise](studio-07.md#t07-08)　·　[本卷目录 · Contents](#toc)

给物品贴上保留、待确认、可转赠标签，不替他人决定处置

Label items as keep, needs review or possible donation without deciding for others

**检查材料 · Evidence**　保留物品占用体积 · volume of retained items

**本题重点 · Key decision**　[物品分拣 · Item sorting](atlas-13.md#k07-08)

**同组术语 · Related terms**　[打包清单 · Packing list](atlas-13.md#k07-04)　·　[无障碍路径 · Accessible route](atlas-13.md#k07-05)　·　[续航余量 · Range margin](atlas-13.md#k07-06)　·　[要件清单 · Document checklist](atlas-13.md#k07-07)　·　[纪念仪式 · Commemorative ritual](atlas-13.md#k07-13)

**术语辨析 · Compare terms**　[时间块 · Time blocking](atlas-21.md#kx07-1a)　·　[碎片时间 · Fragmented time](atlas-21.md#kx07-1b)　·　[长期目标 · Long-term goal](atlas-21.md#kx07-2a)　·　[短期目标 · Short-term goal](atlas-21.md#kx07-2b)　·　[习惯触发器 · Habit trigger](atlas-21.md#kx07-3a)　·　[习惯奖励 · Habit reward](atlas-21.md#kx07-3b)　·　[备选路线 · Alternative route](atlas-21.md#kx07-6a)　·　[必经停靠点 · Mandatory stopover](atlas-21.md#kx07-6b)　·　[二手成色 · Second-hand condition](atlas-21.md#kx07-9a)　·　[二手功能状态 · Functional status](atlas-21.md#kx07-9b)

**排程与产能 · Scheduling and capacity**　[完成定义 · Definition of done](atlas-03.md#ko7-5)　·　[完成率 · Completion rate](atlas-03.md#ko7-6)　·　[预警阈值 · Warning threshold](atlas-03.md#ko7-7)　·　[可用容量 · Available capacity](atlas-03.md#ko7-14)　·　[外部依赖 · External dependency](atlas-03.md#ko7-17)　·　[阻塞项 · Blocker](atlas-03.md#ko7-19)　·　[在制品 · Work in progress](atlas-03.md#ko7-28)　·　[瓶颈 · Bottleneck](atlas-03.md#ko7-29)　·　[里程碑 · Milestone](atlas-03.md#ko7-30)　·　[剩余工作量 · Remaining work](atlas-03.md#ko7-31)　·　[积压量 · Backlog size](atlas-03.md#ko7-33)　·　[吞吐量 · Throughput](atlas-03.md#ko7-34)　·　[周期时间 · Cycle time](atlas-03.md#ko7-35)　·　[前置时间 · Lead time](atlas-03.md#ko7-36)　·　[工作项年龄 · Work item age](atlas-03.md#ko7-37)　·　[在制品上限 · WIP limit](atlas-03.md#ko7-38)　·　[净消化量 · Net backlog reduction](atlas-03.md#ko7-39)　·　[返工率 · Rework rate](atlas-03.md#ko7-40)　·　[准时交付率 · On-time delivery rate](atlas-03.md#ko7-41)　·　[燃尽图 · Burndown](atlas-03.md#ko7-42)　·　[燃起图 · Burnup](atlas-03.md#ko7-43)　·　[关键依赖 · Critical dependency](atlas-03.md#ko7-61)　·　[并行工序 · Parallel tasks](atlas-10.md#ko21-14)　·　[关键路径 · Critical path](atlas-10.md#ko21-24)　·　[主动工时 · Active time](atlas-10.md#ko21-74)　·　[被动工时 · Passive time](atlas-10.md#ko21-75)　·　[工序依赖 · Task dependency](atlas-10.md#ko21-76)　·　[处理能力 · Processing capacity](atlas-05.md#ko13-14)　·　[容量上限 · Capacity](atlas-02.md#ko5-16)　·　[容量余量 · Spare capacity](atlas-03.md#ko8-15)

**交接与责任 · Handoffs**　[交接记录 · Handoff note](atlas-03.md#ko7-1)　·　[授权范围 · Scope of authority](atlas-03.md#ko7-9)　·　[可追溯性 · Traceability](atlas-03.md#ko7-10)　·　[状态更新 · Status update](atlas-03.md#ko7-11)　·　[变更记录 · Change log](atlas-03.md#ko7-20)　·　[利益相关方 · Stakeholder](atlas-03.md#ko7-21)　·　[交付物 · Deliverable](atlas-03.md#ko7-22)　·　[决策人 · Decision maker](atlas-03.md#ko7-26)　·　[行动项 · Action item](atlas-03.md#ko7-27)　·　[升级机制 · Escalation path](atlas-03.md#ko7-32)　·　[问题日志 · Issue log](atlas-03.md#ko7-54)　·　[决策日志 · Decision log](atlas-03.md#ko7-59)　·　[责任分配矩阵 · RACI matrix](atlas-03.md#ko7-60)　·　[上下文恢复 · Context recap](atlas-04.md#ko9-56)　·　[闭环沟通 · Closed-loop communication](atlas-04.md#ko9-57)　·　[行动摘要 · Action recap](atlas-04.md#ko9-58)　·　[响应时限 · Response time](atlas-04.md#ko9-59)　·　[升级沟通 · Escalation](atlas-04.md#ko9-60)

**规格与实测 · Specifications**　[适配性 · Fit](atlas-06.md#ko15-1)　·　[使用说明 · Usage instructions](atlas-06.md#ko15-3)　·　[使用场景 · Use case](atlas-06.md#ko15-4)　·　[净尺寸 · Clear dimension](atlas-06.md#ko15-5)　·　[视差误差 · Parallax error](atlas-06.md#ko15-8)　·　[规格限制 · Specification limit](atlas-06.md#ko15-9)　·　[主张佐证 · Claim substantiation](atlas-06.md#ko15-10)　·　[测量误差 · Measurement error](atlas-06.md#ko15-11)　·　[标称容量 · Nominal capacity](atlas-06.md#ko15-12)　·　[使用限制 · Use limitations](atlas-06.md#ko15-14)　·　[正对取景 · Straight-on view](atlas-06.md#ko15-15)　·　[型号核对 · Model identification](atlas-06.md#ko15-16)　·　[统计范围 · Reporting scope](atlas-06.md#ko15-17)　·　[计量单位换算 · Unit conversion](atlas-06.md#ko15-18)　·　[测试条件 · Test conditions](atlas-06.md#ko15-20)　·　[公差 · Tolerance](atlas-06.md#ko15-22)　·　[参照物 · Scale reference](atlas-06.md#ko15-25)　·　[证据链 · Evidence trail](atlas-06.md#ko15-27)　·　[最小间隙 · Minimum clearance](atlas-06.md#ko15-28)　·　[尺寸图 · Dimension drawing](atlas-06.md#ko15-29)　·　[包装清单 · Package contents](atlas-06.md#ko15-30)　·　[使用前提 · Prerequisite for use](atlas-06.md#ko15-31)

<a id="k07-09"></a>

## 07.09　维修还是换新 · Repair or replace

[原课示范 · Original exercise](studio-07.md#t07-09)　·　[本卷目录 · Contents](#toc)

查报价后对比新机价再决定是否修

Compare the quote with the new unit price before deciding to repair

**检查材料 · Evidence**　含运费的维修总额 · repair total including delivery

**本题重点 · Key decision**　[维修成本比 · Repair cost ratio](atlas-13.md#k07-09)

**同组术语 · Related terms**　[验机记录 · Inspection record](atlas-13.md#k07-10)　·　[凭证留存 · Proof retention](atlas-13.md#k07-11)　·　[礼物预算 · Gift budget](atlas-13.md#k07-12)　·　[日期标签 · Date label](atlas-13.md#k07-14)　·　[命名规则 · Naming convention](atlas-13.md#k07-15)

**术语辨析 · Compare terms**　[时间块 · Time blocking](atlas-21.md#kx07-1a)　·　[碎片时间 · Fragmented time](atlas-21.md#kx07-1b)　·　[长期目标 · Long-term goal](atlas-21.md#kx07-2a)　·　[短期目标 · Short-term goal](atlas-21.md#kx07-2b)　·　[习惯触发器 · Habit trigger](atlas-21.md#kx07-3a)　·　[习惯奖励 · Habit reward](atlas-21.md#kx07-3b)　·　[备选路线 · Alternative route](atlas-21.md#kx07-6a)　·　[必经停靠点 · Mandatory stopover](atlas-21.md#kx07-6b)　·　[二手成色 · Second-hand condition](atlas-21.md#kx07-9a)　·　[二手功能状态 · Functional status](atlas-21.md#kx07-9b)

**成本权衡 · Cost trade-offs**　[增量成本 · Incremental cost](atlas-09.md#ko20-1)　·　[可维护性 · Maintainability](atlas-09.md#ko20-3)　·　[到手总价 · Total purchase cost](atlas-09.md#ko20-9)　·　[可选费用 · Optional cost](atlas-09.md#ko20-16)　·　[总拥有成本 · Total cost of ownership · TCO](atlas-09.md#ko20-18)　·　[情景分析 · Scenario analysis](atlas-09.md#ko20-19)　·　[成本交叉点 · Cost crossover point](atlas-09.md#ko20-20)　·　[使用频率 · Usage frequency](atlas-09.md#ko20-21)　·　[耗材成本 · Consumable cost](atlas-09.md#ko20-26)　·　[决策反转 · Preference reversal](atlas-09.md#ko20-27)　·　[固定成本 · Fixed cost](atlas-09.md#ko20-28)　·　[边际成本 · Marginal cost](atlas-09.md#ko20-29)　·　[残值 · Residual value](atlas-09.md#ko20-30)　·　[沉没成本 · Sunk cost](atlas-09.md#ko20-31)　·　[有效产出成本 · Cost per usable unit](atlas-09.md#ko20-32)　·　[参考价格 · Reference price](atlas-09.md#ko20-56)　·　[锚定效应 · Anchoring effect](atlas-09.md#ko20-57)　·　[框架效应 · Framing effect](atlas-09.md#ko20-58)　·　[捆绑定价 · Bundle pricing](atlas-09.md#ko20-59)　·　[替代成本 · Replacement cost](atlas-09.md#ko20-60)　·　[盈亏平衡量 · Break-even quantity](atlas-09.md#ko20-61)　·　[确认偏误 · Confirmation bias](atlas-09.md#ko20-62)　·　[后悔值 · Regret](atlas-09.md#ko20-63)

**对照实测 · Controlled comparison**　[最低要求 · Minimum requirement](atlas-09.md#ko20-2)　·　[需求规格 · Requirements specification](atlas-09.md#ko20-4)　·　[净空 · Clearance](atlas-09.md#ko20-5)　·　[可比性 · Comparability](atlas-09.md#ko20-6)　·　[非补偿性规则 · Noncompensatory rule](atlas-09.md#ko20-7)　·　[可用性测试 · Usability test](atlas-09.md#ko20-8)　·　[外廓尺寸 · Overall dimensions](atlas-09.md#ko20-12)　·　[净重 · Net weight](atlas-09.md#ko20-13)　·　[否决条件 · Veto criterion](atlas-09.md#ko20-14)　·　[观察期 · Observation period](atlas-09.md#ko20-15)　·　[配对比较 · Paired comparison](atlas-09.md#ko20-17)　·　[兼容性 · Compatibility](atlas-09.md#ko20-22)　·　[标准化比较 · Like-for-like comparison](atlas-09.md#ko20-23)　·　[交叉试验 · Crossover design](atlas-09.md#ko20-25)　·　[基准测试 · Benchmark](atlas-09.md#ko20-46)　·　[控制变量 · Controlled variable](atlas-09.md#ko20-47)　·　[重复测量 · Repeated measures](atlas-09.md#ko20-48)　·　[顺序效应 · Order effect](atlas-09.md#ko20-49)　·　[盲测 · Blind test](atlas-09.md#ko20-50)　·　[主观量表 · Rating scale](atlas-09.md#ko20-51)　·　[失效模式 · Failure mode](atlas-09.md#ko20-52)　·　[耐久性 · Durability](atlas-09.md#ko20-53)　·　[维修周期 · Repair turnaround](atlas-09.md#ko20-54)　·　[备件可得性 · Spare parts availability](atlas-09.md#ko20-55)

**多方案选择 · Comparing options**　[条件推荐 · Conditional recommendation](atlas-09.md#ko20-10)　·　[权重 · Criterion weight](atlas-09.md#ko20-11)　·　[优先级排序 · Prioritization](atlas-09.md#ko20-24)　·　[决策矩阵 · Decision matrix](atlas-09.md#ko20-33)　·　[效益型指标 · Benefit criterion](atlas-09.md#ko20-34)　·　[成本型指标 · Cost criterion](atlas-09.md#ko20-35)　·　[极差归一化 · Min-max scaling](atlas-09.md#ko20-36)　·　[加权评分 · Weighted scoring](atlas-09.md#ko20-37)　·　[等权法 · Equal weighting](atlas-09.md#ko20-38)　·　[支配关系 · Dominance](atlas-09.md#ko20-39)　·　[帕累托前沿 · Pareto frontier](atlas-09.md#ko20-40)　·　[字典序法 · Lexicographic rule](atlas-09.md#ko20-41)　·　[满意化决策 · Satisficing](atlas-09.md#ko20-42)　·　[敏感性分析 · Sensitivity analysis](atlas-09.md#ko20-43)　·　[权衡曲线 · Trade-off curve](atlas-09.md#ko20-44)　·　[单位性能成本 · Cost per performance unit](atlas-09.md#ko20-45)　·　[对比表 · Comparison table](atlas-02.md#ko5-2)　·　[风险提示 · Cautionary note](atlas-02.md#ko5-3)

<a id="k07-10"></a>

## 07.10　二手物品交易 · Secondhand buying and selling

[原课示范 · Original exercise](studio-07.md#t07-10)　·　[本卷目录 · Contents](#toc)

对照已提供的验机报告与外观照片，标记缺少凭据的情况

Compare the supplied inspection report with photos and flag any missing evidence

**检查材料 · Evidence**　无法核实的设备历史 · unverified device history

**本题重点 · Key decision**　[验机记录 · Inspection record](atlas-13.md#k07-10)

**同组术语 · Related terms**　[维修成本比 · Repair cost ratio](atlas-13.md#k07-09)　·　[凭证留存 · Proof retention](atlas-13.md#k07-11)　·　[礼物预算 · Gift budget](atlas-13.md#k07-12)　·　[日期标签 · Date label](atlas-13.md#k07-14)　·　[命名规则 · Naming convention](atlas-13.md#k07-15)

**术语辨析 · Compare terms**　[时间块 · Time blocking](atlas-21.md#kx07-1a)　·　[碎片时间 · Fragmented time](atlas-21.md#kx07-1b)　·　[长期目标 · Long-term goal](atlas-21.md#kx07-2a)　·　[短期目标 · Short-term goal](atlas-21.md#kx07-2b)　·　[习惯触发器 · Habit trigger](atlas-21.md#kx07-3a)　·　[习惯奖励 · Habit reward](atlas-21.md#kx07-3b)　·　[备选路线 · Alternative route](atlas-21.md#kx07-6a)　·　[必经停靠点 · Mandatory stopover](atlas-21.md#kx07-6b)　·　[二手成色 · Second-hand condition](atlas-21.md#kx07-9a)　·　[二手功能状态 · Functional status](atlas-21.md#kx07-9b)

**商品档案 · Catalog data**　[净尺寸 · Clear dimension](atlas-06.md#ko15-5)　·　[品类词 · Product category keyword](atlas-06.md#ko15-6)　·　[规格限制 · Specification limit](atlas-06.md#ko15-9)　·　[标称容量 · Nominal capacity](atlas-06.md#ko15-12)　·　[描述性标题 · Descriptive title](atlas-06.md#ko15-13)　·　[型号核对 · Model identification](atlas-06.md#ko15-16)　·　[计量单位换算 · Unit conversion](atlas-06.md#ko15-18)　·　[库存单位 · Stock keeping unit · SKU](atlas-06.md#ko15-19)　·　[公差 · Tolerance](atlas-06.md#ko15-22)　·　[尺寸图 · Dimension drawing](atlas-06.md#ko15-29)　·　[包装清单 · Package contents](atlas-06.md#ko15-30)　·　[商品变体 · Product variant](atlas-06.md#ko15-33)　·　[商品组标识 · Item group ID](atlas-06.md#ko15-34)　·　[全球贸易项目代码 · GTIN](atlas-06.md#ko15-35)　·　[制造商零件号 · MPN](atlas-06.md#ko15-36)　·　[商品分类 · Product taxonomy](atlas-06.md#ko15-37)　·　[属性值 · Attribute value](atlas-06.md#ko15-38)　·　[材质成分 · Material composition](atlas-06.md#ko15-39)　·　[净重 · Net weight](atlas-06.md#ko15-40)　·　[毛重 · Gross weight](atlas-06.md#ko15-41)　·　[起订量 · Minimum order quantity](atlas-06.md#ko15-42)　·　[供货状态 · Availability](atlas-07.md#ko15-43)　·　[组合装 · Bundle](atlas-07.md#ko15-54)　·　[多件装 · Multipack](atlas-07.md#ko15-55)　·　[单位价格 · Unit price](atlas-07.md#ko15-56)　·　[计价单位 · Pricing unit](atlas-07.md#ko15-57)　·　[可选配件 · Optional accessory](atlas-07.md#ko15-58)

**对照实测 · Controlled comparison**　[最低要求 · Minimum requirement](atlas-09.md#ko20-2)　·　[可维护性 · Maintainability](atlas-09.md#ko20-3)　·　[需求规格 · Requirements specification](atlas-09.md#ko20-4)　·　[净空 · Clearance](atlas-09.md#ko20-5)　·　[可比性 · Comparability](atlas-09.md#ko20-6)　·　[非补偿性规则 · Noncompensatory rule](atlas-09.md#ko20-7)　·　[可用性测试 · Usability test](atlas-09.md#ko20-8)　·　[外廓尺寸 · Overall dimensions](atlas-09.md#ko20-12)　·　[否决条件 · Veto criterion](atlas-09.md#ko20-14)　·　[观察期 · Observation period](atlas-09.md#ko20-15)　·　[配对比较 · Paired comparison](atlas-09.md#ko20-17)　·　[使用频率 · Usage frequency](atlas-09.md#ko20-21)　·　[兼容性 · Compatibility](atlas-09.md#ko20-22)　·　[标准化比较 · Like-for-like comparison](atlas-09.md#ko20-23)　·　[交叉试验 · Crossover design](atlas-09.md#ko20-25)　·　[有效产出成本 · Cost per usable unit](atlas-09.md#ko20-32)　·　[基准测试 · Benchmark](atlas-09.md#ko20-46)　·　[控制变量 · Controlled variable](atlas-09.md#ko20-47)　·　[重复测量 · Repeated measures](atlas-09.md#ko20-48)　·　[顺序效应 · Order effect](atlas-09.md#ko20-49)　·　[盲测 · Blind test](atlas-09.md#ko20-50)　·　[主观量表 · Rating scale](atlas-09.md#ko20-51)　·　[失效模式 · Failure mode](atlas-09.md#ko20-52)　·　[耐久性 · Durability](atlas-09.md#ko20-53)　·　[维修周期 · Repair turnaround](atlas-09.md#ko20-54)　·　[备件可得性 · Spare parts availability](atlas-09.md#ko20-55)

**协商与取舍 · Negotiation**　[明确拒绝 · Direct refusal](atlas-04.md#ko9-1)　·　[工作范围 · Scope of work](atlas-04.md#ko9-7)　·　[权衡 · Trade-off](atlas-04.md#ko9-8)　·　[异议处理 · Objection handling](atlas-04.md#ko9-9)　·　[条件承诺 · Conditional commitment](atlas-04.md#ko9-11)　·　[责任边界 · Responsibility boundaries](atlas-04.md#ko9-14)　·　[范围变更 · Scope change](atlas-04.md#ko9-16)　·　[承诺强度 · Degree of commitment](atlas-04.md#ko9-24)　·　[备选方案 · Alternative proposal](atlas-04.md#ko9-25)　·　[请求理由 · Account giving](atlas-04.md#ko9-40)　·　[面子维护 · Facework](atlas-04.md#ko9-41)　·　[立场 · Position](atlas-04.md#ko9-42)　·　[利益 · Interest](atlas-04.md#ko9-43)　·　[最佳替代方案 · BATNA](atlas-04.md#ko9-44)　·　[保留底线 · Reservation point](atlas-04.md#ko9-45)　·　[可协议区间 · ZOPA](atlas-04.md#ko9-46)　·　[锚定 · Anchoring](atlas-04.md#ko9-47)　·　[条件交换 · Conditional concession](atlas-04.md#ko9-48)　·　[打包提案 · Package offer](atlas-04.md#ko9-49)　·　[重构问题 · Reframing](atlas-04.md#ko9-50)　·　[客观标准 · Objective criteria](atlas-04.md#ko9-51)

**来源核查 · Source checks**　[引语核实 · Quote verification](atlas-01.md#ko4-8)　·　[直接引语 · Direct quotation](atlas-01.md#ko4-15)　·　[更正启事 · Correction notice](atlas-02.md#ko4-20)　·　[转述 · Paraphrase](atlas-02.md#ko4-25)　·　[限定语 · Qualifier](atlas-02.md#ko4-30)　·　[消息源 · Source](atlas-02.md#ko4-33)　·　[归因标记 · Attribution](atlas-02.md#ko4-34)　·　[独立信源 · Independent source](atlas-02.md#ko4-35)　·　[一手资料 · Primary source](atlas-02.md#ko4-36)　·　[背景段 · Nut graf](atlas-02.md#ko4-37)　·　[事实性主张 · Factual claim](atlas-02.md#ko4-38)　·　[价值判断 · Value judgment](atlas-02.md#ko4-39)　·　[以偏概全 · Hasty generalization](atlas-02.md#ko4-43)　·　[研究局限 · Study limitations](atlas-05.md#ko12-3)　·　[证据溯源 · Evidence tracing](atlas-05.md#ko12-9)　·　[批判性评价 · Critical appraisal](atlas-05.md#ko12-10)　·　[原始研究 · Primary study](atlas-05.md#ko12-26)

<a id="k07-11"></a>

## 07.11　退换货与消费申诉 · Returns and complaints

[原课示范 · Original exercise](studio-07.md#t07-11)　·　[本卷目录 · Contents](#toc)

退货前截图保存商品页和客服对话

Screenshot the product page and customer service chat before returning

**检查材料 · Evidence**　票据日期的辅助证据 · corroborating date record

**本题重点 · Key decision**　[凭证留存 · Proof retention](atlas-13.md#k07-11)

**同组术语 · Related terms**　[维修成本比 · Repair cost ratio](atlas-13.md#k07-09)　·　[验机记录 · Inspection record](atlas-13.md#k07-10)　·　[礼物预算 · Gift budget](atlas-13.md#k07-12)　·　[日期标签 · Date label](atlas-13.md#k07-14)　·　[命名规则 · Naming convention](atlas-13.md#k07-15)

**术语辨析 · Compare terms**　[时间块 · Time blocking](atlas-21.md#kx07-1a)　·　[碎片时间 · Fragmented time](atlas-21.md#kx07-1b)　·　[长期目标 · Long-term goal](atlas-21.md#kx07-2a)　·　[短期目标 · Short-term goal](atlas-21.md#kx07-2b)　·　[习惯触发器 · Habit trigger](atlas-21.md#kx07-3a)　·　[习惯奖励 · Habit reward](atlas-21.md#kx07-3b)　·　[备选路线 · Alternative route](atlas-21.md#kx07-6a)　·　[必经停靠点 · Mandatory stopover](atlas-21.md#kx07-6b)　·　[二手成色 · Second-hand condition](atlas-21.md#kx07-9a)　·　[二手功能状态 · Functional status](atlas-21.md#kx07-9b)

**沟通边界 · Communication boundaries**　[明确拒绝 · Direct refusal](atlas-04.md#ko9-1)　·　[回复期限 · Response deadline](atlas-04.md#ko9-2)　·　[会话修复 · Conversational repair](atlas-04.md#ko9-3)　·　[澄清性问题 · Clarifying question](atlas-04.md#ko9-4)　·　[礼貌策略 · Politeness strategy](atlas-04.md#ko9-5)　·　[选择性披露 · Selective disclosure](atlas-04.md#ko9-6)　·　[工作范围 · Scope of work](atlas-04.md#ko9-7)　·　[权衡 · Trade-off](atlas-04.md#ko9-8)　·　[消歧 · Disambiguation](atlas-04.md#ko9-10)　·　[条件承诺 · Conditional commitment](atlas-04.md#ko9-11)　·　[收件人分析 · Recipient analysis](atlas-04.md#ko9-12)　·　[最少必要信息 · Minimum necessary information](atlas-04.md#ko9-13)　·　[责任边界 · Responsibility boundaries](atlas-04.md#ko9-14)　·　[渠道选择 · Channel selection](atlas-04.md#ko9-15)　·　[明确同意 · Explicit consent](atlas-04.md#ko9-17)　·　[言语行为 · Speech act](atlas-04.md#ko9-21)　·　[称谓 · Form of address](atlas-04.md#ko9-22)　·　[信息边界 · Privacy boundary](atlas-04.md#ko9-23)　·　[承诺强度 · Degree of commitment](atlas-04.md#ko9-24)　·　[备选方案 · Alternative proposal](atlas-04.md#ko9-25)　·　[复述确认 · Check-back](atlas-04.md#ko9-26)　·　[歧义 · Ambiguity](atlas-04.md#ko9-27)　·　[缓和语 · Mitigator](atlas-04.md#ko9-28)　·　[共同基础 · Common ground](atlas-04.md#ko9-30)　·　[失物招领启事 · Found-item notice](atlas-04.md#ko9-18)

**协商与取舍 · Negotiation**　[异议处理 · Objection handling](atlas-04.md#ko9-9)　·　[范围变更 · Scope change](atlas-04.md#ko9-16)　·　[请求理由 · Account giving](atlas-04.md#ko9-40)　·　[面子维护 · Facework](atlas-04.md#ko9-41)　·　[立场 · Position](atlas-04.md#ko9-42)　·　[利益 · Interest](atlas-04.md#ko9-43)　·　[最佳替代方案 · BATNA](atlas-04.md#ko9-44)　·　[保留底线 · Reservation point](atlas-04.md#ko9-45)　·　[可协议区间 · ZOPA](atlas-04.md#ko9-46)　·　[锚定 · Anchoring](atlas-04.md#ko9-47)　·　[条件交换 · Conditional concession](atlas-04.md#ko9-48)　·　[打包提案 · Package offer](atlas-04.md#ko9-49)　·　[重构问题 · Reframing](atlas-04.md#ko9-50)　·　[客观标准 · Objective criteria](atlas-04.md#ko9-51)

**邮件与跟进 · Correspondence**　[结案通知 · Closure notice](atlas-04.md#ko9-20)　·　[回执确认 · Acknowledgment](atlas-04.md#ko9-31)　·　[异步沟通 · Asynchronous communication](atlas-04.md#ko9-32)　·　[收件人栏 · To field](atlas-04.md#ko9-52)　·　[抄送 · CC](atlas-04.md#ko9-53)　·　[密送 · BCC](atlas-04.md#ko9-54)　·　[主题行 · Subject line](atlas-04.md#ko9-55)　·　[上下文恢复 · Context recap](atlas-04.md#ko9-56)　·　[闭环沟通 · Closed-loop communication](atlas-04.md#ko9-57)　·　[行动摘要 · Action recap](atlas-04.md#ko9-58)　·　[响应时限 · Response time](atlas-04.md#ko9-59)　·　[升级沟通 · Escalation](atlas-04.md#ko9-60)

**来源核查 · Source checks**　[引语核实 · Quote verification](atlas-01.md#ko4-8)　·　[直接引语 · Direct quotation](atlas-01.md#ko4-15)　·　[更正启事 · Correction notice](atlas-02.md#ko4-20)　·　[转述 · Paraphrase](atlas-02.md#ko4-25)　·　[限定语 · Qualifier](atlas-02.md#ko4-30)　·　[消息源 · Source](atlas-02.md#ko4-33)　·　[归因标记 · Attribution](atlas-02.md#ko4-34)　·　[独立信源 · Independent source](atlas-02.md#ko4-35)　·　[一手资料 · Primary source](atlas-02.md#ko4-36)　·　[背景段 · Nut graf](atlas-02.md#ko4-37)　·　[事实性主张 · Factual claim](atlas-02.md#ko4-38)　·　[价值判断 · Value judgment](atlas-02.md#ko4-39)　·　[以偏概全 · Hasty generalization](atlas-02.md#ko4-43)　·　[研究局限 · Study limitations](atlas-05.md#ko12-3)　·　[证据溯源 · Evidence tracing](atlas-05.md#ko12-9)　·　[批判性评价 · Critical appraisal](atlas-05.md#ko12-10)　·　[原始研究 · Primary study](atlas-05.md#ko12-26)

<a id="k07-12"></a>

## 07.12　礼物挑选与祝福 · Gift selection and notes

[原课示范 · Original exercise](studio-07.md#t07-12)　·　[本卷目录 · Contents](#toc)

先定预算再挑礼物不超支

Set the budget first then pick a gift within it

**检查材料 · Evidence**　分摊之和与预算差额 · contributions versus budget

**本题重点 · Key decision**　[礼物预算 · Gift budget](atlas-13.md#k07-12)

**同组术语 · Related terms**　[维修成本比 · Repair cost ratio](atlas-13.md#k07-09)　·　[验机记录 · Inspection record](atlas-13.md#k07-10)　·　[凭证留存 · Proof retention](atlas-13.md#k07-11)　·　[日期标签 · Date label](atlas-13.md#k07-14)　·　[命名规则 · Naming convention](atlas-13.md#k07-15)

**术语辨析 · Compare terms**　[时间块 · Time blocking](atlas-21.md#kx07-1a)　·　[碎片时间 · Fragmented time](atlas-21.md#kx07-1b)　·　[长期目标 · Long-term goal](atlas-21.md#kx07-2a)　·　[短期目标 · Short-term goal](atlas-21.md#kx07-2b)　·　[习惯触发器 · Habit trigger](atlas-21.md#kx07-3a)　·　[习惯奖励 · Habit reward](atlas-21.md#kx07-3b)　·　[备选路线 · Alternative route](atlas-21.md#kx07-6a)　·　[必经停靠点 · Mandatory stopover](atlas-21.md#kx07-6b)　·　[二手成色 · Second-hand condition](atlas-21.md#kx07-9a)　·　[二手功能状态 · Functional status](atlas-21.md#kx07-9b)

**多方案选择 · Comparing options**　[最低要求 · Minimum requirement](atlas-09.md#ko20-2)　·　[需求规格 · Requirements specification](atlas-09.md#ko20-4)　·　[可比性 · Comparability](atlas-09.md#ko20-6)　·　[非补偿性规则 · Noncompensatory rule](atlas-09.md#ko20-7)　·　[可用性测试 · Usability test](atlas-09.md#ko20-8)　·　[条件推荐 · Conditional recommendation](atlas-09.md#ko20-10)　·　[权重 · Criterion weight](atlas-09.md#ko20-11)　·　[否决条件 · Veto criterion](atlas-09.md#ko20-14)　·　[配对比较 · Paired comparison](atlas-09.md#ko20-17)　·　[情景分析 · Scenario analysis](atlas-09.md#ko20-19)　·　[使用频率 · Usage frequency](atlas-09.md#ko20-21)　·　[标准化比较 · Like-for-like comparison](atlas-09.md#ko20-23)　·　[优先级排序 · Prioritization](atlas-09.md#ko20-24)　·　[决策反转 · Preference reversal](atlas-09.md#ko20-27)　·　[决策矩阵 · Decision matrix](atlas-09.md#ko20-33)　·　[效益型指标 · Benefit criterion](atlas-09.md#ko20-34)　·　[成本型指标 · Cost criterion](atlas-09.md#ko20-35)　·　[极差归一化 · Min-max scaling](atlas-09.md#ko20-36)　·　[加权评分 · Weighted scoring](atlas-09.md#ko20-37)　·　[等权法 · Equal weighting](atlas-09.md#ko20-38)　·　[支配关系 · Dominance](atlas-09.md#ko20-39)　·　[帕累托前沿 · Pareto frontier](atlas-09.md#ko20-40)　·　[字典序法 · Lexicographic rule](atlas-09.md#ko20-41)　·　[满意化决策 · Satisficing](atlas-09.md#ko20-42)　·　[敏感性分析 · Sensitivity analysis](atlas-09.md#ko20-43)　·　[权衡曲线 · Trade-off curve](atlas-09.md#ko20-44)　·　[单位性能成本 · Cost per performance unit](atlas-09.md#ko20-45)　·　[对比表 · Comparison table](atlas-02.md#ko5-2)　·　[风险提示 · Cautionary note](atlas-02.md#ko5-3)

**读者与语气 · Audience and register**　[读者分析 · Audience analysis](atlas-01.md#ko4-4)　·　[句子节奏 · Sentence rhythm](atlas-01.md#ko4-9)　·　[受众转换 · Audience adaptation](atlas-01.md#ko4-11)　·　[语域 · Register](atlas-02.md#ko4-16)　·　[指代消解 · Reference resolution](atlas-02.md#ko4-17)　·　[目标读者 · Target audience](atlas-02.md#ko4-21)　·　[转述 · Paraphrase](atlas-02.md#ko4-25)　·　[主动语态 · Active voice](atlas-02.md#ko4-26)　·　[限定语 · Qualifier](atlas-02.md#ko4-30)　·　[礼貌策略 · Politeness strategy](atlas-04.md#ko9-5)　·　[消歧 · Disambiguation](atlas-04.md#ko9-10)　·　[收件人分析 · Recipient analysis](atlas-04.md#ko9-12)　·　[称谓 · Form of address](atlas-04.md#ko9-22)　·　[歧义 · Ambiguity](atlas-04.md#ko9-27)　·　[缓和语 · Mitigator](atlas-04.md#ko9-28)

**真实需求 · User needs**　[问题访谈 · Problem interview](atlas-05.md#ko13-1)　·　[转换成本 · Switching cost](atlas-05.md#ko13-2)　·　[支付意愿 · Willingness to pay · WTP](atlas-05.md#ko13-3)　·　[招募标准 · Recruitment criteria](atlas-05.md#ko13-4)　·　[替代方案 · Alternative solution](atlas-05.md#ko13-5)　·　[关键假设 · Critical assumption](atlas-05.md#ko13-6)　·　[抽样偏差 · Sampling bias](atlas-05.md#ko13-11)　·　[需求假设 · Demand hypothesis](atlas-05.md#ko13-12)　·　[覆盖偏差 · Coverage bias](atlas-05.md#ko13-19)　·　[早期采用者 · Early adopter](atlas-06.md#ko13-21)　·　[现有替代方案 · Status quo](atlas-06.md#ko13-22)　·　[可证伪性 · Falsifiability](atlas-06.md#ko13-23)　·　[待办任务 · Jobs to be done](atlas-06.md#ko13-33)　·　[触发事件 · Trigger event](atlas-06.md#ko13-34)　·　[问题频率 · Problem frequency](atlas-06.md#ko13-35)　·　[痛点强度 · Pain severity](atlas-06.md#ko13-36)　·　[绕行方案 · Workaround](atlas-06.md#ko13-37)　·　[滩头市场 · Beachhead market](atlas-06.md#ko13-38)　·　[使用者与付费者 · User and payer](atlas-06.md#ko13-39)　·　[反向筛选 · Exclusion screening](atlas-06.md#ko13-40)　·　[机会成本 · Opportunity cost](atlas-06.md#ko13-41)　·　[行为回溯 · Retrospective probing](atlas-06.md#ko14-1)　·　[价格感知 · Price perception](atlas-06.md#ko14-2)　·　[关键事件法 · Critical incident technique](atlas-06.md#ko14-23)　·　[根因分析 · Root cause analysis](atlas-06.md#ko13-27)

<a id="k07-13"></a>

## 07.13　个人纪念日安排 · Celebrations and anniversaries

[原课示范 · Original exercise](studio-07.md#t07-13)　·　[本卷目录 · Contents](#toc)

每年同一天做同一道菜

Cook the same dish every year on that date

**检查材料 · Evidence**　远程参与的时间与方式 · remote participation plan

**本题重点 · Key decision**　[纪念仪式 · Commemorative ritual](atlas-13.md#k07-13)

**同组术语 · Related terms**　[打包清单 · Packing list](atlas-13.md#k07-04)　·　[无障碍路径 · Accessible route](atlas-13.md#k07-05)　·　[续航余量 · Range margin](atlas-13.md#k07-06)　·　[要件清单 · Document checklist](atlas-13.md#k07-07)　·　[物品分拣 · Item sorting](atlas-13.md#k07-08)

**术语辨析 · Compare terms**　[时间块 · Time blocking](atlas-21.md#kx07-1a)　·　[碎片时间 · Fragmented time](atlas-21.md#kx07-1b)　·　[长期目标 · Long-term goal](atlas-21.md#kx07-2a)　·　[短期目标 · Short-term goal](atlas-21.md#kx07-2b)　·　[习惯触发器 · Habit trigger](atlas-21.md#kx07-3a)　·　[习惯奖励 · Habit reward](atlas-21.md#kx07-3b)　·　[备选路线 · Alternative route](atlas-21.md#kx07-6a)　·　[必经停靠点 · Mandatory stopover](atlas-21.md#kx07-6b)　·　[二手成色 · Second-hand condition](atlas-21.md#kx07-9a)　·　[二手功能状态 · Functional status](atlas-21.md#kx07-9b)

**路线与约束 · Routing**　[边际路程 · Incremental distance](atlas-08.md#ko19-1)　·　[停留时间 · Dwell time](atlas-08.md#ko19-2)　·　[时间窗 · Time window](atlas-08.md#ko19-3)　·　[硬约束 · Hard constraint](atlas-08.md#ko19-4)　·　[往返距离 · Round-trip distance](atlas-08.md#ko19-5)　·　[行程时间估算 · Travel time estimation](atlas-08.md#ko19-6)　·　[剩余里程 · Remaining distance allowance](atlas-08.md#ko19-7)　·　[配速 · Pace](atlas-08.md#ko19-8)　·　[备选行程 · Contingency itinerary](atlas-08.md#ko19-9)　·　[折返时间 · Turnaround time](atlas-09.md#ko19-10)　·　[共同时间窗 · Overlapping availability](atlas-09.md#ko19-11)　·　[绕行距离 · Detour distance](atlas-09.md#ko19-12)　·　[单程上限 · One-way distance limit](atlas-09.md#ko19-14)　·　[动态重规划 · En-route replanning](atlas-09.md#ko19-15)　·　[可达性 · Reachability](atlas-09.md#ko19-16)　·　[逆向排程 · Backward scheduling](atlas-09.md#ko19-17)　·　[软约束 · Soft constraint](atlas-09.md#ko19-21)　·　[折返路线 · Out-and-back route](atlas-09.md#ko19-22)　·　[时间缓冲 · Time buffer](atlas-09.md#ko19-23)　·　[累计距离 · Cumulative distance](atlas-09.md#ko19-24)　·　[休息间隔 · Rest interval](atlas-09.md#ko19-25)　·　[替代点 · Fallback stop](atlas-09.md#ko19-26)　·　[最迟出发时间 · Latest departure](atlas-09.md#ko19-27)　·　[等时圈 · Isochrone](atlas-09.md#ko19-28)　·　[停留预算 · Dwell budget](atlas-09.md#ko19-29)　·　[异地返程 · Return from a different location](atlas-09.md#ko19-30)　·　[路径不对称 · Route asymmetry](atlas-09.md#ko19-31)　·　[时间检查点 · Time checkpoint](atlas-09.md#ko19-32)　·　[环线 · Loop route](atlas-09.md#ko19-43)　·　[放射式行程 · Hub and spoke](atlas-09.md#ko19-44)　·　[单向路线 · Point-to-point route](atlas-09.md#ko19-45)　·　[锚点行程 · Anchor activity](atlas-09.md#ko19-46)　·　[地理聚类 · Geographic clustering](atlas-09.md#ko19-47)　·　[路径成本 · Path cost](atlas-09.md#ko19-48)　·　[最短路径 · Shortest path](atlas-09.md#ko19-49)　·　[时间预算 · Time budget](atlas-09.md#ko19-50)　·　[替换成本 · Substitution cost](atlas-09.md#ko19-51)

**项目成本 · Project costs**　[基期 · Base period](atlas-03.md#ko7-12)　·　[预算约束 · Budget constraint](atlas-03.md#ko7-15)　·　[交付物 · Deliverable](atlas-03.md#ko7-22)　·　[风险敞口 · Risk exposure](atlas-03.md#ko7-24)　·　[机会成本 · Opportunity cost](atlas-03.md#ko7-25)　·　[里程碑 · Milestone](atlas-03.md#ko7-30)　·　[剩余工作量 · Remaining work](atlas-03.md#ko7-31)　·　[完工预算 · Budget at completion (BAC)](atlas-03.md#ko7-44)　·　[计划价值 · Planned value (PV)](atlas-03.md#ko7-45)　·　[挣值 · Earned value (EV)](atlas-03.md#ko7-46)　·　[实际成本 · Actual cost (AC)](atlas-03.md#ko7-47)　·　[进度偏差 · Schedule variance (SV)](atlas-03.md#ko7-48)　·　[成本偏差 · Cost variance (CV)](atlas-03.md#ko7-49)　·　[进度绩效指数 · Schedule performance index (SPI)](atlas-03.md#ko7-50)　·　[成本绩效指数 · Cost performance index (CPI)](atlas-03.md#ko7-51)　·　[完工估算 · Estimate at completion (EAC)](atlas-03.md#ko7-52)　·　[尚需估算 · Estimate to complete (ETC)](atlas-03.md#ko7-53)

**排程与产能 · Scheduling and capacity**　[完成定义 · Definition of done](atlas-03.md#ko7-5)　·　[完成率 · Completion rate](atlas-03.md#ko7-6)　·　[预警阈值 · Warning threshold](atlas-03.md#ko7-7)　·　[可用容量 · Available capacity](atlas-03.md#ko7-14)　·　[外部依赖 · External dependency](atlas-03.md#ko7-17)　·　[阻塞项 · Blocker](atlas-03.md#ko7-19)　·　[在制品 · Work in progress](atlas-03.md#ko7-28)　·　[瓶颈 · Bottleneck](atlas-03.md#ko7-29)　·　[积压量 · Backlog size](atlas-03.md#ko7-33)　·　[吞吐量 · Throughput](atlas-03.md#ko7-34)　·　[周期时间 · Cycle time](atlas-03.md#ko7-35)　·　[前置时间 · Lead time](atlas-03.md#ko7-36)　·　[工作项年龄 · Work item age](atlas-03.md#ko7-37)　·　[在制品上限 · WIP limit](atlas-03.md#ko7-38)　·　[净消化量 · Net backlog reduction](atlas-03.md#ko7-39)　·　[返工率 · Rework rate](atlas-03.md#ko7-40)　·　[准时交付率 · On-time delivery rate](atlas-03.md#ko7-41)　·　[燃尽图 · Burndown](atlas-03.md#ko7-42)　·　[燃起图 · Burnup](atlas-03.md#ko7-43)　·　[关键依赖 · Critical dependency](atlas-03.md#ko7-61)　·　[并行工序 · Parallel tasks](atlas-10.md#ko21-14)　·　[关键路径 · Critical path](atlas-10.md#ko21-24)　·　[主动工时 · Active time](atlas-10.md#ko21-74)　·　[被动工时 · Passive time](atlas-10.md#ko21-75)　·　[工序依赖 · Task dependency](atlas-10.md#ko21-76)　·　[处理能力 · Processing capacity](atlas-05.md#ko13-14)　·　[容量上限 · Capacity](atlas-02.md#ko5-16)　·　[容量余量 · Spare capacity](atlas-03.md#ko8-15)

<a id="k07-14"></a>

## 07.14　家庭物资盘点 · Household supplies

[原课示范 · Original exercise](studio-07.md#t07-14)　·　[本卷目录 · Contents](#toc)

开封调料瓶贴上今天日期

Stick today’s date on the opened spice jar

**检查材料 · Evidence**　两份日期标签的来源 · source of each date

**本题重点 · Key decision**　[日期标签 · Date label](atlas-13.md#k07-14)

**同组术语 · Related terms**　[维修成本比 · Repair cost ratio](atlas-13.md#k07-09)　·　[验机记录 · Inspection record](atlas-13.md#k07-10)　·　[凭证留存 · Proof retention](atlas-13.md#k07-11)　·　[礼物预算 · Gift budget](atlas-13.md#k07-12)　·　[命名规则 · Naming convention](atlas-13.md#k07-15)

**术语辨析 · Compare terms**　[时间块 · Time blocking](atlas-21.md#kx07-1a)　·　[碎片时间 · Fragmented time](atlas-21.md#kx07-1b)　·　[长期目标 · Long-term goal](atlas-21.md#kx07-2a)　·　[短期目标 · Short-term goal](atlas-21.md#kx07-2b)　·　[习惯触发器 · Habit trigger](atlas-21.md#kx07-3a)　·　[习惯奖励 · Habit reward](atlas-21.md#kx07-3b)　·　[备选路线 · Alternative route](atlas-21.md#kx07-6a)　·　[必经停靠点 · Mandatory stopover](atlas-21.md#kx07-6b)　·　[二手成色 · Second-hand condition](atlas-21.md#kx07-9a)　·　[二手功能状态 · Functional status](atlas-21.md#kx07-9b)

**数据核对 · Reconciliation**　[对账 · Reconciliation](atlas-08.md#ko18-3)　·　[包含关系 · Subset relationship](atlas-08.md#ko18-5)　·　[零分母 · Zero denominator](atlas-08.md#ko18-6)　·　[分层分析 · Stratified analysis](atlas-08.md#ko18-17)　·　[账面结存 · Book inventory](atlas-08.md#ko18-18)　·　[盘点差异 · Inventory variance](atlas-08.md#ko18-19)　·　[截止测试 · Cutoff testing](atlas-08.md#ko18-20)　·　[统计粒度 · Granularity](atlas-08.md#ko18-21)　·　[唯一键 · Unique key](atlas-08.md#ko18-22)　·　[列联表 · Contingency table](atlas-08.md#ko18-29)　·　[边际合计 · Marginal total](atlas-08.md#ko18-30)　·　[透视表 · Pivot table](atlas-08.md#ko18-31)　·　[长表 · Long format](atlas-08.md#ko18-32)　·　[内连接 · Inner join](atlas-08.md#ko18-112)　·　[左连接 · Left join](atlas-08.md#ko18-113)　·　[全外连接 · Full outer join](atlas-08.md#ko18-114)　·　[反连接 · Anti join](atlas-08.md#ko18-115)　·　[一对多 · One-to-many](atlas-08.md#ko18-116)　·　[多对多 · Many-to-many](atlas-08.md#ko18-117)　·　[复合键 · Composite key](atlas-08.md#ko18-118)　·　[数据字典 · Data dictionary](atlas-08.md#ko18-119)　·　[缺失值填补 · Imputation](atlas-08.md#ko18-120)　·　[数据血缘 · Data lineage](atlas-08.md#ko18-121)　·　[宽表 · Wide format](atlas-08.md#ko18-122)　·　[逆透视 · Unpivot](atlas-08.md#ko18-123)　·　[行完整性 · Row integrity](atlas-04.md#ko11-12)　·　[冲突消解 · Conflict resolution](atlas-04.md#ko11-13)　·　[缺失值 · Missing value](atlas-05.md#ko11-15)

**电子表格计算 · Spreadsheet formulas**　[加权合并率 · Pooled rate](atlas-08.md#ko18-8)　·　[简单平均 · Simple mean](atlas-08.md#ko18-15)　·　[加权平均 · Weighted average](atlas-08.md#ko18-25)　·　[求和 · SUM](atlas-08.md#ko18-33)　·　[均值 · AVERAGE](atlas-08.md#ko18-34)　·　[计数 · COUNT](atlas-08.md#ko18-35)　·　[非空计数 · COUNTA](atlas-08.md#ko18-36)　·　[空白计数 · COUNTBLANK](atlas-08.md#ko18-37)　·　[最大值 · MAX](atlas-08.md#ko18-38)　·　[最小值 · MIN](atlas-08.md#ko18-39)　·　[第K大值 · LARGE](atlas-08.md#ko18-40)　·　[第K小值 · SMALL](atlas-08.md#ko18-41)　·　[中位数函数 · MEDIAN](atlas-08.md#ko18-42)　·　[单众数 · MODE.SNGL](atlas-08.md#ko18-43)　·　[样本标准差 · STDEV.S](atlas-08.md#ko18-44)　·　[总体标准差 · STDEV.P](atlas-08.md#ko18-45)　·　[包含端点的分位数 · PERCENTILE.INC](atlas-08.md#ko18-46)　·　[包含端点的四分位数 · QUARTILE.INC](atlas-08.md#ko18-47)　·　[并列排名 · RANK.EQ](atlas-08.md#ko18-48)　·　[乘积求和 · SUMPRODUCT](atlas-08.md#ko18-49)　·　[条件计数 · COUNTIF](atlas-08.md#ko18-50)　·　[多条件计数 · COUNTIFS](atlas-08.md#ko18-51)　·　[条件求和 · SUMIF](atlas-08.md#ko18-52)　·　[多条件求和 · SUMIFS](atlas-08.md#ko18-53)　·　[条件平均 · AVERAGEIF](atlas-08.md#ko18-54)　·　[多条件平均 · AVERAGEIFS](atlas-08.md#ko18-55)　·　[条件最大值 · MAXIFS](atlas-08.md#ko18-56)　·　[条件最小值 · MINIFS](atlas-08.md#ko18-57)　·　[分类汇总 · SUBTOTAL](atlas-08.md#ko18-58)

**成本权衡 · Cost trade-offs**　[增量成本 · Incremental cost](atlas-09.md#ko20-1)　·　[可维护性 · Maintainability](atlas-09.md#ko20-3)　·　[到手总价 · Total purchase cost](atlas-09.md#ko20-9)　·　[可选费用 · Optional cost](atlas-09.md#ko20-16)　·　[总拥有成本 · Total cost of ownership · TCO](atlas-09.md#ko20-18)　·　[情景分析 · Scenario analysis](atlas-09.md#ko20-19)　·　[成本交叉点 · Cost crossover point](atlas-09.md#ko20-20)　·　[使用频率 · Usage frequency](atlas-09.md#ko20-21)　·　[耗材成本 · Consumable cost](atlas-09.md#ko20-26)　·　[决策反转 · Preference reversal](atlas-09.md#ko20-27)　·　[固定成本 · Fixed cost](atlas-09.md#ko20-28)　·　[边际成本 · Marginal cost](atlas-09.md#ko20-29)　·　[残值 · Residual value](atlas-09.md#ko20-30)　·　[沉没成本 · Sunk cost](atlas-09.md#ko20-31)　·　[有效产出成本 · Cost per usable unit](atlas-09.md#ko20-32)　·　[参考价格 · Reference price](atlas-09.md#ko20-56)　·　[锚定效应 · Anchoring effect](atlas-09.md#ko20-57)　·　[框架效应 · Framing effect](atlas-09.md#ko20-58)　·　[捆绑定价 · Bundle pricing](atlas-09.md#ko20-59)　·　[替代成本 · Replacement cost](atlas-09.md#ko20-60)　·　[盈亏平衡量 · Break-even quantity](atlas-09.md#ko20-61)　·　[确认偏误 · Confirmation bias](atlas-09.md#ko20-62)　·　[后悔值 · Regret](atlas-09.md#ko20-63)

<a id="k07-15"></a>

## 07.15　照片与家庭档案整理 · Family photos and archives

[原课示范 · Original exercise](studio-07.md#t07-15)　·　[本卷目录 · Contents](#toc)

按年月日加事件重命名照片

Rename photos by date plus event name

**检查材料 · Evidence**　同名冲突的处理记录 · name collision log

**本题重点 · Key decision**　[命名规则 · Naming convention](atlas-13.md#k07-15)

**同组术语 · Related terms**　[维修成本比 · Repair cost ratio](atlas-13.md#k07-09)　·　[验机记录 · Inspection record](atlas-13.md#k07-10)　·　[凭证留存 · Proof retention](atlas-13.md#k07-11)　·　[礼物预算 · Gift budget](atlas-13.md#k07-12)　·　[日期标签 · Date label](atlas-13.md#k07-14)

**术语辨析 · Compare terms**　[时间块 · Time blocking](atlas-21.md#kx07-1a)　·　[碎片时间 · Fragmented time](atlas-21.md#kx07-1b)　·　[长期目标 · Long-term goal](atlas-21.md#kx07-2a)　·　[短期目标 · Short-term goal](atlas-21.md#kx07-2b)　·　[习惯触发器 · Habit trigger](atlas-21.md#kx07-3a)　·　[习惯奖励 · Habit reward](atlas-21.md#kx07-3b)　·　[备选路线 · Alternative route](atlas-21.md#kx07-6a)　·　[必经停靠点 · Mandatory stopover](atlas-21.md#kx07-6b)　·　[二手成色 · Second-hand condition](atlas-21.md#kx07-9a)　·　[二手功能状态 · Functional status](atlas-21.md#kx07-9b)

**摄影表达 · Photographic styles**　[自然主义摄影 · Naturalistic photography](atlas-10.md#ko24-1)　·　[纪实摄影 · Documentary photography](atlas-10.md#ko24-2)　·　[场面调度 · Mise-en-scène](atlas-10.md#ko24-3)　·　[黑色电影 · Film noir](atlas-10.md#ko24-4)　·　[高明度配色 · High-value palette](atlas-10.md#ko24-5)　·　[商业摄影 · Commercial photography](atlas-10.md#ko24-6)　·　[时装摄影 · Fashion photography](atlas-10.md#ko24-7)　·　[环境肖像 · Environmental portrait](atlas-10.md#ko24-8)　·　[街头摄影 · Street photography](atlas-10.md#ko24-9)　·　[静物摄影 · Still-life photography](atlas-10.md#ko24-10)　·　[微缩摄影 · Miniature photography](atlas-10.md#ko24-11)　·　[建筑摄影 · Architectural photography](atlas-10.md#ko24-12)　·　[纪实肖像 · Documentary portrait](atlas-10.md#ko24-13)　·　[生活方式摄影 · Lifestyle photography](atlas-10.md#ko24-14)　·　[平铺摄影 · Flat lay](atlas-10.md#ko24-15)　·　[长曝光夜景 · Night light trails](atlas-10.md#ko24-16)　·　[远距离观察 · Distant viewpoint](atlas-11.md#ko27-1)　·　[斜侧机位 · Oblique view](atlas-11.md#ko27-2)　·　[背面机位 · Rear view](atlas-11.md#ko27-3)　·　[过肩镜头 · Over-the-shoulder shot · OTS](atlas-11.md#ko27-4)　·　[主观镜头 · Point-of-view shot · POV](atlas-11.md#ko27-5)　·　[由内向外取景 · Interior looking out](atlas-11.md#ko27-6)　·　[水面机位 · Water-level shot](atlas-11.md#ko27-7)　·　[视平机位 · Eye level](atlas-11.md#ko27-8)　·　[仰拍 · Low angle](atlas-11.md#ko27-9)　·　[俯拍 · High angle](atlas-11.md#ko27-10)　·　[垂直顶拍 · Overhead shot](atlas-11.md#ko27-11)　·　[贴地平拍 · Level ground shot](atlas-11.md#ko27-12)　·　[荷兰角 · Dutch angle](atlas-11.md#ko27-13)

**文字精编 · Line editing**　[过渡句 · Transition](atlas-01.md#ko4-7)　·　[句子节奏 · Sentence rhythm](atlas-01.md#ko4-9)　·　[反向提纲 · Reverse outline](atlas-01.md#ko4-10)　·　[删冗 · Trimming redundancy](atlas-01.md#ko4-13)　·　[语域 · Register](atlas-02.md#ko4-16)　·　[指代消解 · Reference resolution](atlas-02.md#ko4-17)　·　[标题准确性 · Headline accuracy](atlas-02.md#ko4-18)　·　[图片说明 · Caption](atlas-02.md#ko4-19)　·　[主题句 · Topic sentence](atlas-02.md#ko4-24)　·　[转述 · Paraphrase](atlas-02.md#ko4-25)　·　[主动语态 · Active voice](atlas-02.md#ko4-26)　·　[限定语 · Qualifier](atlas-02.md#ko4-30)　·　[平行结构 · Parallelism](atlas-02.md#ko4-31)　·　[小标题 · Subheading](atlas-02.md#ko4-32)　·　[首语重复 · Anaphora](atlas-02.md#ko4-63)　·　[省略 · Ellipsis](atlas-02.md#ko4-64)　·　[名词化 · Nominalization](atlas-02.md#ko4-65)　·　[感官细节 · Sensory detail](atlas-02.md#ko4-66)　·　[校样 · Proofreading](atlas-02.md#ko4-67)

**版式与信息层次 · Layout and hierarchy**　[远距可读性 · Distance legibility](atlas-01.md#ko2-1)　·　[裁切安全区 · Crop-safe area](atlas-01.md#ko2-2)　·　[独立文案 · Self-contained copy](atlas-01.md#ko2-3)　·　[信息层级 · Visual hierarchy](atlas-01.md#ko2-4)　·　[网格系统 · Grid system](atlas-01.md#ko2-5)　·　[视觉隐喻 · Visual metaphor](atlas-01.md#ko2-6)　·　[视觉动线 · Visual flow](atlas-01.md#ko2-7)　·　[明度对比 · Luminance contrast](atlas-01.md#ko2-8)　·　[行动号召 · Call to action · CTA](atlas-01.md#ko2-9)　·　[版式适配 · Layout adaptation](atlas-01.md#ko2-14)　·　[灰度校样 · Grayscale proof](atlas-01.md#ko2-15)　·　[双语排版 · Bilingual typography](atlas-01.md#ko2-18)　·　[主视觉 · Key visual](atlas-01.md#ko2-23)　·　[留白 · White space](atlas-01.md#ko2-24)　·　[对比度 · Contrast ratio](atlas-01.md#ko2-25)　·　[基线网格 · Baseline grid](atlas-01.md#ko2-28)　·　[孤行 · Orphan line](atlas-01.md#ko2-32)　·　[分栏 · Columns](atlas-01.md#ko2-44)　·　[栏间距 · Gutter](atlas-01.md#ko2-45)　·　[版心 · Type area](atlas-01.md#ko2-46)　·　[模块网格 · Modular grid](atlas-01.md#ko2-47)　·　[跨栏 · Column span](atlas-01.md#ko2-48)　·　[邻近原则 · Proximity](atlas-01.md#ko2-49)　·　[相似原则 · Similarity](atlas-01.md#ko2-50)　·　[视觉节奏 · Visual rhythm](atlas-01.md#ko2-51)　·　[方向线索 · Directional cue](atlas-01.md#ko2-52)　·　[焦点顺序 · Focus order](atlas-04.md#ko8-57)　·　[阅读顺序 · Reading order](atlas-04.md#ko8-58)　·　[冗余编码 · Redundant encoding](atlas-04.md#ko8-59)　·　[标注线 · Leader line](atlas-04.md#ko8-60)　·　[强调色 · Accent color](atlas-04.md#ko8-61)

<a id="k07-16"></a>

## 07.16　数字订阅与续费管理 · Subscriptions and renewals

[原课示范 · Original exercise](studio-07.md#t07-16)　·　[本卷目录 · Contents](#toc)

每月一号集中查看有哪些自动续费

Check all auto-renewals together on the first of each month

**检查材料 · Evidence**　通知与扣款的时间差 · notice-to-charge interval

**本题重点 · Key decision**　[续费日历 · Renewal calendar](atlas-13.md#k07-16)

**同组术语 · Related terms**　[缓冲时段 · Buffer time](atlas-13.md#k07-01)　·　[最小行动 · Smallest step](atlas-13.md#k07-02)　·　[机会成本 · Opportunity cost](atlas-13.md#k07-03)

**术语辨析 · Compare terms**　[时间块 · Time blocking](atlas-21.md#kx07-1a)　·　[碎片时间 · Fragmented time](atlas-21.md#kx07-1b)　·　[长期目标 · Long-term goal](atlas-21.md#kx07-2a)　·　[短期目标 · Short-term goal](atlas-21.md#kx07-2b)　·　[习惯触发器 · Habit trigger](atlas-21.md#kx07-3a)　·　[习惯奖励 · Habit reward](atlas-21.md#kx07-3b)　·　[备选路线 · Alternative route](atlas-21.md#kx07-6a)　·　[必经停靠点 · Mandatory stopover](atlas-21.md#kx07-6b)　·　[二手成色 · Second-hand condition](atlas-21.md#kx07-9a)　·　[二手功能状态 · Functional status](atlas-21.md#kx07-9b)

**成本权衡 · Cost trade-offs**　[增量成本 · Incremental cost](atlas-09.md#ko20-1)　·　[可维护性 · Maintainability](atlas-09.md#ko20-3)　·　[到手总价 · Total purchase cost](atlas-09.md#ko20-9)　·　[可选费用 · Optional cost](atlas-09.md#ko20-16)　·　[总拥有成本 · Total cost of ownership · TCO](atlas-09.md#ko20-18)　·　[情景分析 · Scenario analysis](atlas-09.md#ko20-19)　·　[成本交叉点 · Cost crossover point](atlas-09.md#ko20-20)　·　[使用频率 · Usage frequency](atlas-09.md#ko20-21)　·　[耗材成本 · Consumable cost](atlas-09.md#ko20-26)　·　[决策反转 · Preference reversal](atlas-09.md#ko20-27)　·　[固定成本 · Fixed cost](atlas-09.md#ko20-28)　·　[边际成本 · Marginal cost](atlas-09.md#ko20-29)　·　[残值 · Residual value](atlas-09.md#ko20-30)　·　[沉没成本 · Sunk cost](atlas-09.md#ko20-31)　·　[有效产出成本 · Cost per usable unit](atlas-09.md#ko20-32)　·　[参考价格 · Reference price](atlas-09.md#ko20-56)　·　[锚定效应 · Anchoring effect](atlas-09.md#ko20-57)　·　[框架效应 · Framing effect](atlas-09.md#ko20-58)　·　[捆绑定价 · Bundle pricing](atlas-09.md#ko20-59)　·　[替代成本 · Replacement cost](atlas-09.md#ko20-60)　·　[盈亏平衡量 · Break-even quantity](atlas-09.md#ko20-61)　·　[确认偏误 · Confirmation bias](atlas-09.md#ko20-62)　·　[后悔值 · Regret](atlas-09.md#ko20-63)

**日期与时间 · Date calculations**　[构造日期 · DATE](atlas-08.md#ko18-100)　·　[提取年份 · YEAR](atlas-08.md#ko18-101)　·　[提取月份 · MONTH](atlas-08.md#ko18-102)　·　[提取日号 · DAY](atlas-08.md#ko18-103)　·　[星期序号 · WEEKDAY](atlas-08.md#ko18-104)　·　[月末日期 · EOMONTH](atlas-08.md#ko18-105)　·　[整月偏移 · EDATE](atlas-08.md#ko18-106)　·　[工作日计数 · NETWORKDAYS](atlas-08.md#ko18-107)　·　[工作日平移 · WORKDAY](atlas-08.md#ko18-108)　·　[相对引用 · Relative reference](atlas-08.md#ko18-109)　·　[绝对引用 · Absolute reference](atlas-08.md#ko18-110)　·　[混合引用 · Mixed reference](atlas-08.md#ko18-111)　·　[时间窗 · Time window](atlas-08.md#ko19-3)　·　[行程时间估算 · Travel time estimation](atlas-08.md#ko19-6)　·　[共同时间窗 · Overlapping availability](atlas-09.md#ko19-11)　·　[逆向排程 · Backward scheduling](atlas-09.md#ko19-17)　·　[时间缓冲 · Time buffer](atlas-09.md#ko19-23)　·　[最迟出发时间 · Latest departure](atlas-09.md#ko19-27)

**数据核对 · Reconciliation**　[对账 · Reconciliation](atlas-08.md#ko18-3)　·　[包含关系 · Subset relationship](atlas-08.md#ko18-5)　·　[零分母 · Zero denominator](atlas-08.md#ko18-6)　·　[分层分析 · Stratified analysis](atlas-08.md#ko18-17)　·　[账面结存 · Book inventory](atlas-08.md#ko18-18)　·　[盘点差异 · Inventory variance](atlas-08.md#ko18-19)　·　[截止测试 · Cutoff testing](atlas-08.md#ko18-20)　·　[统计粒度 · Granularity](atlas-08.md#ko18-21)　·　[唯一键 · Unique key](atlas-08.md#ko18-22)　·　[列联表 · Contingency table](atlas-08.md#ko18-29)　·　[边际合计 · Marginal total](atlas-08.md#ko18-30)　·　[透视表 · Pivot table](atlas-08.md#ko18-31)　·　[长表 · Long format](atlas-08.md#ko18-32)　·　[内连接 · Inner join](atlas-08.md#ko18-112)　·　[左连接 · Left join](atlas-08.md#ko18-113)　·　[全外连接 · Full outer join](atlas-08.md#ko18-114)　·　[反连接 · Anti join](atlas-08.md#ko18-115)　·　[一对多 · One-to-many](atlas-08.md#ko18-116)　·　[多对多 · Many-to-many](atlas-08.md#ko18-117)　·　[复合键 · Composite key](atlas-08.md#ko18-118)　·　[数据字典 · Data dictionary](atlas-08.md#ko18-119)　·　[缺失值填补 · Imputation](atlas-08.md#ko18-120)　·　[数据血缘 · Data lineage](atlas-08.md#ko18-121)　·　[宽表 · Wide format](atlas-08.md#ko18-122)　·　[逆透视 · Unpivot](atlas-08.md#ko18-123)　·　[行完整性 · Row integrity](atlas-04.md#ko11-12)　·　[冲突消解 · Conflict resolution](atlas-04.md#ko11-13)　·　[缺失值 · Missing value](atlas-05.md#ko11-15)

<a id="k08-01"></a>

## 08.01　让 AI 反问并帮我选 · Guided prompting through questions

[原课示范 · Original exercise](studio-08.md#t08-01)　·　[本卷目录 · Contents](#toc)

先问我这张图要用在哪里，再给两种版式让我选

Ask where the image will appear, then offer two layouts

**检查材料 · Evidence**　一个回答能排除的选项 · options excluded by one answer

**本题重点 · Key decision**　[澄清式提问 · Clarifying questions](atlas-13.md#k08-01)

**同组术语 · Related terms**　[任务规格化 · Task specification](atlas-13.md#k08-02)　·　[依据材料作答 · Grounding](atlas-13.md#k08-04)　·　[角色限定 · Role scoping](atlas-13.md#k08-05)　·　[对照示例 · Contrastive examples](atlas-13.md#k08-06)　·　[检查点 · Checkpoint](atlas-13.md#k08-07)　·　[优先级排序 · Priority ordering](atlas-13.md#k08-08)　·　[结构化输出 · Structured output](atlas-13.md#k08-09)

**术语辨析 · Compare terms**　[提示词 · Prompt](atlas-21.md#kx08-1a)　·　[系统提示 · System prompt](atlas-21.md#kx08-1b)　·　[用户消息 · User message](atlas-21.md#kx08-2a)　·　[上下文窗口 · Context window](atlas-21.md#kx08-2b)　·　[温度参数 · Temperature](atlas-21.md#kx08-3a)　·　[最大生成长度 · Max tokens](atlas-21.md#kx08-3b)　·　[停止序列 · Stop sequence](atlas-21.md#kx08-4a)　·　[采样方法 · Sampling method](atlas-21.md#kx08-4b)　·　[评估基准 · Benchmark](atlas-21.md#kx08-8a)　·　[回归测试 · Regression testing](atlas-21.md#kx08-8b)

**访谈技巧 · Interviewing**　[行为回溯 · Retrospective probing](atlas-06.md#ko14-1)　·　[筛选题 · Screener question](atlas-06.md#ko14-4)　·　[知情同意 · Informed consent](atlas-06.md#ko14-5)　·　[记忆线索 · Recall cue](atlas-06.md#ko14-6)　·　[诱导性问题 · Leading question](atlas-06.md#ko14-7)　·　[跳题逻辑 · Skip logic](atlas-06.md#ko14-8)　·　[退出权 · Right to withdraw](atlas-06.md#ko14-12)　·　[回忆偏差 · Recall bias](atlas-06.md#ko14-13)　·　[中性追问 · Neutral probe](atlas-06.md#ko14-14)　·　[复合问题 · Double-barreled question](atlas-06.md#ko14-15)　·　[转录缺口 · Transcript gap](atlas-06.md#ko14-16)　·　[参与者说明 · Participant information](atlas-06.md#ko14-22)　·　[关键事件法 · Critical incident technique](atlas-06.md#ko14-23)　·　[社会赞许偏差 · Social desirability bias](atlas-06.md#ko14-24)　·　[追问 · Probe](atlas-06.md#ko14-25)　·　[逐字稿 · Verbatim transcript](atlas-06.md#ko14-26)　·　[访谈提纲 · Discussion guide](atlas-06.md#ko14-28)　·　[受访者核对 · Member checking](atlas-06.md#ko14-29)　·　[破冰题 · Warm-up question](atlas-06.md#ko14-42)　·　[漏斗式提问 · Funneling](atlas-06.md#ko14-43)　·　[镜像追问 · Mirroring](atlas-06.md#ko14-44)　·　[阶梯追问 · Laddering](atlas-06.md#ko14-45)　·　[沉默探问 · Silent probe](atlas-06.md#ko14-46)　·　[对比提问 · Contrast question](atlas-06.md#ko14-47)　·　[澄清探问 · Clarification probe](atlas-06.md#ko14-48)　·　[关键时间线 · Event timeline](atlas-06.md#ko14-49)　·　[假设性提问 · Hypothetical question](atlas-06.md#ko14-50)　·　[双重否定 · Double negative](atlas-06.md#ko14-51)　·　[流失访谈 · Churn interview](atlas-06.md#ko14-3)

**真实需求 · User needs**　[问题访谈 · Problem interview](atlas-05.md#ko13-1)　·　[转换成本 · Switching cost](atlas-05.md#ko13-2)　·　[支付意愿 · Willingness to pay · WTP](atlas-05.md#ko13-3)　·　[招募标准 · Recruitment criteria](atlas-05.md#ko13-4)　·　[替代方案 · Alternative solution](atlas-05.md#ko13-5)　·　[关键假设 · Critical assumption](atlas-05.md#ko13-6)　·　[抽样偏差 · Sampling bias](atlas-05.md#ko13-11)　·　[需求假设 · Demand hypothesis](atlas-05.md#ko13-12)　·　[覆盖偏差 · Coverage bias](atlas-05.md#ko13-19)　·　[早期采用者 · Early adopter](atlas-06.md#ko13-21)　·　[现有替代方案 · Status quo](atlas-06.md#ko13-22)　·　[可证伪性 · Falsifiability](atlas-06.md#ko13-23)　·　[待办任务 · Jobs to be done](atlas-06.md#ko13-33)　·　[触发事件 · Trigger event](atlas-06.md#ko13-34)　·　[问题频率 · Problem frequency](atlas-06.md#ko13-35)　·　[痛点强度 · Pain severity](atlas-06.md#ko13-36)　·　[绕行方案 · Workaround](atlas-06.md#ko13-37)　·　[滩头市场 · Beachhead market](atlas-06.md#ko13-38)　·　[使用者与付费者 · User and payer](atlas-06.md#ko13-39)　·　[反向筛选 · Exclusion screening](atlas-06.md#ko13-40)　·　[机会成本 · Opportunity cost](atlas-06.md#ko13-41)　·　[价格感知 · Price perception](atlas-06.md#ko14-2)　·　[根因分析 · Root cause analysis](atlas-06.md#ko13-27)

**沟通边界 · Communication boundaries**　[明确拒绝 · Direct refusal](atlas-04.md#ko9-1)　·　[回复期限 · Response deadline](atlas-04.md#ko9-2)　·　[会话修复 · Conversational repair](atlas-04.md#ko9-3)　·　[澄清性问题 · Clarifying question](atlas-04.md#ko9-4)　·　[礼貌策略 · Politeness strategy](atlas-04.md#ko9-5)　·　[选择性披露 · Selective disclosure](atlas-04.md#ko9-6)　·　[工作范围 · Scope of work](atlas-04.md#ko9-7)　·　[权衡 · Trade-off](atlas-04.md#ko9-8)　·　[消歧 · Disambiguation](atlas-04.md#ko9-10)　·　[条件承诺 · Conditional commitment](atlas-04.md#ko9-11)　·　[收件人分析 · Recipient analysis](atlas-04.md#ko9-12)　·　[最少必要信息 · Minimum necessary information](atlas-04.md#ko9-13)　·　[责任边界 · Responsibility boundaries](atlas-04.md#ko9-14)　·　[渠道选择 · Channel selection](atlas-04.md#ko9-15)　·　[明确同意 · Explicit consent](atlas-04.md#ko9-17)　·　[言语行为 · Speech act](atlas-04.md#ko9-21)　·　[称谓 · Form of address](atlas-04.md#ko9-22)　·　[信息边界 · Privacy boundary](atlas-04.md#ko9-23)　·　[承诺强度 · Degree of commitment](atlas-04.md#ko9-24)　·　[备选方案 · Alternative proposal](atlas-04.md#ko9-25)　·　[复述确认 · Check-back](atlas-04.md#ko9-26)　·　[歧义 · Ambiguity](atlas-04.md#ko9-27)　·　[缓和语 · Mitigator](atlas-04.md#ko9-28)　·　[共同基础 · Common ground](atlas-04.md#ko9-30)　·　[失物招领启事 · Found-item notice](atlas-04.md#ko9-18)

<a id="k08-02"></a>

## 08.02　模糊需求变任务说明 · Turning vague goals into briefs

[原课示范 · Original exercise](studio-08.md#t08-02)　·　[本卷目录 · Contents](#toc)

列出目标、输入、约束和验收标准

List goal, inputs, constraints, and acceptance criteria

**检查材料 · Evidence**　格式变化前后的字段映射 · output field mapping

**本题重点 · Key decision**　[任务规格化 · Task specification](atlas-13.md#k08-02)

**同组术语 · Related terms**　[澄清式提问 · Clarifying questions](atlas-13.md#k08-01)　·　[依据材料作答 · Grounding](atlas-13.md#k08-04)　·　[角色限定 · Role scoping](atlas-13.md#k08-05)　·　[对照示例 · Contrastive examples](atlas-13.md#k08-06)　·　[检查点 · Checkpoint](atlas-13.md#k08-07)　·　[优先级排序 · Priority ordering](atlas-13.md#k08-08)　·　[结构化输出 · Structured output](atlas-13.md#k08-09)

**术语辨析 · Compare terms**　[提示词 · Prompt](atlas-21.md#kx08-1a)　·　[系统提示 · System prompt](atlas-21.md#kx08-1b)　·　[用户消息 · User message](atlas-21.md#kx08-2a)　·　[上下文窗口 · Context window](atlas-21.md#kx08-2b)　·　[温度参数 · Temperature](atlas-21.md#kx08-3a)　·　[最大生成长度 · Max tokens](atlas-21.md#kx08-3b)　·　[停止序列 · Stop sequence](atlas-21.md#kx08-4a)　·　[采样方法 · Sampling method](atlas-21.md#kx08-4b)　·　[评估基准 · Benchmark](atlas-21.md#kx08-8a)　·　[回归测试 · Regression testing](atlas-21.md#kx08-8b)

**真实需求 · User needs**　[问题访谈 · Problem interview](atlas-05.md#ko13-1)　·　[转换成本 · Switching cost](atlas-05.md#ko13-2)　·　[支付意愿 · Willingness to pay · WTP](atlas-05.md#ko13-3)　·　[招募标准 · Recruitment criteria](atlas-05.md#ko13-4)　·　[替代方案 · Alternative solution](atlas-05.md#ko13-5)　·　[关键假设 · Critical assumption](atlas-05.md#ko13-6)　·　[抽样偏差 · Sampling bias](atlas-05.md#ko13-11)　·　[需求假设 · Demand hypothesis](atlas-05.md#ko13-12)　·　[覆盖偏差 · Coverage bias](atlas-05.md#ko13-19)　·　[早期采用者 · Early adopter](atlas-06.md#ko13-21)　·　[现有替代方案 · Status quo](atlas-06.md#ko13-22)　·　[可证伪性 · Falsifiability](atlas-06.md#ko13-23)　·　[待办任务 · Jobs to be done](atlas-06.md#ko13-33)　·　[触发事件 · Trigger event](atlas-06.md#ko13-34)　·　[问题频率 · Problem frequency](atlas-06.md#ko13-35)　·　[痛点强度 · Pain severity](atlas-06.md#ko13-36)　·　[绕行方案 · Workaround](atlas-06.md#ko13-37)　·　[滩头市场 · Beachhead market](atlas-06.md#ko13-38)　·　[使用者与付费者 · User and payer](atlas-06.md#ko13-39)　·　[反向筛选 · Exclusion screening](atlas-06.md#ko13-40)　·　[机会成本 · Opportunity cost](atlas-06.md#ko13-41)　·　[行为回溯 · Retrospective probing](atlas-06.md#ko14-1)　·　[价格感知 · Price perception](atlas-06.md#ko14-2)　·　[关键事件法 · Critical incident technique](atlas-06.md#ko14-23)　·　[根因分析 · Root cause analysis](atlas-06.md#ko13-27)

**工程交付 · Software delivery**　[纵向切片 · Vertical slice](atlas-07.md#ko16-4)　·　[可撤销操作 · Undoable action](atlas-07.md#ko16-9)　·　[验收测试 · Acceptance testing](atlas-07.md#ko16-10)　·　[范围裁剪 · Scope reduction](atlas-07.md#ko16-11)　·　[降级方案 · Graceful degradation](atlas-07.md#ko16-16)　·　[状态一致性 · State consistency](atlas-07.md#ko16-17)　·　[边界值分析 · Boundary value analysis](atlas-07.md#ko16-18)　·　[最小可行产品 · Minimum viable product · MVP](atlas-07.md#ko16-21)　·　[测试用例 · Test case](atlas-07.md#ko16-27)　·　[纯函数 · Pure function](atlas-07.md#ko16-28)　·　[幂等性 · Idempotence](atlas-07.md#ko16-29)　·　[时间复杂度 · Time complexity](atlas-07.md#ko16-32)　·　[用户故事 · User story](atlas-07.md#ko16-33)　·　[状态机 · State machine](atlas-07.md#ko16-64)　·　[异常传播 · Error propagation](atlas-07.md#ko16-65)　·　[单元测试 · Unit test](atlas-07.md#ko16-66)　·　[集成测试 · Integration test](atlas-07.md#ko16-67)　·　[端到端测试 · End-to-end test](atlas-07.md#ko16-68)　·　[测试替身 · Test double](atlas-07.md#ko16-69)　·　[依赖注入 · Dependency injection](atlas-07.md#ko16-70)　·　[重构 · Refactoring](atlas-07.md#ko16-71)　·　[空间复杂度 · Space complexity](atlas-07.md#ko16-72)　·　[回归测试 · Regression testing](atlas-07.md#ko17-9)　·　[测试夹具 · Test fixture](atlas-07.md#ko17-26)　·　[回滚 · Rollback](atlas-07.md#ko17-27)　·　[前置条件 · Precondition](atlas-07.md#ko17-28)　·　[清理阶段 · Teardown](atlas-08.md#ko17-71)　·　[取余 · Remainder](atlas-07.md#ko16-24)

**交接与责任 · Handoffs**　[交接记录 · Handoff note](atlas-03.md#ko7-1)　·　[完成定义 · Definition of done](atlas-03.md#ko7-5)　·　[授权范围 · Scope of authority](atlas-03.md#ko7-9)　·　[可追溯性 · Traceability](atlas-03.md#ko7-10)　·　[状态更新 · Status update](atlas-03.md#ko7-11)　·　[外部依赖 · External dependency](atlas-03.md#ko7-17)　·　[阻塞项 · Blocker](atlas-03.md#ko7-19)　·　[变更记录 · Change log](atlas-03.md#ko7-20)　·　[利益相关方 · Stakeholder](atlas-03.md#ko7-21)　·　[交付物 · Deliverable](atlas-03.md#ko7-22)　·　[决策人 · Decision maker](atlas-03.md#ko7-26)　·　[行动项 · Action item](atlas-03.md#ko7-27)　·　[里程碑 · Milestone](atlas-03.md#ko7-30)　·　[剩余工作量 · Remaining work](atlas-03.md#ko7-31)　·　[升级机制 · Escalation path](atlas-03.md#ko7-32)　·　[问题日志 · Issue log](atlas-03.md#ko7-54)　·　[决策日志 · Decision log](atlas-03.md#ko7-59)　·　[责任分配矩阵 · RACI matrix](atlas-03.md#ko7-60)　·　[关键依赖 · Critical dependency](atlas-03.md#ko7-61)　·　[上下文恢复 · Context recap](atlas-04.md#ko9-56)　·　[闭环沟通 · Closed-loop communication](atlas-04.md#ko9-57)　·　[行动摘要 · Action recap](atlas-04.md#ko9-58)　·　[响应时限 · Response time](atlas-04.md#ko9-59)　·　[升级沟通 · Escalation](atlas-04.md#ko9-60)

<a id="k08-03"></a>

## 08.03　按任务选择模型与工具 · Matching tools to tasks

[原课示范 · Original exercise](studio-08.md#t08-03)　·　[本卷目录 · Contents](#toc)

让候选工具处理同一页带表格的扫描件，比较错列数与耗时

Run the same scanned table through each tool and compare column errors and elapsed time

**检查材料 · Evidence**　相同样本的质量和成本 · matched quality and cost

**本题重点 · Key decision**　[模型匹配 · Model fit](atlas-13.md#k08-03)

**同组术语 · Related terms**　[对照示例 · Contrastive examples](atlas-13.md#k08-06)　·　[结构化输出 · Structured output](atlas-13.md#k08-09)　·　[差异比对 · Diff comparison](atlas-13.md#k08-10)　·　[失效归因 · Failure attribution](atlas-13.md#k08-11)　·　[版本控制 · Version control](atlas-13.md#k08-13)　·　[幻觉检测 · Hallucination detection](atlas-13.md#k08-14)

**术语辨析 · Compare terms**　[提示词 · Prompt](atlas-21.md#kx08-1a)　·　[系统提示 · System prompt](atlas-21.md#kx08-1b)　·　[用户消息 · User message](atlas-21.md#kx08-2a)　·　[上下文窗口 · Context window](atlas-21.md#kx08-2b)　·　[温度参数 · Temperature](atlas-21.md#kx08-3a)　·　[最大生成长度 · Max tokens](atlas-21.md#kx08-3b)　·　[停止序列 · Stop sequence](atlas-21.md#kx08-4a)　·　[采样方法 · Sampling method](atlas-21.md#kx08-4b)　·　[评估基准 · Benchmark](atlas-21.md#kx08-8a)　·　[回归测试 · Regression testing](atlas-21.md#kx08-8b)

**对照实测 · Controlled comparison**　[最低要求 · Minimum requirement](atlas-09.md#ko20-2)　·　[可维护性 · Maintainability](atlas-09.md#ko20-3)　·　[需求规格 · Requirements specification](atlas-09.md#ko20-4)　·　[净空 · Clearance](atlas-09.md#ko20-5)　·　[可比性 · Comparability](atlas-09.md#ko20-6)　·　[非补偿性规则 · Noncompensatory rule](atlas-09.md#ko20-7)　·　[可用性测试 · Usability test](atlas-09.md#ko20-8)　·　[外廓尺寸 · Overall dimensions](atlas-09.md#ko20-12)　·　[净重 · Net weight](atlas-09.md#ko20-13)　·　[否决条件 · Veto criterion](atlas-09.md#ko20-14)　·　[观察期 · Observation period](atlas-09.md#ko20-15)　·　[配对比较 · Paired comparison](atlas-09.md#ko20-17)　·　[使用频率 · Usage frequency](atlas-09.md#ko20-21)　·　[兼容性 · Compatibility](atlas-09.md#ko20-22)　·　[标准化比较 · Like-for-like comparison](atlas-09.md#ko20-23)　·　[交叉试验 · Crossover design](atlas-09.md#ko20-25)　·　[有效产出成本 · Cost per usable unit](atlas-09.md#ko20-32)　·　[基准测试 · Benchmark](atlas-09.md#ko20-46)　·　[控制变量 · Controlled variable](atlas-09.md#ko20-47)　·　[重复测量 · Repeated measures](atlas-09.md#ko20-48)　·　[顺序效应 · Order effect](atlas-09.md#ko20-49)　·　[盲测 · Blind test](atlas-09.md#ko20-50)　·　[主观量表 · Rating scale](atlas-09.md#ko20-51)　·　[失效模式 · Failure mode](atlas-09.md#ko20-52)　·　[耐久性 · Durability](atlas-09.md#ko20-53)　·　[维修周期 · Repair turnaround](atlas-09.md#ko20-54)　·　[备件可得性 · Spare parts availability](atlas-09.md#ko20-55)

**多方案选择 · Comparing options**　[条件推荐 · Conditional recommendation](atlas-09.md#ko20-10)　·　[权重 · Criterion weight](atlas-09.md#ko20-11)　·　[情景分析 · Scenario analysis](atlas-09.md#ko20-19)　·　[优先级排序 · Prioritization](atlas-09.md#ko20-24)　·　[决策反转 · Preference reversal](atlas-09.md#ko20-27)　·　[决策矩阵 · Decision matrix](atlas-09.md#ko20-33)　·　[效益型指标 · Benefit criterion](atlas-09.md#ko20-34)　·　[成本型指标 · Cost criterion](atlas-09.md#ko20-35)　·　[极差归一化 · Min-max scaling](atlas-09.md#ko20-36)　·　[加权评分 · Weighted scoring](atlas-09.md#ko20-37)　·　[等权法 · Equal weighting](atlas-09.md#ko20-38)　·　[支配关系 · Dominance](atlas-09.md#ko20-39)　·　[帕累托前沿 · Pareto frontier](atlas-09.md#ko20-40)　·　[字典序法 · Lexicographic rule](atlas-09.md#ko20-41)　·　[满意化决策 · Satisficing](atlas-09.md#ko20-42)　·　[敏感性分析 · Sensitivity analysis](atlas-09.md#ko20-43)　·　[权衡曲线 · Trade-off curve](atlas-09.md#ko20-44)　·　[单位性能成本 · Cost per performance unit](atlas-09.md#ko20-45)　·　[对比表 · Comparison table](atlas-02.md#ko5-2)　·　[风险提示 · Cautionary note](atlas-02.md#ko5-3)

**复现与验证 · Reproducible tests**　[逻辑错误 · Logic error](atlas-07.md#ko17-3)　·　[实际行为 · Actual behavior](atlas-07.md#ko17-4)　·　[最小可复现示例 · Minimal reproducible example · MRE](atlas-07.md#ko17-6)　·　[输入歧义 · Ambiguous input](atlas-07.md#ko17-7)　·　[输入校验 · Input validation](atlas-07.md#ko17-8)　·　[回归测试 · Regression testing](atlas-07.md#ko17-9)　·　[复现步骤 · Steps to reproduce](atlas-07.md#ko17-10)　·　[假设检验 · Hypothesis testing in debugging](atlas-07.md#ko17-11)　·　[堆栈回溯 · Traceback](atlas-07.md#ko17-12)　·　[快速失败 · Fail fast](atlas-07.md#ko17-16)　·　[不变量 · Invariant](atlas-07.md#ko17-20)　·　[测试夹具 · Test fixture](atlas-07.md#ko17-26)　·　[回滚 · Rollback](atlas-07.md#ko17-27)　·　[前置条件 · Precondition](atlas-07.md#ko17-28)　·　[断言 · Assertion](atlas-07.md#ko17-31)　·　[二分定位 · Bisection](atlas-08.md#ko17-63)　·　[差分测试 · Differential testing](atlas-08.md#ko17-64)　·　[最小失败输入 · Minimal failing input](atlas-08.md#ko17-65)　·　[偏一错误 · Off-by-one error](atlas-08.md#ko17-66)　·　[橡皮鸭调试 · Rubber duck debugging](atlas-08.md#ko17-67)　·　[偶发失败 · Flaky test](atlas-08.md#ko17-68)　·　[共享可变状态 · Shared mutable state](atlas-08.md#ko17-69)　·　[测试隔离 · Test isolation](atlas-08.md#ko17-70)　·　[清理阶段 · Teardown](atlas-08.md#ko17-71)　·　[版本锁定 · Version pinning](atlas-08.md#ko17-72)　·　[随机种子 · Random seed](atlas-08.md#ko17-73)　·　[超时 · Timeout](atlas-08.md#ko17-74)　·　[根因分析 · Root cause analysis](atlas-08.md#ko17-75)　·　[验收测试 · Acceptance testing](atlas-07.md#ko16-10)　·　[边界值分析 · Boundary value analysis](atlas-07.md#ko16-18)　·　[测试用例 · Test case](atlas-07.md#ko16-27)　·　[单元测试 · Unit test](atlas-07.md#ko16-66)　·　[集成测试 · Integration test](atlas-07.md#ko16-67)　·　[端到端测试 · End-to-end test](atlas-07.md#ko16-68)　·　[测试替身 · Test double](atlas-07.md#ko16-69)

<a id="k08-04"></a>

## 08.04　准备背景与参考材料 · Context and reference packs

[原课示范 · Original exercise](studio-08.md#t08-04)　·　[本卷目录 · Contents](#toc)

粘贴产品手册段落并要求据此回答

Paste the manual section and require answers based on it

**检查材料 · Evidence**　无法从材料推出的主张 · unsupported claim

**本题重点 · Key decision**　[依据材料作答 · Grounding](atlas-13.md#k08-04)

**同组术语 · Related terms**　[澄清式提问 · Clarifying questions](atlas-13.md#k08-01)　·　[任务规格化 · Task specification](atlas-13.md#k08-02)　·　[角色限定 · Role scoping](atlas-13.md#k08-05)　·　[对照示例 · Contrastive examples](atlas-13.md#k08-06)　·　[检查点 · Checkpoint](atlas-13.md#k08-07)　·　[优先级排序 · Priority ordering](atlas-13.md#k08-08)　·　[结构化输出 · Structured output](atlas-13.md#k08-09)　·　[上下文交接 · Context handoff](atlas-13.md#k08-12)　·　[版本控制 · Version control](atlas-13.md#k08-13)　·　[幻觉检测 · Hallucination detection](atlas-13.md#k08-14)　·　[脱敏审查 · Redaction review](atlas-13.md#k08-15)

**术语辨析 · Compare terms**　[提示词 · Prompt](atlas-21.md#kx08-1a)　·　[系统提示 · System prompt](atlas-21.md#kx08-1b)　·　[用户消息 · User message](atlas-21.md#kx08-2a)　·　[上下文窗口 · Context window](atlas-21.md#kx08-2b)　·　[温度参数 · Temperature](atlas-21.md#kx08-3a)　·　[最大生成长度 · Max tokens](atlas-21.md#kx08-3b)　·　[停止序列 · Stop sequence](atlas-21.md#kx08-4a)　·　[采样方法 · Sampling method](atlas-21.md#kx08-4b)　·　[评估基准 · Benchmark](atlas-21.md#kx08-8a)　·　[回归测试 · Regression testing](atlas-21.md#kx08-8b)

**来源核查 · Source checks**　[引语核实 · Quote verification](atlas-01.md#ko4-8)　·　[直接引语 · Direct quotation](atlas-01.md#ko4-15)　·　[更正启事 · Correction notice](atlas-02.md#ko4-20)　·　[转述 · Paraphrase](atlas-02.md#ko4-25)　·　[限定语 · Qualifier](atlas-02.md#ko4-30)　·　[消息源 · Source](atlas-02.md#ko4-33)　·　[归因标记 · Attribution](atlas-02.md#ko4-34)　·　[独立信源 · Independent source](atlas-02.md#ko4-35)　·　[一手资料 · Primary source](atlas-02.md#ko4-36)　·　[背景段 · Nut graf](atlas-02.md#ko4-37)　·　[事实性主张 · Factual claim](atlas-02.md#ko4-38)　·　[价值判断 · Value judgment](atlas-02.md#ko4-39)　·　[以偏概全 · Hasty generalization](atlas-02.md#ko4-43)　·　[研究局限 · Study limitations](atlas-05.md#ko12-3)　·　[证据溯源 · Evidence tracing](atlas-05.md#ko12-9)　·　[批判性评价 · Critical appraisal](atlas-05.md#ko12-10)　·　[原始研究 · Primary study](atlas-05.md#ko12-26)

**定性证据 · Qualitative evidence**　[定性编码 · Qualitative coding](atlas-06.md#ko14-9)　·　[反例分析 · Negative case analysis](atlas-06.md#ko14-10)　·　[幸存者偏差 · Survivorship bias](atlas-06.md#ko14-11)　·　[退出权 · Right to withdraw](atlas-06.md#ko14-12)　·　[回忆偏差 · Recall bias](atlas-06.md#ko14-13)　·　[转录缺口 · Transcript gap](atlas-06.md#ko14-16)　·　[异议案例 · Deviant case](atlas-06.md#ko14-17)　·　[亲和图 · Affinity diagram](atlas-06.md#ko14-18)　·　[可执行建议 · Actionable recommendation](atlas-06.md#ko14-19)　·　[研究发现 · Research finding](atlas-06.md#ko14-20)　·　[关键事件法 · Critical incident technique](atlas-06.md#ko14-23)　·　[逐字稿 · Verbatim transcript](atlas-06.md#ko14-26)　·　[主题分析 · Thematic analysis](atlas-06.md#ko14-27)　·　[受访者核对 · Member checking](atlas-06.md#ko14-29)　·　[编码本 · Codebook](atlas-06.md#ko14-30)　·　[反思备忘录 · Reflexive memo](atlas-06.md#ko14-31)　·　[资料三角验证 · Data triangulation](atlas-06.md#ko14-32)　·　[现场笔记 · Field notes](atlas-06.md#ko14-52)　·　[匿名化 · Anonymization](atlas-06.md#ko14-53)　·　[原词编码 · In vivo coding](atlas-06.md#ko14-54)　·　[开放编码 · Open coding](atlas-06.md#ko14-55)　·　[演绎编码 · Deductive coding](atlas-06.md#ko14-56)　·　[持续比较法 · Constant comparison](atlas-06.md#ko14-57)　·　[资料饱和 · Data saturation](atlas-06.md#ko14-58)　·　[分析轨迹 · Audit trail](atlas-06.md#ko14-59)　·　[用户旅程图 · Journey map](atlas-06.md#ko14-60)

**文字精编 · Line editing**　[过渡句 · Transition](atlas-01.md#ko4-7)　·　[句子节奏 · Sentence rhythm](atlas-01.md#ko4-9)　·　[反向提纲 · Reverse outline](atlas-01.md#ko4-10)　·　[删冗 · Trimming redundancy](atlas-01.md#ko4-13)　·　[语域 · Register](atlas-02.md#ko4-16)　·　[指代消解 · Reference resolution](atlas-02.md#ko4-17)　·　[标题准确性 · Headline accuracy](atlas-02.md#ko4-18)　·　[图片说明 · Caption](atlas-02.md#ko4-19)　·　[主题句 · Topic sentence](atlas-02.md#ko4-24)　·　[主动语态 · Active voice](atlas-02.md#ko4-26)　·　[平行结构 · Parallelism](atlas-02.md#ko4-31)　·　[小标题 · Subheading](atlas-02.md#ko4-32)　·　[首语重复 · Anaphora](atlas-02.md#ko4-63)　·　[省略 · Ellipsis](atlas-02.md#ko4-64)　·　[名词化 · Nominalization](atlas-02.md#ko4-65)　·　[感官细节 · Sensory detail](atlas-02.md#ko4-66)　·　[校样 · Proofreading](atlas-02.md#ko4-67)

<a id="k08-05"></a>

## 08.05　指定受众与角色边界 · Audience and role boundaries

[原课示范 · Original exercise](studio-08.md#t08-05)　·　[本卷目录 · Contents](#toc)

写明“你是面向新手的科普作者”

Write “You are a science writer for beginners”

**检查材料 · Evidence**　去掉角色后缺失的要求 · lost role requirement

**本题重点 · Key decision**　[角色限定 · Role scoping](atlas-13.md#k08-05)

**同组术语 · Related terms**　[澄清式提问 · Clarifying questions](atlas-13.md#k08-01)　·　[任务规格化 · Task specification](atlas-13.md#k08-02)　·　[依据材料作答 · Grounding](atlas-13.md#k08-04)　·　[对照示例 · Contrastive examples](atlas-13.md#k08-06)　·　[检查点 · Checkpoint](atlas-13.md#k08-07)　·　[优先级排序 · Priority ordering](atlas-13.md#k08-08)　·　[结构化输出 · Structured output](atlas-13.md#k08-09)

**术语辨析 · Compare terms**　[提示词 · Prompt](atlas-21.md#kx08-1a)　·　[系统提示 · System prompt](atlas-21.md#kx08-1b)　·　[用户消息 · User message](atlas-21.md#kx08-2a)　·　[上下文窗口 · Context window](atlas-21.md#kx08-2b)　·　[温度参数 · Temperature](atlas-21.md#kx08-3a)　·　[最大生成长度 · Max tokens](atlas-21.md#kx08-3b)　·　[停止序列 · Stop sequence](atlas-21.md#kx08-4a)　·　[采样方法 · Sampling method](atlas-21.md#kx08-4b)　·　[评估基准 · Benchmark](atlas-21.md#kx08-8a)　·　[回归测试 · Regression testing](atlas-21.md#kx08-8b)

**读者与语气 · Audience and register**　[读者分析 · Audience analysis](atlas-01.md#ko4-4)　·　[句子节奏 · Sentence rhythm](atlas-01.md#ko4-9)　·　[受众转换 · Audience adaptation](atlas-01.md#ko4-11)　·　[语域 · Register](atlas-02.md#ko4-16)　·　[指代消解 · Reference resolution](atlas-02.md#ko4-17)　·　[目标读者 · Target audience](atlas-02.md#ko4-21)　·　[转述 · Paraphrase](atlas-02.md#ko4-25)　·　[主动语态 · Active voice](atlas-02.md#ko4-26)　·　[限定语 · Qualifier](atlas-02.md#ko4-30)　·　[礼貌策略 · Politeness strategy](atlas-04.md#ko9-5)　·　[消歧 · Disambiguation](atlas-04.md#ko9-10)　·　[收件人分析 · Recipient analysis](atlas-04.md#ko9-12)　·　[称谓 · Form of address](atlas-04.md#ko9-22)　·　[歧义 · Ambiguity](atlas-04.md#ko9-27)　·　[缓和语 · Mitigator](atlas-04.md#ko9-28)

**沟通边界 · Communication boundaries**　[明确拒绝 · Direct refusal](atlas-04.md#ko9-1)　·　[回复期限 · Response deadline](atlas-04.md#ko9-2)　·　[会话修复 · Conversational repair](atlas-04.md#ko9-3)　·　[澄清性问题 · Clarifying question](atlas-04.md#ko9-4)　·　[选择性披露 · Selective disclosure](atlas-04.md#ko9-6)　·　[工作范围 · Scope of work](atlas-04.md#ko9-7)　·　[权衡 · Trade-off](atlas-04.md#ko9-8)　·　[条件承诺 · Conditional commitment](atlas-04.md#ko9-11)　·　[最少必要信息 · Minimum necessary information](atlas-04.md#ko9-13)　·　[责任边界 · Responsibility boundaries](atlas-04.md#ko9-14)　·　[渠道选择 · Channel selection](atlas-04.md#ko9-15)　·　[明确同意 · Explicit consent](atlas-04.md#ko9-17)　·　[言语行为 · Speech act](atlas-04.md#ko9-21)　·　[信息边界 · Privacy boundary](atlas-04.md#ko9-23)　·　[承诺强度 · Degree of commitment](atlas-04.md#ko9-24)　·　[备选方案 · Alternative proposal](atlas-04.md#ko9-25)　·　[复述确认 · Check-back](atlas-04.md#ko9-26)　·　[共同基础 · Common ground](atlas-04.md#ko9-30)　·　[失物招领启事 · Found-item notice](atlas-04.md#ko9-18)

**写作结构 · Writing structure**　[说明文 · Expository writing](atlas-01.md#ko4-1)　·　[中心论点 · Thesis statement](atlas-01.md#ko4-5)　·　[导语 · Lead · lede](atlas-01.md#ko4-6)　·　[过渡句 · Transition](atlas-01.md#ko4-7)　·　[反向提纲 · Reverse outline](atlas-01.md#ko4-10)　·　[价值主张 · Value proposition](atlas-01.md#ko4-12)　·　[删冗 · Trimming redundancy](atlas-01.md#ko4-13)　·　[倒金字塔 · Inverted pyramid](atlas-01.md#ko4-14)　·　[标题准确性 · Headline accuracy](atlas-02.md#ko4-18)　·　[悬念式开头 · Curiosity lead](atlas-02.md#ko4-23)　·　[主题句 · Topic sentence](atlas-02.md#ko4-24)　·　[首尾呼应 · Circular structure](atlas-02.md#ko4-27)　·　[平行结构 · Parallelism](atlas-02.md#ko4-31)　·　[小标题 · Subheading](atlas-02.md#ko4-32)

<a id="k08-06"></a>

## 08.06　用示例和反例描述标准 · Examples and counterexamples

[原课示范 · Original exercise](studio-08.md#t08-06)　·　[本卷目录 · Contents](#toc)

对照一句模糊要求和一句可检验的要求

Compare one vague instruction and one testable instruction

**检查材料 · Evidence**　正反例的最小差别 · minimal contrast

**本题重点 · Key decision**　[对照示例 · Contrastive examples](atlas-13.md#k08-06)

**同组术语 · Related terms**　[澄清式提问 · Clarifying questions](atlas-13.md#k08-01)　·　[任务规格化 · Task specification](atlas-13.md#k08-02)　·　[依据材料作答 · Grounding](atlas-13.md#k08-04)　·　[角色限定 · Role scoping](atlas-13.md#k08-05)　·　[检查点 · Checkpoint](atlas-13.md#k08-07)　·　[优先级排序 · Priority ordering](atlas-13.md#k08-08)　·　[结构化输出 · Structured output](atlas-13.md#k08-09)　·　[模型匹配 · Model fit](atlas-13.md#k08-03)　·　[差异比对 · Diff comparison](atlas-13.md#k08-10)　·　[失效归因 · Failure attribution](atlas-13.md#k08-11)　·　[版本控制 · Version control](atlas-13.md#k08-13)　·　[幻觉检测 · Hallucination detection](atlas-13.md#k08-14)

**术语辨析 · Compare terms**　[提示词 · Prompt](atlas-21.md#kx08-1a)　·　[系统提示 · System prompt](atlas-21.md#kx08-1b)　·　[用户消息 · User message](atlas-21.md#kx08-2a)　·　[上下文窗口 · Context window](atlas-21.md#kx08-2b)　·　[温度参数 · Temperature](atlas-21.md#kx08-3a)　·　[最大生成长度 · Max tokens](atlas-21.md#kx08-3b)　·　[停止序列 · Stop sequence](atlas-21.md#kx08-4a)　·　[采样方法 · Sampling method](atlas-21.md#kx08-4b)　·　[评估基准 · Benchmark](atlas-21.md#kx08-8a)　·　[回归测试 · Regression testing](atlas-21.md#kx08-8b)

**量规与评估 · Assessment**　[独立表现 · Independent performance](atlas-04.md#ko11-1)　·　[模拟考核 · Mock assessment](atlas-04.md#ko11-3)　·　[学习成果 · Learning outcome](atlas-04.md#ko11-4)　·　[诊断性评价 · Diagnostic assessment](atlas-04.md#ko11-5)　·　[形成性反馈 · Formative feedback](atlas-04.md#ko11-8)　·　[错误分析 · Error analysis](atlas-05.md#ko11-19)　·　[迁移测验 · Transfer test](atlas-05.md#ko11-20)　·　[达标标准 · Mastery criterion](atlas-05.md#ko11-21)　·　[起点水平 · Baseline performance](atlas-05.md#ko11-22)　·　[技能层级 · Skill hierarchy](atlas-05.md#ko11-23)　·　[纠正性反馈 · Corrective feedback](atlas-05.md#ko11-25)　·　[保持测验 · Retention test](atlas-05.md#ko11-26)　·　[评分量规 · Rubric](atlas-05.md#ko11-27)　·　[掌握学习 · Mastery learning](atlas-05.md#ko11-32)　·　[效标参照 · Criterion referencing](atlas-05.md#ko11-53)　·　[常模参照 · Norm referencing](atlas-05.md#ko11-54)　·　[总结性评价 · Summative assessment](atlas-05.md#ko11-55)　·　[近迁移 · Near transfer](atlas-05.md#ko11-56)　·　[远迁移 · Far transfer](atlas-05.md#ko11-57)　·　[元认知 · Metacognition](atlas-05.md#ko11-58)　·　[校准误差 · Calibration error](atlas-05.md#ko11-59)　·　[天花板效应 · Ceiling effect](atlas-05.md#ko11-60)　·　[地板效应 · Floor effect](atlas-05.md#ko11-61)　·　[评分者一致性 · Inter-rater agreement](atlas-05.md#ko11-62)

**概念与边界 · Concepts and logic**　[空集 · Empty set](atlas-04.md#ko10-8)　·　[范围检验 · Range check](atlas-04.md#ko10-9)　·　[知识迁移 · Transfer of learning](atlas-04.md#ko10-10)　·　[置换不变性 · Permutation invariance](atlas-04.md#ko10-11)　·　[平移等变性 · Translation equivariance](atlas-04.md#ko10-12)　·　[反例法 · Disproof by counterexample](atlas-04.md#ko10-13)　·　[内涵 · Intension](atlas-04.md#ko10-33)　·　[外延 · Extension](atlas-04.md#ko10-34)　·　[上位概念 · Superordinate concept](atlas-04.md#ko10-35)　·　[种差 · Differentia](atlas-04.md#ko10-36)　·　[必要条件 · Necessary condition](atlas-04.md#ko10-37)　·　[充分条件 · Sufficient condition](atlas-04.md#ko10-38)　·　[充要条件 · Necessary and sufficient condition](atlas-04.md#ko10-39)　·　[全称命题 · Universal statement](atlas-04.md#ko10-40)　·　[存在命题 · Existential statement](atlas-04.md#ko10-41)　·　[逆命题 · Converse](atlas-04.md#ko10-42)　·　[逆否命题 · Contrapositive](atlas-04.md#ko10-43)　·　[交集 · Intersection](atlas-04.md#ko10-44)　·　[并集 · Union](atlas-04.md#ko10-45)　·　[补集 · Complement](atlas-04.md#ko10-46)

**复现与验证 · Reproducible tests**　[逻辑错误 · Logic error](atlas-07.md#ko17-3)　·　[实际行为 · Actual behavior](atlas-07.md#ko17-4)　·　[最小可复现示例 · Minimal reproducible example · MRE](atlas-07.md#ko17-6)　·　[输入歧义 · Ambiguous input](atlas-07.md#ko17-7)　·　[输入校验 · Input validation](atlas-07.md#ko17-8)　·　[回归测试 · Regression testing](atlas-07.md#ko17-9)　·　[复现步骤 · Steps to reproduce](atlas-07.md#ko17-10)　·　[假设检验 · Hypothesis testing in debugging](atlas-07.md#ko17-11)　·　[堆栈回溯 · Traceback](atlas-07.md#ko17-12)　·　[快速失败 · Fail fast](atlas-07.md#ko17-16)　·　[不变量 · Invariant](atlas-07.md#ko17-20)　·　[测试夹具 · Test fixture](atlas-07.md#ko17-26)　·　[回滚 · Rollback](atlas-07.md#ko17-27)　·　[前置条件 · Precondition](atlas-07.md#ko17-28)　·　[断言 · Assertion](atlas-07.md#ko17-31)　·　[二分定位 · Bisection](atlas-08.md#ko17-63)　·　[差分测试 · Differential testing](atlas-08.md#ko17-64)　·　[最小失败输入 · Minimal failing input](atlas-08.md#ko17-65)　·　[偏一错误 · Off-by-one error](atlas-08.md#ko17-66)　·　[橡皮鸭调试 · Rubber duck debugging](atlas-08.md#ko17-67)　·　[偶发失败 · Flaky test](atlas-08.md#ko17-68)　·　[共享可变状态 · Shared mutable state](atlas-08.md#ko17-69)　·　[测试隔离 · Test isolation](atlas-08.md#ko17-70)　·　[清理阶段 · Teardown](atlas-08.md#ko17-71)　·　[版本锁定 · Version pinning](atlas-08.md#ko17-72)　·　[随机种子 · Random seed](atlas-08.md#ko17-73)　·　[超时 · Timeout](atlas-08.md#ko17-74)　·　[根因分析 · Root cause analysis](atlas-08.md#ko17-75)　·　[验收测试 · Acceptance testing](atlas-07.md#ko16-10)　·　[边界值分析 · Boundary value analysis](atlas-07.md#ko16-18)　·　[测试用例 · Test case](atlas-07.md#ko16-27)　·　[单元测试 · Unit test](atlas-07.md#ko16-66)　·　[集成测试 · Integration test](atlas-07.md#ko16-67)　·　[端到端测试 · End-to-end test](atlas-07.md#ko16-68)　·　[测试替身 · Test double](atlas-07.md#ko16-69)

<a id="k08-07"></a>

## 08.07　拆解长任务与检查点 · Task breakdown and checkpoints

[原课示范 · Original exercise](studio-08.md#t08-07)　·　[本卷目录 · Contents](#toc)

每完成一步让我确认后再继续下一步

Ask me to confirm each step before proceeding

**检查材料 · Evidence**　恢复所需的最后结果 · last state needed to resume

**本题重点 · Key decision**　[检查点 · Checkpoint](atlas-13.md#k08-07)

**同组术语 · Related terms**　[澄清式提问 · Clarifying questions](atlas-13.md#k08-01)　·　[任务规格化 · Task specification](atlas-13.md#k08-02)　·　[依据材料作答 · Grounding](atlas-13.md#k08-04)　·　[角色限定 · Role scoping](atlas-13.md#k08-05)　·　[对照示例 · Contrastive examples](atlas-13.md#k08-06)　·　[优先级排序 · Priority ordering](atlas-13.md#k08-08)　·　[结构化输出 · Structured output](atlas-13.md#k08-09)　·　[上下文交接 · Context handoff](atlas-13.md#k08-12)　·　[版本控制 · Version control](atlas-13.md#k08-13)　·　[幻觉检测 · Hallucination detection](atlas-13.md#k08-14)　·　[脱敏审查 · Redaction review](atlas-13.md#k08-15)

**术语辨析 · Compare terms**　[提示词 · Prompt](atlas-21.md#kx08-1a)　·　[系统提示 · System prompt](atlas-21.md#kx08-1b)　·　[用户消息 · User message](atlas-21.md#kx08-2a)　·　[上下文窗口 · Context window](atlas-21.md#kx08-2b)　·　[温度参数 · Temperature](atlas-21.md#kx08-3a)　·　[最大生成长度 · Max tokens](atlas-21.md#kx08-3b)　·　[停止序列 · Stop sequence](atlas-21.md#kx08-4a)　·　[采样方法 · Sampling method](atlas-21.md#kx08-4b)　·　[评估基准 · Benchmark](atlas-21.md#kx08-8a)　·　[回归测试 · Regression testing](atlas-21.md#kx08-8b)

**排程与产能 · Scheduling and capacity**　[完成定义 · Definition of done](atlas-03.md#ko7-5)　·　[完成率 · Completion rate](atlas-03.md#ko7-6)　·　[预警阈值 · Warning threshold](atlas-03.md#ko7-7)　·　[可用容量 · Available capacity](atlas-03.md#ko7-14)　·　[外部依赖 · External dependency](atlas-03.md#ko7-17)　·　[阻塞项 · Blocker](atlas-03.md#ko7-19)　·　[在制品 · Work in progress](atlas-03.md#ko7-28)　·　[瓶颈 · Bottleneck](atlas-03.md#ko7-29)　·　[里程碑 · Milestone](atlas-03.md#ko7-30)　·　[剩余工作量 · Remaining work](atlas-03.md#ko7-31)　·　[积压量 · Backlog size](atlas-03.md#ko7-33)　·　[吞吐量 · Throughput](atlas-03.md#ko7-34)　·　[周期时间 · Cycle time](atlas-03.md#ko7-35)　·　[前置时间 · Lead time](atlas-03.md#ko7-36)　·　[工作项年龄 · Work item age](atlas-03.md#ko7-37)　·　[在制品上限 · WIP limit](atlas-03.md#ko7-38)　·　[净消化量 · Net backlog reduction](atlas-03.md#ko7-39)　·　[返工率 · Rework rate](atlas-03.md#ko7-40)　·　[准时交付率 · On-time delivery rate](atlas-03.md#ko7-41)　·　[燃尽图 · Burndown](atlas-03.md#ko7-42)　·　[燃起图 · Burnup](atlas-03.md#ko7-43)　·　[关键依赖 · Critical dependency](atlas-03.md#ko7-61)　·　[并行工序 · Parallel tasks](atlas-10.md#ko21-14)　·　[关键路径 · Critical path](atlas-10.md#ko21-24)　·　[主动工时 · Active time](atlas-10.md#ko21-74)　·　[被动工时 · Passive time](atlas-10.md#ko21-75)　·　[工序依赖 · Task dependency](atlas-10.md#ko21-76)　·　[处理能力 · Processing capacity](atlas-05.md#ko13-14)　·　[容量上限 · Capacity](atlas-02.md#ko5-16)　·　[容量余量 · Spare capacity](atlas-03.md#ko8-15)

**复现与验证 · Reproducible tests**　[逻辑错误 · Logic error](atlas-07.md#ko17-3)　·　[实际行为 · Actual behavior](atlas-07.md#ko17-4)　·　[最小可复现示例 · Minimal reproducible example · MRE](atlas-07.md#ko17-6)　·　[输入歧义 · Ambiguous input](atlas-07.md#ko17-7)　·　[输入校验 · Input validation](atlas-07.md#ko17-8)　·　[回归测试 · Regression testing](atlas-07.md#ko17-9)　·　[复现步骤 · Steps to reproduce](atlas-07.md#ko17-10)　·　[假设检验 · Hypothesis testing in debugging](atlas-07.md#ko17-11)　·　[堆栈回溯 · Traceback](atlas-07.md#ko17-12)　·　[快速失败 · Fail fast](atlas-07.md#ko17-16)　·　[不变量 · Invariant](atlas-07.md#ko17-20)　·　[测试夹具 · Test fixture](atlas-07.md#ko17-26)　·　[回滚 · Rollback](atlas-07.md#ko17-27)　·　[前置条件 · Precondition](atlas-07.md#ko17-28)　·　[断言 · Assertion](atlas-07.md#ko17-31)　·　[二分定位 · Bisection](atlas-08.md#ko17-63)　·　[差分测试 · Differential testing](atlas-08.md#ko17-64)　·　[最小失败输入 · Minimal failing input](atlas-08.md#ko17-65)　·　[偏一错误 · Off-by-one error](atlas-08.md#ko17-66)　·　[橡皮鸭调试 · Rubber duck debugging](atlas-08.md#ko17-67)　·　[偶发失败 · Flaky test](atlas-08.md#ko17-68)　·　[共享可变状态 · Shared mutable state](atlas-08.md#ko17-69)　·　[测试隔离 · Test isolation](atlas-08.md#ko17-70)　·　[清理阶段 · Teardown](atlas-08.md#ko17-71)　·　[版本锁定 · Version pinning](atlas-08.md#ko17-72)　·　[随机种子 · Random seed](atlas-08.md#ko17-73)　·　[超时 · Timeout](atlas-08.md#ko17-74)　·　[根因分析 · Root cause analysis](atlas-08.md#ko17-75)　·　[验收测试 · Acceptance testing](atlas-07.md#ko16-10)　·　[边界值分析 · Boundary value analysis](atlas-07.md#ko16-18)　·　[测试用例 · Test case](atlas-07.md#ko16-27)　·　[单元测试 · Unit test](atlas-07.md#ko16-66)　·　[集成测试 · Integration test](atlas-07.md#ko16-67)　·　[端到端测试 · End-to-end test](atlas-07.md#ko16-68)　·　[测试替身 · Test double](atlas-07.md#ko16-69)

**交接与责任 · Handoffs**　[交接记录 · Handoff note](atlas-03.md#ko7-1)　·　[授权范围 · Scope of authority](atlas-03.md#ko7-9)　·　[可追溯性 · Traceability](atlas-03.md#ko7-10)　·　[状态更新 · Status update](atlas-03.md#ko7-11)　·　[变更记录 · Change log](atlas-03.md#ko7-20)　·　[利益相关方 · Stakeholder](atlas-03.md#ko7-21)　·　[交付物 · Deliverable](atlas-03.md#ko7-22)　·　[决策人 · Decision maker](atlas-03.md#ko7-26)　·　[行动项 · Action item](atlas-03.md#ko7-27)　·　[升级机制 · Escalation path](atlas-03.md#ko7-32)　·　[问题日志 · Issue log](atlas-03.md#ko7-54)　·　[决策日志 · Decision log](atlas-03.md#ko7-59)　·　[责任分配矩阵 · RACI matrix](atlas-03.md#ko7-60)　·　[上下文恢复 · Context recap](atlas-04.md#ko9-56)　·　[闭环沟通 · Closed-loop communication](atlas-04.md#ko9-57)　·　[行动摘要 · Action recap](atlas-04.md#ko9-58)　·　[响应时限 · Response time](atlas-04.md#ko9-59)　·　[升级沟通 · Escalation](atlas-04.md#ko9-60)

<a id="k08-08"></a>

## 08.08　处理互相冲突的要求 · Resolving conflicting constraints

[原课示范 · Original exercise](studio-08.md#t08-08)　·　[本卷目录 · Contents](#toc)

写明“准确性高于简洁性”

State “Accuracy takes priority over brevity”

**检查材料 · Evidence**　无法同时满足的条件对 · incompatible constraints

**本题重点 · Key decision**　[优先级排序 · Priority ordering](atlas-13.md#k08-08)

**同组术语 · Related terms**　[澄清式提问 · Clarifying questions](atlas-13.md#k08-01)　·　[任务规格化 · Task specification](atlas-13.md#k08-02)　·　[依据材料作答 · Grounding](atlas-13.md#k08-04)　·　[角色限定 · Role scoping](atlas-13.md#k08-05)　·　[对照示例 · Contrastive examples](atlas-13.md#k08-06)　·　[检查点 · Checkpoint](atlas-13.md#k08-07)　·　[结构化输出 · Structured output](atlas-13.md#k08-09)

**术语辨析 · Compare terms**　[提示词 · Prompt](atlas-21.md#kx08-1a)　·　[系统提示 · System prompt](atlas-21.md#kx08-1b)　·　[用户消息 · User message](atlas-21.md#kx08-2a)　·　[上下文窗口 · Context window](atlas-21.md#kx08-2b)　·　[温度参数 · Temperature](atlas-21.md#kx08-3a)　·　[最大生成长度 · Max tokens](atlas-21.md#kx08-3b)　·　[停止序列 · Stop sequence](atlas-21.md#kx08-4a)　·　[采样方法 · Sampling method](atlas-21.md#kx08-4b)　·　[评估基准 · Benchmark](atlas-21.md#kx08-8a)　·　[回归测试 · Regression testing](atlas-21.md#kx08-8b)

**多方案选择 · Comparing options**　[最低要求 · Minimum requirement](atlas-09.md#ko20-2)　·　[需求规格 · Requirements specification](atlas-09.md#ko20-4)　·　[可比性 · Comparability](atlas-09.md#ko20-6)　·　[非补偿性规则 · Noncompensatory rule](atlas-09.md#ko20-7)　·　[可用性测试 · Usability test](atlas-09.md#ko20-8)　·　[条件推荐 · Conditional recommendation](atlas-09.md#ko20-10)　·　[权重 · Criterion weight](atlas-09.md#ko20-11)　·　[否决条件 · Veto criterion](atlas-09.md#ko20-14)　·　[配对比较 · Paired comparison](atlas-09.md#ko20-17)　·　[情景分析 · Scenario analysis](atlas-09.md#ko20-19)　·　[使用频率 · Usage frequency](atlas-09.md#ko20-21)　·　[标准化比较 · Like-for-like comparison](atlas-09.md#ko20-23)　·　[决策反转 · Preference reversal](atlas-09.md#ko20-27)　·　[决策矩阵 · Decision matrix](atlas-09.md#ko20-33)　·　[效益型指标 · Benefit criterion](atlas-09.md#ko20-34)　·　[成本型指标 · Cost criterion](atlas-09.md#ko20-35)　·　[极差归一化 · Min-max scaling](atlas-09.md#ko20-36)　·　[加权评分 · Weighted scoring](atlas-09.md#ko20-37)　·　[等权法 · Equal weighting](atlas-09.md#ko20-38)　·　[支配关系 · Dominance](atlas-09.md#ko20-39)　·　[帕累托前沿 · Pareto frontier](atlas-09.md#ko20-40)　·　[字典序法 · Lexicographic rule](atlas-09.md#ko20-41)　·　[满意化决策 · Satisficing](atlas-09.md#ko20-42)　·　[敏感性分析 · Sensitivity analysis](atlas-09.md#ko20-43)　·　[权衡曲线 · Trade-off curve](atlas-09.md#ko20-44)　·　[单位性能成本 · Cost per performance unit](atlas-09.md#ko20-45)　·　[对比表 · Comparison table](atlas-02.md#ko5-2)　·　[风险提示 · Cautionary note](atlas-02.md#ko5-3)

**概念与边界 · Concepts and logic**　[空集 · Empty set](atlas-04.md#ko10-8)　·　[范围检验 · Range check](atlas-04.md#ko10-9)　·　[知识迁移 · Transfer of learning](atlas-04.md#ko10-10)　·　[置换不变性 · Permutation invariance](atlas-04.md#ko10-11)　·　[平移等变性 · Translation equivariance](atlas-04.md#ko10-12)　·　[反例法 · Disproof by counterexample](atlas-04.md#ko10-13)　·　[内涵 · Intension](atlas-04.md#ko10-33)　·　[外延 · Extension](atlas-04.md#ko10-34)　·　[上位概念 · Superordinate concept](atlas-04.md#ko10-35)　·　[种差 · Differentia](atlas-04.md#ko10-36)　·　[必要条件 · Necessary condition](atlas-04.md#ko10-37)　·　[充分条件 · Sufficient condition](atlas-04.md#ko10-38)　·　[充要条件 · Necessary and sufficient condition](atlas-04.md#ko10-39)　·　[全称命题 · Universal statement](atlas-04.md#ko10-40)　·　[存在命题 · Existential statement](atlas-04.md#ko10-41)　·　[逆命题 · Converse](atlas-04.md#ko10-42)　·　[逆否命题 · Contrapositive](atlas-04.md#ko10-43)　·　[交集 · Intersection](atlas-04.md#ko10-44)　·　[并集 · Union](atlas-04.md#ko10-45)　·　[补集 · Complement](atlas-04.md#ko10-46)

**沟通边界 · Communication boundaries**　[明确拒绝 · Direct refusal](atlas-04.md#ko9-1)　·　[回复期限 · Response deadline](atlas-04.md#ko9-2)　·　[会话修复 · Conversational repair](atlas-04.md#ko9-3)　·　[澄清性问题 · Clarifying question](atlas-04.md#ko9-4)　·　[礼貌策略 · Politeness strategy](atlas-04.md#ko9-5)　·　[选择性披露 · Selective disclosure](atlas-04.md#ko9-6)　·　[工作范围 · Scope of work](atlas-04.md#ko9-7)　·　[权衡 · Trade-off](atlas-04.md#ko9-8)　·　[消歧 · Disambiguation](atlas-04.md#ko9-10)　·　[条件承诺 · Conditional commitment](atlas-04.md#ko9-11)　·　[收件人分析 · Recipient analysis](atlas-04.md#ko9-12)　·　[最少必要信息 · Minimum necessary information](atlas-04.md#ko9-13)　·　[责任边界 · Responsibility boundaries](atlas-04.md#ko9-14)　·　[渠道选择 · Channel selection](atlas-04.md#ko9-15)　·　[明确同意 · Explicit consent](atlas-04.md#ko9-17)　·　[言语行为 · Speech act](atlas-04.md#ko9-21)　·　[称谓 · Form of address](atlas-04.md#ko9-22)　·　[信息边界 · Privacy boundary](atlas-04.md#ko9-23)　·　[承诺强度 · Degree of commitment](atlas-04.md#ko9-24)　·　[备选方案 · Alternative proposal](atlas-04.md#ko9-25)　·　[复述确认 · Check-back](atlas-04.md#ko9-26)　·　[歧义 · Ambiguity](atlas-04.md#ko9-27)　·　[缓和语 · Mitigator](atlas-04.md#ko9-28)　·　[共同基础 · Common ground](atlas-04.md#ko9-30)　·　[失物招领启事 · Found-item notice](atlas-04.md#ko9-18)

<a id="k08-09"></a>

## 08.09　指定表格、清单与 JSON 输出 · Tables, checklists and JSON output

[原课示范 · Original exercise](studio-08.md#t08-09)　·　[本卷目录 · Contents](#toc)

返回对象组成的 JSON 数组，每个对象都按给定字段名填写

Return a JSON array of objects with the specified field names

**检查材料 · Evidence**　两类空值的输出样例 · null and empty outputs

**本题重点 · Key decision**　[结构化输出 · Structured output](atlas-13.md#k08-09)

**同组术语 · Related terms**　[澄清式提问 · Clarifying questions](atlas-13.md#k08-01)　·　[任务规格化 · Task specification](atlas-13.md#k08-02)　·　[依据材料作答 · Grounding](atlas-13.md#k08-04)　·　[角色限定 · Role scoping](atlas-13.md#k08-05)　·　[对照示例 · Contrastive examples](atlas-13.md#k08-06)　·　[检查点 · Checkpoint](atlas-13.md#k08-07)　·　[优先级排序 · Priority ordering](atlas-13.md#k08-08)　·　[模型匹配 · Model fit](atlas-13.md#k08-03)　·　[差异比对 · Diff comparison](atlas-13.md#k08-10)　·　[失效归因 · Failure attribution](atlas-13.md#k08-11)　·　[版本控制 · Version control](atlas-13.md#k08-13)　·　[幻觉检测 · Hallucination detection](atlas-13.md#k08-14)

**术语辨析 · Compare terms**　[提示词 · Prompt](atlas-21.md#kx08-1a)　·　[系统提示 · System prompt](atlas-21.md#kx08-1b)　·　[用户消息 · User message](atlas-21.md#kx08-2a)　·　[上下文窗口 · Context window](atlas-21.md#kx08-2b)　·　[温度参数 · Temperature](atlas-21.md#kx08-3a)　·　[最大生成长度 · Max tokens](atlas-21.md#kx08-3b)　·　[停止序列 · Stop sequence](atlas-21.md#kx08-4a)　·　[采样方法 · Sampling method](atlas-21.md#kx08-4b)　·　[评估基准 · Benchmark](atlas-21.md#kx08-8a)　·　[回归测试 · Regression testing](atlas-21.md#kx08-8b)

**输入与校验 · Input validation**　[表单重置 · Form reset](atlas-07.md#ko16-1)　·　[输入规范化 · Input normalization](atlas-07.md#ko16-2)　·　[类型转换 · Type conversion](atlas-07.md#ko16-3)　·　[换行符 · Line ending](atlas-07.md#ko16-5)　·　[数据最小化 · Data minimization](atlas-07.md#ko16-8)　·　[分隔符 · Delimiter](atlas-07.md#ko16-12)　·　[前导零填充 · Zero padding](atlas-07.md#ko16-14)　·　[边界值分析 · Boundary value analysis](atlas-07.md#ko16-18)　·　[空值校验 · Missing input validation](atlas-07.md#ko16-19)　·　[空白字符 · Whitespace](atlas-07.md#ko16-22)　·　[测试用例 · Test case](atlas-07.md#ko16-27)　·　[数据模型 · Data model](atlas-07.md#ko16-45)　·　[唯一标识符 · Unique identifier](atlas-07.md#ko16-46)　·　[序列化 · Serialization](atlas-07.md#ko16-53)　·　[反序列化 · Deserialization](atlas-07.md#ko16-54)　·　[输入歧义 · Ambiguous input](atlas-07.md#ko17-7)　·　[输入校验 · Input validation](atlas-07.md#ko17-8)　·　[路径解析 · Path resolution](atlas-07.md#ko17-13)　·　[文件扩展名 · File extension](atlas-07.md#ko17-14)　·　[显式参数 · Explicit argument](atlas-07.md#ko17-15)　·　[快速失败 · Fail fast](atlas-07.md#ko17-16)　·　[文件编码 · File encoding](atlas-07.md#ko17-30)

**数据结构 · Data structures**　[本地持久化 · Local persistence](atlas-07.md#ko16-15)　·　[状态一致性 · State consistency](atlas-07.md#ko16-17)　·　[内存状态 · In-memory state](atlas-07.md#ko16-25)　·　[纯函数 · Pure function](atlas-07.md#ko16-28)　·　[幂等性 · Idempotence](atlas-07.md#ko16-29)　·　[时间复杂度 · Time complexity](atlas-07.md#ko16-32)　·　[数组 · Array](atlas-07.md#ko16-47)　·　[对象 · Object](atlas-07.md#ko16-48)　·　[映射表 · Map](atlas-07.md#ko16-49)　·　[集合 · Set](atlas-07.md#ko16-50)　·　[不可变更新 · Immutable update](atlas-07.md#ko16-51)　·　[派生状态 · Derived state](atlas-07.md#ko16-52)　·　[空间复杂度 · Space complexity](atlas-07.md#ko16-72)

**数据清洗 · Data cleaning**　[统计粒度 · Granularity](atlas-08.md#ko18-21)　·　[唯一键 · Unique key](atlas-08.md#ko18-22)　·　[长表 · Long format](atlas-08.md#ko18-32)　·　[去除多余空格 · TRIM](atlas-08.md#ko18-75)　·　[清除控制字符 · CLEAN](atlas-08.md#ko18-76)　·　[文本长度 · LEN](atlas-08.md#ko18-77)　·　[左侧截取 · LEFT](atlas-08.md#ko18-78)　·　[右侧截取 · RIGHT](atlas-08.md#ko18-79)　·　[中段截取 · MID](atlas-08.md#ko18-80)　·　[区分大小写定位 · FIND](atlas-08.md#ko18-81)　·　[忽略大小写定位 · SEARCH](atlas-08.md#ko18-82)　·　[按内容替换 · SUBSTITUTE](atlas-08.md#ko18-83)　·　[分列 · TEXTSPLIT](atlas-08.md#ko18-84)　·　[文本合并 · TEXTJOIN](atlas-08.md#ko18-85)　·　[统一大写 · UPPER](atlas-08.md#ko18-86)　·　[精确文本比较 · EXACT](atlas-08.md#ko18-87)　·　[文本转数值 · VALUE](atlas-08.md#ko18-88)　·　[数字格式化 · TEXT](atlas-08.md#ko18-89)　·　[四舍五入 · ROUND](atlas-08.md#ko18-90)　·　[向外舍入 · ROUNDUP](atlas-08.md#ko18-91)　·　[向内舍入 · ROUNDDOWN](atlas-08.md#ko18-92)　·　[条件判断 · IF](atlas-08.md#ko18-93)　·　[多分支判断 · IFS](atlas-08.md#ko18-94)　·　[逻辑与 · AND](atlas-08.md#ko18-95)　·　[逻辑或 · OR](atlas-08.md#ko18-96)　·　[错误处理 · IFERROR](atlas-08.md#ko18-97)　·　[局部命名 · LET](atlas-08.md#ko18-98)　·　[自定义函数 · LAMBDA](atlas-08.md#ko18-99)　·　[数据字典 · Data dictionary](atlas-08.md#ko18-119)　·　[缺失值填补 · Imputation](atlas-08.md#ko18-120)　·　[数据血缘 · Data lineage](atlas-08.md#ko18-121)　·　[宽表 · Wide format](atlas-08.md#ko18-122)　·　[逆透视 · Unpivot](atlas-08.md#ko18-123)　·　[去重 · Deduplication](atlas-03.md#ko7-13)　·　[互斥分类 · Mutually exclusive categories](atlas-03.md#ko7-18)

<a id="k08-10"></a>

## 08.10　对比两版结果与修改 · Comparing and revising outputs

[原课示范 · Original exercise](studio-08.md#t08-10)　·　[本卷目录 · Contents](#toc)

把新旧版本并列标注增删改位置

Place old and new versions side by side marking edits

**检查材料 · Evidence**　限定词影响的那一行 · line affected by qualifier

**本题重点 · Key decision**　[差异比对 · Diff comparison](atlas-13.md#k08-10)

**同组术语 · Related terms**　[模型匹配 · Model fit](atlas-13.md#k08-03)　·　[对照示例 · Contrastive examples](atlas-13.md#k08-06)　·　[结构化输出 · Structured output](atlas-13.md#k08-09)　·　[失效归因 · Failure attribution](atlas-13.md#k08-11)　·　[版本控制 · Version control](atlas-13.md#k08-13)　·　[幻觉检测 · Hallucination detection](atlas-13.md#k08-14)

**术语辨析 · Compare terms**　[提示词 · Prompt](atlas-21.md#kx08-1a)　·　[系统提示 · System prompt](atlas-21.md#kx08-1b)　·　[用户消息 · User message](atlas-21.md#kx08-2a)　·　[上下文窗口 · Context window](atlas-21.md#kx08-2b)　·　[温度参数 · Temperature](atlas-21.md#kx08-3a)　·　[最大生成长度 · Max tokens](atlas-21.md#kx08-3b)　·　[停止序列 · Stop sequence](atlas-21.md#kx08-4a)　·　[采样方法 · Sampling method](atlas-21.md#kx08-4b)　·　[评估基准 · Benchmark](atlas-21.md#kx08-8a)　·　[回归测试 · Regression testing](atlas-21.md#kx08-8b)

**文字精编 · Line editing**　[过渡句 · Transition](atlas-01.md#ko4-7)　·　[句子节奏 · Sentence rhythm](atlas-01.md#ko4-9)　·　[反向提纲 · Reverse outline](atlas-01.md#ko4-10)　·　[删冗 · Trimming redundancy](atlas-01.md#ko4-13)　·　[语域 · Register](atlas-02.md#ko4-16)　·　[指代消解 · Reference resolution](atlas-02.md#ko4-17)　·　[标题准确性 · Headline accuracy](atlas-02.md#ko4-18)　·　[图片说明 · Caption](atlas-02.md#ko4-19)　·　[主题句 · Topic sentence](atlas-02.md#ko4-24)　·　[转述 · Paraphrase](atlas-02.md#ko4-25)　·　[主动语态 · Active voice](atlas-02.md#ko4-26)　·　[限定语 · Qualifier](atlas-02.md#ko4-30)　·　[平行结构 · Parallelism](atlas-02.md#ko4-31)　·　[小标题 · Subheading](atlas-02.md#ko4-32)　·　[首语重复 · Anaphora](atlas-02.md#ko4-63)　·　[省略 · Ellipsis](atlas-02.md#ko4-64)　·　[名词化 · Nominalization](atlas-02.md#ko4-65)　·　[感官细节 · Sensory detail](atlas-02.md#ko4-66)　·　[校样 · Proofreading](atlas-02.md#ko4-67)

**复现与验证 · Reproducible tests**　[逻辑错误 · Logic error](atlas-07.md#ko17-3)　·　[实际行为 · Actual behavior](atlas-07.md#ko17-4)　·　[最小可复现示例 · Minimal reproducible example · MRE](atlas-07.md#ko17-6)　·　[输入歧义 · Ambiguous input](atlas-07.md#ko17-7)　·　[输入校验 · Input validation](atlas-07.md#ko17-8)　·　[回归测试 · Regression testing](atlas-07.md#ko17-9)　·　[复现步骤 · Steps to reproduce](atlas-07.md#ko17-10)　·　[假设检验 · Hypothesis testing in debugging](atlas-07.md#ko17-11)　·　[堆栈回溯 · Traceback](atlas-07.md#ko17-12)　·　[快速失败 · Fail fast](atlas-07.md#ko17-16)　·　[不变量 · Invariant](atlas-07.md#ko17-20)　·　[测试夹具 · Test fixture](atlas-07.md#ko17-26)　·　[回滚 · Rollback](atlas-07.md#ko17-27)　·　[前置条件 · Precondition](atlas-07.md#ko17-28)　·　[断言 · Assertion](atlas-07.md#ko17-31)　·　[二分定位 · Bisection](atlas-08.md#ko17-63)　·　[差分测试 · Differential testing](atlas-08.md#ko17-64)　·　[最小失败输入 · Minimal failing input](atlas-08.md#ko17-65)　·　[偏一错误 · Off-by-one error](atlas-08.md#ko17-66)　·　[橡皮鸭调试 · Rubber duck debugging](atlas-08.md#ko17-67)　·　[偶发失败 · Flaky test](atlas-08.md#ko17-68)　·　[共享可变状态 · Shared mutable state](atlas-08.md#ko17-69)　·　[测试隔离 · Test isolation](atlas-08.md#ko17-70)　·　[清理阶段 · Teardown](atlas-08.md#ko17-71)　·　[版本锁定 · Version pinning](atlas-08.md#ko17-72)　·　[随机种子 · Random seed](atlas-08.md#ko17-73)　·　[超时 · Timeout](atlas-08.md#ko17-74)　·　[根因分析 · Root cause analysis](atlas-08.md#ko17-75)　·　[验收测试 · Acceptance testing](atlas-07.md#ko16-10)　·　[边界值分析 · Boundary value analysis](atlas-07.md#ko16-18)　·　[测试用例 · Test case](atlas-07.md#ko16-27)　·　[单元测试 · Unit test](atlas-07.md#ko16-66)　·　[集成测试 · Integration test](atlas-07.md#ko16-67)　·　[端到端测试 · End-to-end test](atlas-07.md#ko16-68)　·　[测试替身 · Test double](atlas-07.md#ko16-69)

**对照实测 · Controlled comparison**　[最低要求 · Minimum requirement](atlas-09.md#ko20-2)　·　[可维护性 · Maintainability](atlas-09.md#ko20-3)　·　[需求规格 · Requirements specification](atlas-09.md#ko20-4)　·　[净空 · Clearance](atlas-09.md#ko20-5)　·　[可比性 · Comparability](atlas-09.md#ko20-6)　·　[非补偿性规则 · Noncompensatory rule](atlas-09.md#ko20-7)　·　[可用性测试 · Usability test](atlas-09.md#ko20-8)　·　[外廓尺寸 · Overall dimensions](atlas-09.md#ko20-12)　·　[净重 · Net weight](atlas-09.md#ko20-13)　·　[否决条件 · Veto criterion](atlas-09.md#ko20-14)　·　[观察期 · Observation period](atlas-09.md#ko20-15)　·　[配对比较 · Paired comparison](atlas-09.md#ko20-17)　·　[使用频率 · Usage frequency](atlas-09.md#ko20-21)　·　[兼容性 · Compatibility](atlas-09.md#ko20-22)　·　[标准化比较 · Like-for-like comparison](atlas-09.md#ko20-23)　·　[交叉试验 · Crossover design](atlas-09.md#ko20-25)　·　[有效产出成本 · Cost per usable unit](atlas-09.md#ko20-32)　·　[基准测试 · Benchmark](atlas-09.md#ko20-46)　·　[控制变量 · Controlled variable](atlas-09.md#ko20-47)　·　[重复测量 · Repeated measures](atlas-09.md#ko20-48)　·　[顺序效应 · Order effect](atlas-09.md#ko20-49)　·　[盲测 · Blind test](atlas-09.md#ko20-50)　·　[主观量表 · Rating scale](atlas-09.md#ko20-51)　·　[失效模式 · Failure mode](atlas-09.md#ko20-52)　·　[耐久性 · Durability](atlas-09.md#ko20-53)　·　[维修周期 · Repair turnaround](atlas-09.md#ko20-54)　·　[备件可得性 · Spare parts availability](atlas-09.md#ko20-55)

<a id="k08-11"></a>

## 08.11　分析提示词失效原因 · Diagnosing failed prompts

[原课示范 · Original exercise](studio-08.md#t08-11)　·　[本卷目录 · Contents](#toc)

每次只改一句要求，用同样的输入复测并记录差异

Change one instruction at a time and repeat the test on the same input

**检查材料 · Evidence**　新旧样例的共同失败点 · shared failure across examples

**本题重点 · Key decision**　[失效归因 · Failure attribution](atlas-13.md#k08-11)

**同组术语 · Related terms**　[模型匹配 · Model fit](atlas-13.md#k08-03)　·　[对照示例 · Contrastive examples](atlas-13.md#k08-06)　·　[结构化输出 · Structured output](atlas-13.md#k08-09)　·　[差异比对 · Diff comparison](atlas-13.md#k08-10)　·　[版本控制 · Version control](atlas-13.md#k08-13)　·　[幻觉检测 · Hallucination detection](atlas-13.md#k08-14)

**术语辨析 · Compare terms**　[提示词 · Prompt](atlas-21.md#kx08-1a)　·　[系统提示 · System prompt](atlas-21.md#kx08-1b)　·　[用户消息 · User message](atlas-21.md#kx08-2a)　·　[上下文窗口 · Context window](atlas-21.md#kx08-2b)　·　[温度参数 · Temperature](atlas-21.md#kx08-3a)　·　[最大生成长度 · Max tokens](atlas-21.md#kx08-3b)　·　[停止序列 · Stop sequence](atlas-21.md#kx08-4a)　·　[采样方法 · Sampling method](atlas-21.md#kx08-4b)　·　[评估基准 · Benchmark](atlas-21.md#kx08-8a)　·　[回归测试 · Regression testing](atlas-21.md#kx08-8b)

**复现与验证 · Reproducible tests**　[逻辑错误 · Logic error](atlas-07.md#ko17-3)　·　[实际行为 · Actual behavior](atlas-07.md#ko17-4)　·　[最小可复现示例 · Minimal reproducible example · MRE](atlas-07.md#ko17-6)　·　[输入歧义 · Ambiguous input](atlas-07.md#ko17-7)　·　[输入校验 · Input validation](atlas-07.md#ko17-8)　·　[回归测试 · Regression testing](atlas-07.md#ko17-9)　·　[复现步骤 · Steps to reproduce](atlas-07.md#ko17-10)　·　[假设检验 · Hypothesis testing in debugging](atlas-07.md#ko17-11)　·　[堆栈回溯 · Traceback](atlas-07.md#ko17-12)　·　[快速失败 · Fail fast](atlas-07.md#ko17-16)　·　[不变量 · Invariant](atlas-07.md#ko17-20)　·　[测试夹具 · Test fixture](atlas-07.md#ko17-26)　·　[回滚 · Rollback](atlas-07.md#ko17-27)　·　[前置条件 · Precondition](atlas-07.md#ko17-28)　·　[断言 · Assertion](atlas-07.md#ko17-31)　·　[二分定位 · Bisection](atlas-08.md#ko17-63)　·　[差分测试 · Differential testing](atlas-08.md#ko17-64)　·　[最小失败输入 · Minimal failing input](atlas-08.md#ko17-65)　·　[偏一错误 · Off-by-one error](atlas-08.md#ko17-66)　·　[橡皮鸭调试 · Rubber duck debugging](atlas-08.md#ko17-67)　·　[偶发失败 · Flaky test](atlas-08.md#ko17-68)　·　[共享可变状态 · Shared mutable state](atlas-08.md#ko17-69)　·　[测试隔离 · Test isolation](atlas-08.md#ko17-70)　·　[清理阶段 · Teardown](atlas-08.md#ko17-71)　·　[版本锁定 · Version pinning](atlas-08.md#ko17-72)　·　[随机种子 · Random seed](atlas-08.md#ko17-73)　·　[超时 · Timeout](atlas-08.md#ko17-74)　·　[根因分析 · Root cause analysis](atlas-08.md#ko17-75)　·　[验收测试 · Acceptance testing](atlas-07.md#ko16-10)　·　[边界值分析 · Boundary value analysis](atlas-07.md#ko16-18)　·　[测试用例 · Test case](atlas-07.md#ko16-27)　·　[单元测试 · Unit test](atlas-07.md#ko16-66)　·　[集成测试 · Integration test](atlas-07.md#ko16-67)　·　[端到端测试 · End-to-end test](atlas-07.md#ko16-68)　·　[测试替身 · Test double](atlas-07.md#ko16-69)

**报错定位 · Debugging**　[运行环境 · Runtime environment](atlas-07.md#ko17-1)　·　[异常 · Exception](atlas-07.md#ko17-2)　·　[调用栈 · Call stack](atlas-07.md#ko17-5)　·　[路径解析 · Path resolution](atlas-07.md#ko17-13)　·　[文件扩展名 · File extension](atlas-07.md#ko17-14)　·　[显式参数 · Explicit argument](atlas-07.md#ko17-15)　·　[生命周期 · Lifecycle](atlas-07.md#ko17-18)　·　[事件监听器 · Event listener](atlas-07.md#ko17-19)　·　[错误消息 · Error message](atlas-07.md#ko17-21)　·　[调用点 · Call site](atlas-07.md#ko17-22)　·　[相对路径 · Relative path](atlas-07.md#ko17-23)　·　[异常处理 · Exception handling](atlas-07.md#ko17-25)　·　[资源释放 · Resource cleanup](atlas-07.md#ko17-32)　·　[断点 · Breakpoint](atlas-08.md#ko17-56)　·　[条件断点 · Conditional breakpoint](atlas-08.md#ko17-57)　·　[单步进入 · Step into](atlas-08.md#ko17-58)　·　[单步跳过 · Step over](atlas-08.md#ko17-59)　·　[监视表达式 · Watch expression](atlas-08.md#ko17-60)　·　[日志级别 · Log level](atlas-08.md#ko17-61)　·　[结构化日志 · Structured logging](atlas-08.md#ko17-62)　·　[工作目录 · Working directory](atlas-07.md#ko17-17)

**概念与边界 · Concepts and logic**　[空集 · Empty set](atlas-04.md#ko10-8)　·　[范围检验 · Range check](atlas-04.md#ko10-9)　·　[知识迁移 · Transfer of learning](atlas-04.md#ko10-10)　·　[置换不变性 · Permutation invariance](atlas-04.md#ko10-11)　·　[平移等变性 · Translation equivariance](atlas-04.md#ko10-12)　·　[反例法 · Disproof by counterexample](atlas-04.md#ko10-13)　·　[内涵 · Intension](atlas-04.md#ko10-33)　·　[外延 · Extension](atlas-04.md#ko10-34)　·　[上位概念 · Superordinate concept](atlas-04.md#ko10-35)　·　[种差 · Differentia](atlas-04.md#ko10-36)　·　[必要条件 · Necessary condition](atlas-04.md#ko10-37)　·　[充分条件 · Sufficient condition](atlas-04.md#ko10-38)　·　[充要条件 · Necessary and sufficient condition](atlas-04.md#ko10-39)　·　[全称命题 · Universal statement](atlas-04.md#ko10-40)　·　[存在命题 · Existential statement](atlas-04.md#ko10-41)　·　[逆命题 · Converse](atlas-04.md#ko10-42)　·　[逆否命题 · Contrapositive](atlas-04.md#ko10-43)　·　[交集 · Intersection](atlas-04.md#ko10-44)　·　[并集 · Union](atlas-04.md#ko10-45)　·　[补集 · Complement](atlas-04.md#ko10-46)

<a id="k08-12"></a>

## 08.12　多轮对话与上下文交接 · Conversation handoffs

[原课示范 · Original exercise](studio-08.md#t08-12)　·　[本卷目录 · Contents](#toc)

在新对话开头附上上一轮结论摘要

Start the new chat with a summary of prior conclusions

**检查材料 · Evidence**　接手人缺的必要上下文 · context missing at handover

**本题重点 · Key decision**　[上下文交接 · Context handoff](atlas-13.md#k08-12)

**同组术语 · Related terms**　[依据材料作答 · Grounding](atlas-13.md#k08-04)　·　[检查点 · Checkpoint](atlas-13.md#k08-07)　·　[版本控制 · Version control](atlas-13.md#k08-13)　·　[幻觉检测 · Hallucination detection](atlas-13.md#k08-14)　·　[脱敏审查 · Redaction review](atlas-13.md#k08-15)

**术语辨析 · Compare terms**　[提示词 · Prompt](atlas-21.md#kx08-1a)　·　[系统提示 · System prompt](atlas-21.md#kx08-1b)　·　[用户消息 · User message](atlas-21.md#kx08-2a)　·　[上下文窗口 · Context window](atlas-21.md#kx08-2b)　·　[温度参数 · Temperature](atlas-21.md#kx08-3a)　·　[最大生成长度 · Max tokens](atlas-21.md#kx08-3b)　·　[停止序列 · Stop sequence](atlas-21.md#kx08-4a)　·　[采样方法 · Sampling method](atlas-21.md#kx08-4b)　·　[评估基准 · Benchmark](atlas-21.md#kx08-8a)　·　[回归测试 · Regression testing](atlas-21.md#kx08-8b)

**交接与责任 · Handoffs**　[交接记录 · Handoff note](atlas-03.md#ko7-1)　·　[完成定义 · Definition of done](atlas-03.md#ko7-5)　·　[授权范围 · Scope of authority](atlas-03.md#ko7-9)　·　[可追溯性 · Traceability](atlas-03.md#ko7-10)　·　[状态更新 · Status update](atlas-03.md#ko7-11)　·　[外部依赖 · External dependency](atlas-03.md#ko7-17)　·　[阻塞项 · Blocker](atlas-03.md#ko7-19)　·　[变更记录 · Change log](atlas-03.md#ko7-20)　·　[利益相关方 · Stakeholder](atlas-03.md#ko7-21)　·　[交付物 · Deliverable](atlas-03.md#ko7-22)　·　[决策人 · Decision maker](atlas-03.md#ko7-26)　·　[行动项 · Action item](atlas-03.md#ko7-27)　·　[里程碑 · Milestone](atlas-03.md#ko7-30)　·　[剩余工作量 · Remaining work](atlas-03.md#ko7-31)　·　[升级机制 · Escalation path](atlas-03.md#ko7-32)　·　[问题日志 · Issue log](atlas-03.md#ko7-54)　·　[决策日志 · Decision log](atlas-03.md#ko7-59)　·　[责任分配矩阵 · RACI matrix](atlas-03.md#ko7-60)　·　[关键依赖 · Critical dependency](atlas-03.md#ko7-61)　·　[上下文恢复 · Context recap](atlas-04.md#ko9-56)　·　[闭环沟通 · Closed-loop communication](atlas-04.md#ko9-57)　·　[行动摘要 · Action recap](atlas-04.md#ko9-58)　·　[响应时限 · Response time](atlas-04.md#ko9-59)　·　[升级沟通 · Escalation](atlas-04.md#ko9-60)

**邮件与跟进 · Correspondence**　[回复期限 · Response deadline](atlas-04.md#ko9-2)　·　[澄清性问题 · Clarifying question](atlas-04.md#ko9-4)　·　[礼貌策略 · Politeness strategy](atlas-04.md#ko9-5)　·　[选择性披露 · Selective disclosure](atlas-04.md#ko9-6)　·　[工作范围 · Scope of work](atlas-04.md#ko9-7)　·　[条件承诺 · Conditional commitment](atlas-04.md#ko9-11)　·　[收件人分析 · Recipient analysis](atlas-04.md#ko9-12)　·　[最少必要信息 · Minimum necessary information](atlas-04.md#ko9-13)　·　[责任边界 · Responsibility boundaries](atlas-04.md#ko9-14)　·　[渠道选择 · Channel selection](atlas-04.md#ko9-15)　·　[结案通知 · Closure notice](atlas-04.md#ko9-20)　·　[称谓 · Form of address](atlas-04.md#ko9-22)　·　[承诺强度 · Degree of commitment](atlas-04.md#ko9-24)　·　[回执确认 · Acknowledgment](atlas-04.md#ko9-31)　·　[异步沟通 · Asynchronous communication](atlas-04.md#ko9-32)　·　[收件人栏 · To field](atlas-04.md#ko9-52)　·　[抄送 · CC](atlas-04.md#ko9-53)　·　[密送 · BCC](atlas-04.md#ko9-54)　·　[主题行 · Subject line](atlas-04.md#ko9-55)

**文字精编 · Line editing**　[过渡句 · Transition](atlas-01.md#ko4-7)　·　[句子节奏 · Sentence rhythm](atlas-01.md#ko4-9)　·　[反向提纲 · Reverse outline](atlas-01.md#ko4-10)　·　[删冗 · Trimming redundancy](atlas-01.md#ko4-13)　·　[语域 · Register](atlas-02.md#ko4-16)　·　[指代消解 · Reference resolution](atlas-02.md#ko4-17)　·　[标题准确性 · Headline accuracy](atlas-02.md#ko4-18)　·　[图片说明 · Caption](atlas-02.md#ko4-19)　·　[主题句 · Topic sentence](atlas-02.md#ko4-24)　·　[转述 · Paraphrase](atlas-02.md#ko4-25)　·　[主动语态 · Active voice](atlas-02.md#ko4-26)　·　[限定语 · Qualifier](atlas-02.md#ko4-30)　·　[平行结构 · Parallelism](atlas-02.md#ko4-31)　·　[小标题 · Subheading](atlas-02.md#ko4-32)　·　[首语重复 · Anaphora](atlas-02.md#ko4-63)　·　[省略 · Ellipsis](atlas-02.md#ko4-64)　·　[名词化 · Nominalization](atlas-02.md#ko4-65)　·　[感官细节 · Sensory detail](atlas-02.md#ko4-66)　·　[校样 · Proofreading](atlas-02.md#ko4-67)

<a id="k08-13"></a>

## 08.13　提示词模板与版本管理 · Prompt templates and versioning

[原课示范 · Original exercise](studio-08.md#t08-13)　·　[本卷目录 · Contents](#toc)

每次修改保存为新版本号并记录改动

Save each edit as a new version noting changes

**检查材料 · Evidence**　旧版提示对应输出 · prior version output

**本题重点 · Key decision**　[版本控制 · Version control](atlas-13.md#k08-13)

**同组术语 · Related terms**　[模型匹配 · Model fit](atlas-13.md#k08-03)　·　[对照示例 · Contrastive examples](atlas-13.md#k08-06)　·　[结构化输出 · Structured output](atlas-13.md#k08-09)　·　[差异比对 · Diff comparison](atlas-13.md#k08-10)　·　[失效归因 · Failure attribution](atlas-13.md#k08-11)　·　[幻觉检测 · Hallucination detection](atlas-13.md#k08-14)　·　[依据材料作答 · Grounding](atlas-13.md#k08-04)　·　[检查点 · Checkpoint](atlas-13.md#k08-07)　·　[上下文交接 · Context handoff](atlas-13.md#k08-12)　·　[脱敏审查 · Redaction review](atlas-13.md#k08-15)

**术语辨析 · Compare terms**　[提示词 · Prompt](atlas-21.md#kx08-1a)　·　[系统提示 · System prompt](atlas-21.md#kx08-1b)　·　[用户消息 · User message](atlas-21.md#kx08-2a)　·　[上下文窗口 · Context window](atlas-21.md#kx08-2b)　·　[温度参数 · Temperature](atlas-21.md#kx08-3a)　·　[最大生成长度 · Max tokens](atlas-21.md#kx08-3b)　·　[停止序列 · Stop sequence](atlas-21.md#kx08-4a)　·　[采样方法 · Sampling method](atlas-21.md#kx08-4b)　·　[评估基准 · Benchmark](atlas-21.md#kx08-8a)　·　[回归测试 · Regression testing](atlas-21.md#kx08-8b)

**交接与责任 · Handoffs**　[交接记录 · Handoff note](atlas-03.md#ko7-1)　·　[完成定义 · Definition of done](atlas-03.md#ko7-5)　·　[授权范围 · Scope of authority](atlas-03.md#ko7-9)　·　[可追溯性 · Traceability](atlas-03.md#ko7-10)　·　[状态更新 · Status update](atlas-03.md#ko7-11)　·　[外部依赖 · External dependency](atlas-03.md#ko7-17)　·　[阻塞项 · Blocker](atlas-03.md#ko7-19)　·　[变更记录 · Change log](atlas-03.md#ko7-20)　·　[利益相关方 · Stakeholder](atlas-03.md#ko7-21)　·　[交付物 · Deliverable](atlas-03.md#ko7-22)　·　[决策人 · Decision maker](atlas-03.md#ko7-26)　·　[行动项 · Action item](atlas-03.md#ko7-27)　·　[里程碑 · Milestone](atlas-03.md#ko7-30)　·　[剩余工作量 · Remaining work](atlas-03.md#ko7-31)　·　[升级机制 · Escalation path](atlas-03.md#ko7-32)　·　[问题日志 · Issue log](atlas-03.md#ko7-54)　·　[决策日志 · Decision log](atlas-03.md#ko7-59)　·　[责任分配矩阵 · RACI matrix](atlas-03.md#ko7-60)　·　[关键依赖 · Critical dependency](atlas-03.md#ko7-61)　·　[上下文恢复 · Context recap](atlas-04.md#ko9-56)　·　[闭环沟通 · Closed-loop communication](atlas-04.md#ko9-57)　·　[行动摘要 · Action recap](atlas-04.md#ko9-58)　·　[响应时限 · Response time](atlas-04.md#ko9-59)　·　[升级沟通 · Escalation](atlas-04.md#ko9-60)

**复现与验证 · Reproducible tests**　[逻辑错误 · Logic error](atlas-07.md#ko17-3)　·　[实际行为 · Actual behavior](atlas-07.md#ko17-4)　·　[最小可复现示例 · Minimal reproducible example · MRE](atlas-07.md#ko17-6)　·　[输入歧义 · Ambiguous input](atlas-07.md#ko17-7)　·　[输入校验 · Input validation](atlas-07.md#ko17-8)　·　[回归测试 · Regression testing](atlas-07.md#ko17-9)　·　[复现步骤 · Steps to reproduce](atlas-07.md#ko17-10)　·　[假设检验 · Hypothesis testing in debugging](atlas-07.md#ko17-11)　·　[堆栈回溯 · Traceback](atlas-07.md#ko17-12)　·　[快速失败 · Fail fast](atlas-07.md#ko17-16)　·　[不变量 · Invariant](atlas-07.md#ko17-20)　·　[测试夹具 · Test fixture](atlas-07.md#ko17-26)　·　[回滚 · Rollback](atlas-07.md#ko17-27)　·　[前置条件 · Precondition](atlas-07.md#ko17-28)　·　[断言 · Assertion](atlas-07.md#ko17-31)　·　[二分定位 · Bisection](atlas-08.md#ko17-63)　·　[差分测试 · Differential testing](atlas-08.md#ko17-64)　·　[最小失败输入 · Minimal failing input](atlas-08.md#ko17-65)　·　[偏一错误 · Off-by-one error](atlas-08.md#ko17-66)　·　[橡皮鸭调试 · Rubber duck debugging](atlas-08.md#ko17-67)　·　[偶发失败 · Flaky test](atlas-08.md#ko17-68)　·　[共享可变状态 · Shared mutable state](atlas-08.md#ko17-69)　·　[测试隔离 · Test isolation](atlas-08.md#ko17-70)　·　[清理阶段 · Teardown](atlas-08.md#ko17-71)　·　[版本锁定 · Version pinning](atlas-08.md#ko17-72)　·　[随机种子 · Random seed](atlas-08.md#ko17-73)　·　[超时 · Timeout](atlas-08.md#ko17-74)　·　[根因分析 · Root cause analysis](atlas-08.md#ko17-75)　·　[验收测试 · Acceptance testing](atlas-07.md#ko16-10)　·　[边界值分析 · Boundary value analysis](atlas-07.md#ko16-18)　·　[测试用例 · Test case](atlas-07.md#ko16-27)　·　[单元测试 · Unit test](atlas-07.md#ko16-66)　·　[集成测试 · Integration test](atlas-07.md#ko16-67)　·　[端到端测试 · End-to-end test](atlas-07.md#ko16-68)　·　[测试替身 · Test double](atlas-07.md#ko16-69)

**工程交付 · Software delivery**　[纵向切片 · Vertical slice](atlas-07.md#ko16-4)　·　[可撤销操作 · Undoable action](atlas-07.md#ko16-9)　·　[范围裁剪 · Scope reduction](atlas-07.md#ko16-11)　·　[降级方案 · Graceful degradation](atlas-07.md#ko16-16)　·　[状态一致性 · State consistency](atlas-07.md#ko16-17)　·　[最小可行产品 · Minimum viable product · MVP](atlas-07.md#ko16-21)　·　[纯函数 · Pure function](atlas-07.md#ko16-28)　·　[幂等性 · Idempotence](atlas-07.md#ko16-29)　·　[时间复杂度 · Time complexity](atlas-07.md#ko16-32)　·　[用户故事 · User story](atlas-07.md#ko16-33)　·　[状态机 · State machine](atlas-07.md#ko16-64)　·　[异常传播 · Error propagation](atlas-07.md#ko16-65)　·　[依赖注入 · Dependency injection](atlas-07.md#ko16-70)　·　[重构 · Refactoring](atlas-07.md#ko16-71)　·　[空间复杂度 · Space complexity](atlas-07.md#ko16-72)　·　[取余 · Remainder](atlas-07.md#ko16-24)

<a id="k08-14"></a>

## 08.14　识别不确定回答与编造 · Detecting unsupported answers

[原课示范 · Original exercise](studio-08.md#t08-14)　·　[本卷目录 · Contents](#toc)

核对引用来源和数据是否真实存在

Verify cited sources and figures actually exist

**检查材料 · Evidence**　出处与主张逐句对照 · claim-to-source alignment

**本题重点 · Key decision**　[幻觉检测 · Hallucination detection](atlas-13.md#k08-14)

**同组术语 · Related terms**　[模型匹配 · Model fit](atlas-13.md#k08-03)　·　[对照示例 · Contrastive examples](atlas-13.md#k08-06)　·　[结构化输出 · Structured output](atlas-13.md#k08-09)　·　[差异比对 · Diff comparison](atlas-13.md#k08-10)　·　[失效归因 · Failure attribution](atlas-13.md#k08-11)　·　[版本控制 · Version control](atlas-13.md#k08-13)　·　[依据材料作答 · Grounding](atlas-13.md#k08-04)　·　[检查点 · Checkpoint](atlas-13.md#k08-07)　·　[上下文交接 · Context handoff](atlas-13.md#k08-12)　·　[脱敏审查 · Redaction review](atlas-13.md#k08-15)

**术语辨析 · Compare terms**　[提示词 · Prompt](atlas-21.md#kx08-1a)　·　[系统提示 · System prompt](atlas-21.md#kx08-1b)　·　[用户消息 · User message](atlas-21.md#kx08-2a)　·　[上下文窗口 · Context window](atlas-21.md#kx08-2b)　·　[温度参数 · Temperature](atlas-21.md#kx08-3a)　·　[最大生成长度 · Max tokens](atlas-21.md#kx08-3b)　·　[停止序列 · Stop sequence](atlas-21.md#kx08-4a)　·　[采样方法 · Sampling method](atlas-21.md#kx08-4b)　·　[评估基准 · Benchmark](atlas-21.md#kx08-8a)　·　[回归测试 · Regression testing](atlas-21.md#kx08-8b)

**来源核查 · Source checks**　[引语核实 · Quote verification](atlas-01.md#ko4-8)　·　[直接引语 · Direct quotation](atlas-01.md#ko4-15)　·　[更正启事 · Correction notice](atlas-02.md#ko4-20)　·　[转述 · Paraphrase](atlas-02.md#ko4-25)　·　[限定语 · Qualifier](atlas-02.md#ko4-30)　·　[消息源 · Source](atlas-02.md#ko4-33)　·　[归因标记 · Attribution](atlas-02.md#ko4-34)　·　[独立信源 · Independent source](atlas-02.md#ko4-35)　·　[一手资料 · Primary source](atlas-02.md#ko4-36)　·　[背景段 · Nut graf](atlas-02.md#ko4-37)　·　[事实性主张 · Factual claim](atlas-02.md#ko4-38)　·　[价值判断 · Value judgment](atlas-02.md#ko4-39)　·　[以偏概全 · Hasty generalization](atlas-02.md#ko4-43)　·　[研究局限 · Study limitations](atlas-05.md#ko12-3)　·　[证据溯源 · Evidence tracing](atlas-05.md#ko12-9)　·　[批判性评价 · Critical appraisal](atlas-05.md#ko12-10)　·　[原始研究 · Primary study](atlas-05.md#ko12-26)

**证据综合 · Evidence synthesis**　[外部效度 · External validity](atlas-05.md#ko12-11)　·　[方法学核查 · Methods appraisal](atlas-05.md#ko12-16)　·　[适用性 · Applicability](atlas-05.md#ko12-17)　·　[结局指标 · Outcome measure](atlas-05.md#ko12-18)　·　[异质性 · Heterogeneity](atlas-05.md#ko12-19)　·　[叙述性综合 · Narrative synthesis](atlas-05.md#ko12-20)　·　[效应量 · Effect size](atlas-05.md#ko12-27)　·　[稳健性检验 · Robustness check](atlas-05.md#ko12-31)　·　[实际意义 · Practical significance](atlas-05.md#ko12-32)　·　[系统综述 · Systematic review](atlas-05.md#ko12-59)　·　[纳入标准 · Eligibility criteria](atlas-05.md#ko12-60)　·　[检索式 · Search strategy](atlas-05.md#ko12-61)　·　[文献去重 · Deduplication](atlas-05.md#ko12-62)　·　[数据提取 · Data extraction](atlas-05.md#ko12-63)　·　[偏倚风险 · Risk of bias](atlas-05.md#ko12-64)　·　[荟萃分析 · Meta-analysis](atlas-05.md#ko12-65)　·　[逆方差加权 · Inverse-variance weighting](atlas-05.md#ko12-66)　·　[森林图 · Forest plot](atlas-05.md#ko12-67)　·　[发表偏倚 · Publication bias](atlas-05.md#ko12-68)　·　[固定效应模型 · Fixed-effect model](atlas-05.md#ko12-69)　·　[随机效应模型 · Random-effects model](atlas-05.md#ko12-70)　·　[漏斗图 · Funnel plot](atlas-05.md#ko12-71)

**概念与边界 · Concepts and logic**　[空集 · Empty set](atlas-04.md#ko10-8)　·　[范围检验 · Range check](atlas-04.md#ko10-9)　·　[知识迁移 · Transfer of learning](atlas-04.md#ko10-10)　·　[置换不变性 · Permutation invariance](atlas-04.md#ko10-11)　·　[平移等变性 · Translation equivariance](atlas-04.md#ko10-12)　·　[反例法 · Disproof by counterexample](atlas-04.md#ko10-13)　·　[内涵 · Intension](atlas-04.md#ko10-33)　·　[外延 · Extension](atlas-04.md#ko10-34)　·　[上位概念 · Superordinate concept](atlas-04.md#ko10-35)　·　[种差 · Differentia](atlas-04.md#ko10-36)　·　[必要条件 · Necessary condition](atlas-04.md#ko10-37)　·　[充分条件 · Sufficient condition](atlas-04.md#ko10-38)　·　[充要条件 · Necessary and sufficient condition](atlas-04.md#ko10-39)　·　[全称命题 · Universal statement](atlas-04.md#ko10-40)　·　[存在命题 · Existential statement](atlas-04.md#ko10-41)　·　[逆命题 · Converse](atlas-04.md#ko10-42)　·　[逆否命题 · Contrapositive](atlas-04.md#ko10-43)　·　[交集 · Intersection](atlas-04.md#ko10-44)　·　[并集 · Union](atlas-04.md#ko10-45)　·　[补集 · Complement](atlas-04.md#ko10-46)

<a id="k08-15"></a>

## 08.15　隐私脱敏与上传前检查 · Redaction before upload

[原课示范 · Original exercise](studio-08.md#t08-15)　·　[本卷目录 · Contents](#toc)

扫描文本替换姓名电话和账号为占位符

Scan the text and replace names phones and IDs with placeholders

**检查材料 · Evidence**　可联合识别的剩余字段 · remaining identifying combination

**本题重点 · Key decision**　[脱敏审查 · Redaction review](atlas-13.md#k08-15)

**同组术语 · Related terms**　[依据材料作答 · Grounding](atlas-13.md#k08-04)　·　[检查点 · Checkpoint](atlas-13.md#k08-07)　·　[上下文交接 · Context handoff](atlas-13.md#k08-12)　·　[版本控制 · Version control](atlas-13.md#k08-13)　·　[幻觉检测 · Hallucination detection](atlas-13.md#k08-14)

**术语辨析 · Compare terms**　[提示词 · Prompt](atlas-21.md#kx08-1a)　·　[系统提示 · System prompt](atlas-21.md#kx08-1b)　·　[用户消息 · User message](atlas-21.md#kx08-2a)　·　[上下文窗口 · Context window](atlas-21.md#kx08-2b)　·　[温度参数 · Temperature](atlas-21.md#kx08-3a)　·　[最大生成长度 · Max tokens](atlas-21.md#kx08-3b)　·　[停止序列 · Stop sequence](atlas-21.md#kx08-4a)　·　[采样方法 · Sampling method](atlas-21.md#kx08-4b)　·　[评估基准 · Benchmark](atlas-21.md#kx08-8a)　·　[回归测试 · Regression testing](atlas-21.md#kx08-8b)

**沟通边界 · Communication boundaries**　[明确拒绝 · Direct refusal](atlas-04.md#ko9-1)　·　[回复期限 · Response deadline](atlas-04.md#ko9-2)　·　[会话修复 · Conversational repair](atlas-04.md#ko9-3)　·　[澄清性问题 · Clarifying question](atlas-04.md#ko9-4)　·　[礼貌策略 · Politeness strategy](atlas-04.md#ko9-5)　·　[选择性披露 · Selective disclosure](atlas-04.md#ko9-6)　·　[工作范围 · Scope of work](atlas-04.md#ko9-7)　·　[权衡 · Trade-off](atlas-04.md#ko9-8)　·　[消歧 · Disambiguation](atlas-04.md#ko9-10)　·　[条件承诺 · Conditional commitment](atlas-04.md#ko9-11)　·　[收件人分析 · Recipient analysis](atlas-04.md#ko9-12)　·　[最少必要信息 · Minimum necessary information](atlas-04.md#ko9-13)　·　[责任边界 · Responsibility boundaries](atlas-04.md#ko9-14)　·　[渠道选择 · Channel selection](atlas-04.md#ko9-15)　·　[明确同意 · Explicit consent](atlas-04.md#ko9-17)　·　[言语行为 · Speech act](atlas-04.md#ko9-21)　·　[称谓 · Form of address](atlas-04.md#ko9-22)　·　[信息边界 · Privacy boundary](atlas-04.md#ko9-23)　·　[承诺强度 · Degree of commitment](atlas-04.md#ko9-24)　·　[备选方案 · Alternative proposal](atlas-04.md#ko9-25)　·　[复述确认 · Check-back](atlas-04.md#ko9-26)　·　[歧义 · Ambiguity](atlas-04.md#ko9-27)　·　[缓和语 · Mitigator](atlas-04.md#ko9-28)　·　[共同基础 · Common ground](atlas-04.md#ko9-30)　·　[失物招领启事 · Found-item notice](atlas-04.md#ko9-18)

**输入与校验 · Input validation**　[表单重置 · Form reset](atlas-07.md#ko16-1)　·　[输入规范化 · Input normalization](atlas-07.md#ko16-2)　·　[类型转换 · Type conversion](atlas-07.md#ko16-3)　·　[换行符 · Line ending](atlas-07.md#ko16-5)　·　[数据最小化 · Data minimization](atlas-07.md#ko16-8)　·　[分隔符 · Delimiter](atlas-07.md#ko16-12)　·　[前导零填充 · Zero padding](atlas-07.md#ko16-14)　·　[边界值分析 · Boundary value analysis](atlas-07.md#ko16-18)　·　[空值校验 · Missing input validation](atlas-07.md#ko16-19)　·　[空白字符 · Whitespace](atlas-07.md#ko16-22)　·　[测试用例 · Test case](atlas-07.md#ko16-27)　·　[数据模型 · Data model](atlas-07.md#ko16-45)　·　[唯一标识符 · Unique identifier](atlas-07.md#ko16-46)　·　[序列化 · Serialization](atlas-07.md#ko16-53)　·　[反序列化 · Deserialization](atlas-07.md#ko16-54)　·　[输入歧义 · Ambiguous input](atlas-07.md#ko17-7)　·　[输入校验 · Input validation](atlas-07.md#ko17-8)　·　[路径解析 · Path resolution](atlas-07.md#ko17-13)　·　[文件扩展名 · File extension](atlas-07.md#ko17-14)　·　[显式参数 · Explicit argument](atlas-07.md#ko17-15)　·　[快速失败 · Fail fast](atlas-07.md#ko17-16)　·　[文件编码 · File encoding](atlas-07.md#ko17-30)

**邮件与跟进 · Correspondence**　[结案通知 · Closure notice](atlas-04.md#ko9-20)　·　[回执确认 · Acknowledgment](atlas-04.md#ko9-31)　·　[异步沟通 · Asynchronous communication](atlas-04.md#ko9-32)　·　[收件人栏 · To field](atlas-04.md#ko9-52)　·　[抄送 · CC](atlas-04.md#ko9-53)　·　[密送 · BCC](atlas-04.md#ko9-54)　·　[主题行 · Subject line](atlas-04.md#ko9-55)　·　[上下文恢复 · Context recap](atlas-04.md#ko9-56)　·　[闭环沟通 · Closed-loop communication](atlas-04.md#ko9-57)　·　[行动摘要 · Action recap](atlas-04.md#ko9-58)　·　[响应时限 · Response time](atlas-04.md#ko9-59)　·　[升级沟通 · Escalation](atlas-04.md#ko9-60)

<a id="k09-01"></a>

## 09.01　带出处的专题调研 · Sourced research briefs

[原课示范 · Original exercise](studio-09.md#t09-01)　·　[本卷目录 · Contents](#toc)

在笔记里逐条记录作者、日期和链接

Log author, date and URL for each note

**检查材料 · Evidence**　三条引用的共同源头 · common citation root

**本题重点 · Key decision**　[引证溯源 · Citation tracing](atlas-13.md#k09-01)

**同组术语 · Related terms**　[检索式构建 · Query construction](atlas-13.md#k09-02)　·　[一手来源 · Primary source](atlas-13.md#k09-03)　·　[独立信源 · Independent source](atlas-13.md#k09-04)　·　[时效标注 · Currency check](atlas-14.md#k09-05)　·　[语境还原 · Context restoration](atlas-14.md#k09-07)　·　[素材溯源 · Asset provenance](atlas-14.md#k09-08)　·　[论点分离 · Claim separation](atlas-14.md#k09-09)　·　[统计口径 · Statistical scope](atlas-14.md#k09-06)　·　[动态监测 · Ongoing monitoring](atlas-14.md#k09-10)　·　[条款比对 · Clause comparison](atlas-14.md#k09-11)　·　[公开档案 · Public records](atlas-14.md#k09-12)　·　[更正留痕 · Correction log](atlas-14.md#k09-13)

**术语辨析 · Compare terms**　[关键词扩展 · Keyword expansion](atlas-21.md#kx09-1a)　·　[布尔组合 · Boolean combination](atlas-21.md#kx09-1b)　·　[精确匹配 · Exact match](atlas-21.md#kx09-2a)　·　[模糊匹配 · Fuzzy match](atlas-21.md#kx09-2b)　·　[结果集 · Result set](atlas-21.md#kx09-3a)　·　[命中项 · Hit item](atlas-21.md#kx09-3b)　·　[召回率 · Recall](atlas-21.md#kx09-4a)　·　[查准率 · Precision](atlas-21.md#kx09-4b)　·　[去重 · Deduplication](atlas-21.md#kx09-5a)　·　[聚类 · Clustering](atlas-21.md#kx09-5b)　·　[原始出处 · Primary source](atlas-21.md#kx09-6a)　·　[二手转述 · Secondary account](atlas-21.md#kx09-6b)　·　[版本差异 · Version discrepancy](atlas-21.md#kx09-8a)　·　[地域差异 · Regional variation](atlas-21.md#kx09-8b)

**来源核查 · Source checks**　[引语核实 · Quote verification](atlas-01.md#ko4-8)　·　[直接引语 · Direct quotation](atlas-01.md#ko4-15)　·　[更正启事 · Correction notice](atlas-02.md#ko4-20)　·　[转述 · Paraphrase](atlas-02.md#ko4-25)　·　[限定语 · Qualifier](atlas-02.md#ko4-30)　·　[消息源 · Source](atlas-02.md#ko4-33)　·　[归因标记 · Attribution](atlas-02.md#ko4-34)　·　[独立信源 · Independent source](atlas-02.md#ko4-35)　·　[一手资料 · Primary source](atlas-02.md#ko4-36)　·　[背景段 · Nut graf](atlas-02.md#ko4-37)　·　[事实性主张 · Factual claim](atlas-02.md#ko4-38)　·　[价值判断 · Value judgment](atlas-02.md#ko4-39)　·　[以偏概全 · Hasty generalization](atlas-02.md#ko4-43)　·　[研究局限 · Study limitations](atlas-05.md#ko12-3)　·　[证据溯源 · Evidence tracing](atlas-05.md#ko12-9)　·　[批判性评价 · Critical appraisal](atlas-05.md#ko12-10)　·　[原始研究 · Primary study](atlas-05.md#ko12-26)

**证据综合 · Evidence synthesis**　[外部效度 · External validity](atlas-05.md#ko12-11)　·　[方法学核查 · Methods appraisal](atlas-05.md#ko12-16)　·　[适用性 · Applicability](atlas-05.md#ko12-17)　·　[结局指标 · Outcome measure](atlas-05.md#ko12-18)　·　[异质性 · Heterogeneity](atlas-05.md#ko12-19)　·　[叙述性综合 · Narrative synthesis](atlas-05.md#ko12-20)　·　[效应量 · Effect size](atlas-05.md#ko12-27)　·　[稳健性检验 · Robustness check](atlas-05.md#ko12-31)　·　[实际意义 · Practical significance](atlas-05.md#ko12-32)　·　[系统综述 · Systematic review](atlas-05.md#ko12-59)　·　[纳入标准 · Eligibility criteria](atlas-05.md#ko12-60)　·　[检索式 · Search strategy](atlas-05.md#ko12-61)　·　[文献去重 · Deduplication](atlas-05.md#ko12-62)　·　[数据提取 · Data extraction](atlas-05.md#ko12-63)　·　[偏倚风险 · Risk of bias](atlas-05.md#ko12-64)　·　[荟萃分析 · Meta-analysis](atlas-05.md#ko12-65)　·　[逆方差加权 · Inverse-variance weighting](atlas-05.md#ko12-66)　·　[森林图 · Forest plot](atlas-05.md#ko12-67)　·　[发表偏倚 · Publication bias](atlas-05.md#ko12-68)　·　[固定效应模型 · Fixed-effect model](atlas-05.md#ko12-69)　·　[随机效应模型 · Random-effects model](atlas-05.md#ko12-70)　·　[漏斗图 · Funnel plot](atlas-05.md#ko12-71)

**报道结构 · Reporting**　[导语 · Lead · lede](atlas-01.md#ko4-6)　·　[倒金字塔 · Inverted pyramid](atlas-01.md#ko4-14)　·　[标题准确性 · Headline accuracy](atlas-02.md#ko4-18)　·　[图片说明 · Caption](atlas-02.md#ko4-19)　·　[前置条件 · Prerequisite](atlas-01.md#ko2-16)　·　[时效性 · Time sensitivity](atlas-01.md#ko2-17)

**写作结构 · Writing structure**　[说明文 · Expository writing](atlas-01.md#ko4-1)　·　[读者分析 · Audience analysis](atlas-01.md#ko4-4)　·　[中心论点 · Thesis statement](atlas-01.md#ko4-5)　·　[过渡句 · Transition](atlas-01.md#ko4-7)　·　[句子节奏 · Sentence rhythm](atlas-01.md#ko4-9)　·　[反向提纲 · Reverse outline](atlas-01.md#ko4-10)　·　[受众转换 · Audience adaptation](atlas-01.md#ko4-11)　·　[价值主张 · Value proposition](atlas-01.md#ko4-12)　·　[删冗 · Trimming redundancy](atlas-01.md#ko4-13)　·　[目标读者 · Target audience](atlas-02.md#ko4-21)　·　[悬念式开头 · Curiosity lead](atlas-02.md#ko4-23)　·　[主题句 · Topic sentence](atlas-02.md#ko4-24)　·　[首尾呼应 · Circular structure](atlas-02.md#ko4-27)　·　[平行结构 · Parallelism](atlas-02.md#ko4-31)　·　[小标题 · Subheading](atlas-02.md#ko4-32)

<a id="k09-02"></a>

## 09.02　关键词扩展与检索策略 · Search query design

[原课示范 · Original exercise](studio-09.md#t09-02)　·　[本卷目录 · Contents](#toc)

把同义词用OR连接再用AND限定主题

Join synonyms with OR then AND them to the topic

**检查材料 · Evidence**　消歧前后的无关结果 · irrelevant hits after disambiguation

**本题重点 · Key decision**　[检索式构建 · Query construction](atlas-13.md#k09-02)

**同组术语 · Related terms**　[引证溯源 · Citation tracing](atlas-13.md#k09-01)　·　[一手来源 · Primary source](atlas-13.md#k09-03)　·　[独立信源 · Independent source](atlas-13.md#k09-04)　·　[时效标注 · Currency check](atlas-14.md#k09-05)　·　[语境还原 · Context restoration](atlas-14.md#k09-07)　·　[素材溯源 · Asset provenance](atlas-14.md#k09-08)　·　[论点分离 · Claim separation](atlas-14.md#k09-09)

**术语辨析 · Compare terms**　[关键词扩展 · Keyword expansion](atlas-21.md#kx09-1a)　·　[布尔组合 · Boolean combination](atlas-21.md#kx09-1b)　·　[精确匹配 · Exact match](atlas-21.md#kx09-2a)　·　[模糊匹配 · Fuzzy match](atlas-21.md#kx09-2b)　·　[结果集 · Result set](atlas-21.md#kx09-3a)　·　[命中项 · Hit item](atlas-21.md#kx09-3b)　·　[召回率 · Recall](atlas-21.md#kx09-4a)　·　[查准率 · Precision](atlas-21.md#kx09-4b)　·　[去重 · Deduplication](atlas-21.md#kx09-5a)　·　[聚类 · Clustering](atlas-21.md#kx09-5b)　·　[原始出处 · Primary source](atlas-21.md#kx09-6a)　·　[二手转述 · Secondary account](atlas-21.md#kx09-6b)　·　[版本差异 · Version discrepancy](atlas-21.md#kx09-8a)　·　[地域差异 · Regional variation](atlas-21.md#kx09-8b)

**选题与检索 · Topic and query design**　[长尾关键词 · Long-tail keyword](atlas-02.md#ko5-4)　·　[标题与内容一致性 · Headline–content alignment](atlas-02.md#ko5-5)　·　[搜索意图 · Search intent](atlas-02.md#ko5-11)　·　[事实核查 · Fact-checking](atlas-02.md#ko5-12)　·　[核心关键词 · Primary keyword](atlas-02.md#ko5-21)　·　[信息缺口 · Information gap](atlas-02.md#ko5-22)　·　[话题标签 · Hashtag](atlas-02.md#ko5-31)　·　[系列选题 · Content series](atlas-02.md#ko5-32)　·　[内容支柱 · Content pillar](atlas-02.md#ko5-33)　·　[用户画像 · Persona](atlas-02.md#ko5-34)　·　[痛点 · Pain point](atlas-02.md#ko5-35)　·　[场景词 · Context keyword](atlas-02.md#ko5-36)　·　[同义词簇 · Synonym cluster](atlas-02.md#ko5-37)　·　[内容缺口 · Content gap](atlas-02.md#ko5-38)　·　[常青内容 · Evergreen content](atlas-02.md#ko5-39)　·　[差异化角度 · Editorial angle](atlas-02.md#ko5-40)　·　[内容简报 · Content brief](atlas-02.md#ko5-41)

**证据综合 · Evidence synthesis**　[研究局限 · Study limitations](atlas-05.md#ko12-3)　·　[证据溯源 · Evidence tracing](atlas-05.md#ko12-9)　·　[批判性评价 · Critical appraisal](atlas-05.md#ko12-10)　·　[外部效度 · External validity](atlas-05.md#ko12-11)　·　[方法学核查 · Methods appraisal](atlas-05.md#ko12-16)　·　[适用性 · Applicability](atlas-05.md#ko12-17)　·　[结局指标 · Outcome measure](atlas-05.md#ko12-18)　·　[异质性 · Heterogeneity](atlas-05.md#ko12-19)　·　[叙述性综合 · Narrative synthesis](atlas-05.md#ko12-20)　·　[原始研究 · Primary study](atlas-05.md#ko12-26)　·　[效应量 · Effect size](atlas-05.md#ko12-27)　·　[稳健性检验 · Robustness check](atlas-05.md#ko12-31)　·　[实际意义 · Practical significance](atlas-05.md#ko12-32)　·　[系统综述 · Systematic review](atlas-05.md#ko12-59)　·　[纳入标准 · Eligibility criteria](atlas-05.md#ko12-60)　·　[检索式 · Search strategy](atlas-05.md#ko12-61)　·　[文献去重 · Deduplication](atlas-05.md#ko12-62)　·　[数据提取 · Data extraction](atlas-05.md#ko12-63)　·　[偏倚风险 · Risk of bias](atlas-05.md#ko12-64)　·　[荟萃分析 · Meta-analysis](atlas-05.md#ko12-65)　·　[逆方差加权 · Inverse-variance weighting](atlas-05.md#ko12-66)　·　[森林图 · Forest plot](atlas-05.md#ko12-67)　·　[发表偏倚 · Publication bias](atlas-05.md#ko12-68)　·　[固定效应模型 · Fixed-effect model](atlas-05.md#ko12-69)　·　[随机效应模型 · Random-effects model](atlas-05.md#ko12-70)　·　[漏斗图 · Funnel plot](atlas-05.md#ko12-71)

**来源核查 · Source checks**　[引语核实 · Quote verification](atlas-01.md#ko4-8)　·　[直接引语 · Direct quotation](atlas-01.md#ko4-15)　·　[更正启事 · Correction notice](atlas-02.md#ko4-20)　·　[转述 · Paraphrase](atlas-02.md#ko4-25)　·　[限定语 · Qualifier](atlas-02.md#ko4-30)　·　[消息源 · Source](atlas-02.md#ko4-33)　·　[归因标记 · Attribution](atlas-02.md#ko4-34)　·　[独立信源 · Independent source](atlas-02.md#ko4-35)　·　[一手资料 · Primary source](atlas-02.md#ko4-36)　·　[背景段 · Nut graf](atlas-02.md#ko4-37)　·　[事实性主张 · Factual claim](atlas-02.md#ko4-38)　·　[价值判断 · Value judgment](atlas-02.md#ko4-39)　·　[以偏概全 · Hasty generalization](atlas-02.md#ko4-43)

<a id="k09-03"></a>

## 09.03　追溯原始出处 · Tracing original sources

[原课示范 · Original exercise](studio-09.md#t09-03)　·　[本卷目录 · Contents](#toc)

优先找原始公告而非转述报道

Seek the official release before secondary coverage

**检查材料 · Evidence**　更正前后的关键原句 · corrected source wording

**本题重点 · Key decision**　[一手来源 · Primary source](atlas-13.md#k09-03)

**同组术语 · Related terms**　[引证溯源 · Citation tracing](atlas-13.md#k09-01)　·　[检索式构建 · Query construction](atlas-13.md#k09-02)　·　[独立信源 · Independent source](atlas-13.md#k09-04)　·　[时效标注 · Currency check](atlas-14.md#k09-05)　·　[语境还原 · Context restoration](atlas-14.md#k09-07)　·　[素材溯源 · Asset provenance](atlas-14.md#k09-08)　·　[论点分离 · Claim separation](atlas-14.md#k09-09)

**术语辨析 · Compare terms**　[关键词扩展 · Keyword expansion](atlas-21.md#kx09-1a)　·　[布尔组合 · Boolean combination](atlas-21.md#kx09-1b)　·　[精确匹配 · Exact match](atlas-21.md#kx09-2a)　·　[模糊匹配 · Fuzzy match](atlas-21.md#kx09-2b)　·　[结果集 · Result set](atlas-21.md#kx09-3a)　·　[命中项 · Hit item](atlas-21.md#kx09-3b)　·　[召回率 · Recall](atlas-21.md#kx09-4a)　·　[查准率 · Precision](atlas-21.md#kx09-4b)　·　[去重 · Deduplication](atlas-21.md#kx09-5a)　·　[聚类 · Clustering](atlas-21.md#kx09-5b)　·　[原始出处 · Primary source](atlas-21.md#kx09-6a)　·　[二手转述 · Secondary account](atlas-21.md#kx09-6b)　·　[版本差异 · Version discrepancy](atlas-21.md#kx09-8a)　·　[地域差异 · Regional variation](atlas-21.md#kx09-8b)

**来源核查 · Source checks**　[引语核实 · Quote verification](atlas-01.md#ko4-8)　·　[直接引语 · Direct quotation](atlas-01.md#ko4-15)　·　[更正启事 · Correction notice](atlas-02.md#ko4-20)　·　[转述 · Paraphrase](atlas-02.md#ko4-25)　·　[限定语 · Qualifier](atlas-02.md#ko4-30)　·　[消息源 · Source](atlas-02.md#ko4-33)　·　[归因标记 · Attribution](atlas-02.md#ko4-34)　·　[独立信源 · Independent source](atlas-02.md#ko4-35)　·　[一手资料 · Primary source](atlas-02.md#ko4-36)　·　[背景段 · Nut graf](atlas-02.md#ko4-37)　·　[事实性主张 · Factual claim](atlas-02.md#ko4-38)　·　[价值判断 · Value judgment](atlas-02.md#ko4-39)　·　[以偏概全 · Hasty generalization](atlas-02.md#ko4-43)　·　[研究局限 · Study limitations](atlas-05.md#ko12-3)　·　[证据溯源 · Evidence tracing](atlas-05.md#ko12-9)　·　[批判性评价 · Critical appraisal](atlas-05.md#ko12-10)　·　[原始研究 · Primary study](atlas-05.md#ko12-26)

**报道结构 · Reporting**　[导语 · Lead · lede](atlas-01.md#ko4-6)　·　[倒金字塔 · Inverted pyramid](atlas-01.md#ko4-14)　·　[标题准确性 · Headline accuracy](atlas-02.md#ko4-18)　·　[图片说明 · Caption](atlas-02.md#ko4-19)　·　[前置条件 · Prerequisite](atlas-01.md#ko2-16)　·　[时效性 · Time sensitivity](atlas-01.md#ko2-17)

**证据综合 · Evidence synthesis**　[外部效度 · External validity](atlas-05.md#ko12-11)　·　[方法学核查 · Methods appraisal](atlas-05.md#ko12-16)　·　[适用性 · Applicability](atlas-05.md#ko12-17)　·　[结局指标 · Outcome measure](atlas-05.md#ko12-18)　·　[异质性 · Heterogeneity](atlas-05.md#ko12-19)　·　[叙述性综合 · Narrative synthesis](atlas-05.md#ko12-20)　·　[效应量 · Effect size](atlas-05.md#ko12-27)　·　[稳健性检验 · Robustness check](atlas-05.md#ko12-31)　·　[实际意义 · Practical significance](atlas-05.md#ko12-32)　·　[系统综述 · Systematic review](atlas-05.md#ko12-59)　·　[纳入标准 · Eligibility criteria](atlas-05.md#ko12-60)　·　[检索式 · Search strategy](atlas-05.md#ko12-61)　·　[文献去重 · Deduplication](atlas-05.md#ko12-62)　·　[数据提取 · Data extraction](atlas-05.md#ko12-63)　·　[偏倚风险 · Risk of bias](atlas-05.md#ko12-64)　·　[荟萃分析 · Meta-analysis](atlas-05.md#ko12-65)　·　[逆方差加权 · Inverse-variance weighting](atlas-05.md#ko12-66)　·　[森林图 · Forest plot](atlas-05.md#ko12-67)　·　[发表偏倚 · Publication bias](atlas-05.md#ko12-68)　·　[固定效应模型 · Fixed-effect model](atlas-05.md#ko12-69)　·　[随机效应模型 · Random-effects model](atlas-05.md#ko12-70)　·　[漏斗图 · Funnel plot](atlas-05.md#ko12-71)

<a id="k09-04"></a>

## 09.04　交叉核验多个来源 · Cross-checking sources

[原课示范 · Original exercise](studio-09.md#t09-04)　·　[本卷目录 · Contents](#toc)

核实两家媒体有没有引用同一通稿

Check whether both outlets rely on the same release

**检查材料 · Evidence**　两人独立见到的部分 · independently witnessed details

**本题重点 · Key decision**　[独立信源 · Independent source](atlas-13.md#k09-04)

**同组术语 · Related terms**　[引证溯源 · Citation tracing](atlas-13.md#k09-01)　·　[检索式构建 · Query construction](atlas-13.md#k09-02)　·　[一手来源 · Primary source](atlas-13.md#k09-03)　·　[时效标注 · Currency check](atlas-14.md#k09-05)　·　[语境还原 · Context restoration](atlas-14.md#k09-07)　·　[素材溯源 · Asset provenance](atlas-14.md#k09-08)　·　[论点分离 · Claim separation](atlas-14.md#k09-09)

**术语辨析 · Compare terms**　[关键词扩展 · Keyword expansion](atlas-21.md#kx09-1a)　·　[布尔组合 · Boolean combination](atlas-21.md#kx09-1b)　·　[精确匹配 · Exact match](atlas-21.md#kx09-2a)　·　[模糊匹配 · Fuzzy match](atlas-21.md#kx09-2b)　·　[结果集 · Result set](atlas-21.md#kx09-3a)　·　[命中项 · Hit item](atlas-21.md#kx09-3b)　·　[召回率 · Recall](atlas-21.md#kx09-4a)　·　[查准率 · Precision](atlas-21.md#kx09-4b)　·　[去重 · Deduplication](atlas-21.md#kx09-5a)　·　[聚类 · Clustering](atlas-21.md#kx09-5b)　·　[原始出处 · Primary source](atlas-21.md#kx09-6a)　·　[二手转述 · Secondary account](atlas-21.md#kx09-6b)　·　[版本差异 · Version discrepancy](atlas-21.md#kx09-8a)　·　[地域差异 · Regional variation](atlas-21.md#kx09-8b)

**来源核查 · Source checks**　[引语核实 · Quote verification](atlas-01.md#ko4-8)　·　[直接引语 · Direct quotation](atlas-01.md#ko4-15)　·　[更正启事 · Correction notice](atlas-02.md#ko4-20)　·　[转述 · Paraphrase](atlas-02.md#ko4-25)　·　[限定语 · Qualifier](atlas-02.md#ko4-30)　·　[消息源 · Source](atlas-02.md#ko4-33)　·　[归因标记 · Attribution](atlas-02.md#ko4-34)　·　[一手资料 · Primary source](atlas-02.md#ko4-36)　·　[背景段 · Nut graf](atlas-02.md#ko4-37)　·　[事实性主张 · Factual claim](atlas-02.md#ko4-38)　·　[价值判断 · Value judgment](atlas-02.md#ko4-39)　·　[以偏概全 · Hasty generalization](atlas-02.md#ko4-43)　·　[研究局限 · Study limitations](atlas-05.md#ko12-3)　·　[证据溯源 · Evidence tracing](atlas-05.md#ko12-9)　·　[批判性评价 · Critical appraisal](atlas-05.md#ko12-10)　·　[原始研究 · Primary study](atlas-05.md#ko12-26)

**证据综合 · Evidence synthesis**　[外部效度 · External validity](atlas-05.md#ko12-11)　·　[方法学核查 · Methods appraisal](atlas-05.md#ko12-16)　·　[适用性 · Applicability](atlas-05.md#ko12-17)　·　[结局指标 · Outcome measure](atlas-05.md#ko12-18)　·　[异质性 · Heterogeneity](atlas-05.md#ko12-19)　·　[叙述性综合 · Narrative synthesis](atlas-05.md#ko12-20)　·　[效应量 · Effect size](atlas-05.md#ko12-27)　·　[稳健性检验 · Robustness check](atlas-05.md#ko12-31)　·　[实际意义 · Practical significance](atlas-05.md#ko12-32)　·　[系统综述 · Systematic review](atlas-05.md#ko12-59)　·　[纳入标准 · Eligibility criteria](atlas-05.md#ko12-60)　·　[检索式 · Search strategy](atlas-05.md#ko12-61)　·　[文献去重 · Deduplication](atlas-05.md#ko12-62)　·　[数据提取 · Data extraction](atlas-05.md#ko12-63)　·　[偏倚风险 · Risk of bias](atlas-05.md#ko12-64)　·　[荟萃分析 · Meta-analysis](atlas-05.md#ko12-65)　·　[逆方差加权 · Inverse-variance weighting](atlas-05.md#ko12-66)　·　[森林图 · Forest plot](atlas-05.md#ko12-67)　·　[发表偏倚 · Publication bias](atlas-05.md#ko12-68)　·　[固定效应模型 · Fixed-effect model](atlas-05.md#ko12-69)　·　[随机效应模型 · Random-effects model](atlas-05.md#ko12-70)　·　[漏斗图 · Funnel plot](atlas-05.md#ko12-71)

**定性证据 · Qualitative evidence**　[定性编码 · Qualitative coding](atlas-06.md#ko14-9)　·　[反例分析 · Negative case analysis](atlas-06.md#ko14-10)　·　[幸存者偏差 · Survivorship bias](atlas-06.md#ko14-11)　·　[退出权 · Right to withdraw](atlas-06.md#ko14-12)　·　[回忆偏差 · Recall bias](atlas-06.md#ko14-13)　·　[转录缺口 · Transcript gap](atlas-06.md#ko14-16)　·　[异议案例 · Deviant case](atlas-06.md#ko14-17)　·　[亲和图 · Affinity diagram](atlas-06.md#ko14-18)　·　[可执行建议 · Actionable recommendation](atlas-06.md#ko14-19)　·　[研究发现 · Research finding](atlas-06.md#ko14-20)　·　[关键事件法 · Critical incident technique](atlas-06.md#ko14-23)　·　[逐字稿 · Verbatim transcript](atlas-06.md#ko14-26)　·　[主题分析 · Thematic analysis](atlas-06.md#ko14-27)　·　[受访者核对 · Member checking](atlas-06.md#ko14-29)　·　[编码本 · Codebook](atlas-06.md#ko14-30)　·　[反思备忘录 · Reflexive memo](atlas-06.md#ko14-31)　·　[资料三角验证 · Data triangulation](atlas-06.md#ko14-32)　·　[现场笔记 · Field notes](atlas-06.md#ko14-52)　·　[匿名化 · Anonymization](atlas-06.md#ko14-53)　·　[原词编码 · In vivo coding](atlas-06.md#ko14-54)　·　[开放编码 · Open coding](atlas-06.md#ko14-55)　·　[演绎编码 · Deductive coding](atlas-06.md#ko14-56)　·　[持续比较法 · Constant comparison](atlas-06.md#ko14-57)　·　[资料饱和 · Data saturation](atlas-06.md#ko14-58)　·　[分析轨迹 · Audit trail](atlas-06.md#ko14-59)　·　[用户旅程图 · Journey map](atlas-06.md#ko14-60)

<a id="k09-05"></a>

## 09.05　时效、版本与地域核查 · Date, version and region checks

[原课示范 · Original exercise](studio-09.md#t09-05)　·　[本卷目录 · Contents](#toc)

对比政策文件的生效日与废止日

Compare the policy effective date with its repeal date

**检查材料 · Evidence**　资料采集时间 · data collection date

**本题重点 · Key decision**　[时效标注 · Currency check](atlas-14.md#k09-05)

**同组术语 · Related terms**　[引证溯源 · Citation tracing](atlas-13.md#k09-01)　·　[检索式构建 · Query construction](atlas-13.md#k09-02)　·　[一手来源 · Primary source](atlas-13.md#k09-03)　·　[独立信源 · Independent source](atlas-13.md#k09-04)　·　[语境还原 · Context restoration](atlas-14.md#k09-07)　·　[素材溯源 · Asset provenance](atlas-14.md#k09-08)　·　[论点分离 · Claim separation](atlas-14.md#k09-09)　·　[统计口径 · Statistical scope](atlas-14.md#k09-06)　·　[动态监测 · Ongoing monitoring](atlas-14.md#k09-10)　·　[条款比对 · Clause comparison](atlas-14.md#k09-11)　·　[公开档案 · Public records](atlas-14.md#k09-12)　·　[更正留痕 · Correction log](atlas-14.md#k09-13)

**术语辨析 · Compare terms**　[关键词扩展 · Keyword expansion](atlas-21.md#kx09-1a)　·　[布尔组合 · Boolean combination](atlas-21.md#kx09-1b)　·　[精确匹配 · Exact match](atlas-21.md#kx09-2a)　·　[模糊匹配 · Fuzzy match](atlas-21.md#kx09-2b)　·　[结果集 · Result set](atlas-21.md#kx09-3a)　·　[命中项 · Hit item](atlas-21.md#kx09-3b)　·　[召回率 · Recall](atlas-21.md#kx09-4a)　·　[查准率 · Precision](atlas-21.md#kx09-4b)　·　[去重 · Deduplication](atlas-21.md#kx09-5a)　·　[聚类 · Clustering](atlas-21.md#kx09-5b)　·　[原始出处 · Primary source](atlas-21.md#kx09-6a)　·　[二手转述 · Secondary account](atlas-21.md#kx09-6b)　·　[版本差异 · Version discrepancy](atlas-21.md#kx09-8a)　·　[地域差异 · Regional variation](atlas-21.md#kx09-8b)

**来源核查 · Source checks**　[引语核实 · Quote verification](atlas-01.md#ko4-8)　·　[直接引语 · Direct quotation](atlas-01.md#ko4-15)　·　[更正启事 · Correction notice](atlas-02.md#ko4-20)　·　[转述 · Paraphrase](atlas-02.md#ko4-25)　·　[限定语 · Qualifier](atlas-02.md#ko4-30)　·　[消息源 · Source](atlas-02.md#ko4-33)　·　[归因标记 · Attribution](atlas-02.md#ko4-34)　·　[独立信源 · Independent source](atlas-02.md#ko4-35)　·　[一手资料 · Primary source](atlas-02.md#ko4-36)　·　[背景段 · Nut graf](atlas-02.md#ko4-37)　·　[事实性主张 · Factual claim](atlas-02.md#ko4-38)　·　[价值判断 · Value judgment](atlas-02.md#ko4-39)　·　[以偏概全 · Hasty generalization](atlas-02.md#ko4-43)　·　[研究局限 · Study limitations](atlas-05.md#ko12-3)　·　[证据溯源 · Evidence tracing](atlas-05.md#ko12-9)　·　[批判性评价 · Critical appraisal](atlas-05.md#ko12-10)　·　[原始研究 · Primary study](atlas-05.md#ko12-26)

**日期与时间 · Date calculations**　[构造日期 · DATE](atlas-08.md#ko18-100)　·　[提取年份 · YEAR](atlas-08.md#ko18-101)　·　[提取月份 · MONTH](atlas-08.md#ko18-102)　·　[提取日号 · DAY](atlas-08.md#ko18-103)　·　[星期序号 · WEEKDAY](atlas-08.md#ko18-104)　·　[月末日期 · EOMONTH](atlas-08.md#ko18-105)　·　[整月偏移 · EDATE](atlas-08.md#ko18-106)　·　[工作日计数 · NETWORKDAYS](atlas-08.md#ko18-107)　·　[工作日平移 · WORKDAY](atlas-08.md#ko18-108)　·　[相对引用 · Relative reference](atlas-08.md#ko18-109)　·　[绝对引用 · Absolute reference](atlas-08.md#ko18-110)　·　[混合引用 · Mixed reference](atlas-08.md#ko18-111)　·　[时间窗 · Time window](atlas-08.md#ko19-3)　·　[行程时间估算 · Travel time estimation](atlas-08.md#ko19-6)　·　[共同时间窗 · Overlapping availability](atlas-09.md#ko19-11)　·　[逆向排程 · Backward scheduling](atlas-09.md#ko19-17)　·　[时间缓冲 · Time buffer](atlas-09.md#ko19-23)　·　[最迟出发时间 · Latest departure](atlas-09.md#ko19-27)

**报道结构 · Reporting**　[导语 · Lead · lede](atlas-01.md#ko4-6)　·　[倒金字塔 · Inverted pyramid](atlas-01.md#ko4-14)　·　[标题准确性 · Headline accuracy](atlas-02.md#ko4-18)　·　[图片说明 · Caption](atlas-02.md#ko4-19)　·　[前置条件 · Prerequisite](atlas-01.md#ko2-16)　·　[时效性 · Time sensitivity](atlas-01.md#ko2-17)

<a id="k09-06"></a>

## 09.06　统计口径冲突排查 · Reconciling conflicting metrics

[原课示范 · Original exercise](studio-09.md#t09-06)　·　[本卷目录 · Contents](#toc)

核对分子分母是否使用同一人群

Check numerator and denominator use the same population

**检查材料 · Evidence**　两套分母的纳入边界 · denominator inclusion rules

**本题重点 · Key decision**　[统计口径 · Statistical scope](atlas-14.md#k09-06)

**同组术语 · Related terms**　[引证溯源 · Citation tracing](atlas-13.md#k09-01)　·　[时效标注 · Currency check](atlas-14.md#k09-05)　·　[动态监测 · Ongoing monitoring](atlas-14.md#k09-10)　·　[条款比对 · Clause comparison](atlas-14.md#k09-11)　·　[公开档案 · Public records](atlas-14.md#k09-12)　·　[更正留痕 · Correction log](atlas-14.md#k09-13)

**术语辨析 · Compare terms**　[关键词扩展 · Keyword expansion](atlas-21.md#kx09-1a)　·　[布尔组合 · Boolean combination](atlas-21.md#kx09-1b)　·　[精确匹配 · Exact match](atlas-21.md#kx09-2a)　·　[模糊匹配 · Fuzzy match](atlas-21.md#kx09-2b)　·　[结果集 · Result set](atlas-21.md#kx09-3a)　·　[命中项 · Hit item](atlas-21.md#kx09-3b)　·　[召回率 · Recall](atlas-21.md#kx09-4a)　·　[查准率 · Precision](atlas-21.md#kx09-4b)　·　[去重 · Deduplication](atlas-21.md#kx09-5a)　·　[聚类 · Clustering](atlas-21.md#kx09-5b)　·　[原始出处 · Primary source](atlas-21.md#kx09-6a)　·　[二手转述 · Secondary account](atlas-21.md#kx09-6b)　·　[版本差异 · Version discrepancy](atlas-21.md#kx09-8a)　·　[地域差异 · Regional variation](atlas-21.md#kx09-8b)

**指标与变化 · Changes and metrics**　[绝对变化量 · Absolute change](atlas-08.md#ko18-1)　·　[贡献分解 · Contribution analysis](atlas-08.md#ko18-2)　·　[转化率 · Conversion rate](atlas-08.md#ko18-4)　·　[零分母 · Zero denominator](atlas-08.md#ko18-6)　·　[百分点 · Percentage point · pp](atlas-08.md#ko18-7)　·　[加权合并率 · Pooled rate](atlas-08.md#ko18-8)　·　[坐标轴基线 · Axis baseline](atlas-08.md#ko18-9)　·　[因果归因 · Causal attribution](atlas-08.md#ko18-10)　·　[归因窗口 · Attribution window](atlas-08.md#ko18-12)　·　[浏览量 · Page views · PV](atlas-08.md#ko18-13)　·　[相对变化率 · Relative change](atlas-08.md#ko18-14)　·　[简单平均 · Simple mean](atlas-08.md#ko18-15)　·　[时间趋势 · Time trend](atlas-08.md#ko18-16)　·　[分层分析 · Stratified analysis](atlas-08.md#ko18-17)　·　[统计粒度 · Granularity](atlas-08.md#ko18-21)　·　[独立访客 · Unique visitors · UV](atlas-08.md#ko18-23)　·　[基数效应 · Base effect](atlas-08.md#ko18-24)　·　[加权平均 · Weighted average](atlas-08.md#ko18-25)　·　[双轴图 · Dual-axis chart](atlas-08.md#ko18-26)　·　[辛普森悖论 · Simpson’s paradox](atlas-08.md#ko18-27)　·　[直接标准化 · Direct standardization](atlas-08.md#ko18-28)　·　[列联表 · Contingency table](atlas-08.md#ko18-29)　·　[边际合计 · Marginal total](atlas-08.md#ko18-30)　·　[并发量 · Concurrency](atlas-08.md#ko18-11)　·　[分子 · Numerator](atlas-03.md#ko7-23)

**分布与统计量 · Descriptive statistics**　[加权算术平均数 · Weighted arithmetic mean](atlas-04.md#ko10-5)　·　[等权平均 · Unweighted mean](atlas-04.md#ko10-6)　·　[顺序统计量 · Order statistic](atlas-04.md#ko10-14)　·　[偶数样本中位数 · Even-sample median](atlas-04.md#ko10-15)　·　[超阈值计数 · Exceedance count](atlas-04.md#ko10-16)　·　[算术平均数 · Arithmetic mean](atlas-04.md#ko10-21)　·　[总和 · Sum](atlas-04.md#ko10-22)　·　[中位数 · Median](atlas-04.md#ko10-23)　·　[离群值 · Outlier](atlas-04.md#ko10-24)　·　[样本量 · Sample size](atlas-04.md#ko10-25)　·　[分位数 · Quantile](atlas-04.md#ko10-26)　·　[众数 · Mode](atlas-04.md#ko10-27)　·　[极差 · Range](atlas-04.md#ko10-28)　·　[四分位距 · Interquartile range](atlas-04.md#ko10-29)　·　[总体方差 · Population variance](atlas-04.md#ko10-30)　·　[经验累积分布 · Empirical cumulative distribution](atlas-04.md#ko10-31)　·　[截尾均值 · Trimmed mean](atlas-04.md#ko10-32)　·　[描述性统计 · Descriptive statistics](atlas-05.md#ko12-1)　·　[均值差 · Mean difference](atlas-05.md#ko12-7)　·　[标准差 · Standard deviation · SD](atlas-05.md#ko12-14)　·　[置信区间 · Confidence interval](atlas-05.md#ko12-24)　·　[中间秩次 · Central ranks](atlas-04.md#ko10-17)

**数据核对 · Reconciliation**　[对账 · Reconciliation](atlas-08.md#ko18-3)　·　[包含关系 · Subset relationship](atlas-08.md#ko18-5)　·　[账面结存 · Book inventory](atlas-08.md#ko18-18)　·　[盘点差异 · Inventory variance](atlas-08.md#ko18-19)　·　[截止测试 · Cutoff testing](atlas-08.md#ko18-20)　·　[唯一键 · Unique key](atlas-08.md#ko18-22)　·　[透视表 · Pivot table](atlas-08.md#ko18-31)　·　[长表 · Long format](atlas-08.md#ko18-32)　·　[内连接 · Inner join](atlas-08.md#ko18-112)　·　[左连接 · Left join](atlas-08.md#ko18-113)　·　[全外连接 · Full outer join](atlas-08.md#ko18-114)　·　[反连接 · Anti join](atlas-08.md#ko18-115)　·　[一对多 · One-to-many](atlas-08.md#ko18-116)　·　[多对多 · Many-to-many](atlas-08.md#ko18-117)　·　[复合键 · Composite key](atlas-08.md#ko18-118)　·　[数据字典 · Data dictionary](atlas-08.md#ko18-119)　·　[缺失值填补 · Imputation](atlas-08.md#ko18-120)　·　[数据血缘 · Data lineage](atlas-08.md#ko18-121)　·　[宽表 · Wide format](atlas-08.md#ko18-122)　·　[逆透视 · Unpivot](atlas-08.md#ko18-123)　·　[行完整性 · Row integrity](atlas-04.md#ko11-12)　·　[冲突消解 · Conflict resolution](atlas-04.md#ko11-13)　·　[缺失值 · Missing value](atlas-05.md#ko11-15)

<a id="k09-07"></a>

## 09.07　引文与上下文核对 · Verifying quotations in context

[原课示范 · Original exercise](studio-09.md#t09-07)　·　[本卷目录 · Contents](#toc)

查看引文前后各两段再下判断

Read two paragraphs before and after any quote

**检查材料 · Evidence**　上文补回的限定 · restored qualification

**本题重点 · Key decision**　[语境还原 · Context restoration](atlas-14.md#k09-07)

**同组术语 · Related terms**　[引证溯源 · Citation tracing](atlas-13.md#k09-01)　·　[检索式构建 · Query construction](atlas-13.md#k09-02)　·　[一手来源 · Primary source](atlas-13.md#k09-03)　·　[独立信源 · Independent source](atlas-13.md#k09-04)　·　[时效标注 · Currency check](atlas-14.md#k09-05)　·　[素材溯源 · Asset provenance](atlas-14.md#k09-08)　·　[论点分离 · Claim separation](atlas-14.md#k09-09)

**术语辨析 · Compare terms**　[关键词扩展 · Keyword expansion](atlas-21.md#kx09-1a)　·　[布尔组合 · Boolean combination](atlas-21.md#kx09-1b)　·　[精确匹配 · Exact match](atlas-21.md#kx09-2a)　·　[模糊匹配 · Fuzzy match](atlas-21.md#kx09-2b)　·　[结果集 · Result set](atlas-21.md#kx09-3a)　·　[命中项 · Hit item](atlas-21.md#kx09-3b)　·　[召回率 · Recall](atlas-21.md#kx09-4a)　·　[查准率 · Precision](atlas-21.md#kx09-4b)　·　[去重 · Deduplication](atlas-21.md#kx09-5a)　·　[聚类 · Clustering](atlas-21.md#kx09-5b)　·　[原始出处 · Primary source](atlas-21.md#kx09-6a)　·　[二手转述 · Secondary account](atlas-21.md#kx09-6b)　·　[版本差异 · Version discrepancy](atlas-21.md#kx09-8a)　·　[地域差异 · Regional variation](atlas-21.md#kx09-8b)

**来源核查 · Source checks**　[引语核实 · Quote verification](atlas-01.md#ko4-8)　·　[直接引语 · Direct quotation](atlas-01.md#ko4-15)　·　[更正启事 · Correction notice](atlas-02.md#ko4-20)　·　[转述 · Paraphrase](atlas-02.md#ko4-25)　·　[限定语 · Qualifier](atlas-02.md#ko4-30)　·　[消息源 · Source](atlas-02.md#ko4-33)　·　[归因标记 · Attribution](atlas-02.md#ko4-34)　·　[独立信源 · Independent source](atlas-02.md#ko4-35)　·　[一手资料 · Primary source](atlas-02.md#ko4-36)　·　[背景段 · Nut graf](atlas-02.md#ko4-37)　·　[事实性主张 · Factual claim](atlas-02.md#ko4-38)　·　[价值判断 · Value judgment](atlas-02.md#ko4-39)　·　[以偏概全 · Hasty generalization](atlas-02.md#ko4-43)　·　[研究局限 · Study limitations](atlas-05.md#ko12-3)　·　[证据溯源 · Evidence tracing](atlas-05.md#ko12-9)　·　[批判性评价 · Critical appraisal](atlas-05.md#ko12-10)　·　[原始研究 · Primary study](atlas-05.md#ko12-26)

**报道结构 · Reporting**　[导语 · Lead · lede](atlas-01.md#ko4-6)　·　[倒金字塔 · Inverted pyramid](atlas-01.md#ko4-14)　·　[标题准确性 · Headline accuracy](atlas-02.md#ko4-18)　·　[图片说明 · Caption](atlas-02.md#ko4-19)　·　[前置条件 · Prerequisite](atlas-01.md#ko2-16)　·　[时效性 · Time sensitivity](atlas-01.md#ko2-17)

**文字精编 · Line editing**　[过渡句 · Transition](atlas-01.md#ko4-7)　·　[句子节奏 · Sentence rhythm](atlas-01.md#ko4-9)　·　[反向提纲 · Reverse outline](atlas-01.md#ko4-10)　·　[删冗 · Trimming redundancy](atlas-01.md#ko4-13)　·　[语域 · Register](atlas-02.md#ko4-16)　·　[指代消解 · Reference resolution](atlas-02.md#ko4-17)　·　[主题句 · Topic sentence](atlas-02.md#ko4-24)　·　[主动语态 · Active voice](atlas-02.md#ko4-26)　·　[平行结构 · Parallelism](atlas-02.md#ko4-31)　·　[小标题 · Subheading](atlas-02.md#ko4-32)　·　[首语重复 · Anaphora](atlas-02.md#ko4-63)　·　[省略 · Ellipsis](atlas-02.md#ko4-64)　·　[名词化 · Nominalization](atlas-02.md#ko4-65)　·　[感官细节 · Sensory detail](atlas-02.md#ko4-66)　·　[校样 · Proofreading](atlas-02.md#ko4-67)

<a id="k09-08"></a>

## 09.08　图片与视频来源核对 · Media provenance checks

[原课示范 · Original exercise](studio-09.md#t09-08)　·　[本卷目录 · Contents](#toc)

核对反向检索中找到的较早版本，区分最早查到的记录与原始作者

Compare earlier matches from reverse search and distinguish the earliest result found from authorship

**检查材料 · Evidence**　裁掉的边缘线索 · cropped context

**本题重点 · Key decision**　[素材溯源 · Asset provenance](atlas-14.md#k09-08)

**同组术语 · Related terms**　[引证溯源 · Citation tracing](atlas-13.md#k09-01)　·　[检索式构建 · Query construction](atlas-13.md#k09-02)　·　[一手来源 · Primary source](atlas-13.md#k09-03)　·　[独立信源 · Independent source](atlas-13.md#k09-04)　·　[时效标注 · Currency check](atlas-14.md#k09-05)　·　[语境还原 · Context restoration](atlas-14.md#k09-07)　·　[论点分离 · Claim separation](atlas-14.md#k09-09)

**术语辨析 · Compare terms**　[关键词扩展 · Keyword expansion](atlas-21.md#kx09-1a)　·　[布尔组合 · Boolean combination](atlas-21.md#kx09-1b)　·　[精确匹配 · Exact match](atlas-21.md#kx09-2a)　·　[模糊匹配 · Fuzzy match](atlas-21.md#kx09-2b)　·　[结果集 · Result set](atlas-21.md#kx09-3a)　·　[命中项 · Hit item](atlas-21.md#kx09-3b)　·　[召回率 · Recall](atlas-21.md#kx09-4a)　·　[查准率 · Precision](atlas-21.md#kx09-4b)　·　[去重 · Deduplication](atlas-21.md#kx09-5a)　·　[聚类 · Clustering](atlas-21.md#kx09-5b)　·　[原始出处 · Primary source](atlas-21.md#kx09-6a)　·　[二手转述 · Secondary account](atlas-21.md#kx09-6b)　·　[版本差异 · Version discrepancy](atlas-21.md#kx09-8a)　·　[地域差异 · Regional variation](atlas-21.md#kx09-8b)

**来源核查 · Source checks**　[引语核实 · Quote verification](atlas-01.md#ko4-8)　·　[直接引语 · Direct quotation](atlas-01.md#ko4-15)　·　[更正启事 · Correction notice](atlas-02.md#ko4-20)　·　[转述 · Paraphrase](atlas-02.md#ko4-25)　·　[限定语 · Qualifier](atlas-02.md#ko4-30)　·　[消息源 · Source](atlas-02.md#ko4-33)　·　[归因标记 · Attribution](atlas-02.md#ko4-34)　·　[独立信源 · Independent source](atlas-02.md#ko4-35)　·　[一手资料 · Primary source](atlas-02.md#ko4-36)　·　[背景段 · Nut graf](atlas-02.md#ko4-37)　·　[事实性主张 · Factual claim](atlas-02.md#ko4-38)　·　[价值判断 · Value judgment](atlas-02.md#ko4-39)　·　[以偏概全 · Hasty generalization](atlas-02.md#ko4-43)　·　[研究局限 · Study limitations](atlas-05.md#ko12-3)　·　[证据溯源 · Evidence tracing](atlas-05.md#ko12-9)　·　[批判性评价 · Critical appraisal](atlas-05.md#ko12-10)　·　[原始研究 · Primary study](atlas-05.md#ko12-26)

**摄影表达 · Photographic styles**　[自然主义摄影 · Naturalistic photography](atlas-10.md#ko24-1)　·　[纪实摄影 · Documentary photography](atlas-10.md#ko24-2)　·　[场面调度 · Mise-en-scène](atlas-10.md#ko24-3)　·　[黑色电影 · Film noir](atlas-10.md#ko24-4)　·　[高明度配色 · High-value palette](atlas-10.md#ko24-5)　·　[商业摄影 · Commercial photography](atlas-10.md#ko24-6)　·　[时装摄影 · Fashion photography](atlas-10.md#ko24-7)　·　[环境肖像 · Environmental portrait](atlas-10.md#ko24-8)　·　[街头摄影 · Street photography](atlas-10.md#ko24-9)　·　[静物摄影 · Still-life photography](atlas-10.md#ko24-10)　·　[微缩摄影 · Miniature photography](atlas-10.md#ko24-11)　·　[建筑摄影 · Architectural photography](atlas-10.md#ko24-12)　·　[纪实肖像 · Documentary portrait](atlas-10.md#ko24-13)　·　[生活方式摄影 · Lifestyle photography](atlas-10.md#ko24-14)　·　[平铺摄影 · Flat lay](atlas-10.md#ko24-15)　·　[长曝光夜景 · Night light trails](atlas-10.md#ko24-16)　·　[远距离观察 · Distant viewpoint](atlas-11.md#ko27-1)　·　[斜侧机位 · Oblique view](atlas-11.md#ko27-2)　·　[背面机位 · Rear view](atlas-11.md#ko27-3)　·　[过肩镜头 · Over-the-shoulder shot · OTS](atlas-11.md#ko27-4)　·　[主观镜头 · Point-of-view shot · POV](atlas-11.md#ko27-5)　·　[由内向外取景 · Interior looking out](atlas-11.md#ko27-6)　·　[水面机位 · Water-level shot](atlas-11.md#ko27-7)　·　[视平机位 · Eye level](atlas-11.md#ko27-8)　·　[仰拍 · Low angle](atlas-11.md#ko27-9)　·　[俯拍 · High angle](atlas-11.md#ko27-10)　·　[垂直顶拍 · Overhead shot](atlas-11.md#ko27-11)　·　[贴地平拍 · Level ground shot](atlas-11.md#ko27-12)　·　[荷兰角 · Dutch angle](atlas-11.md#ko27-13)

**报道结构 · Reporting**　[导语 · Lead · lede](atlas-01.md#ko4-6)　·　[倒金字塔 · Inverted pyramid](atlas-01.md#ko4-14)　·　[标题准确性 · Headline accuracy](atlas-02.md#ko4-18)　·　[图片说明 · Caption](atlas-02.md#ko4-19)　·　[前置条件 · Prerequisite](atlas-01.md#ko2-16)　·　[时效性 · Time sensitivity](atlas-01.md#ko2-17)

<a id="k09-09"></a>

## 09.09　拆分观点、证据与推断 · Claims, evidence and inferences

[原课示范 · Original exercise](studio-09.md#t09-09)　·　[本卷目录 · Contents](#toc)

把每条笔记标成事实或推测

Tag each note as fact or inference

**检查材料 · Evidence**　可检验的最小事实 · smallest testable statement

**本题重点 · Key decision**　[论点分离 · Claim separation](atlas-14.md#k09-09)

**同组术语 · Related terms**　[引证溯源 · Citation tracing](atlas-13.md#k09-01)　·　[检索式构建 · Query construction](atlas-13.md#k09-02)　·　[一手来源 · Primary source](atlas-13.md#k09-03)　·　[独立信源 · Independent source](atlas-13.md#k09-04)　·　[时效标注 · Currency check](atlas-14.md#k09-05)　·　[语境还原 · Context restoration](atlas-14.md#k09-07)　·　[素材溯源 · Asset provenance](atlas-14.md#k09-08)

**术语辨析 · Compare terms**　[关键词扩展 · Keyword expansion](atlas-21.md#kx09-1a)　·　[布尔组合 · Boolean combination](atlas-21.md#kx09-1b)　·　[精确匹配 · Exact match](atlas-21.md#kx09-2a)　·　[模糊匹配 · Fuzzy match](atlas-21.md#kx09-2b)　·　[结果集 · Result set](atlas-21.md#kx09-3a)　·　[命中项 · Hit item](atlas-21.md#kx09-3b)　·　[召回率 · Recall](atlas-21.md#kx09-4a)　·　[查准率 · Precision](atlas-21.md#kx09-4b)　·　[去重 · Deduplication](atlas-21.md#kx09-5a)　·　[聚类 · Clustering](atlas-21.md#kx09-5b)　·　[原始出处 · Primary source](atlas-21.md#kx09-6a)　·　[二手转述 · Secondary account](atlas-21.md#kx09-6b)　·　[版本差异 · Version discrepancy](atlas-21.md#kx09-8a)　·　[地域差异 · Regional variation](atlas-21.md#kx09-8b)

**观点与论证 · Argument**　[说服性写作 · Persuasive writing](atlas-01.md#ko4-2)　·　[中心论点 · Thesis statement](atlas-01.md#ko4-5)　·　[论据 · Evidence](atlas-02.md#ko4-22)　·　[让步句 · Concession](atlas-02.md#ko4-28)　·　[论证桥梁 · Warrant](atlas-02.md#ko4-29)　·　[限定语 · Qualifier](atlas-02.md#ko4-30)　·　[事实性主张 · Factual claim](atlas-02.md#ko4-38)　·　[价值判断 · Value judgment](atlas-02.md#ko4-39)　·　[反方论证 · Counterargument](atlas-02.md#ko4-40)　·　[反驳 · Rebuttal](atlas-02.md#ko4-41)　·　[类比论证 · Analogical argument](atlas-02.md#ko4-42)　·　[以偏概全 · Hasty generalization](atlas-02.md#ko4-43)　·　[虚假两难 · False dilemma](atlas-02.md#ko4-44)　·　[循环论证 · Circular reasoning](atlas-02.md#ko4-45)　·　[论证链 · Chain of reasoning](atlas-03.md#ko8-5)　·　[反例 · Counterexample](atlas-03.md#ko8-8)　·　[论断与证据 · Assertion–evidence](atlas-03.md#ko8-23)　·　[反事实情景 · Counterfactual scenario](atlas-03.md#ko8-39)

**来源核查 · Source checks**　[引语核实 · Quote verification](atlas-01.md#ko4-8)　·　[直接引语 · Direct quotation](atlas-01.md#ko4-15)　·　[更正启事 · Correction notice](atlas-02.md#ko4-20)　·　[转述 · Paraphrase](atlas-02.md#ko4-25)　·　[消息源 · Source](atlas-02.md#ko4-33)　·　[归因标记 · Attribution](atlas-02.md#ko4-34)　·　[独立信源 · Independent source](atlas-02.md#ko4-35)　·　[一手资料 · Primary source](atlas-02.md#ko4-36)　·　[背景段 · Nut graf](atlas-02.md#ko4-37)　·　[研究局限 · Study limitations](atlas-05.md#ko12-3)　·　[证据溯源 · Evidence tracing](atlas-05.md#ko12-9)　·　[批判性评价 · Critical appraisal](atlas-05.md#ko12-10)　·　[原始研究 · Primary study](atlas-05.md#ko12-26)

**概念与边界 · Concepts and logic**　[空集 · Empty set](atlas-04.md#ko10-8)　·　[范围检验 · Range check](atlas-04.md#ko10-9)　·　[知识迁移 · Transfer of learning](atlas-04.md#ko10-10)　·　[置换不变性 · Permutation invariance](atlas-04.md#ko10-11)　·　[平移等变性 · Translation equivariance](atlas-04.md#ko10-12)　·　[反例法 · Disproof by counterexample](atlas-04.md#ko10-13)　·　[内涵 · Intension](atlas-04.md#ko10-33)　·　[外延 · Extension](atlas-04.md#ko10-34)　·　[上位概念 · Superordinate concept](atlas-04.md#ko10-35)　·　[种差 · Differentia](atlas-04.md#ko10-36)　·　[必要条件 · Necessary condition](atlas-04.md#ko10-37)　·　[充分条件 · Sufficient condition](atlas-04.md#ko10-38)　·　[充要条件 · Necessary and sufficient condition](atlas-04.md#ko10-39)　·　[全称命题 · Universal statement](atlas-04.md#ko10-40)　·　[存在命题 · Existential statement](atlas-04.md#ko10-41)　·　[逆命题 · Converse](atlas-04.md#ko10-42)　·　[逆否命题 · Contrapositive](atlas-04.md#ko10-43)　·　[交集 · Intersection](atlas-04.md#ko10-44)　·　[并集 · Union](atlas-04.md#ko10-45)　·　[补集 · Complement](atlas-04.md#ko10-46)

<a id="k09-10"></a>

## 09.10　行业动态追踪 · Industry monitoring

[原课示范 · Original exercise](studio-09.md#t09-10)　·　[本卷目录 · Contents](#toc)

设置关键词提醒并每周复查

Set keyword alerts and review weekly

**检查材料 · Evidence**　首次发现与重复时间 · first and repeated timestamps

**本题重点 · Key decision**　[动态监测 · Ongoing monitoring](atlas-14.md#k09-10)

**同组术语 · Related terms**　[引证溯源 · Citation tracing](atlas-13.md#k09-01)　·　[时效标注 · Currency check](atlas-14.md#k09-05)　·　[统计口径 · Statistical scope](atlas-14.md#k09-06)　·　[条款比对 · Clause comparison](atlas-14.md#k09-11)　·　[公开档案 · Public records](atlas-14.md#k09-12)　·　[更正留痕 · Correction log](atlas-14.md#k09-13)

**术语辨析 · Compare terms**　[关键词扩展 · Keyword expansion](atlas-21.md#kx09-1a)　·　[布尔组合 · Boolean combination](atlas-21.md#kx09-1b)　·　[精确匹配 · Exact match](atlas-21.md#kx09-2a)　·　[模糊匹配 · Fuzzy match](atlas-21.md#kx09-2b)　·　[结果集 · Result set](atlas-21.md#kx09-3a)　·　[命中项 · Hit item](atlas-21.md#kx09-3b)　·　[召回率 · Recall](atlas-21.md#kx09-4a)　·　[查准率 · Precision](atlas-21.md#kx09-4b)　·　[去重 · Deduplication](atlas-21.md#kx09-5a)　·　[聚类 · Clustering](atlas-21.md#kx09-5b)　·　[原始出处 · Primary source](atlas-21.md#kx09-6a)　·　[二手转述 · Secondary account](atlas-21.md#kx09-6b)　·　[版本差异 · Version discrepancy](atlas-21.md#kx09-8a)　·　[地域差异 · Regional variation](atlas-21.md#kx09-8b)

**报道结构 · Reporting**　[导语 · Lead · lede](atlas-01.md#ko4-6)　·　[引语核实 · Quote verification](atlas-01.md#ko4-8)　·　[倒金字塔 · Inverted pyramid](atlas-01.md#ko4-14)　·　[直接引语 · Direct quotation](atlas-01.md#ko4-15)　·　[标题准确性 · Headline accuracy](atlas-02.md#ko4-18)　·　[图片说明 · Caption](atlas-02.md#ko4-19)　·　[更正启事 · Correction notice](atlas-02.md#ko4-20)　·　[转述 · Paraphrase](atlas-02.md#ko4-25)　·　[限定语 · Qualifier](atlas-02.md#ko4-30)　·　[消息源 · Source](atlas-02.md#ko4-33)　·　[归因标记 · Attribution](atlas-02.md#ko4-34)　·　[独立信源 · Independent source](atlas-02.md#ko4-35)　·　[一手资料 · Primary source](atlas-02.md#ko4-36)　·　[背景段 · Nut graf](atlas-02.md#ko4-37)　·　[事实性主张 · Factual claim](atlas-02.md#ko4-38)　·　[价值判断 · Value judgment](atlas-02.md#ko4-39)　·　[前置条件 · Prerequisite](atlas-01.md#ko2-16)　·　[时效性 · Time sensitivity](atlas-01.md#ko2-17)

**选题与检索 · Topic and query design**　[长尾关键词 · Long-tail keyword](atlas-02.md#ko5-4)　·　[标题与内容一致性 · Headline–content alignment](atlas-02.md#ko5-5)　·　[搜索意图 · Search intent](atlas-02.md#ko5-11)　·　[事实核查 · Fact-checking](atlas-02.md#ko5-12)　·　[核心关键词 · Primary keyword](atlas-02.md#ko5-21)　·　[信息缺口 · Information gap](atlas-02.md#ko5-22)　·　[话题标签 · Hashtag](atlas-02.md#ko5-31)　·　[系列选题 · Content series](atlas-02.md#ko5-32)　·　[内容支柱 · Content pillar](atlas-02.md#ko5-33)　·　[用户画像 · Persona](atlas-02.md#ko5-34)　·　[痛点 · Pain point](atlas-02.md#ko5-35)　·　[场景词 · Context keyword](atlas-02.md#ko5-36)　·　[同义词簇 · Synonym cluster](atlas-02.md#ko5-37)　·　[内容缺口 · Content gap](atlas-02.md#ko5-38)　·　[常青内容 · Evergreen content](atlas-02.md#ko5-39)　·　[差异化角度 · Editorial angle](atlas-02.md#ko5-40)　·　[内容简报 · Content brief](atlas-02.md#ko5-41)

**指标与变化 · Changes and metrics**　[绝对变化量 · Absolute change](atlas-08.md#ko18-1)　·　[贡献分解 · Contribution analysis](atlas-08.md#ko18-2)　·　[转化率 · Conversion rate](atlas-08.md#ko18-4)　·　[零分母 · Zero denominator](atlas-08.md#ko18-6)　·　[百分点 · Percentage point · pp](atlas-08.md#ko18-7)　·　[加权合并率 · Pooled rate](atlas-08.md#ko18-8)　·　[坐标轴基线 · Axis baseline](atlas-08.md#ko18-9)　·　[因果归因 · Causal attribution](atlas-08.md#ko18-10)　·　[归因窗口 · Attribution window](atlas-08.md#ko18-12)　·　[浏览量 · Page views · PV](atlas-08.md#ko18-13)　·　[相对变化率 · Relative change](atlas-08.md#ko18-14)　·　[简单平均 · Simple mean](atlas-08.md#ko18-15)　·　[时间趋势 · Time trend](atlas-08.md#ko18-16)　·　[分层分析 · Stratified analysis](atlas-08.md#ko18-17)　·　[统计粒度 · Granularity](atlas-08.md#ko18-21)　·　[独立访客 · Unique visitors · UV](atlas-08.md#ko18-23)　·　[基数效应 · Base effect](atlas-08.md#ko18-24)　·　[加权平均 · Weighted average](atlas-08.md#ko18-25)　·　[双轴图 · Dual-axis chart](atlas-08.md#ko18-26)　·　[辛普森悖论 · Simpson’s paradox](atlas-08.md#ko18-27)　·　[直接标准化 · Direct standardization](atlas-08.md#ko18-28)　·　[列联表 · Contingency table](atlas-08.md#ko18-29)　·　[边际合计 · Marginal total](atlas-08.md#ko18-30)　·　[并发量 · Concurrency](atlas-08.md#ko18-11)　·　[分子 · Numerator](atlas-03.md#ko7-23)
