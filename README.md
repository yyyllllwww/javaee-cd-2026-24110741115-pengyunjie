# 短视频拍摄设备租赁与排期系统（Java EE 课程设计）

| 项 | 内容 |
| --- | --- |
| 姓名 / 学号 / 班级 | 彭允杰 / 24110741115 / 24级软件工程2班 |
| 仓库命名 | `javaee-cd-2026-24110741115-pengyunjie` |
| 题目 | 短视频拍摄设备租赁与排期系统 |
| 抽题编号 | 待课程设计平台抽题登记后回填（本选题沿用本人实验课个人项目，见 `docs/需求/需求规格说明书.md` 1.3 节） |

## 一、题目简介与系统边界

面向短视频创作团队的小型设备租赁商家，提供设备台账、档期排期与订单管理：按分类/关键词/可租状态浏览相机、镜头、灯光、收音、稳定器、配件等拍摄设备；登录后选择设备与租期下单，系统校验业务规则并计算租金；支持订单查询、筛选与取消，以及按设备查看已订时段。

- **系统内**：设备台账浏览与新增、用户登录/注销（HttpSession）、租赁下单与排期冲突控制、订单查询与取消、排期查看。
- **系统外**：在线支付、短信通知、多角色权限体系、设备库存采购与维修工单流转（需求边界详见 `docs/需求/需求规格说明书.md`）。

核心业务规则（在 Service 层真实生效）：

1. 状态为「维修中」的设备不可下单；
2. 结束日期不得早于开始日期；
3. 同一设备与未取消订单的租期不得重叠（区间重叠判定 `start_date <= 新结束日 AND end_date >= 新开始日`）；
4. 订单总价 = 天数（含首尾）× 日租金；取消订单后该时段重新放出。

## 二、技术栈与选型依据

严格遵循课程 JavaEE 8 基线，不使用 `jakarta.*` 与 Tomcat 10+。

| 层次 | 技术 | 说明 |
| --- | --- | --- |
| 视图层 | JSP + JSTL 1.2 + EL | URI `http://java.sun.com/jsp/jstl/core`，无 Java 脚本片段 |
| 控制层 | Servlet 4.0（`@WebServlet` / `@WebFilter`） | `javax.servlet-api:4.0.1`（provided） |
| 业务层 | `RentalService` / `UserService` | 集中业务规则与异常校验 |
| 数据层 | DAO + JDBC `PreparedStatement` | `DBUtil` 统一连接与资源关闭，全参数化查询 |
| 数据库 | MySQL 8（utf8mb4） | 建库脚本 `db/schema.sql` |
| 容器 / JDK | Apache Tomcat 9.0.x / JDK 8 | Servlet 4.0 命名空间 `web-app_4_0.xsd` |
| 构建 | Maven 3.8+ | `mvn clean package` 生成 `video-rental.war` |

架构决策记录（ADR）与备选方案对比见 `docs/设计/架构设计说明书.md`。

## 三、运行步骤（他机可复现）

1. 准备 JDK 8、Maven 3.8+、Tomcat 9.0.x、MySQL 8.x。
2. 初始化数据库（在仓库根目录执行；`db/schema.sql` 是**唯一主副本**，含建库、建表、CHECK 约束、组合索引、BEFORE INSERT/UPDATE 触发器与演示数据，需使用 `mysql` 命令行客户端导入以识别 `DELIMITER`）：
   ```bash
   mysql --default-character-set=utf8mb4 -h 127.0.0.1 -P 3306 -u root -p < db/schema.sql
   ```
   数据库层已落实「维修中不可下单」与「租期不重叠」的 INSERT/UPDATE 双向兜底校验（触发器 + CHECK），详细映射与实测见 `docs/设计/数据库设计说明书.md` 第 3 节；`src/main/resources` 下不再保留重复脚本。
3. 创建最小权限应用账号（密码自行设定，不要使用示例密码）：
   ```sql
   CREATE USER IF NOT EXISTS 'vrent'@'127.0.0.1' IDENTIFIED BY '<你的密码>';
   GRANT SELECT, INSERT, UPDATE, DELETE ON video_rental.* TO 'vrent'@'127.0.0.1';
   FLUSH PRIVILEGES;
   ```
4. 配置数据库连接：复制 `src/main/resources/db.properties.example` 为 `src/main/resources/db.properties`，填写本机端口、账号与密码。该文件已加入 `.gitignore`，真实密码不进入仓库。
5. 构建并部署：
   ```bash
   mvn clean package
   ```
   将 `target/video-rental.war` 复制到 `<Tomcat9>/webapps/`，在 `<Tomcat9>/bin` 执行 `catalina.bat run`（Linux/macOS 用 `catalina.sh run`）。
6. 浏览器访问 `http://localhost:8080/video-rental/`，默认演示账号 `admin / 123456`（演示用户位于 `db/schema.sql`，仅用于本地演示）。

完整排错与命令说明见 [DEPLOY.md](DEPLOY.md)。

## 四、目录说明

| 路径 | 内容 |
| --- | --- |
| `README.md` | 题目与抽题编号、技术栈、运行与数据库初始化说明、目录说明、AI 使用声明 |
| `DEPLOY.md` | 可复现部署手册与常见问题 |
| `AI_LOG.md` | AI 协作逐条留痕（L2 级实质协作、未采纳建议及原因） |
| `db/schema.sql` | 建库、建表与初始化数据脚本 |
| `docs/需求/` | 需求规格说明书（边界、角色、用例、功能/非功能需求、验收标准） |
| `docs/设计/` | 架构设计说明书（含 ADR）、数据库设计说明书、接口清单 |
| `docs/测试/` | 测试用例集、测试报告、缺陷登记与回归记录 |
| `src/main/java/` | 分层源码：`servlet` / `service` / `dao` / `model` / `util` / `filter` |
| `src/main/webapp/` | JSP 页面、CSS、图片与 `WEB-INF/web.xml` |
| `src/main/resources/` | `db.properties.example`（本地 `db.properties` 不入库；数据库脚本统一在 `db/schema.sql`） |
| `pom.xml` | JavaEE 8 依赖坐标与 WAR 打包配置 |

## 五、AI 工具使用声明

本项目为 AI 友好型课程设计，开发过程中使用 AI 编程助手（WorkBuddy）辅助：技术栈迁移清单、DAO/Service 初稿、报错定位、文档骨架与措辞润色（L1 级零散查询不逐条记录）。L2 级实质性协作（架构与数据层方案、排期冲突 SQL、JSTL 改造、文档起草）均在 `AI_LOG.md` 中逐条记录时间、工具、目的、提示要点、产出摘要、采纳与修改情况，并列出未采纳的建议与原因。全部核心业务代码与文档均经本人逐行审查、修改并在本机 Tomcat 9 + MySQL 8 真实运行验证；所有测试结论与缺陷记录均来自实际执行结果，无伪造。

## 六、进度与版本标签

按课程关键节点推进：`v0.1` 需求冻结、`v0.2` 架构评审通过、`v0.5` 中期版本、`v1.0` 答辩版本。

- `v0.1`（提交 `4a97481`）：首轮提交，需求/架构/数据库 v0.1、可运行系统。
- 第 1 轮评语整改（PR #1）：按评语补充数据库层 CHECK 与 BEFORE INSERT 触发器、统一 `db/schema.sql` 单一数据源、补全架构模块表与 ADR↔AI_LOG 溯源、明确接口冲突检测触发时机，并新增 4 条数据库层测试用例（TC-15～TC-18）。
- 第 1 轮评语深化整改（PR #2）：补充 BEFORE UPDATE 触发器防止通过改期/恢复订单绕过维修与重叠规则，逐项校正 README/架构/数据库/接口/测试文档与代码的一致性；后续依据平台评语继续迭代并在仓库留痕。
