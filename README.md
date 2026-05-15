# go-kratos-kit

`go-kratos-kit` 是面向 [go-kratos/kratos](https://github.com/go-kratos/kratos) 的 Go 服务工具包，提供应用响应编解码、客户端封装、上下文辅助、错误包装、日志、常用中间件、pprof、transport 和 WebSocket 辅助能力。项目适合在基于 Kratos 的 HTTP/gRPC 服务中复用基础设施代码。

## 功能特性

- `app`：运行环境判断、JSON/protobuf 编解码、HTTP 响应编码、请求解码和服务端/客户端日志中间件。
- `client`：Kratos HTTP/gRPC 客户端创建和统一响应解码。
- `context`：Kratos server/client transport 匹配、客户端 IP 提取和 trace 上下文传递。
- `error`：基于 `github.com/go-kratos/kratos/v2/errors` 的错误创建、包装、枚举错误和堆栈格式化。
- `log`：控制台日志、文件轮转日志、多路日志、全局 helper 和异步 writer。
- `middleware`：默认服务端/客户端中间件、限流、恢复、请求 ID、校验、CORS、白名单匹配和 tracing provider 设置。
- `pprof`：为 Kratos HTTP server 注册标准 pprof 路由。
- `transport`：从上下文读取 Kratos transport 类型。
- `websocket`：基于 `gorilla/websocket` 的连接升级和关闭错误判断。

## 安装

```bash
go get github.com/ikaiguang/go-kratos-kit
```

按需导入具体包：

```go
import (
    apppkg "github.com/ikaiguang/go-kratos-kit/app"
    logpkg "github.com/ikaiguang/go-kratos-kit/log"
    middlewarepkg "github.com/ikaiguang/go-kratos-kit/middleware"
)
```

## 快速开始

配置运行环境和 HTTP 编解码：

```go
apppkg.SetRuntimeEnv(apppkg.RuntimeEnvEnum_DEVELOP)
apppkg.RegisterCodec()

if apppkg.IsDebugMode() {
    // enable extra debug behavior in your service
}
```

创建日志并装配默认服务端中间件：

```go
logger, err := logpkg.NewStdLogger(&logpkg.ConfigStd{
    Level:      log.LevelInfo,
    CallerSkip: logpkg.DefaultCallerSkip,
})
if err != nil {
    return err
}
defer logger.Close()

logHelper := log.NewHelper(logger)
middlewares := middlewarepkg.DefaultServerMiddlewares(logHelper)
_ = middlewares
```

创建自定义错误并保留 metadata：

```go
err := errorpkg.NewWithMetadata(
    http.StatusBadRequest,
    "INVALID_ARGUMENT",
    "invalid request",
    map[string]string{"field": "name"},
)
_ = err
```

## 目录结构

```text
.
├── app/         # 应用运行环境、响应模型、HTTP 编解码和日志中间件
├── client/      # Kratos HTTP/gRPC 客户端辅助
├── context/     # Kratos context、transport、客户端 IP 和 trace 辅助
├── debug/       # 调试日志 helper
├── docs/        # 文档索引和环境/协作说明
├── error/       # Kratos 错误包装、枚举错误和堆栈工具
├── log/         # zap/kratos 日志实现和 helper
├── middleware/  # 常用 Kratos 中间件
├── pprof/       # pprof 路由注册
├── transport/   # transport 类型读取
└── websocket/   # WebSocket 升级和关闭错误识别
```

## 包说明

| 包 | 导入路径 | 说明 |
| --- | --- | --- |
| [app](app/README.md) | `github.com/ikaiguang/go-kratos-kit/app` | 应用环境、响应编解码、请求解码和日志中间件 |
| [client](client/README.md) | `github.com/ikaiguang/go-kratos-kit/client` | HTTP/gRPC 客户端创建和响应解码 |
| [context](context/README.md) | `github.com/ikaiguang/go-kratos-kit/context` | Kratos transport、客户端 IP、trace context 辅助 |
| [debug](debug/README.md) | `github.com/ikaiguang/go-kratos-kit/debug` | 调试日志 helper |
| [error](error/README.md) | `github.com/ikaiguang/go-kratos-kit/error` | 错误创建、包装、判断、metadata 和堆栈 |
| [log](log/README.md) | `github.com/ikaiguang/go-kratos-kit/log` | 控制台、文件、多路、空日志和异步日志能力 |
| [middleware](middleware/README.md) | `github.com/ikaiguang/go-kratos-kit/middleware` | 默认中间件、限流、恢复、校验、CORS、tracing |
| [pprof](pprof/README.md) | `github.com/ikaiguang/go-kratos-kit/pprof` | 注册标准 pprof HTTP 路由 |
| [transport](transport/README.md) | `github.com/ikaiguang/go-kratos-kit/transport` | 从 context 读取服务 transport kind |
| [websocket](websocket/README.md) | `github.com/ikaiguang/go-kratos-kit/websocket` | WebSocket 连接升级和关闭错误判断 |

## 常用命令

```bash
make init
make generate
make format-protobuf
go test ./...
go vet ./...
```

说明：

- `make init` 会安装 Kratos、protobuf、wire、goimports、golangci-lint 等开发工具。
- `make generate` 目前保留为生成入口，实际 `go generate ./...` 在 Makefile 中处于注释状态。
- Proto 生成和格式化以 `Makefile` 中目标为准，不要手工修改生成的 `*.pb.go`、`*_grpc.pb.go`、`*_http.pb.go`、`*.validate.go` 或 `wire_gen.go`。

## 文档

- [docs/README.md](docs/README.md)：文档索引和阅读建议。
- [README_CODING_STANDARDS.md](README_CODING_STANDARDS.md)：Go 编码规范参考。
- [README_GITFLOW.md](README_GITFLOW.md)：协作流程说明，公开发布前建议检查是否仍包含组织内部流程。
- [AGENTS.md](AGENTS.md)：仓库内 agent 工作规则，适合自动化协作时阅读。

## 安全注意事项

- 不要在配置、日志或 README 示例中暴露账号、Token、密码、连接串、内网地址或私有域名。
- `middleware.NewCORS()` 当前允许 `AllowedOrigins("*")` 且启用 credentials，公开服务使用前应按实际域名收敛跨域策略。
- `context.ClientIP` 会读取代理头，只有在可信网关或代理链路下才应信任 `X-Forwarded-For`、`X-Real-Ip` 或自定义平台头。
- `pprof.RegisterPprof` 会暴露调试端点，生产环境应通过网络隔离、鉴权或单独调试端口限制访问。
- 文件日志会写入本地目录，部署前确认目录权限、磁盘容量和日志保留策略。

## 贡献

提交前建议执行：

```bash
go test ./...
go vet ./...
git diff --check
```

代码变更应遵循 `Service -> Biz -> Data` 分层约束；公共 API、Proto、Wire、配置和生成代码相关变更需要同步检查 README、docs、测试和生成命令。

## Give a star! ⭐

如果您觉得这个项目有趣，或者对您有帮助，请给个 star 吧！

If you think this project is interesting, or helpful to you, please give a star!

## License

本项目使用 [Apache License 2.0](LICENSE)。
