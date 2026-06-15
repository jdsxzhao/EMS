# EMS 打印系统（emsdyxt）

面向法院/审判场景的 **EMS 快递单（送达文书）打印与管理系统**。系统从案件与当事人数据中生成 EMS 快递单，支持查询、预览、打印、批量导入及送达信息维护，帮助书记员高效完成法律文书的邮寄送达工作。

## 功能概览

- **登录与权限**：用户登录/登出，基于拦截器的访问控制。
- **案件信息查询**：按案件、当事人等条件检索案件基本信息（`ajxxcx`）。
- **快递单管理**：
  - 生成/申请快递单（`sqkdd`、`bckdd`）。
  - 未打印 / 已打印列表（`showWdy`、`showYdy`），支持删除、预览、标记已打印。
  - 查询统计（`cxtj`）。
- **送达信息**：投递站、批量处理、已送达记录及快递回执上传（`showTdz`、`showYsd`、`sd`、`kdhzUpload`）。
- **打印与预览**：基于前端 `jquery.PrintArea` / `jqprint` 的快递单套打与预览。

## 技术栈

| 层 | 技术 |
| --- | --- |
| Web 框架 | Spring MVC 3.1 |
| 持久层 | Hibernate 3.2 + JPA 注解 |
| 数据库 | MySQL / Sybase |
| 视图 | JSP + JSTL |
| 前端 | jQuery、jQuery UI、PrintArea/jqprint |
| 文档处理 | Apache POI |
| 构建 | Maven（打包为 WAR） |

## 目录结构

仓库主体位于 `EMS/trunk/EMS打印系统/` 下，包含 `文档/`（设计图、系统截图、建表语句）与 `源码/emsdyxt/`（Maven Web 工程）。

源码采用经典分层架构（包名 `nju.software.ems`）：

```
web/controller   Spring MVC 控制器（请求入口）
web/filter       编码、URL Session、访问拦截器
service          业务服务接口与实现、领域模型（model）
biz              业务管理（manager）与 VO
data/dao         Hibernate DAO
data/daoobject   数据库实体（DO / DOId）
util             日期、字符串、数组等工具类
```

资源与页面位于 `src/main/webapp/`（`WEB-INF/views` 下的 JSP、`resources` 下的 css/js）。

## 构建与运行

> 需要 JDK 1.5+、Maven 与 Servlet 容器（如 Tomcat）。

```bash
cd EMS/trunk/EMS打印系统/源码/emsdyxt
mvn clean package        # 生成 target/emsdyxt.war
```

1. 在 `src/main/resources/jdbc.properties` 中配置数据库连接。
2. 使用 `文档/PUB_KDTD建表语句.txt` 初始化数据库表。
3. 将生成的 `emsdyxt.war` 部署到 Tomcat 等容器并访问登录页。

## 说明

本仓库由 SVN 迁移而来，源码目录中仍保留 `.svn` 元数据；实体类与页面采用 GBK 编码。
