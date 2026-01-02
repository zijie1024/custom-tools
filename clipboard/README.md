<div align="center">
  <h1 align="center">局域网文本/文件传输工具</h1>
  <img src="https://img.shields.io/badge/Backend-Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/Frontend-Vue.js-4FC08D?style=flat-square&logo=vue.js&logoColor=white" alt="Vue" />
  <img src="https://img.shields.io/badge/Downloads-500%2B-orange?style=flat-square" alt="Downloads" />
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS-blue?style=flat-square" alt="Platform" />
</div>


本文将介绍一款自制文本和文件传输工具，可实现局域网内文本/文件传输与共享。支持传输文本，可一键复制、粘贴，文本字数无限制，以缩略形式展示。支持传输文件，文件大小无限制。工作在局域网，含操作校验，安全可靠。

## 👋  前言

在线剪切板工具累计下载量已达 500+，感谢大家的喜爱与支持！同时衷心感谢各位用户在使用过程中提出的宝贵建议——每一条反馈，都是我们改进的动力。

## 💡编写初衷

在平时的学习或者工作过程中，或多或少会碰到如下场景：

1. 在 A 设备复制的一段文字想发送到 B 设备上；
2. 在 A 设备接收的一个文件想发送到 B 设备上。

诚然，现有的通讯软件/传输软件足以满足上述需求，但，仅针对上述两个需求而言，有些大材小用且不够方便。

1. 临时性：无论是文本还是文件，在 B 设备接收后，记录便无需保留。因此，希望记录能够过期自动删除。
2. 可折叠：主要针对文本，当 A 设备发送一大段文字时，B 设备只需能否获取到全部内容就行，而不需要预览或者说不关心全部内容，记录展示的信息能够区分不同记录足矣。屏幕空间有限，应在有限的屏幕内展示尽可能多的记录，直接展示全部内容反而影响查找其他记录。因此，记录应该是缩略的或者可折叠的。
3. 免登录：为了发送一段字数不多的文字或者一个体积不大的一段文件而登录某软件通常是不值得的，麻烦且浪费时间。
4. 体积限制：主要针对文件，通常，通讯软件对于待发送文件的大小是有限制的。
5. 便捷简单：仅为上述两个场景而下载特定软件或者登录特定软件是不值得的。

基于上述场景和需求，就自己编写了一个文本/文件传输工具。

- 支持传输文本，可一键复制、粘贴，文本字数无限制，以缩略形式展示；
- 支持传输文件，文件大小无限制；
- 工作在局域网，含操作校验，安全可靠；
- 可自定义配置，如记录过期时间、文件大小限制；
- 传输工具运行在 Windows/MacOS，处于同一局域网的设备（电脑、手机、平板等）可通过浏览器访问。
- 快速启动与关闭，简单易用。

## 🛠️ 设计与实现

本章将介绍该工具的整体设计思路与关键实现细节，旨在帮助具备一定编程能力的用户理解其内部机制，并为自行开发类似工具提供参考。

### 技术选型

本工具主要面向桌面端用户，支持 Windows（主平台）和 macOS 等操作系统。为便于分发，最终程序需能编译为独立可执行文件（如 .exe）。基于此需求，后端采用 Go 语言：其出色的跨平台编译能力与单文件部署特性非常契合目标场景。

前端界面使用 Vue 3 构建，兼顾开发效率与用户体验。借助 Go 提供的 http.FS 与 embed 机制，可将前端构建产物（如打包后的静态资源）嵌入到 Go 二进制中。通过 gin 框架的 StaticFS 功能挂载这些资源，实现前后端一体化打包，最终生成单一可执行文件。

### 项目结构

```
.
│  main.go
├─bean
│  ├─record
│  └─result
├─config
├─enum
│  ├─data_type
│  ├─file_state
│  └─ws_msg_type
├─handler
│  └─permission_handler
├─router
│  ├─com_router
│  ├─file_router
│  └─ws_router
├─ssl
├─util
│  ├─common_util
│  ├─file_util
│  ├─jwt_util
│  ├─log_util
│  └─net_util
└─web
    └─dist
```

### 工作流程

#### 配置加载

客户端首次访问应用时，向服务端请求文件服务配置。主要是获取文件服务地址（host），用于和文件服务之间建立 socket 连接。

#### 封装 WebSocket

定义消息类型：服务端消息、客户端消息。

```ts
export const WS_MSG_TYPE = {
  CLIENT_HEARTBEAT: 10,
  ...
  SERVER_SEND_CONFIG: 21,
  ...
}
```

封装 WebSocket 工具：

- WebSocket 配置：当前 ws 是否可用 available、主机地址 host 等信息。
- 接收到服务端消息时的回调，用于监听到服务端消息时执行相关逻辑。
- 客户端向服务端发送消息的方法，实际是对 `ws.send()` 的进一步封装，方便调用。

```ts
export interface WsHolder {
  config: WsConfig
  build: (
    host: string,
    onReady: () => any,
    handleServerSendData: (v: any) => any,
    handleServerSendItem: (v: any) => any,
    handleServerRemoveItem: (v: any) => any,
    handleServerRemoveBatchItem: (v: any) => any,
  ) => void
  getRecordList: () => void
  sendText: (text: string) => any
  sendFile: (text: string) => any
  removeRecord: (id: string) => any
  removeBatchRecord: (idList: string[]) => any
}
```

建立 WebSocket 连接。建立服务端消息码与回调方法的映射，建立 WS 连接。config 用于存放工作期间的信息，仅工具内部使用，使用者实际不需要用到。记录回调方法等用于建立 WS 连接的信息是为了重连时使用，不然，直接使用这些信息建立连接即可。

```ts
const build = (
  host: string,
  onReady: () => any,
  handleServerSendData: (v: any) => any,
  handleServerSendItem: (v: any) => any,
  handleServerRemoveItem: (v: any) => any,
  handleServerRemoveBatchItem: (v: any) => any,
) => {
  config.host = host
  config.url =
    (window.location.protocol === 'https:' ? 'wss' : 'ws') + '://' + config.host + '/ws'
  config.onOpen = () => {
    message.success('服务连接成功', 1)
    config.available = true
    onReady()
    checkHeartbeat()
  }
  actions[WS_MSG_TYPE.SERVER_SEND_DATA] = handleServerSendData
  actions[WS_MSG_TYPE.SERVER_SEND_ITEM] = handleServerSendItem
  actions[WS_MSG_TYPE.SERVER_REMOVE_ITEM] = handleServerRemoveItem
  actions[WS_MSG_TYPE.SERVER_REMOVE_BATCH_ITEM] = handleServerRemoveBatchItem
  buildWs()
}
const buildWs = () => {
  ws = new WebSocket(config.url)
  ws.onopen = config.onOpen
  ws.onmessage = ({ data }) => {
    const obj = JSON.parse(data)
    actions[obj.type](obj.data)
  }
  ws.onclose = ws.onerror = () => {
    message.error('服务连接已断开', 1)
    config.available = false
  }
}
```

心跳机制用于维持 WebSocket 连接的活跃状态。当服务端不稳定可能导致连接中断时，心跳既能向服务端证明客户端仍在线，也能让客户端及时感知服务端是否存活。

```ts
const checkHeartbeat = () => {
  heartbeatHandler.heartbeat = false
  clearHeartbeatTimer()
  heartbeatHandler.timer = setTimeout(() => {
    // 发送心跳信息
    sendWsMsg(WS_MSG_TYPE.CLIENT_HEARTBEAT)
    // 等待心跳响应
    heartbeatHandler.respTimer = setTimeout(() => {
      heartbeatHandler.heartbeat ? checkHeartbeat() : wsReconnect()
    }, heartbeatHandler.waitTime)
  })
}
```

当与服务端断开时，自动尝试重建 WebSocket 连接；若重试次数超过设定阈值，则终止重连。

```ts
const wsReconnect = () => {
  config.available = false
  clearHeartbeatTimer()
  clearReconnectInterval()
  let cnt = 0
  reconnectHandler.interval = setInterval(() => {
    cnt++
    if (config.available || cnt > reconnectHandler.retryLimit) {
      clearReconnectInterval()
    } else {
      buildWs()
    }
  }, reconnectHandler.betweenTime)
}
```

如果客户端支持 window.SharedWorker，可以将上述 WS 的创建、心跳检测、重连等工作交由 SharedWorker 线程执行。

#### 文件上传

使用文件哈希作为唯一标识，可通过 SparkMD5 等库实现。为提升计算效率，可采用分段采样策略：从前、中、后各读取部分字节，拼接后计算哈希值。

```ts
const spark = new SparkMD5.ArrayBuffer()
```

预校验阶段，客户端根据文件哈希向服务端查询文件的上传状态，包括未上传、部分上传或已上传。若文件已完整上传，则直接返回成功。

```ts
const data = await preCheck(hash)
```

对于未上传或部分上传的文件：先对文件进行分片处理，根据划分阈值将文件划分为若干块，每个 Worker 负责对一块文件进行分片，划分阈值应根据系统核心数设置。然后，结合服务端提供的已上传分片列表，过滤掉已上传的分片，仅保留尚未上传的部分。最后，通过异步任务池并发上传分片，所有分片上传完成后，通知服务端合并分片。

> 实际在切片时可以直接进行过滤，对于已经上传切片，没必要计算哈希。如何快速判断当前切片是否已上传是待解决的问题，可借鉴布隆过滤器的思想。

服务端接收到上传的分片后，将分片暂存在以文件 Hash 命名的目录下，切片名为切片的编号。当收到合并请求后，对切片进行合并。

#### 分片上传、断点续传、秒传

通过【文件上传】小节的阐述可以知道，本工具实现了 分片上传、断点续传以及秒传。

客户端：计算文件 hash、分片上传文件。文件 hash 的计算较为耗时，可采用多线程完成（Web Workers）。出于减轻服务器压力、避免浏览器卡顿等考虑，可手动限制并发请求数量。对于 HTTP/1.1，浏览器对并发请求的数量限制通常为 6 个，HTTP/2 和 HTTP/3 支持多路复用，消除了传统意义上的并发请求数量限制，但，手动限制并发请求数量仍是有益的。

服务端：暂存上传的分片、合并分片。将上传的分片暂存到临时目录，待全部分片上传完毕后，按照约定顺序将分片合并。

断点续传、秒传：计算完文件 hash 后，先发送请求询问服务器哪些分片已上传，然后仅上传未上传的分片（断点续传）。当文件已上传时，无未上传的分片，可做到秒传。

#### 同步显示

当一个设备发送文本/文件完毕后，希望其他设备能够及时显示记录，有两种可选方案：

- 客户端拉取：客户端定时向服务端发送请求拉取数据（短轮询）。
- 服务端推送：服务端收到新的数据后，主动将数据推送给客户端。

对于客户端拉取，实现简单，服务端每当收到数据请求，便将最新的数据响应给客户端，但是，无论数据是否有更改都会发送请求，每次请求都会返回全部数据，可能会造成不必要的浪费。

对于服务端推送，实现更为复杂，但是，服务端可以实时且细粒度地将数据的修改推送给客户端。服务端推送可采用 WebSocket 实现，WebSocket 是一种全双工通信协议，通过建立持久连接，双方可实时进行数据传输。

本传输工具采用 WebSocket 来实现各设备同步显示。由于某些原因，WS 连接可能会意外断开，为保证连接的稳定性与可靠性，引入心跳检测机制，使用 WebScoket 定时向服务端发送心跳数据包，若发送失败或者服务端无响应，则进行重连操作，为避免无限重连，可设置重连次数限制。

#### 粘贴、复制、拖曳

封装剪切板组件，监听粘贴操作，同时对外提供粘贴、复制的方法，此外支持设置粘贴、复制后的回调。

```ts
const useIClipboard = (
  options: IClipboardOptions = {
    enableGlobalPaste: false,
    afterPaste: (v) => {},
    afterCopy: (v) => {},
  },
) => {...}
```

```ts
document.addEventListener('paste', pasteListener)
```

封装拖曳组件，监听拖曳事件，提供拖曳后的回调。

```ts
const useIDropper = (
  options: IDropperOptions = {
    enableGlobalDrop: false,
    afterDrop: (v) => {},
  },
) => {...}
```

```ts
document.addEventListener('dragover', (e) => e.preventDefault())
document.addEventListener('drop', dropListener)
```

#### HTTPS

本传输工具提供粘贴功能，粘贴功能可通过如下方式实现：

```js
// 方式一（已弃用）
document.execCommand('paste')
// 方式二
navigator.clipboard.readText()
```

粘贴功能需要读取剪切板，涉及用户隐私，目前仅在安全上下文（HTTPS）中可用。所以，为了实现粘贴功能，需要采用 HTTPS。开启 HTTPS 需要两个文件：key 和 crt，key 是密钥，crt 是 TLS 证书。

TLS 证书可分为两类。一类是向权威机构申请的 TLS 证书，这类证书会被浏览器信任。一类是自签名的 TLS 证书，这类证书不被浏览器信任，会弹出警告，如前文所示。权威机构的 TLS 证书通常是收费的，且通常不支持通过 IP地址申请。对于一个简单的本地服务而言，使用自签名的 TLS 证书足矣，尽管浏览器会提示不安全。自签名证书可用 OpenSSL 生成。

对于本传输工具而言，如果不实现粘贴功能的话，完全可以使用 HTTP。

## 📝 TODO

自定义配置：将程序的某些设置抽取出来，可在配置文件中进行配置，比如文件过期时间、文件上传大小限制等。

设备直传：显示所有已连接的设备，可直接选择任意一台设备并向其传输文件，省去文件上传完成后手动点击下载的操作。

房间隔离：可创建房间并设置房间密码，加入房间需验证密码。在房间内发送的文本/文件仅加入房间的设备可见。
