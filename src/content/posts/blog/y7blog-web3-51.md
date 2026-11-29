---
title: 50｜用 CRE 获取城市天气数据
published: 2026-11-26
pinned: false
draft: false
comment: true
description: 天气预报里的温度，怎么才能让智能合约也知道？这篇拿一个完整的例子练手：用 CRE 工作流调 Open-Meteo 的免费天气 API，把东京的实时温度写进 Sepolia 上的消费端合约。从城市名查坐标、调 API、取中位数共识、生成签名报告再到写链，拼成一个真正能用的小应用。
image: https://www.y7img.ccwu.cc/file/1795766738173_y7blog-web3-51-1600.png
tags: [Chainlink, CRE, 天气 API, 智能合约, Web3]
category: Web3
slug: blog/y7blog-web3-51
series: "区块链百科"
seriesOrder: 1
---

你有没有想过，手机天气 App 里那个温度，是怎么跑到智能合约里去的？

天气预报、航班延误险、农业保险、户外活动的链上应用，都需要知道“现在外面多少度”。可智能合约是看不到互联网的，它既不会打开天气网站，也调不了天气 API。数据得有人从链下拿进来，再可信地写上链。

这篇就拿一个完整的例子练手：**用 CRE 工作流调天气 API，把东京的实时温度写进 Sepolia 上的智能合约。** 前面几篇讲过的东西——Cron 触发器、HTTP 能力、消费端合约——在这里拼成一个真正能用的小应用。跑通它，等于把“链下数据上链”这条路从头到尾走了一遍。

> 💡 **先说清楚**：这篇是知识科普，不是投资建议。原选题是 Chainlink Functions 的天气案例，但 Functions 主网已于 2026-06-30 关闭，本篇按接替者 CRE 的写法写，框架冲突处如实说明。CRE 还在快速演进，本文按 2026 年 11 月 27 日核对的官方文档和实测的 API 返回写；如果你照着动手，遇到和本文不一致的地方，以官方文档为准，先在测试网练手。

---

## 一、为什么天气数据上链，是个好例子

先想清楚一件事：为什么偏偏拿天气当例子？因为天气数据有三个特点，正好能把“链下数据上链”的关键问题都暴露出来。

**第一，天气数据一直在变。** 温度、湿度、降雨概率，每时每刻都不一样。合约里存的温度不能是一次性的，得定期更新。这就逼着你要想清楚触发频率：多久取一次才合理？太勤了烧 Gas，太懒了数据过期。

**第二，天气数据来自互联网。** 合约自己拿不到，必须走链下取数、链上验证的路线。这正是 CRE 存在的意义：19 篇讲过，智能合约不能直接访问互联网，Oracle 就是来补这个缺口的。

**第三，天气数据人人都能验证。** 你随时可以打开天气网站，对一下链上存的温度准不准。这种“能对照”的例子，练手的时候最友好——写错了马上能发现。

这三个特点凑在一起，天气就成了教“链下数据上链”最合适的例子。学会了它，换成币价、体育比分、航班状态，都是同一套路：调 API、共识、写链。

## 二、整体路线：四步走完

在写代码之前，先把路线画清楚。整个应用一共四步，每一步对应一个前面讲过的概念：

```
Cron 触发器（每 10 分钟一次）
        ↓  ① 调天气 API
HTTP 能力调 Open-Meteo，多个节点各自取数、取中位数共识
        ↓  ② 生成签名报告
工作流把温度编码，DON 共识、签名，生成一份报告
        ↓  ③ 提交给 Forwarder
EVM 写能力把报告交给 KeystoneForwarder 验签
        ↓  ④ 回调消费端合约
Forwarder 回调 TemperatureConsumer 的 onReport，温度写进合约
```

触发器是 45 篇讲过的 Cron 触发器；调 API 用的是 46 篇讲过的 HTTP 能力；生成报告和写链是 47 篇讲过的 `runtime.report()` + `evmClient.writeReport()`；接数据的合约就是 49 篇写的 `TemperatureConsumer`，一个 `int256` 的温度值、一个 `_processReport` 函数，连代码都不用重写。

所以这篇不是从零开始，而是把前面几篇的零件组装起来。组装的时候，最容易出问题的地方往往不在单个零件，而在零件之间的接口：API 返回的是小数，合约要的是整数；API 认的是经纬度，你手里只有城市名。这些接口处的转换，就是这篇要讲细的地方。

## 三、先选 API：为什么用 Open-Meteo

天气 API 有很多，OpenWeatherMap 最有名，但它要注册、要密钥。练手的第一选择，我选 **Open-Meteo**，原因很简单：**免费、不用注册、不用密钥**。

Open-Meteo 的预报接口长这样：

```
https://api.open-meteo.com/v1/forecast?latitude=35.6895&longitude=139.69171&current=temperature_2m
```

直接在浏览器里打开这个链接就能看到返回，不用登录、不用填密钥。2026 年 11 月 27 日实测，查香港（纬度 22.28、经度 114.15）返回的是：

```
{
  "latitude": 22.319859,
  "longitude": 114.198555,
  "current_units": {
    "time": "iso8601",
    "temperature_2m": "°C"
  },
  "current": {
    "time": "2026-11-27T07:45",
    "temperature_2m": 24.3
  }
}
```

`temperature_2m` 就是离地面 2 米处的气温，单位默认是摄氏度。`current=` 后面可以一次要多个变量，比如 `current=temperature_2m,relative_humidity_2m,weather_code`，一次把温度、湿度、天气状况都拿回来。

|  | Open-Meteo | OpenWeatherMap |
|---|---|---|
| 要不要注册 | 不用 | 要注册账号 |
| 要不要 API 密钥 | 不用 | 要，请求里带 `appid` |
| 免费额度 | 免费，非商业使用 | 免费套餐有调用次数上限 |
| 数据来源 | 各国气象局的数值预报模型汇总 | 自有数据源 |
| 练手适合度 | 直接就能调，最适合第一步 | 适合第二步，练“带密钥的 API 怎么接” |

Open-Meteo 免费给非商业使用，数据按 CC BY 4.0 协议提供。注意一个细节：**它只认经纬度，不认城市名。** 你传 `Tokyo` 过去是查不到的，得先把城市名换成坐标。

换坐标也有现成的免费接口，同一个服务商的 Geocoding API：

```
https://geocoding-api.open-meteo.com/v1/search?name=Tokyo&count=1&language=en&format=json
```

2026 年 11 月 27 日实测返回：

```
{
  "results": [{
    "name": "Tokyo",
    "latitude": 35.6895,
    "longitude": 139.69171,
    "country": "Japan",
    "timezone": "Asia/Tokyo"
  }]
}
```

东京的坐标就是 35.6895、139.69171。城市名只在开发的时候查一次，查到了就把坐标写进工作流的配置文件里，不用每次执行都查一遍——每次执行都查 Geocoding，既多一次请求，又多一个出错的环节。

还有一个小细节值得留意：预报接口返回的 `latitude` 是 22.319859，而我传进去的是 22.28。这不是错了，是 Open-Meteo 把坐标对齐到了它用的预报模型的网格点上。温度值本身不受影响，写代码的时候不用去纠这个小数点。

## 四、第一步：工作流里调天气 API

工作流的骨架和 47 篇的链上计算器一样：`initWorkflow` 注册一个 Cron 处理器，`onCronTrigger` 回调里做正事。配置也类似：

```
{
  "schedule": "0 */10 * * * *",
  "apiUrl": "https://api.open-meteo.com/v1/forecast?latitude=35.6895&longitude=139.69171&current=temperature_2m",
  "temperatureConsumerAddress": "0x你的消费端合约地址...",
  "chainSelector": 16015286601757825753
}
```

`schedule` 是 6 段的 Cron 表达式，`0 */10 * * * *` 的意思是每 10 分钟触发一次。为什么是 10 分钟不是 30 秒？天气数据本身更新就没那么快，Open-Meteo 的当前天气大约 10 分钟刷新一次，算得再勤，拿到的也是同一个数，还白白多花写链的 Gas。触发频率要跟着数据的更新速度走，不是越快越好。

`chainSelector` 还是 Sepolia 的固定值 `16015286601757825753`，49 篇用过的那个。

取数的函数和 47 篇的写法是一个套路，包在 `runInNodeMode` 里跑，多个节点各自调一次 API，再取中位数：

```
const fetchWeather = (nodeRuntime: NodeRuntime<Config>): bigint => {
  const httpClient = new HTTPClient()

  const req = {
    url: nodeRuntime.config.apiUrl,
    method: "GET" as const,
  }

  const resp = httpClient.sendRequest(nodeRuntime, req).result()
  const bodyText = new TextDecoder().decode(resp.body)

  const data = JSON.parse(bodyText)
  const tempCelsius = data.current.temperature_2m

  // 温度是小数（比如 24.3），合约只认整数，先乘 100 再取整
  return BigInt(Math.round(tempCelsius * 100))
}
```

然后在回调里这样调用它：

```
const tempPromise = runtime.runInNodeMode(fetchWeather, consensusMedianAggregation())()
```

这里有三个地方，初学者经常踩坑，值得一个一个说清楚。

**第一，温度是小数，合约只认整数。**

API 返回的 `24.3` 是个带小数点的数，Solidity 的 `int256` 存不了小数。处理办法是先放大再存：24.3 乘以 100 变成 2430，存进合约；读出来的时候再除以 100，得到 24.30°C。放大多少倍是你和合约约好的规矩，写代码和读数据的人必须用同一个倍数，不然读出来的数就错了一百倍。这个“放大再存”的办法在链上很常见，价格预言机返回的价格也是这么处理的。

**第二，解析要在节点函数里做完，别把原始字符串交给共识。**

47 篇提过，返回原始字符串给中位数聚合会报错，因为中位数只能对数字算。天气 API 返回的是一整段 JSON，更得先在 `fetchWeather` 里把 `temperature_2m` 解析出来、转成数字再返回。哪个节点调 API 失败了、返回了报错页面，解析那一步就会抛错，这个节点的结果会被共识机制自然地排除掉，不会把一串报错文字当成温度写上链。

**第三，HTTP 请求有超时限制。**

官方文档写明：HTTP 请求默认 5 秒超时，最长不超过 10 秒。天气 API 平时几百毫秒就返回了，这个限制碰不上；但如果 API 那头变慢了，超过 10 秒请求会直接报错，节点会把这次执行记成失败。写工作流的时候，心里要有这个上限，别指望一个请求能等半分钟。

## 五、第二步：生成报告，写进消费端合约

温度取到了，接下来就是 47 篇和 49 篇讲过的写链两步：生成签名报告，再提交给消费端合约。

消费端合约不用重写，直接用 49 篇的 `TemperatureConsumer`：

```
contract TemperatureConsumer is ReceiverTemplate {
  int256 public s_currentTemperature;

  event TemperatureUpdated(int256 newTemperature);

  constructor(address _forwarderAddress) ReceiverTemplate(_forwarderAddress) {}

  function _processReport(bytes calldata report) internal override {
    int256 newTemperature = abi.decode(report, (int256));
    s_currentTemperature = newTemperature;
    emit TemperatureUpdated(newTemperature);
  }
}
```

部署的时候构造函数传 Forwarder 地址：模拟用 MockKeystoneForwarder（Sepolia 是 `0x15fC6ae953E024d975e77382eEeC56A9101f9F88`），生产用 KeystoneForwarder（Sepolia 是 `0xF8344CFd5c43616a4366C34E3EEE75af79a74482`）。这两个地址 49 篇核对过，部署之前再核对一次，别搞混。

工作流里写链的代码，同样是两步：

```
const reportData = encodeAbiParameters(
  [{ type: "int256" }],
  [tempScaled],
)

const reportResponse = runtime
  .report({
    encodedPayload: hexToBase64(reportData),
    encoderName: "evm",
    signingAlgo: "ecdsa",
    hashingAlgo: "keccak256",
  })
  .result()

const writeReportResult = evmClient
  .writeReport(runtime, {
    receiver: evmConfig.temperatureConsumerAddress,
    report: reportResponse,
    gasConfig: {
      gasLimit: evmConfig.gasLimit,
    },
  })
  .result()
```

这里最关键的一行是 `encodeAbiParameters` 里的类型：**`int256`，必须和合约里 `abi.decode(report, (int256))` 一字不差。** 编码成 `uint256`，合约解码会直接失败；编码成别的结构体，解出来的数也是错的。报告的编码方式和合约的解码方式是同一份约定，两边改一边、另一边没跟着改，数据就送不进去。这个检查点，模拟的时候就能测出来，别等到部署了才发现。

还有一个容易忽略的点：**合约里存的是 2430，不是 24.3。** 去 Sepolia 浏览器上查 `s_currentTemperature`，看到 2430 别以为是写错了——那是放大了 100 倍的 24.30°C。写个前端展示的时候，记得除以 100 再显示，不然用户会看到“东京今天 2430 度”。

## 六、怎么验证跑通了

合约部署好了、工作流也写好了，怎么知道整条路是通的？按下面三步查：

**第一步，本地模拟跑一遍。**

```
cre workflow simulate --target staging-settings --config config.staging.json main.ts --broadcast
```

不加 `--broadcast`，模拟只在本地算，不真的写链；加了才会把报告发到 Mock Forwarder、再调你的合约。模拟跑通的标志是日志里没有报错，并且 Mock Forwarder 那边收到了报告。

**第二步，去 Sepolia 浏览器上查合约。**

打开你的 `TemperatureConsumer` 合约页面，看 `s_currentTemperature` 的值是不是变了。再调一次天气 API，对一下数：比如 API 返回东京 18.6°C，合约里就应该是 1860。两个数对得上（差 100 倍是正常的），说明从 API 到合约的整条路都通了。

**第三步，看更新频率对不对。**

等 10 分钟，看值会不会跟着变。天气本身变化慢，10 分钟内温度可能只动 0.1°C，合约里的值从 1860 变成 1850 这样的小幅变化，就是正常的。值一直不动，先查工作流的日志：是 Cron 没触发，还是 API 调失败了，还是写链那一步被拒了。日志只能用 `runtime.log()`，47 篇讲过，`console.log` 在 WASM 环境里不输出。

验证的时候顺便想一想：如果这是生产环境，温度多久更新一次才合理？航班延误险可能每小时更新一次就够了，农业保险可能一天一次就行。更新频率不是技术问题，是成本问题：**每写一次链，都是一笔 Gas。** 48 篇算过这笔账——写链的 Gas 由工作流关联的密钥出，调得越勤，烧得越快。

## 七、需要密钥的天气 API 怎么办

Open-Meteo 不用密钥，练手很方便。但迟早会遇到要密钥的 API——OpenWeatherMap 要密钥，很多行情 API 也要密钥。密钥的处理，是“调 API”这个话题里最重要的一课，值得单独讲清楚。

**密钥绝不能写进代码里，也不能写进 `config.json`。**

工作流的代码是要编译、部署到 DON 网络上跑的，配置文件也可能进版本管理。密钥一旦写进去，就等于公开了。正确的做法是走 CRE 的密钥机制：`secrets.yaml` 里只声明“有哪些值是机密”，真正的值本地走 `.env` 提供，生产上走 Vault DON 托管。48 篇讲过这个结构，47 篇的工程里也有 `secrets.yaml` 这一层。

**更进一步的要求：密钥连节点运营方都不想给它看到。**

普通的 HTTP 能力，DON 里的节点是能看到请求内容的，密钥会在请求头里出现。如果你调的是付费 API，密钥泄露了，别人能拿你的密钥去调，白花你的钱。CRE 为此准备了 Confidential HTTP 能力：在可信执行环境（TEE）里调 API，密钥只在 TEE 里出现，节点运营方也看不到，还能把返回结果加密。调需要密钥的私有 API，又不想让节点看到密钥，就用这个。

| 办法 | 密钥谁能看到 | 适合什么时候 |
|---|---|---|
| 直接写进代码 / config.json | 所有人，千万别这么干 | 永远不适合 |
| secrets.yaml 声明 + Vault DON 托管 | DON 节点在执行时能看到 | 一般的付费 API |
| Confidential HTTP（TEE） | 只有 TEE 里能看到，节点运营方也看不到 | 密钥很敏感、不想让任何节点看到 |
| x402 按次付费 | 不用密钥，每次调用付一小笔稳定币 | API 支持 x402 的时候 |

x402 是 48 篇提过的一种新模式：API 不用密钥，改成每次调用付一小笔稳定币，比如 Chainlink 官方演示里创建一个价格提醒付 0.01 USDC。CRE 的工作流可以直接调这种 x402 保护的 API。练手阶段用 Open-Meteo 这种免密钥的 API，生产上再根据 API 商的规则选一种——这就是从练手到生产的正常路径。

## 八、经常踩的坑

**小数没放大，直接存进合约。**

温度 24.3，直接 `abi.encode` 一个带小数的数，Solidity 不认。记住：链上没有小数，先乘 100（或 1000，看你约好的精度）再存，读出来再除回去。

**拿城市名直接去调预报接口。**

Open-Meteo 的预报接口只认经纬度，传 `Tokyo` 查不到东西。城市名要先走 Geocoding API 换成坐标，坐标写进配置文件，工作流只调预报接口。

**Cron 表达式写成 5 段。**

CRE 的 Cron 是 6 段（秒、分、时、日、月、周），最短 30 秒。`*/10 * * * *` 是 5 段的 Linux 写法，CRE 里要写成 `0 */10 * * * *`。47 篇讲过这个坑，天气工作流每 10 分钟一次，正好再检查一遍。

**摄氏度和华氏度搞混。**

Open-Meteo 默认返回摄氏度，加 `temperature_unit=fahrenheit` 会返回华氏度。18.6°C 和 65.5°F 是同一个温度，单位搞混了，合约里存的数就全错了。调 API 的时候，先确认返回的单位是什么，`current_units` 里写着呢。

**报告编码类型和合约解码对不上。**

工作流里 `encodeAbiParameters` 写的是 `int256`，合约里 `abi.decode` 也得是 `int256`。两边差一个字母，模拟的时候就会失败。改一边的时候，另一边也要跟着改。

**触发太勤，白白烧 Gas。**

天气 10 分钟才更新一次，Cron 设成每 30 秒跑，就是每 10 分钟里有 19 次在重复写同一个数。每次写链都要 Gas，练手的时候还好，部署到生产就是真金白银。触发频率跟着数据的更新速度走。

**用要密钥的 API，却没配 secrets。**

换成 OpenWeatherMap 这类要密钥的 API，不配 `secrets.yaml`、不走 Vault DON，请求会直接被 API 商拒绝。而且报错未必会明说“密钥不对”，查日志的时候容易往错的方向找。

---

## 总结

- 天气数据是练“链下数据上链”最好的例子：一直在变、来自互联网、人人都能对照验证。跑通它，换成币价、比分、航班状态都是同一套路。
- 选 API 先看要不要密钥：Open-Meteo 免费、免注册、免密钥，最适合练手；OpenWeatherMap 这类要密钥的 API 是第二步，要走 secrets 机制。
- Open-Meteo 只认经纬度不认城市名：城市名先走 Geocoding API 换成坐标（东京是 35.6895、139.69171），坐标写进配置文件，工作流只调预报接口。
- 取数用 HTTP 能力：`runInNodeMode` 包起取数函数，多节点各自调 API、取中位数共识；温度是小数，先在节点函数里解析出来、乘 100 转成整数再返回，别把原始 JSON 字符串交给共识。
- 写链还是两步：`runtime.report()` 生成 DON 签名报告，`evmClient.writeReport()` 提交给 Forwarder，Forwarder 回调 `TemperatureConsumer` 的 `onReport`。报告编码的 `int256` 必须和合约解码一字不差。
- 消费端合约直接复用 49 篇的 `TemperatureConsumer`，模拟用 MockKeystoneForwarder、生产用 KeystoneForwarder，Sepolia 地址部署前再核对一次。
- 触发频率跟着数据更新速度走：天气约 10 分钟更新一次，Cron 设 `0 */10 * * * *` 就够了；每次写链都要 Gas，调太勤就是烧钱。
- 密钥绝不能写进代码或配置文件：走 `secrets.yaml` 声明 + Vault DON 托管；密钥敏感就用 Confidential HTTP（TEE）；API 支持 x402 的话可以按次付费、不用密钥。
- 容易踩的坑：小数没放大直接存、拿城市名调预报接口、Cron 写成 5 段、摄氏华氏搞混、报告编码和合约解码对不上、触发太勤烧 Gas、要密钥的 API 没配 secrets。

---

## 下一篇是第 51 篇：

[[blog/y7blog-web3-52]]

天气数据跑通了，下一篇把同样的套路换到另一个数据源上：用 CRE 做一个去中心化新闻应用。调 Hacker News 的公开 API，把热门新闻取回来、存进智能合约——数据从“一个数”变成“一条条的新闻”，编码、存储和读取的方式都会跟着变。

---

*参考资料：Chainlink CRE HTTP 能力（多节点取数、中位数共识，2026-11-27 核对，https://docs.chain.link/cre/capabilities/http）；Chainlink CRE API 交互指南：GET 请求 Go 版（http.SendRequest、consensus_aggregation 标签、超时默认 5 秒最长 10 秒，2026-11-27 核对，https://docs.chain.link/cre/guides/workflow/using-http-client/get-request-go）；Chainlink CRE API 交互指南总览（GET/POST、报告提交，2026-11-27 核对，https://docs.chain.link/cre/guides/workflow/using-http-client）；@chainlink/cre-sdk 说明（TypeScript 工作流、HTTPClient、consensusMedianAggregation、runInNodeMode、WASM/QuickJS 环境限制，2026-11-27 核对，https://socket.dev/npm/package/@chainlink/cre-sdk）；Open-Meteo 预报 API 文档（免费、免密钥、非商业使用、current=temperature_2m，2026-11-27 实测，https://open-meteo.com/en/docs）；Open-Meteo Geocoding API（城市名查坐标，东京 35.6895、139.69171，2026-11-27 实测，https://geocoding-api.open-meteo.com/v1/search?name=Tokyo&count=1&language=en&format=json）；Open-Meteo 预报接口实测（香港 22.28、114.15 返回 24.3°C，2026-11-27，https://api.open-meteo.com/v1/forecast?latitude=22.28&longitude=114.15&current=temperature_2m）；Chainlink CRE 消费端合约开发指南（IReceiver、ReceiverTemplate、模拟与生产 Forwarder 地址，2026-11-27 核对，https://docs.chain.link/cre/guides/workflow/using-evm-client/onchain-write/building-consumer-contracts）；Chainlink CRE 入门第二部分：取链下数据（HTTP 能力、runInNodeMode、consensusMedianAggregation，2026-11-25 核对，https://docs.chain.link/cre/getting-started/part-2-fetching-data）；Chainlink CRE 入门第四部分：写回链上（CalculatorConsumer 合约、runtime.report、evmClient.writeReport，2026-11-25 核对，https://docs.chain.link/cre/getting-started/part-4-writing-onchain-ts）。*
