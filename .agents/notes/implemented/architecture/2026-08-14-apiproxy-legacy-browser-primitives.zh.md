# Agent Note: 浏览器缺少现代平台原语时 fetch 载体回退

Status: implemented

[English](2026-08-14-apiproxy-legacy-browser-primitives.md) | 中文

## 问题

浏览器 fetch 载体(`packages/host/apiproxy/src/fetch/client.ts`,所有浏览器 RPC 依赖的 `./client` 通道)依赖三个并非在受支持的 LAN-over-HTTP 部署姿态下普遍可用的平台 API:`crypto.randomUUID` 只存在于安全上下文中(HTTPS 或回环),`AbortSignal.timeout` / `AbortSignal.any` 则是 2022/2023 年的引擎能力。在非安全来源或 2023 年前的浏览器上,每次 unary RPC 都会在载体内部失败——`crypto.randomUUID is not a function` 与 `AbortSignal.any is not a function`——拖垮任意功能(提供方目录、Agent 预设,以及任何直接经 `AbstractApiClient` 调用 API 的部分)。

## 决策

载体在引擎提供该原语时保留原生路径,仅在该原语缺失时回退,全部实现位于 `fetch/client.ts` 内部,不新增导出、不新增依赖:

- `randomUuid()` 在 `crypto.randomUUID` 存在时返回其值;否则用 `crypto.getRandomValues`(所有引擎在所有来源上都提供)构造 RFC 4122 v4 UUID。驱动 `AbstractApiClient.mintRpcId`。
- `timeoutSignal(ms)` 在 `AbortSignal.timeout` 存在时返回其值;否则用一次性定时器 abort 的 controller。
- `anySignal(signals)` 在 `AbortSignal.any` 存在时返回其值;否则用先 abort 的来源触发的组合 controller,并采纳该来源的 reason——与原生 API 记载的 first-reason 语义一致。

回退实现与 `dsh-client-connection` 使用的等价客户端辅助(`client/random-uuid.ts`)镜像,贡献同一兼容目标;载体不能 import 它们,因为载体是 connection 包 re-export 的线协议基座,而不是其消费方。

## 曾考虑的替代方案

- **依赖 `core-js` 或其他 polyfill 包**:否决——受维护的 polyfill 能覆盖整个矩阵,但此处每个原语的手写回退只有十行,而且依赖会随基座通道的每个消费方进入浏览器 bundle。
- **复用 `dsh-util/timeout` / connection 辅助**:否决——`util/timeout` 运行在产品的 Node 侧,connection 包是本通道的消费方,向上 import 会颠倒依赖方向。

## 结果

- 2023 年前的引擎与非安全来源(LAN HTTP)部署在原生路径可用时走原生路径,否则走回退,两种路径的 v4 UUID 与 first-reason abort 语义一致。
- 回归测试(`tests/fetch-carrier.spec.ts` 的 legacy-browser fetch carrier)用属性描述符从运行时移除全部三个原语,并证明完整的 unary 往返仍然成功;载体 36/36 测试、仓库 typecheck、lint、build 全部通过。
- 公共 API、线格式与文档化配置均无变化。