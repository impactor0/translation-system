# 并发文档翻译系统：API 接口设计说明书

> 文档版本：1.0  
> 状态：设计基线  
> 协议：HTTPS + JSON；文件上传使用 `multipart/form-data`  
> 推荐实现：Python 3.12、FastAPI、SQLAlchemy、SQLite

## 1. 文档目的

本文定义网页端、翻译管理服务、翻译执行器与文件存储之间的接口契约。设计目标是保证多用户隔离、并发安全、接口幂等、状态可追踪，并保留从 SQLite 迁移到独立数据库或对象存储的能力。

## 2. 系统边界

```text
Browser
  │ HTTPS
  ▼
Web/API Service ───── SQLite
  │                      │
  ├── source storage     │ 状态、租约、元数据
  └── result storage     │
                         ▼
                  Scheduler / Worker
                         │
                         ▼
                  Translation Command
```

公共 API 面向浏览器；调度与执行器接口仅允许内部网络或同进程调用。

## 3. 通用约定

### 3.1 基础路径与版本

- 公共接口前缀：`/api/v1`
- 内部接口前缀：`/internal/v1`
- API 发生不兼容变更时提升主版本，不在原路径改变字段语义。

### 3.2 鉴权与用户标识

- 使用 `Authorization: Bearer <token>` 或安全会话 Cookie。
- `user_id` 从认证上下文提取。
- 客户端可以显示 `username`，但不得通过提交用户名决定资源归属。
- 所有资源查询都必须同时约束 `file_id` 与当前 `user_id`。

### 3.3 标识符

| 字段 | 格式 | 用途 |
|---|---|---|
| `request_id` | UUID v4/ULID | 一次多文件上传请求 |
| `file_id` | UUID v4/ULID | API 稳定资源标识 |
| `source_uuid` | UUID v4 | 源文件存储名 |
| `result_uuid` | UUID v4 | 译文存储名 |
| `job_id` | UUID v4/ULID | 一次翻译执行尝试 |
| `trace_id` | 字符串 | 请求链路追踪 |

外部接口不返回实际磁盘路径。下载和删除使用 `file_id`，不使用文件名作为唯一键。

### 3.4 时间

- 所有服务端时间使用 UTC。
- JSON 使用 ISO 8601，例如 `2026-07-29T08:30:00Z`。
- 数据库存储 UTC 文本或整数时间戳，禁止混用本地时区。

### 3.5 状态枚举

| 状态 | 含义 | 是否终态 |
|---|---|---:|
| `QUEUED` | 已入库，等待调度 | 否 |
| `CLAIMED` | 已由调度器领取，尚未启动命令 | 否 |
| `TRANSLATING` | 翻译命令正在运行 | 否 |
| `SUCCEEDED` | 翻译成功且结果已落盘 | 是 |
| `FAILED` | 本次任务不可继续或重试耗尽 | 是 |
| `CANCEL_REQUESTED` | 用户请求取消，执行器处理中 | 否 |
| `CANCELLED` | 已取消 | 是 |
| `DELETED` | 逻辑删除 | 是 |

允许的主要状态迁移：

```text
QUEUED -> CLAIMED -> TRANSLATING -> SUCCEEDED
   │         │            │
   ├─────────┴────────────┼-> CANCEL_REQUESTED -> CANCELLED
   └──────────────────────┴-> FAILED
FAILED/CANCELLED -> QUEUED（显式重试，创建新的 job_id）
SUCCEEDED/FAILED/CANCELLED -> DELETED
```

### 3.6 分页

列表接口采用页码分页：

- `page`：从 1 开始，默认 1。
- `page_size`：默认 20，最大 100。
- 响应包含 `items`、`page`、`page_size`、`total`。

### 3.7 幂等

- 上传和重试接口支持 `Idempotency-Key` 请求头。
- 同一用户、同一路径、同一幂等键在 24 小时内返回同一业务结果。
- 幂等键重复但请求摘要不同，返回 `409 IDEMPOTENCY_CONFLICT`。
- 删除与取消接口本身按目标状态设计为幂等。

### 3.8 乐观并发

文件记录包含整数 `version`。取消、删除、重试可提交 `If-Match: "<version>"`。版本不一致返回 `409 VERSION_CONFLICT`，客户端刷新记录后再决定操作。

## 4. 通用响应模型

### 4.1 成功响应

```json
{
  "data": {},
  "trace_id": "01J3ABCDEF..."
}
```

### 4.2 错误响应

```json
{
  "error": {
    "code": "FILE_NOT_READY",
    "message": "Translated file is not ready",
    "details": {
      "status": "TRANSLATING"
    }
  },
  "trace_id": "01J3ABCDEF..."
}
```

`message` 可面向开发者；前端根据稳定的 `code` 映射用户文案。生产环境不得返回堆栈、磁盘路径或命令行。

### 4.3 文件资源模型

```json
{
  "file_id": "7c3a25c6-6118-4b27-9a88-8de8b29e5373",
  "request_id": "c2431905-6005-45e8-9b1a-34c6ce49e041",
  "original_filename": "report.docx",
  "content_type": "application/vnd.openxmlformats-officedocument.wordprocessingml.document",
  "size_bytes": 120381,
  "source_language": "auto",
  "target_language": "zh-CN",
  "status": "QUEUED",
  "uploaded_at": "2026-07-29T08:30:00Z",
  "started_at": null,
  "completed_at": null,
  "failure_code": null,
  "failure_message": null,
  "version": 1,
  "actions": {
    "download": false,
    "cancel": true,
    "delete": false,
    "retry": false
  }
}
```

## 5. 公共接口

### 5.1 上传文件

`POST /api/v1/files`

#### 请求

Content-Type：`multipart/form-data`

| 字段 | 类型 | 必填 | 说明 |
|---|---|---:|---|
| `files` | file[] | 是 | 一个或多个文件 |
| `source_language` | string | 否 | 默认 `auto` |
| `target_language` | string | 是 | 目标语言 |
| `options` | JSON string | 否 | 后端已声明支持的翻译选项 |

请求头：

```http
Authorization: Bearer <token>
Idempotency-Key: 891269d7-8c52-4e5d-bd4e-ae7ab115a3e9
```

#### 服务端处理

1. 校验认证、配额、文件数、大小、扩展名、MIME 和内容特征。
2. 为批次生成 `request_id`，为每个文件生成 `file_id`、`source_uuid` 和 `result_uuid`。
3. 将文件写入同一文件系统内的临时文件。
4. 执行 `fsync`（按可靠性要求配置）后原子重命名到源文件目录。
5. 在短事务中插入请求、文件和初始任务记录，状态为 `QUEUED`。
6. 返回每个文件的独立结果。

文件写入失败不得留下可调度的数据库记录。数据库写入失败时清理已落盘的临时/源文件，或写入待清理日志供补偿任务处理。

#### 成功响应

状态码：`201 Created`

```json
{
  "data": {
    "request_id": "c2431905-6005-45e8-9b1a-34c6ce49e041",
    "accepted": [
      {
        "file_id": "7c3a25c6-6118-4b27-9a88-8de8b29e5373",
        "original_filename": "report.docx",
        "status": "QUEUED",
        "uploaded_at": "2026-07-29T08:30:00Z",
        "version": 1
      }
    ],
    "rejected": []
  },
  "trace_id": "01J3ABCDEF..."
}
```

批量上传允许部分成功。全部失败时返回相应 4xx；部分失败仍返回 `201`，失败项放入 `rejected`。

#### 主要错误

| HTTP | 错误码 | 场景 |
|---:|---|---|
| 400 | `INVALID_ARGUMENT` | 缺少目标语言或字段格式错误 |
| 401 | `UNAUTHENTICATED` | 未登录或令牌失效 |
| 413 | `FILE_TOO_LARGE` | 单文件或总请求超过限制 |
| 415 | `UNSUPPORTED_FILE_TYPE` | 文件格式不支持 |
| 422 | `FILE_VALIDATION_FAILED` | 内容检测失败或损坏 |
| 429 | `QUOTA_EXCEEDED` | 用户配额或系统接收速率超限 |
| 507 | `STORAGE_INSUFFICIENT` | 存储空间不足 |

### 5.2 查询个人文件列表

`GET /api/v1/files`

#### 查询参数

| 参数 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `page` | integer | 1 | 页码 |
| `page_size` | integer | 20 | 最大 100 |
| `status` | string[] | 无 | 可重复传入 |
| `filename` | string | 无 | 原始文件名模糊匹配 |
| `request_id` | UUID | 无 | 限定某次上传 |
| `sort` | string | `-uploaded_at` | 允许 `uploaded_at`、`completed_at` |

#### 响应

```json
{
  "data": {
    "items": [
      {
        "file_id": "7c3a25c6-6118-4b27-9a88-8de8b29e5373",
        "request_id": "c2431905-6005-45e8-9b1a-34c6ce49e041",
        "original_filename": "report.docx",
        "status": "SUCCEEDED",
        "uploaded_at": "2026-07-29T08:30:00Z",
        "completed_at": "2026-07-29T08:34:12Z",
        "version": 4,
        "actions": {
          "download": true,
          "cancel": false,
          "delete": true,
          "retry": false
        }
      }
    ],
    "page": 1,
    "page_size": 20,
    "total": 1
  },
  "trace_id": "01J3ABCDEF..."
}
```

查询必须自动限定当前用户且默认排除 `DELETED`。

### 5.3 查询单个文件

`GET /api/v1/files/{file_id}`

返回完整文件资源模型。资源不存在或不属于当前用户时均返回 `404 FILE_NOT_FOUND`，避免泄露资源存在性。

### 5.4 取消翻译

`POST /api/v1/files/{file_id}/cancel`

#### 请求

可提交 `If-Match`。请求体为空。

#### 语义

- `QUEUED`：直接转为 `CANCELLED`。
- `CLAIMED` 或 `TRANSLATING`：转为 `CANCEL_REQUESTED`，执行器负责终止子进程并清理临时结果。
- 已为 `CANCEL_REQUESTED` 或 `CANCELLED`：返回当前状态，视为幂等成功。
- `SUCCEEDED`、`FAILED`、`DELETED`：返回 `409 INVALID_STATE_TRANSITION`。

#### 响应

状态码：`202 Accepted`（仍需执行器处理）或 `200 OK`（已经取消）。

```json
{
  "data": {
    "file_id": "7c3a25c6-6118-4b27-9a88-8de8b29e5373",
    "status": "CANCEL_REQUESTED",
    "version": 5
  },
  "trace_id": "01J3ABCDEF..."
}
```

### 5.5 删除文件

`DELETE /api/v1/files/{file_id}`

#### 语义

- 仅 `SUCCEEDED`、`FAILED`、`CANCELLED` 允许删除。
- 接口执行逻辑删除，状态更新为 `DELETED`，并记录 `deleted_at`。
- 后台清理器异步删除源文件、译文和临时文件。
- 重复删除返回 `204 No Content`。

不允许在翻译中直接物理删除文件，否则执行器可能仍持有路径或文件句柄。

#### 响应

状态码：`204 No Content`

### 5.6 下载译文

`GET /api/v1/files/{file_id}/download`

#### 服务端处理

1. 使用当前 `user_id` 与 `file_id` 查询记录。
2. 校验状态为 `SUCCEEDED`。
3. 通过记录中的 `result_uuid` 构造受控路径。
4. 校验规范化路径仍位于结果根目录。
5. 流式返回文件。

#### 响应头

```http
Content-Type: application/octet-stream
Content-Disposition: attachment; filename*=UTF-8''report.zh-CN.docx
Content-Length: 123456
ETag: "sha256:..."
X-Content-Type-Options: nosniff
```

#### 主要错误

| HTTP | 错误码 | 场景 |
|---:|---|---|
| 404 | `FILE_NOT_FOUND` | 资源不存在或不属于用户 |
| 409 | `FILE_NOT_READY` | 状态不是 `SUCCEEDED` |
| 410 | `RESULT_FILE_MISSING` | 数据库成功但物理结果缺失 |

### 5.7 获取文件统计

`GET /api/v1/files/counts`

#### 响应

```json
{
  "data": {
    "total": 18,
    "succeeded": 12,
    "queued": 3,
    "claimed": 0,
    "translating": 2,
    "failed": 1,
    "cancel_requested": 0,
    "cancelled": 0
  },
  "trace_id": "01J3ABCDEF..."
}
```

为兼容基础需求，UI 使用 `succeeded / total`；额外状态计数用于概览和诊断。

### 5.8 重试失败或取消的文件

`POST /api/v1/files/{file_id}/retry`

#### 约束

- 仅 `FAILED` 或 `CANCELLED` 可重试。
- 源文件必须仍在保留期内。
- 创建新的 `job_id` 与 `attempt`，文件状态回到 `QUEUED`。
- 支持 `Idempotency-Key`。

成功返回 `202 Accepted`。

### 5.9 获取能力配置

`GET /api/v1/capabilities`

返回支持的扩展名、MIME、语言、单文件大小、单批文件数和可选翻译参数，避免前端硬编码。

```json
{
  "data": {
    "max_file_size_bytes": 52428800,
    "max_files_per_request": 20,
    "extensions": [".docx", ".pdf", ".txt"],
    "target_languages": ["zh-CN", "en", "ja"],
    "poll_interval_seconds": 5
  },
  "trace_id": "01J3ABCDEF..."
}
```

## 6. 内部调度接口

若调度器与 API 服务在同一进程中，以下能力应实现为服务层方法而非 HTTP。若分离部署，则开放为受 mTLS 或内部令牌保护的接口。

### 6.1 领取任务

`POST /internal/v1/jobs/claim`

#### 请求

```json
{
  "worker_id": "worker-01",
  "limit": 4,
  "lease_seconds": 120,
  "supported_types": ["docx", "pdf", "txt"]
}
```

#### 行为

- 在短写事务中按调度排序选择 `QUEUED` 任务。
- 条件更新为 `CLAIMED`，写入 `lease_owner` 和 `lease_expires_at`。
- 仅返回更新成功的任务。
- SQLite 下必须串行化领取写事务，不能先查询后逐条无条件更新。

### 6.2 启动任务

`POST /internal/v1/jobs/{job_id}/start`

要求 `lease_owner` 与调用方一致，将状态转为 `TRANSLATING` 并记录 `started_at`。

### 6.3 续租

`POST /internal/v1/jobs/{job_id}/heartbeat`

延长租约并更新心跳。租约已失效或所有者不匹配返回 `409 LEASE_LOST`。

### 6.4 完成任务

`POST /internal/v1/jobs/{job_id}/complete`

```json
{
  "result_size_bytes": 153221,
  "result_sha256": "hex...",
  "completed_at": "2026-07-29T08:34:12Z"
}
```

执行器必须先把译文写入临时文件并原子重命名到最终 `result_uuid` 路径，再提交完成。数据库状态为 `SUCCEEDED` 时，结果文件必须已可读取。

### 6.5 任务失败

`POST /internal/v1/jobs/{job_id}/fail`

```json
{
  "failure_code": "TRANSLATOR_TIMEOUT",
  "failure_message": "Translation command exceeded 600 seconds",
  "retryable": true
}
```

服务端根据 `attempt`、最大重试次数和退避策略决定回到 `QUEUED` 或转为 `FAILED`。

## 7. 错误码目录

| 错误码 | HTTP | 含义 |
|---|---:|---|
| `INVALID_ARGUMENT` | 400 | 参数错误 |
| `UNAUTHENTICATED` | 401 | 未认证 |
| `FORBIDDEN` | 403 | 无权限 |
| `FILE_NOT_FOUND` | 404 | 文件不存在或不可见 |
| `INVALID_STATE_TRANSITION` | 409 | 当前状态不允许该操作 |
| `VERSION_CONFLICT` | 409 | 资源版本冲突 |
| `IDEMPOTENCY_CONFLICT` | 409 | 幂等键复用但请求不同 |
| `FILE_NOT_READY` | 409 | 译文尚未就绪 |
| `LEASE_LOST` | 409 | 执行器失去租约 |
| `FILE_TOO_LARGE` | 413 | 文件过大 |
| `UNSUPPORTED_FILE_TYPE` | 415 | 格式不支持 |
| `FILE_VALIDATION_FAILED` | 422 | 文件损坏或内容非法 |
| `QUOTA_EXCEEDED` | 429 | 配额或速率超限 |
| `TRANSLATOR_TIMEOUT` | 500 | 翻译命令超时 |
| `STORAGE_IO_ERROR` | 500 | 文件系统异常 |
| `RESULT_FILE_MISSING` | 410 | 译文记录与文件不一致 |
| `STORAGE_INSUFFICIENT` | 507 | 存储空间不足 |

## 8. SQLite 与事务约束

- 启用 WAL：`PRAGMA journal_mode=WAL`。
- 设置 `PRAGMA foreign_keys=ON` 和合理的 `busy_timeout`。
- 每个线程/请求使用独立连接，禁止跨线程共享同一连接对象。
- 写事务要短，翻译命令、文件上传和文件下载不得处于数据库事务中。
- 任务领取通过条件更新或单写者队列实现。
- 索引至少覆盖：
  - `(user_id, deleted_at, uploaded_at DESC)`
  - `(status, available_at, priority, uploaded_at)`
  - `(request_id)`
  - `(lease_expires_at)`
- SQLite 适用于单机和中低写并发；多 API 实例或持续高写并发时应迁移到 PostgreSQL。

## 9. 文件存储约束

推荐目录：

```text
storage/
├── source/ab/cd/<source_uuid>
├── result/ef/01/<result_uuid>
└── temp/<random>.part
```

- UUID 可按前两级前缀分片，避免单目录文件过多。
- 原始文件名仅存数据库和下载响应，不参与物理路径拼接。
- 临时文件与最终文件必须位于同一文件系统，以保证原子重命名。
- 定期清理超时 `.part`、逻辑删除文件和无数据库引用的孤儿文件。

## 10. 安全要求

- 强制 HTTPS。
- 上传接口实施用户级和 IP 级速率限制。
- 校验扩展名、MIME 和文件内容；必要时接入恶意文件扫描。
- 翻译命令使用参数数组启动，不拼接 shell 字符串。
- 执行器以低权限账户运行，限制 CPU、内存、运行时长和输出大小。
- 下载使用受控根目录和规范化路径检查，防止路径穿越。
- 日志不得记录令牌、文档正文和完整敏感文件名。

## 11. 可观测性

每个请求记录 `trace_id`，每个翻译尝试记录 `job_id`。至少提供：

- 接口请求量、延迟、4xx/5xx。
- 上传字节数与失败原因。
- 各状态任务数量与队列等待时间。
- 翻译耗时、成功率、超时率、重试次数。
- SQLite busy/locked 次数。
- 存储剩余空间与孤儿文件数量。

## 12. 验收标准

- 所有公共资源接口均以认证用户为边界。
- 同名文件可独立上传、查询、取消和下载。
- 重复上传请求在相同幂等键下不会创建重复任务。
- 并发调度不会让同一任务被两个执行器同时成功领取。
- `SUCCEEDED` 状态出现前译文已可读取。
- 取消、删除和重试均符合状态机约束。
- 列表分页、筛选和排序在总量增加时仍保持稳定。
- SQLite 锁冲突可退避并被监控。

## 13. 对原始接口需求的调整

| 原接口 | 调整 | 理由 |
|---|---|---|
| Upload | 保留，并增加批次 ID、幂等键、部分成功和文件校验 | 支持多文件与安全重试 |
| List | 增加分页、筛选、排序和单文件查询 | 避免全量返回并支撑 UI |
| Delete | 只允许终态逻辑删除，异步物理清理 | 防止并发删除竞态 |
| Download | 使用 `file_id`，不按用户名 + 文件名查询 | 文件名不唯一且用户名参数不可信 |
| filecount | 扩展为各状态计数 | 支撑概览与运行诊断 |
| 未定义 Cancel | 新增取消接口和取消状态 | UI 已要求取消操作 |
| 未定义 Retry/Capabilities | 新增重试与能力接口 | 完善失败恢复并避免前端硬编码 |
