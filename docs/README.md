# 文档索引

本目录收集项目使用、环境配置和协作相关文档。首次使用建议先读根目录 README，再按需要进入具体包 README 或专题文档。

## 快速入口

| 文档 | 用途 |
| --- | --- |
| [项目 README](../README.md) | 项目介绍、安装、快速开始、功能概览和测试命令 |
| [app](../app/README.md) | 应用环境、响应编解码、请求解码和日志中间件 |
| [client](../client/README.md) | Kratos HTTP/gRPC 客户端辅助 |
| [context](../context/README.md) | Kratos context、transport、客户端 IP 和 trace 辅助 |
| [debug](../debug/README.md) | 调试日志 helper |
| [error](../error/README.md) | 错误创建、包装、判断、metadata 和堆栈 |
| [log](../log/README.md) | 控制台日志、文件日志、多路日志和全局 helper |
| [middleware](../middleware/README.md) | 默认中间件、限流、恢复、校验、CORS 和 tracing |
| [pprof](../pprof/README.md) | Kratos HTTP server pprof 路由注册 |
| [transport](../transport/README.md) | 从 context 读取 transport kind |
| [websocket](../websocket/README.md) | WebSocket 升级和关闭错误判断 |
| [Go 私有包配置](README_GO_PRIVATE.md) | GOPRIVATE 和私有仓库访问说明；公开发布前必须脱敏检查 |
| [子模块](README_SUBMODULE.md) | Git submodule 常用操作 |
| [编码规范](../README_CODING_STANDARDS.md) | Go 编码规范参考 |
| [Git 协作流程](../README_GITFLOW.md) | 分支和协作流程说明；公开发布前建议检查组织内部流程 |
| [Agent 规则](../AGENTS.md) | 自动化协作和仓库约束 |

## 阅读建议

- 只想使用工具包：先读 [项目 README](../README.md)，再读需要导入的包级 README。
- 需要接入 Kratos 服务：重点阅读 `app`、`middleware`、`log`、`error`、`context`。
- 需要排查性能或连接问题：阅读 `pprof`、`transport`、`websocket`。
- 需要维护仓库：阅读 `AGENTS.md`、`.agents/README.md`、编码规范和 Git 协作流程。
- 需要处理私有依赖或 submodule：阅读 `README_GO_PRIVATE.md` 和 `README_SUBMODULE.md`，并先确认内容是否适合当前环境。

## 发布前检查

如果要发布到公开仓库，请检查：

- `docs/README_GO_PRIVATE.md` 是否包含私有域名、账号、Token、密码、内网地址或公司专属流程。
- `README_GITFLOW.md` 是否包含不适合公开的组织流程、邮箱或签名配置。
- 示例配置、日志、错误 metadata 和命令输出是否暴露敏感信息。
- `LICENSE` 是否保持完整，当前仓库提供 Apache License 2.0。
