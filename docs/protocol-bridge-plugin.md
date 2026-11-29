# 协议桥接插件

自 `v3.56.0` 起，网关不再在核心内置 Messages、Responses 和 GenAI 原生协议之间的转换。需要保留这项能力时，请安装独立插件工程：

<https://github.com/ripotala2024/codex-proxy-protocol-bridge>

插件通过官方 Middleware SDK 接入宿主，核心只继续负责路由、认证、上游执行、重试和计费。插件当前覆盖：

- `POST /v1/messages` 与 `POST /v1/responses` 转到 GenAI 上游
- JSON 与 SSE 响应
- 文本、思考载荷、usage、Messages 工具调用和 Responses function call

安装包的宿主兼容范围、构建命令和当前边界以独立工程 README 及包内 `plugin.json` 为准。宿主仓库不再复制协议转换实现，后续 SDK 合同更新只需在独立插件中单独跟进。
