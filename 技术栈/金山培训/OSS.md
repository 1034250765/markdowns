
https://365.kdocs.cn/l/cg4eYWvWeHcf


# 阿里云 OSS：配置密钥、签名授权与浏览器直传

以 `job-portal` 的简历上传为例。后端持有 OSS 凭证，登录的学生先向后端申请一张上传票据。浏览器拿到票据后，把文件直接发给 OSS；上传成功后，再通知后端读取文件并生成简历草稿。

```mermaid
sequenceDiagram
    participant B as 浏览器
    participant W as Gin 网关
    participant L as Go 业务服务
    participant O as 阿里云 OSS

    B->>W: POST /api/student/resume/upload-url：文件名、大小
    W->>L: gRPC CreateResumeUpload
    L->>L: 校验学生身份，生成对象 Key 和预签名 URL
    L-->>W: 上传票据
    W-->>B: url、method、headers、key、filename、expiresIn
    B->>O: PUT 预签名 URL：请求体是文件字节
    O-->>B: 上传成功
    B->>W: POST /api/student/resume/upload-complete：key、filename
    W->>L: gRPC CompleteResumeUpload
    L->>O: HeadObject 检查大小，GetObject 读取内容
    L->>L: 解析简历，草稿写入 SQLite
    L-->>W: 返回草稿
    W-->>B: 显示草稿，等待学生确认
```

## 1. 配置密钥：后端初始化 OSS 客户端

`logic-service` 启动时会读取项目根目录的 `.env`。以下是配置项，值均为占位符：

```dotenv
OSS_BUCKET=<存储桶名称>
OSS_REGION=<存储桶所在地域 ID>
OSS_ACCESS_KEY_ID=<AccessKey ID>
OSS_ACCESS_KEY_SECRET=<AccessKey Secret>
```

| 名称                 | 作用                                                            |
| ------------------ | ------------------------------------------------------------- |
| `Bucket`           | 要操作的存储桶。                                                      |
| 对象 `Key`           | 文件在桶里的完整对象名，例如 `campus/resumes/7/<随机ID>.pdf`。                 |
| `AccessKey ID`     | 标识后端使用的 OSS 凭证。                                               |
| `AccessKey Secret` | 后端 SDK 用它计算签名，只保留在服务端。                                        |
| `Content-Type`     | 文件类型的声明，例如 PDF 是 `application/pdf`。文件的实际字节在请求体中，声明本身不能证明文件格式。 |

`logic-service/archive.go` 的 `configureArchive()` 读取配置，创建凭证提供者，再创建 OSS 客户端。核心代码：

```go
region := os.Getenv("OSS_REGION")
accessID := os.Getenv("OSS_ACCESS_KEY_ID")
accessKey := os.Getenv("OSS_ACCESS_KEY_SECRET")

provider := credentials.NewStaticCredentialsProvider(accessID, accessKey)
config := oss.LoadDefaultConfig().
    WithRegion(region).
    WithCredentialsProvider(provider)
client := oss.NewClient(config)
```

此时客户端已经知道地域和凭证，稍后调用 `Presign()`、`PutObject()` 或 `GetObject()` 时，SDK 会向 `provider` 取凭证。真实密钥放在服务端环境变量或本地 `.env`，不写进前端代码、Git 或日志。

## 2. 签名授权：后端签发临时上传链接

浏览器先向 `POST /api/student/resume/upload-url` 发 `{ filename, size }`。Gin 用登录 Cookie 检查用户身份和 `student` 角色，再通过 gRPC 调用 `CreateResumeUpload()`。业务服务也校验学生身份，检查是否为 PDF/DOCX、申报大小是否超过 10 MB，再用当前学生 ID 和随机草稿 ID 生成对象 `key`。

`logic-service/archive.go` 的 `signedPut()` 用 OSS Go SDK v2 给指定对象签发 `PUT` 链接：

```go
result, err := archive.client.Presign(ctx, &oss.PutObjectRequest{
    Bucket:      oss.Ptr(archive.bucket),
    Key:         oss.Ptr(key),
    ContentType: oss.Ptr(contentType),
}, func(options *oss.PresignOptions) {
    options.Expires = uploadTTL // 10 * time.Minute
})
```

`PutObjectRequest` 在这里描述要签名的上传请求。SDK 调用最后一个匿名函数设置有效期，用服务端的 AccessKey Secret 计算签名并放进 URL 查询参数。`Presign()` 只生成链接，文件还没有上传。

业务服务把 URL、`PUT` 方法、有效期、对象 `key`、原始文件名和需要带上的 `Content-Type` 返回给浏览器。**登录 Cookie 用于向自己的后端申请票据；预签名 URL 用于向 OSS 上传。** 链接在有效期内可以重复使用，应避免把完整链接写进日志。

## 3. 浏览器直传：用票据把文件发给 OSS

下面是 `frontend/src/student.jsx` 里的主流程。项目的 `api()` 已经帮接口路径加上 `/api` 前缀；上传到 OSS 那一步直接用 `fetch()`。

```js
async function uploadResume(file) {
  const ticket = await api('/student/resume/upload-url', {
    method: 'POST',
    data: { filename: file.name, size: file.size },
  });

  const response = await fetch(ticket.url, {
    method: ticket.method || 'PUT',
    headers: ticket.headers,
    body: file,
  });
  if (!response.ok) throw new Error(`OSS 上传失败：${response.status}`);

  return api('/student/resume/upload-complete', {
    method: 'POST',
    data: { key: ticket.key, filename: ticket.filename },
  });
}
```

URL 已经指向指定对象，`PUT` 时只需按票据原样带上请求头，把 `File` 直接放进 `body`。在这条直传路径里不使用 `FormData`。OSS 收到请求后校验签名和有效期，验证通过才接收文件。桶的 CORS 规则还需允许实际前端来源发 `PUT`，并允许 `Content-Type` 请求头。

## 4. 确认上传：后端读取原件并生成草稿

1. `CompleteResumeUpload()` 再次验证学生身份，并确认前端回传的 `key` 符合当前学生的路径和命名规则。
2. `HeadObject` 检查 OSS 上的实际文件大小，`GetObject` 读取内容时也限制读取量。申请票据时的 `size` 只是前端申报，不能替代这里的检查。
3. 解析 PDF/DOCX，将结构化草稿写进 SQLite 的 `resume_drafts`，原件留在 OSS。上传并解析成功只意味着草稿已生成，学生确认保存后才更新正式简历。

上面的前端代码省略了项目的降级逻辑。实际代码在拿不到票据或 `PUT` 失败时，改走 `/api/student/resume/upload`：浏览器用 `FormData` 把文件发给后端；配置了 OSS 时，业务服务通过 `PutObject()` 归档。`upload-complete` 报错不会自动再传一遍。

项目代码以 `D:/code/GO/job-portal` 为根：`logic-service/archive.go` 管凭证和 OSS 请求，`logic-service/resume.go` 管签发票据与确认上传，`web/gateway.go` 和 `web/handlers.go` 管 HTTP 路由及 gRPC 转发，`frontend/src/student.jsx` 管浏览器上传。

官方参考：[OSS Go SDK V2](https://www.alibabacloud.com/help/zh/oss/developer-reference/manual-for-go-sdk-v2)、[使用预签名 URL 上传文件](https://www.alibabacloud.com/help/en/oss/developer-reference/v2-presign-upload)、[配置 OSS CORS 规则](https://www.alibabacloud.com/help/zh/oss/user-guide/configure-cross-origin-resource-sharing)。
