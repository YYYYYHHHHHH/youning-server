# 新人上手指南（youning-server）

## 1. 代码库整体结构

- `src/main.ts`：应用入口，负责启动 Nest、注册 Swagger、全局异常过滤器和全局参数校验管道。
- `src/app.module.ts`：根模块，集中引入所有业务模块并初始化 TypeORM 连接。
- `src/common/`：全局通用能力（统一业务异常、全局异常过滤器）。
- `src/<domain>/`：按业务领域拆分模块，每个模块通常包含：
  - `*.module.ts`
  - `*.controller.ts`
  - `*.service.ts`
  - `*.entity.ts`
  - `*.dto.ts`

## 2. 典型业务主线（建议先理解）

建议先按以下主线学习，能最快建立对系统的整体认识：

1. **人员体系（person）**：账号、权限、登录、密码加密。
2. **销售项目（sales-project）与跟进（follow-up）**：销售线索到成交的过程数据。
3. **施工项目（project）**：施工项目与销售项目关联，以及“待创建施工工地”查询。
4. **仓库与物料（store/store-material/store-history-record/material）**：入出库与库存变更。
5. **媒体文件（media）**：FTP 文件上传、数据库记录关联。

## 3. 新人必须了解的重要实现

### 3.1 全局请求处理机制

- 全局 `ValidationPipe` 已启用（白名单、禁止未定义字段、自动类型转换）。
- 全局异常过滤器会把异常响应统一成 `{ code, message, timestamp }` 结构。

### 3.2 数据模型与关系

- 系统主要依赖 TypeORM 的实体关系（`ManyToOne`/`OneToMany`）描述业务关联。
- 关键关系包括：
  - `SalesProject -> FollowUp`
  - `Project -> SalesProject`
  - `Store -> Project`
  - `Media` 与多个业务实体关联

### 3.3 业务校验与错误处理风格

- 业务层优先在 `service` 中做存在性检查与权限校验，不通过则抛 `BusinessException`。
- 控制器层以路由定义和入参承接为主，复杂逻辑基本放到 `service`。

### 3.4 文件与基础设施依赖

- 媒体上传依赖 FTP（`basic-ftp`），服务启动后会建立连接并尝试重连。
- 数据库是 MariaDB/MySQL；当前使用 `synchronize: true`，对开发方便但生产有风险。

## 4. 上手学习建议（按 7~14 天）

### 第 1~2 天：先跑起来

1. 安装依赖：`pnpm install`
2. 启动服务：`pnpm run start:dev`
3. 打开 Swagger：`/api-docs`
4. 用 Swagger 手动走一遍：`person -> sales-project -> follow-up -> project`

### 第 3~5 天：看“实体 + Service”

- 优先阅读：`person.service.ts`、`sales-project.service.ts`、`project.service.ts`、`store.service.ts`。
- 阅读方法：
  1. 先看 DTO（输入）
  2. 再看 Entity（数据结构）
  3. 最后看 Service（业务规则）

### 第 6~10 天：补齐工程能力

- 跑单测：`pnpm test`
- 补更多模块测试（当前测试覆盖重点偏少）
- 梳理并提炼错误码规范、日志规范、配置规范

### 第 10~14 天：开始小改造

建议从低风险改造开始：

- 把数据库/FTP 等敏感配置迁移到环境变量。
- 规范枚举值的前后端约定与文档。
- 增加接口测试（e2e）覆盖关键流程。

## 5. 推荐的阅读顺序（文件级）

1. `README.md`
2. `package.json`
3. `src/main.ts`
4. `src/app.module.ts`
5. `src/common/exceptions/business.exception.ts`
6. `src/common/filters/http-exception.filter.ts`
7. `src/person/*`
8. `src/sales-project/*` + `src/follow-up/*`
9. `src/project/*`
10. `src/store/*` + `src/store-material/*` + `src/store-history-record/*`
11. `src/media/*`

---

如果你是新人，建议先用“跑通业务链路”的方式理解系统，再回头看代码细节，会比从头逐文件阅读更高效。
