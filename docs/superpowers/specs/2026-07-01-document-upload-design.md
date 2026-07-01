# 文档上传设计

## 范围

实现 PDF、Markdown、Word、Excel、Text 文档上传。

小于 10MB 的文件直接上传。大于 10MB 的文件使用初始化分片上传。客户端上传前先计算 SHA-256，服务端用它防止重复上传。

## API

### 直接上传

`POST /api/documents/upload`

Multipart 表单字段：

- `file`
- `sha256`

处理逻辑：

- 校验扩展名和 MIME 类型。
- 按 `sha256` 查询已完成文档。
- 已存在则返回已有文档，并标记 `exists=true`。
- 不存在则上传到 MinIO 正式对象路径，并写入文档记录。

### 初始化分片上传

`POST /api/documents/uploads/init`

请求体：

- `filename`
- `contentType`
- `size`
- `sha256`

处理逻辑：

- 拒绝不支持的文件类型。
- 如果 `size <= 10MB`，拒绝并要求走直接上传。
- 按 `sha256` 查询已完成文档。
- 已存在则返回已有文档，并标记 `exists=true`。
- 不存在则创建上传会话，返回 `uploadId`。

### 上传分片

`PUT /api/documents/uploads/{uploadId}/parts/{partNumber}`

Multipart 表单字段：

- `file`

处理逻辑：

- 要求上传会话处于 active 状态。
- 将分片存入 MinIO 临时路径。
- 按 `uploadId + partNumber` 更新或插入分片元数据。

### 完成分片上传

`POST /api/documents/uploads/{uploadId}/complete`

处理逻辑：

- 要求上传会话处于 active 状态。
- 校验全部分片已上传。
- 将临时分片对象合并为正式 MinIO 对象。
- 插入带唯一 `sha256` 的已完成文档记录。
- 标记上传会话完成。
- 合并成功后删除临时分片对象。

## 存储

MinIO 路径：

- 正式对象：`documents/{sha256}/{filename}`
- 临时分片：`uploads/{uploadId}/{partNumber}`

数据表：

- `document`：id、filename、content_type、size、sha256、object_key、status、created_at
- `document_upload`：id、upload_id、filename、content_type、size、sha256、status、created_at、completed_at
- `document_upload_part`：id、upload_id、part_number、size、object_key、etag、created_at

约束：

- `document.sha256` 对已完成文档唯一。
- `document_upload.upload_id` 唯一。
- `document_upload_part(upload_id, part_number)` 唯一。

## 校验

允许的扩展名：

- `pdf`
- `md`
- `markdown`
- `doc`
- `docx`
- `xls`
- `xlsx`
- `txt`

允许的 MIME 类型：

- `application/pdf`
- `text/markdown`
- `text/plain`
- `application/msword`
- `application/vnd.openxmlformats-officedocument.wordprocessingml.document`
- `application/vnd.ms-excel`
- `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`

## 错误

- 文件类型不支持：400
- 直接上传超过配置限制：400
- 分片初始化文件小于等于直接上传限制：400
- 上传会话不存在：404
- 上传会话不是 active 状态：409
- 完成上传时缺少分片：400
- 插入时发生 SHA-256 重复：返回已有文档

## 实现说明

Spring Boot multipart 配置应大于允许的最大分片大小。直接上传和分片上传使用 MinIO `putObject`。完成上传使用 MinIO `composeObject`。元数据变更使用 PostgreSQL 事务，必要时在元数据更新成功后清理对象。
