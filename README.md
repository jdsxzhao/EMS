# EMS 打印系统

EMS 快递单打印系统，用于司法送达场景下批量录入、打印 EMS 快递单（邮单/投递单），并跟踪快递的送达状态与查询统计。系统基于 Spring MVC + Hibernate 的经典分层架构开发。

## 功能概览

系统主要围绕"快递单"展开，管理菜单包含以下模块：

- **EMS 申请快递单**
  - 申请快递单：录入案号、收件人、地址、寄件内容等信息生成快递单
  - 未打印快递单：查看待打印的快递单列表并执行打印
  - 已打印快递单：查看已打印记录
- **送达信息**
  - 投递中：查看正在投递的快递
  - 已送达：查看已签收/送达的快递
  - 批量导入：通过 Excel 批量导入快递单数据
- **信息查询**
  - 查询统计：按时间等条件查询、统计快递单与送达情况

登录后进入主框架页面，左侧为管理菜单，主区域展示对应功能。

## 技术栈

| 类别 | 技术 |
| --- | --- |
| 语言 / 构建 | Java 1.5、Maven（war 打包） |
| Web 框架 | Spring MVC 3.1、Spring（IoC/AOP） |
| 持久层 | Hibernate 3、JPA Annotations |
| 数据库 | MySQL（默认）/ Sybase |
| 连接池 / 缓存 | commons-dbcp、Ehcache |
| 报表 / 打印 | Apache POI（Excel 导入导出）、JACOB（调用本地 COM 组件打印） |
| 其它 | Quartz（定时任务）、Gson/json-lib、Log4j + SLF4J、XFire/CXF（WebService） |

## 目录结构

```
EMS/trunk/EMS打印系统/
├── 文档/                       # 设计图、系统截图、数据库建表语句（PUB_KDTD）
└── 源码/emsdyxt/               # Maven Web 工程
    ├── pom.xml
    └── src/main/
        ├── java/nju/software/ems/
        │   ├── web/            # 控制器(controller) 与 过滤器(filter)
        │   ├── biz/            # 业务管理(manager) 与 视图对象(vo)
        │   ├── service/        # 服务接口/实现、领域模型(model)、转换器(convertor)
        │   ├── data/           # DAO 与数据对象(daoobject)
        │   ├── convert/        # 对象转换
        │   └── util/           # 工具类
        ├── resources/          # applicationContext.xml、jdbc.properties、静态 js
        └── webapp/             # WEB-INF（web.xml、SpringMVC 配置、JSP 视图）
```

代码采用分层设计：`controller` → `service`/`biz` → `data(dao)`，各层之间通过 `model`/`vo`/`convertor` 进行数据转换。

## 数据模型

核心表为 `PUB_KDTD`（快递通道/快递单），记录案号（AH）、收件人姓名（SJRXM）、运单号（YDDH）、收件人地址（SJRDZ）、邮政编码（YZBM）、寄件内容（JJNR）、生成日期（SCRQ）、送达日期（SDRQ）、打印日期（DYRQ）等字段，建表语句见 `文档/PUB_KDTD建表语句.txt`。

## 构建与运行

> 这是一个传统的 Java Web（war）工程，需运行在 Servlet 容器（如 Tomcat）中。

1. 准备数据库，按 `文档/PUB_KDTD建表语句.txt` 建表。
2. 修改数据库连接配置 `src/main/resources/jdbc.properties`：

   ```properties
   jdbc.driverClassName=com.mysql.jdbc.Driver
   jdbc.url=jdbc:mysql://127.0.0.1:3306/shstudy
   jdbc.username=root
   jdbc.password=******
   ```

3. 使用 Maven 打包：

   ```bash
   cd EMS/trunk/EMS打印系统/源码/emsdyxt
   mvn clean package
   ```

4. 将生成的 `emsdyxt.war` 部署到 Tomcat，访问首页会自动跳转到登录页（`login.do`）。

> 说明：打印功能通过 JACOB 调用本地 COM 组件实现，依赖 Windows 环境与对应的本地库。
