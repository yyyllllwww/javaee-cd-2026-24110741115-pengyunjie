# AI_LOG — AI 协作记录

学号：24110741115　姓名：彭允杰　班级：24级软件工程2班
课程：《Java EE及高级开发课程设计》

依据课程 AI 使用分级规范（L1 自由使用 / L2 须声明 / L3 禁止），本日志逐条记录 L2 级实质性协作：时间、工具、目的、提示要点、产出摘要、采纳与修改情况。L1 级零散使用（报错解释、语法查询）已在 README 声明，不逐条记录。所有 AI 产出均经本人审查、修改并真实运行验证后方可提交；未采纳的建议及原因一并记录。

## 记录条目

### #001 技术栈迁移方案（JavaEE8 改造）
- 时间：2026-12-02
- 工具：AI 编程助手（WorkBuddy / GLM 系列）
- 目的：原项目基于 Jakarta EE（jdk17/tomcat10/jakarta.*），与课程 JavaEE8 基线冲突，需要完整迁移方案
- 提示要点：课程基线 JavaEE8/javax.*/JDK8/Tomcat9/MySQL8，给出 pom、web.xml、JSTL、Servlet 的迁移清单
- 产出摘要：pom 依赖坐标改写（javax.servlet-api 4.0.1 provided、jstl 1.2、mysql-connector-j 8.0.33）、web.xml 命名空间 web-app_4_0.xsd、JSTL URI 改 java.sun.com
- 采纳与修改：采纳迁移清单；**拒绝**了 AI 建议的"顺手升级到 Jakarta EE 9 + Tomcat 10 以使用新 API"，理由是违反课程基线（javax/jakarta 二进制不兼容）；jstl 坐标按报错修正为 javax.servlet:jstl:1.2（见缺陷 D-03）

### #002 数据层设计（DBUtil / DAO 分层）
- 时间：2026-12-02
- 工具：同上
- 目的：把内存数据层替换为 MySQL 持久化，设计 DAO 结构与连接管理
- 提示要点：三表（equipment/rental_order/app_user）字段与约束、DBUtil 统一关闭资源、PreparedStatement 全量参数化
- 产出摘要：DBUtil.java（读 db.properties、getConnection、close(AutoCloseable...)）、EquipmentDao/OrderDao/UserDao 骨架与 SQL
- 采纳与修改：采纳整体结构；手工修改了资源关闭顺序与 rental_order 的外键、设备名快照字段（订单列表避免联表）

### #003 排期冲突 SQL 与业务规则
- 时间：2026-12-02
- 工具：同上
- 目的：同一设备时段重叠判定 SQL 与 Service 层规则组织
- 提示要点：区间重叠判定 start_date <= 新结束日 AND end_date >= 新开始日；维修中拦截；总价=天数×日租金
- 产出摘要：OrderDao.existsConflict 与 RentalService.createOrder 校验链
- 采纳与修改：采纳；人工核对含首尾日的天数计算（end-start+1），并补充空值/日期非法的异常分支；AI 初稿未含"设备不存在"检查，已补

### #004 会话与过滤器
- 时间：2026-12-02
- 工具：同上
- 目的：登录会话、登录后回跳、全站编码统一
- 提示要点：HttpSession 存 user/loginTime；LoginFilter 拦 /rent 并记录 redirectAfterLogin；EncodingFilter /*
- 产出摘要：LoginServlet/LogoutServlet/EncodingFilter/LoginFilter
- 采纳与修改：采纳；`@WebServlet("/")` 吞静态资源的问题由本人定位修复（AI 初稿即用了该映射，见缺陷 D-01），改为 /home

### #005 JSP 脚本片段改 JSTL/EL
- 时间：2026-12-02
- 工具：同上
- 目的：清除 JSP 中 Java 脚本（for/if scriptlet），改为 JSTL 1.2 + EL
- 提示要点：c:forEach 替换循环、c:choose 替换状态分支、sessionScope/empty 表达式
- 产出摘要：6 个 JSP（index/equipment/rent/orders/schedule/login）的标签改造
- 采纳与修改：采纳；**拒绝**了 AI 建议的 jakarta.tags.core URI（基线冲突），统一用 http://java.sun.com/jsp/jstl/core

### #006 课程设计文档（需求/架构/数据库/接口/测试）
- 时间：2026-12-28
- 工具：同上
- 目的：按课程设计仓库规范生成 docs/ 下六份文档初稿
- 提示要点：提供课程四份文档的仓库结构要求、评审要点（A/C/E 档锚定），文档必须与仓库真实代码一致，禁止虚构
- 产出摘要：需求规格说明书、架构设计说明书（含 ADR）、数据库设计说明书、接口清单、测试用例集/测试报告/缺陷登记
- 采纳与修改：采纳结构与大部分内容；人工核对全部路由、表结构、业务规则与代码逐项一致；抽题编号留待平台登记后回填，未虚构；测试报告仅收录实际执行过的 14 个用例结果；已知的三个未修复项（明文密码/索引/并发竞态）如实登记为 D-04～D-06

### #007 README 与 AI_LOG 本身
- 时间：2026-12-28
- 工具：同上
- 目的：README 按仓库规范（题目/技术栈/运行步骤/目录/AI 声明）组织
- 产出摘要：README.md 初稿
- 采纳与修改：采纳；运行步骤与 DEPLOY.md 逐条核对为本人实际执行过的命令

### #008 第 1 轮评语驱动的数据库规则落库与文档一致性整改
- 时间：2026-12-28
- 工具：同上
- 目的：依据平台第 1 次评语（4a97481）修正数据库脚本重复、业务规则未落库、架构模块表截断、接口触发时机未说明等问题
- 提示要点：把评审意见逐条映射到文件与代码；为 equipment/rental_order 设计 CHECK 与 BEFORE INSERT 触发器；保持文档与真实源码一致
- 产出摘要：db/schema.sql 增加 5 项 CHECK、`idx_eq_status_dates` 与 `trg_rental_order_before_insert`；删除 `src/main/resources/schema.sql` 副本；新增数据库设计说明书第 3 节「业务规则实现」、架构设计说明书第 3.1 节 ADR↔AI_LOG 溯源、接口清单第 2.6 节触发时机；测试集扩充 TC-15～TC-18
- 采纳与修改：采纳数据库兜底、单一脚本源与 PR 评审流程；**未采纳**评语中「查看 /schedule 时自动执行租期重叠校验」的建议措辞——核对 `ScheduleServlet.java` 后确认该路由只读展示，冲突判定实际发生在 POST /rent，故在接口清单中如实记录触发时机并说明未照搬原因。全部 SQL 已在 MySQL 8.4.9 隔离实例真实导入并完成正/负向验证（维修中、重叠、日期倒挂均被拦截，正常下单成功）

### #009 第 1 轮评语深化：UPDATE 双向兜底与全仓一致性自查
- 时间：2026-12-28
- 工具：同上
- 目的：第 2 轮评语尚未发布前，继续按第 1 轮评语深挖未完全落实之处，并排查文档与源码的一致性偏差
- 提示要点：逐条对照第 1 轮评语与本仓库 README/docs/*.md/db/schema.sql；检查是否还有绕过业务规则的数据库写入路径；列出包结构、用例编号、版本表述与资源清单的不一致
- 产出摘要：`db/schema.sql` 新增 `trg_rental_order_before_update`，与 INSERT 触发器形成双向兜底；数据库设计说明书新增 3.1 节 FR-01～FR-11 全量追溯与 8 项实测记录；接口清单在 `/schedule` 路由处补业务规则说明；测试用例扩充至 TC-19～TC-22（合计 22 条）；修正 README 包名 `entity→model`、用例编号 TC-13～TC-15→TC-15～TC-18、架构配置资源清单残留 `schema.sql`、数据库说明书用例引用与「v0.2 可增」过期表述、测试报告需求范围、缺陷 D-04 过期版本计划等 7 处偏差
- 采纳与修改：全部采纳并经 MySQL 8.4.9 隔离实例实测（INSERT 4 项 + UPDATE 5 项正/负向，涵盖维修中、重叠、日期倒挂、取消放行、正常改期）；收窄 INSERT 触发器维修状态检查到 `NEW.status='已预订'`，使历史「已取消」订单补录不被误拒；通过 PR #2 合并以保持评审留痕

## 未采纳的 AI 建议汇总

| 建议 | 未采纳原因 |
| --- | --- |
| 升级 Jakarta EE 9 / Tomcat 10 / Spring Boot 3 | 与课程 JavaEE8 基线冲突（ADR-01） |
| JSTL URI 使用 jakarta.tags.core | 同上 |
| 引入 MyBatis / Spring Security | 当前规模收益不足（ADR-03/04），且超出课程技术栈 |
| 在 README 中写"已由搭档独立部署成功" | 无第三方证据，不实表述已删除（保留"未确认"） |
| 第 1 轮评语建议写「/schedule 自动执行租期重叠校验」 | 与 `ScheduleServlet.java` 实码不符（只读展示）；改为在接口清单 2.6 节如实说明冲突校验在 POST /rent 触发 |

## 使用声明

本项目开发全程使用 AI 编程助手辅助：代码初稿生成、报错定位、文档起草（详见上表）。全部核心业务代码（下单校验、冲突判定、总价计算）经本人逐行审查、修改并在本机 Tomcat 9 + MySQL 8 真实部署运行验证；能够在答辩中解释任意模块的实现细节与取舍理由。
