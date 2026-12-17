# FeatBit 浏览器客户端（JavaScript 和 TypeScript）

在 Web 应用中使用 [FeatBit](https://github.com/featbit/featbit) 做功能开关、灰度发布、A/B 测试和事件上报。本文适用于 `@featbit/js-client-sdk` 4.4.2。使用 1.x 或 2.x 时请参考[旧版说明](https://github.com/featbit/featbit-js-client-sdk/tree/v2)。

以新版结账页为例，在后台创建布尔开关 `new-checkout`，给 50% 的用户返回 `true`。前端用这个值决定展示哪个页面，在支付成功时上报 `purchase`。同一套代码也能用来逐步放量，比例由后台调整。

## 安装

### 使用本仓库打出的安装包

拿到 `.tgz` 后，在前端项目根目录执行下列命令。请按实际存放位置修改文件路径，团队构建环境也要能访问这个文件。

```bash
npm install ./featbit-js-client-sdk-4.4.2.tgz
```

要从源码打包，在开发机上执行以下命令。`npm pack` 只生成本地文件，不会发布到 npm。

```bash
git clone https://github.com/zoudongxu/featbit-js-client-sdk.git
cd featbit-js-client-sdk
npm ci
npm run build
npm test -- --runInBand
npm run test:package
npm pack --ignore-scripts
```

本仓库保留上游包名，业务代码仍从 `@featbit/js-client-sdk` 导入。直接执行 `npm install @featbit/js-client-sdk` 会从配置的 npm 源下载上游包，无法包含本仓库独有的改动。

## 快速接入

在浏览器端初始化一次，整个应用复用该实例。服务端渲染项目请在进入浏览器后再创建客户端。

先在目标项目和环境里找到[客户端密钥](https://docs.featbit.co/sdk/faq#how-to-get-the-environment-secret)和 [SDK 服务地址](https://docs.featbit.co/sdk/faq#how-to-get-the-sdk-urls)。填服务根地址，SDK 会拼接具体路径。浏览器代码只能使用客户端密钥，切勿包含服务端密钥或管理令牌。

| 参数 | 填写方式 |
| --- | --- |
| `sdkKey` | 当前环境的客户端密钥，测试和生产分开 |
| `user` | 使用稳定、不含敏感信息的用户标识。游客可以使用首次生成后持久保存的匿名标识 |
| `pollingUri` | HTTP 轮询的服务根地址 |
| `eventsUri` | 上报开关评估和业务事件的服务根地址 |
| `new-checkout` | 后台的开关键，区分大小写 |

### 通过 HTTP 轮询分流

下面的示例不建立 WebSocket 长连接。将示例中的域名、密钥和用户标识替换成实际值。把模块放在浏览器端的入口代码中。

```javascript
import { FbClientBuilder, UserBuilder, DataSyncModeEnum } from "@featbit/js-client-sdk";

const user = new UserBuilder("user-1001")
  .name("示例用户")
  .custom("platform", "web")
  .build();

const client = new FbClientBuilder()
  .sdkKey("your_client_sdk_key")
  .user(user)
  .dataSyncMode(DataSyncModeEnum.POLLING)
  .pollingUri("https://evaluation.example.com")
  .pollingInterval(30_000)
  .eventsUri("https://events.example.com")
  .build();

export async function showCheckout() {
  try {
    await client.waitForInitialization();
  } catch (error) {
    console.warn("开关暂未就绪，先使用可用的本地值或默认值", error);
  }
  const enabled = client.boolVariation("new-checkout", false);
  return enabled ? "新版结账页" : "旧版结账页";
}

export function onPaymentSucceeded() {
  client.track("purchase");
}
```

页面需要展示时调用 `showCheckout()`，根据返回值渲染对应界面。支付成功回调中再调用 `onPaymentSucceeded()`，避免在渲染页面或重复收到回调时多记一次。分组由后台规则和用户标识决定，页面无需自行生成随机数。

## 只统计功能使用次数

例如统计录音启动次数，在录音真正启动成功时调用下列函数即可。只发业务事件时，无须先创建功能开关。

```javascript
function onRecordingStarted() {
  client.track("recording_started");
}
```

- **触发次数**按事件数统计。同一用户成功启动三次，业务代码应分别调用三次。但 SDK 会把同一发送批次内用户信息、事件名和数值都相同的记录合并，忽略时间戳差异。连续调用三次可能只发送一条。需要精确统计每次操作时，请与独立业务流水核对。
- **使用人数**按用户标识去重。三次事件使用相同标识时计作一人。按设备分流时，去重结果代表设备或安装，可能与自然人数不同。
- **转化率**需要先定义分母。例如某组 100 人看过结账页，其中 12 人至少支付成功一次，该组按人数计算的转化率为 12%。实验还需要绑定开关和指标，并确认曝光先于转化且落在实验统计窗口内。

`track("purchase")` 默认携带数值 `1`。`track("purchase", 12.5)` 发送一条数值为 12.5 的事件。事件键必须和后台指标使用的键一致。若需要统计金额，请统一金额单位。

事件进入队列后会批量发送。联调时可调用 `await client.flush()` 并在浏览器网络面板检查 `/api/public/insight/track` 请求。一次请求可以包含多条事件，网络请求数不能直接当作触发次数。是否进入实验报表还取决于目标环境、事件键、用户标识和曝光记录。

### 事件收集范围

在线时默认启用事件收集。在 `build()` 前调用 `.disableEvents(true)` 将关闭开关评估和自定义事件收集。离线模式下也不发送事件。

单个开关的 `insightsEnabled` 为 `false` 时，该开关仍可正常读取，但不采集其评估事件。这项设置不影响 `track()`。值为 `true` 或未设置时，仍要遵守客户端的全局开关和离线设置。需要做实验时要同时检查开关曝光和业务事件。

## 读取开关与监听变化

读取操作同步访问本地数据，不会为每次读取单独发请求。开关缺失、值类型不匹配或当前没有可用数据时，方法会返回传入的默认值。

| 数据类型 | 只取值 | 同时查看原因 |
| --- | --- | --- |
| 布尔值 | `boolVariation` | `boolVariationDetail` |
| 字符串 | `stringVariation` | `stringVariationDetail` |
| 数字 | `numberVariation` | `numberVariationDetail` |
| JSON | `jsonVariation` | `jsonVariationDetail` |
| 通用值 | `variation` | `variationDetail` |

```javascript
const result = client.boolVariationDetail("new-checkout", false);
console.log(result.value, result.reason);

function watchCheckout(render) {
  const refresh = () => render(client.boolVariation("new-checkout", false));
  client.on("update:new-checkout", refresh);
  refresh();
  return () => client.off("update:new-checkout", refresh);
}
```

组件挂载时调用 `watchCheckout`，卸载时执行它返回的函数。也可以通过 `client.on("update", keys => console.log(keys))` 监听全部开关。每批变化先发送一次包含所有变化键的 `string[]`，再逐个发送 `update:<开关键>`，回调读取到的是整批更新后的数据。

新增、删除、归档、恢复及值或类型变化都会触发更新。只改元数据、重复归档或过期更新被丢弃时不会触发。切换用户导致缓存内容变化时也可能收到通知。

### 初始化与切换账号

`waitForInitialization()` 成功后返回客户端。要取全部可用开关，调用 `await client.getAllVariations()`。也可提前注册 `client.on("ready", callback)` 监听就绪。

默认初始化等待时间为 5 秒，可用 `startWaitTime` 配置毫秒数。不可恢复的同步错误或超时会使等待失败。超时后同步仍可继续，后续成功响应可使客户端就绪。关闭客户端或切换用户会中止上一次等待。

```javascript
async function switchAccount(accountKey) {
  const next = new UserBuilder(accountKey).custom("platform", "web").build();
  await client.identify(next);
  await client.waitForInitialization();
  return client.boolVariation("new-checkout", false);
}
```

登录、退出或属性变化时传入完整的新用户信息。`keyId` 必须非空，`name` 和 `custom` 属性可选。属性可用于定向规则，也可能进入分析数据。只提供必要的字段。即使标识相同，变更属性也可能选中另一份缓存。

## 推送与轮询

HTTP 轮询默认每 30 秒检查一次。若需要更及时地更新，可以用下面的配置替换快速示例中的客户端构建部分。SDK 默认使用 WebSocket 推送。启动时连接失败转轮询的功能默认关闭，开启时必须提供 `pollingUri`。

```javascript
function createStreamingClient(currentUser) {
  return new FbClientBuilder()
    .sdkKey("your_client_sdk_key")
    .user(currentUser)
    .streamingUri("wss://evaluation.example.com")
    .pollingUri("https://evaluation.example.com")
    .enablePollingFallback(true)
    .eventsUri("https://events.example.com")
    .build();
}
```

应用不再使用客户端时执行 `await client.close()`，以移除定时器、页面监听并释放连接。不要在每次路由切换时关闭应用共用的实例。

## 离线、预置值与缓存

```javascript
import { VariationDataType } from "@featbit/js-client-sdk";

function createOfflineClient(currentUser) {
  return new FbClientBuilder()
    .sdkKey("your_client_sdk_key")
    .user(currentUser)
    .offline(true)
    .bootstrap([{
      id: "new-checkout",
      variation: "false",
      variationType: VariationDataType.boolean
    }])
    .build();
}
```

离线初始化使用缓存或预置值，缺失时回退到读取方法中的默认值。临时断网期间仍能读取已有值，在线模式下连接恢复后继续同步。

内置存储默认使用 `localStorage`。有效的缓存快照优先于预置值，包括空快照或只含归档标记的快照。没有可用缓存且存储为空时才使用 `bootstrap`。远端同名数据会替换预置值。全量响应未包含某个纯本地预置项时，会保留该项。一旦该项被远端值或归档标记替换，后续删除远端值时不会自动恢复预置值。

| 构建器选项 | 默认值 | 作用 |
| --- | --- | --- |
| `maxCachedUsers` | `5` | 保留的用户上下文数量，包含当前用户 |
| `userCacheTtl` | `604800000` | 历史缓存闲置 7 天后过期，单位为毫秒 |
| `fullSyncInterval` | `86400000` | 每 24 小时全量刷新，时间有 ±10% 的随机浮动，单位为毫秒 |

这三项要求使用正安全整数，无效值回退到默认值并通过日志提示。内置缓存按数量和空闲时间限制历史数据，没有按字节限制。自定义存储自行管理缓存。

### 全量同步、删除和归档

- 启动和每次 `identify` 后都请求全量快照，等待时可以读取匹配的本地值。普通重连优先增量同步。只有成功提交全量响应才重置刷新周期。增量响应、HTTP 304 和请求失败都不会清除待刷新状态。
- 推送模式下全量刷新会重建连接并从时间戳零开始，待刷新时每 30 秒重试。轮询模式在下一次计划轮询时刷新。页面重新可见或恢复时也会检查到期时间。推送转轮询共用刷新状态。离线时不创建这些任务，自定义同步器需自行安排刷新。
- 收到 `matchReason: "flag archived"` 后，仅保留键、版本、来源与归档标记，防止旧数据恢复该开关。读取返回默认值，全部开关列表也不再包含该项。接受更新的恢复数据后可以重新使用。
- 全量响应会移除已不存在的远端开关和归档标记。空的全量快照会清除旧远端数据并重置游标。收到归档消息或全量快照前，客户端仍可能读到旧缓存。

## 日志和问题排查

默认日志级别为 `none`。排查时可在 `build()` 前添加 `.logLevel("debug")`，其他可选级别为 `info`、`warn`、`error`。自定义 `ILogger` 的优先级高于 `logLevel`。

```javascript
import { BasicLogger } from "@featbit/js-client-sdk";

const logger = new BasicLogger({ level: "debug", destination: console.log });
const builder = new FbClientBuilder().logger(logger);
// 按快速接入示例补齐密钥、用户与服务地址后再调用 build()。
```

| 现象 | 优先检查 |
| --- | --- |
| 总是旧版页面 | 用户是否命中规则，查看 `boolVariationDetail` 的原因，并核对环境和开关键 |
| 页面刷新后分组变化 | 是否每次都重新生成了标识，是否切换了用户属性或后台规则 |
| 事件已发出，实验没有转化 | 是否先读取实验开关、再上报业务事件，事件键、用户、环境和时间窗口是否一致 |
| 轮询没有请求 | 是否设置 `DataSyncModeEnum.POLLING`，地址是否为服务根地址，浏览器是否拦截跨域请求 |

## 示例与参考

- [浏览器示例](./examples/web-app/demo.html) 使用构建生成的 UMD 文件。运行前先检查示例默认连接的上游演示环境，替换为自己的测试环境配置。
- [React 客户端](https://github.com/featbit/featbit-react-client-sdk) · [官方接入文档](https://docs.featbit.co/getting-started/connect-an-sdk#javascript) · [上游问题反馈](https://github.com/featbit/featbit-js-client-sdk/issues/new)
- [MIT 许可证](./LICENSE)
