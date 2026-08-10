我们的项目是一个什么样的项目：
一个跨平台 C++20 后端框架，用于未来 Inking / Goldink Workroom 的后端开发。核心设计思想是"状态驱动模块自检系统"——业务模块只汇报自己每个阶段的成功/失败，基类自动记录状态并写日志，UI 通过状态注册中心查询所有模块状态。框架层保持中性，不含任何具体业务或角色化内容。

这是第 1 周的 AI 上下文整理。

这一周，我们主要做了什么：

- 确定了 `ShineBasicModule` 作为所有非纯数据类的基类，内部用 `std::vector<Stage>` 存储阶段状态
- 实现了 `setStageStatus()` 自动注册阶段、名称校验，以及 `getStage()` 对外只读接口
- 创建了 `ShineStatusChecker` 静态注册中心，用 `ShineBasicModule*` 指针区分同类多实例
- 使用 RAII 思想实现 `ModuleGuard`（Token），模块构造时自动注册、析构时自动注销
- 搭建了 `CommandCenter` 命令系统，支持别名、隐藏命令、模糊匹配（`FuzzyMatchTool`）
- 实现了 `UIThread` 控制台交互循环和 `UIRegisterTool` 分离命令注册
- 实现了 `JsonTool` 封装 nlohmann/json 的读写
- 设计了 `DatabaseManager`（单例门面）+ `IDatabase`（策略接口）+ `MySQLDatabase`（具体实现）
- 定义了 `QueryResult` 数据结构，支持格式化打印和 ANSI 颜色错误输出
- 配置了 CMake 的 MySQL 可选检测逻辑和 `CMakeUserPaths.cmake` 用户自定义路径方案
- 统一了命名规范：工具类以 `Tool` 结尾，`UI` 统一大写，`Manager` 后缀用于单例门面，`I` 前缀用于策略接口

做了什么重要决策：

- 阶段表用 `vector` 而非 `unordered_map`，保证输出顺序稳定
- 外部获取状态返回 `const std::vector<Stage>&`，只读不写
- 不用快照模式，避免数据冗余
- 不在基类构造函数中注册，改用 `ModuleGuard` RAII Token 管理生命周期
- 框架层必须中性，删除所有角色彩蛋、蓝色日志、隐藏命令
- 业务模块不直接调用 `ShineLog`，只调用 `setStageStatus()`
- 日志同步写入、HTML 格式，暂不使用异步
- `DatabaseManager` 不需要额外 Worker，逻辑简单自己全包
- `JsonTool` 不继承 `ShineBasicModule`，纯工具类用静态方法
- `QueryResult` 直接提供 `printResult()`，不把格式化责任推给上层

有下面的哪些重点：

- `ShineBasicModule` 是一个"模块健康检查 + 诊断系统 + 自动日志"，比普通日志系统更结构化
- `ShineStatusChecker` 是 UI 查询所有模块状态的唯一入口，UI 不拥有状态，只观察状态
- cmd 通过 checker 获取模块指针 → `dynamic_cast` 类型安全转换 → 调用业务方法，解耦干净
- `QueryResult` 带表格格式化输出，错误用红色 ANSI，调试体验好
- CMake 模块化注释，MySQL 可选支持，`CMakeUserPaths.cmake` 隔离个人路径

当前项目的架构：

```
Application (ShineBasicModule)
    ├── UIThread (ShineBasicModule) → CommandCenter → FuzzyMatchTool
    │                                    ↑
    │                              UIRegisterTool 注册基础命令
    ├── DatabaseManager (ShineBasicModule, 单例)
    │       └── IDatabase (策略接口)
    │               └── MySQLDatabase
    ├── ShineStatusChecker (静态注册中心，持有所有模块指针)
    ├── ShineLog (同步 HTML 日志)
    └── JsonTool (静态工具类)
```

数据流：业务模块 → setStageStatus() → vector → ShineLog 自动写入 → ShineStatusChecker 持有指针 → UI 的 status 命令查询

接下来我们打算做什么：

- 完成 `MySQLDatabase` 的具体实现（connect + query）
- 实现 `DatabaseManager::init()` 读取配置并连接数据库
- 在 `Application::run()` 中集成数据库初始化流程
- 实现 `db` 控制台命令，交互式执行 SQL
- 后续逐步加入：连接池、参数化查询、QueryBuilder、Transaction、Migration
