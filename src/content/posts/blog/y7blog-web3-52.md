---
title: 51｜用 CRE 做一个去中心化新闻应用
published: 2026-11-27
pinned: false
draft: false
comment: true
description: 天气数据只是一个数，新闻是一条条的内容——把新闻搬上链，做法有什么不一样？这篇用 CRE 工作流调 Hacker News 的公开 API，把热门新闻取回来、存进 Sepolia 上的消费端合约。从两步取数、字符串共识到“存标题还是存指纹”，把“一条条的数据怎么上链”完整走一遍。
image: https://www.y7img.ccwu.cc/file/1795832313969_y7blog-web3-52-1600.png
tags: [Chainlink, CRE, Hacker News, 智能合约, Web3]
category: Web3
slug: blog/y7blog-web3-52
series: "区块链百科"
seriesOrder: 1
---

你有没有想过，手机上的新闻 App 是怎么知道“现在最热门的新闻是什么”的？

它背后是一个新闻接口：App 每隔一会儿问一次“现在最热门的新闻有哪些”，接口返回一个列表，App 再把它画成你看到的样子。可智能合约是看不到互联网的，它既打不开新闻网站，也调不了新闻接口。想让合约知道“现在最热门的新闻是什么”，数据得有人从链下拿进来，再可信地写上链。

这篇就拿一个完整的例子练手：**用 CRE 工作流调 Hacker News 的公开 API，把热门新闻取回来、存进 Sepolia 上的智能合约。** 前面几篇讲过的东西——Cron 触发器、HTTP 能力、消费端合约——在这里拼成一个真正能用的小应用。天气那篇存的是一个数，这篇存的是一条条的新闻，数据从“一个数”变成“一张列表”，编码、存储和读取的方式都会跟着变。

> 💡 **先说清楚**：这篇是知识科普，不是投资建议。原选题是 Chainlink Functions 的新闻案例，但 Functions 主网已于 2026-06-30 关闭，本篇按接替者 CRE 的写法写，框架冲突处如实说明。CRE 还在快速演进，本文按 2026 年 11 月 28 日核对的官方文档和实测的 API 返回写；如果你照着动手，遇到和本文不一致的地方，以官方文档为准，先在测试网练手。

---

## 一、为什么新闻上链，是个好例子

天气那篇练的是“一个数怎么上链”，新闻这篇练的是“一张列表怎么上链”。只差一个字，做法却有三个地方不一样，值得先讲清楚。

**第一，新闻是字符串，天气是数字。**

温度是 24.3，是个数，能取中位数、能放大 100 倍存进合约。新闻标题是一串文字，没法取中位数，也没法“放大 100 倍”。数字那套共识办法，到了字符串这里就得换一套思路。这是这篇最核心的新东西。

**第二，新闻 API 是两步走，天气 API 是一步到位。**

天气 API 一个请求就返回温度。新闻 API 不是：先请求一次拿到“热门新闻的 ID 列表”，再对每个 ID 各请求一次，才能拿到标题和分数。一个工作流里要发不止一次 HTTP 请求，请求的次数、失败的处理，都要重新想。

**第三，新闻一直在变，而且变得很快。**

天气 10 分钟才更新一次，新闻榜单几分钟就可能换位。触发频率、每次写多少条、旧数据怎么处理，都是天气那篇没遇到过的问题。

这三个特点凑在一起，新闻就成了教“列表数据上链”最合适的例子。学会了它，换成排行榜、活动列表、待办事项，都是同一套路：取列表、定共识、选存储方式、写链。

## 二、整体路线：四步走完

在写代码之前，先把路线画清楚。整个应用一共四步，每一步对应一个前面讲过的概念：

```
Cron 触发器（每 30 分钟一次）
        ↓  ① 调新闻 API（两步走）
HTTP 能力先取热门 ID 列表，再逐条取新闻详情
        ↓  ② 共识：对得上才继续
多个节点各自取数，结果一致才算数；字符串不用中位数
        ↓  ③ 生成签名报告
工作流把新闻编码，DON 共识、签名，生成一份报告
        ↓  ④ 提交给 Forwarder
EVM 写能力把报告交给 KeystoneForwarder 验签
        ↓  ⑤ 回调消费端合约
Forwarder 回调 NewsConsumer 的 onReport，新闻写进合约
```

触发器是 45 篇讲过的 Cron 触发器；调 API 用的是 46 篇讲过的 HTTP 能力；生成报告和写链是 47 篇讲过的 `runtime.report()` + `evmClient.writeReport()`；接数据的合约是 49 篇讲过的消费端合约写法，这篇换成存新闻的 `NewsConsumer`。

所以这篇也不是从零开始，而是把前面几篇的零件组装起来，换一个数据源。组装的时候，最容易出问题的地方还是在零件之间的接口：API 返回的是两步的数据，合约要的是一张列表；标题是字符串，合约存的是哈希。这些接口处的转换，就是这篇要讲细的地方。

## 三、先认识 Hacker News API

Hacker News 是程序员常看的一个新闻聚合站，它的 API 有三个特点，对初学者特别友好。

**第一，公开免费，不用注册、不用密钥。**

不用像 OpenWeatherMap 那样先注册账号、再申请密钥，直接调就能用。官方文档明确写着目前没有速率限制。这对练手来说是最友好的：少一个环节，就少一个出错的地方。

**第二，接口很简单，就两个。**

基础地址是 `https://hacker-news.firebaseio.com/v0/`，两个接口就够用了：

| 接口 | 返回什么 |
|---|---|
| `GET /v0/topstories.json` | 热门新闻的 ID 列表，最多 500 个 |
| `GET /v0/item/<id>.json` | 一条新闻的详情：标题、链接、作者、分数、时间 |

注意：`topstories.json` 返回的只是一串数字（ID），不是新闻本身。想拿到标题，得拿着每个 ID 再请求一次 `item/<id>.json`。这就是前面说的“两步走”。

**第三，实测一下，看看返回长什么样。**

2026 年 11 月 28 日实测，`topstories.json` 返回的是这样一串 ID（前 5 个）：

```
[50672565, 50643158, 50668145, 50657346, 50669765, ...]
```

一共 500 个。再拿第一个 ID 去取详情：

```
https://hacker-news.firebaseio.com/v0/item/50672565.json
```

返回是：

```
{
  "by": "ComputedCamp995",
  "descendants": 22,
  "id": 50672565,
  "score": 91,
  "time": 1795820789,
  "title": "Google's DeepCrossAttention achieves comparable model quality up to 3x faster",
  "type": "story",
  "url": "https://research.google/blog/supercharging-transformer-residual-connections/"
}
```

每个字段的意思：

| 字段 | 意思 |
|---|---|
| `id` | 新闻的编号，全站唯一 |
| `title` | 标题，就是要上链的核心内容 |
| `url` | 新闻原文的链接 |
| `by` | 发帖人的用户名 |
| `score` | 分数，相当于点赞数，越高越热门 |
| `time` | 发布时间，Unix 时间戳（秒数，不是日期字符串） |
| `descendants` | 评论数 |
| `type` | 类型，`story` 是普通新闻 |

提醒两个细节：第一，标题和分数每天都在变，上面这条只是 2026 年 11 月 28 日那个时刻的快照，别拿它去对今天的榜单。第二，不是每条新闻都有 `url`——站内发的提问帖（Ask HN）就没有原文链接，只有标题和正文。写代码的时候，别假设 `url` 一定存在。

除了 `topstories`，这个 API 还有 `newstories.json`（最新）、`beststories.json`（最高分）、`askstories.json`（提问帖），换个接口就能换个榜单，工作流的写法是一样的。

## 四、第一步：工作流里调新闻 API

工作流的骨架和 47 篇的链上计算器一样：`initWorkflow` 注册一个 Cron 处理器，`onCronTrigger` 回调里做正事。配置也类似：

```
{
  "schedule": "0 */30 * * * *",
  "apiBaseUrl": "https://hacker-news.firebaseio.com/v0",
  "topCount": 5,
  "newsConsumerAddress": "0x你的消费端合约地址...",
  "chainSelector": 16015286601757825753
}
```

`schedule` 是 6 段的 Cron 表达式，`0 */30 * * * *` 的意思是每 30 分钟触发一次。为什么是 30 分钟不是 30 秒？新闻榜单虽然变得快，但这个应用是演示性质的，30 分钟更新一次足够让人看清变化；设成 30 秒，每次写链都要 Gas，榜单还没怎么变就重复写了好多次。触发频率要跟着应用的需要走，不是越快越好。

`topCount` 是每次取几条，这里取前 5 条。为什么是 5 条不是 500 条？`topstories.json` 一次返回 500 个 ID，逐条取详情就是 500 次请求，再全写上链，Gas 和时间都受不了。演示取前 5 条就够了，生产上按需要再定。

`chainSelector` 还是 Sepolia 的固定值 `16015286601757825753`，49 篇用过的那个。

取数的函数，分两步写。先取 ID 列表，再逐条取详情，都包在 `runInNodeMode` 里跑：

```
const fetchTopStories = (nodeRuntime: NodeRuntime<Config>) => {
  const httpClient = new HTTPClient()
  const baseUrl = nodeRuntime.config.apiBaseUrl

  // 第一步：取热门 ID 列表
  const listResp = httpClient.sendRequest(nodeRuntime, {
    url: `${baseUrl}/topstories.json`,
    method: "GET" as const,
  }).result()
  const ids = JSON.parse(new TextDecoder().decode(listResp.body))
    .slice(0, nodeRuntime.config.topCount)

  // 第二步：逐条取新闻详情
  const stories = ids.map((id) => {
    const itemResp = httpClient.sendRequest(nodeRuntime, {
      url: `${baseUrl}/item/${id}.json`,
      method: "GET" as const,
    }).result()
    return JSON.parse(new TextDecoder().decode(itemResp.body))
  })

  return stories
}
```

这里有三个地方，初学者经常踩坑，值得一个一个说清楚。

**第一，一次请求拿不到标题列表，别写错了流程。**

天气 API 一个请求就返回温度，新闻 API 得先拿 ID、再拿详情。写工作流的时候，先想清楚“我要发几次请求”，再写代码。只发一次 `topstories.json` 就想拿标题，拿到手的只是一串数字。

**第二，解析要在节点函数里做完，别把原始字符串交给共识。**

50 篇提过这个规矩，新闻这里更重要：`topstories.json` 返回的是一串 ID，`item` 返回的是一整段 JSON，都得先在节点函数里解析成结构再返回。哪个节点调 API 失败了、返回了报错页面，解析那一步就会抛错，这个节点的结果会被共识机制自然地排除掉，不会把一串报错文字当成新闻写上链。

**第三，HTTP 请求有超时限制。**

官方文档写明：HTTP 请求默认 5 秒超时，最长不超过 10 秒。这里一次工作流要发 6 次请求（1 次列表 + 5 次详情），每次都要在 10 秒内返回。Hacker News 的接口平时几百毫秒就返回了，这个限制碰不上；但如果一次取 500 条详情，请求次数太多、时间太长，就容易超时。取几条、发几次请求，写之前先算一算。

## 五、字符串的共识怎么办

天气那篇用的是中位数共识：多个节点各自调 API 拿温度，取中位数，个别节点算错了也不影响结果。新闻这里有个新问题：**标题是字符串，中位数没法对文字算。**

这个问题要分两层想。

**第一层：共识比的是“大家算出来的结果是不是一样”，不一定是取中位数。**

CRE 的共识机制本来就是“多个节点各自算、结果对得上才继续”。温度用中位数，是因为温度是数字，中位数是个方便的办法。标题是字符串，没法取中位数，但共识本身还是能做的：多个节点各自取同一批新闻，算出来的结果一样，就通过；有节点取错了、算出来的不一样，就被排除掉。具体到代码里用哪个聚合器、怎么写，要以 SDK 参考为准——中位数聚合只适用于数字，千万别把它套在字符串上，写文章的人不编函数名，动手的人也别凭记忆写。

**第二层：真正要上链的不是标题本身，而是标题的“指纹”。**

标题长度不定，有的短、有的长，直接把完整标题写上链，Gas 贵得没法算，而且每条长度不一样，合约里也不好存。实际做法通常是：**只存新闻的 ID、标题的哈希和分数**。标题的哈希就是用 keccak256 给标题算一个固定长度的“指纹”——标题变一个字母，指纹就完全不同；标题一样，指纹就一样。以后想验证“链上这条新闻是不是真的”，拿标题重新算一次哈希，对一下就知道了。

所以节点函数返回之前，先把每条新闻处理成三样东西：

| 存什么 | 类型 | 为什么 |
|---|---|---|
| `id` | `uint256` | 新闻的编号，全站唯一，用来定位这条新闻 |
| `titleHash` | `bytes32` | 标题的 keccak256 哈希，固定 32 字节，验证用 |
| `score` | `uint256` | 分数，数字，用来看热度变化 |

标题原文不存上链，存在哪？存在工作流的日志里、或者前端自己再调一次 Hacker News API 就能拿到。链上存的是“哪几条新闻、热度多少、标题指纹是什么”，足够证明“这个榜单在某个时间点确实是这样”，又不用为一堆文字付 Gas。这就是新闻上链最常见的取舍：**链上存证明，不存全文。**

## 六、第二步：消费端合约 NewsConsumer

消费端合约的写法是 49 篇讲过的套路，换成存新闻的结构：

```
contract NewsConsumer is ReceiverTemplate {
  struct Story {
    uint256 id;
    bytes32 titleHash;
    uint256 score;
  }

  Story[] public s_topStories;
  uint256 public s_lastUpdated;

  event NewsUpdated(uint256 updatedAt);

  constructor(address _forwarderAddress) ReceiverTemplate(_forwarderAddress) {}

  function _processReport(bytes calldata report) internal override {
    (
      uint256[] memory ids,
      bytes32[] memory titleHashes,
      uint256[] memory scores,
      uint256 fetchedAt
    ) = abi.decode(report, (uint256[], bytes32[], uint256[], uint256));

    delete s_topStories;
    for (uint256 i = 0; i < ids.length; i++) {
      s_topStories.push(Story(ids[i], titleHashes[i], scores[i]));
    }
    s_lastUpdated = fetchedAt;
    emit NewsUpdated(fetchedAt);
  }
}
```

这个合约有三个地方值得留意。

**第一，`delete s_topStories` 是在清空旧榜单。**

天气合约是把旧温度覆盖掉，新闻合约是把旧榜单整张换掉：每次新报告来了，先清空数组，再把新的 5 条写进去。榜单本来就是“当前最热门的 5 条”，旧的不留着。如果想留历史，得另外加一个“历史记录”的结构，那是下一步的事。

**第二，`titleHash` 是 `bytes32`，不是字符串。**

合约里存的是标题的哈希，不是标题本身。想在合约里直接读到标题是读不到的——读到的是 `0x` 开头的一串哈希。想看标题原文，去 Hacker News 上按 `id` 查，或者拿标题重新算哈希来对照。刚接触的人最容易在这里愣住：“我存的新闻呢，怎么是一串看不懂的字符？”——那串字符就是标题的指纹，设计就是这样的。

**第三，部署的时候构造函数要传 Forwarder 地址。**

和 49 篇一样：模拟用 MockKeystoneForwarder（Sepolia 是 `0x15fC6ae953E024d975e77382eEeC56A9101f9F88`），生产用 KeystoneForwarder（Sepolia 是 `0xF8344CFd5c43616a4366C34E3EEE75af79a74482`）。这两个地址 49 篇核对过，部署之前再核对一次，别搞混。模拟用的和生产用的不是同一个，部署生产前必须换掉。

工作流里写链的代码，和 50 篇的天气工作流是一个套路，也是两步：先把数据编码，再生成报告、提交：

```
const reportData = encodeAbiParameters(
  [
    { type: "uint256[]" },
    { type: "bytes32[]" },
    { type: "uint256[]" },
    { type: "uint256" },
  ],
  [ids, titleHashes, scores, fetchedAt],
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
    receiver: evmConfig.newsConsumerAddress,
    report: reportResponse,
    gasConfig: {
      gasLimit: evmConfig.gasLimit,
    },
  })
  .result()
```

这里最关键的一点，和 50 篇一样：**编码的类型必须和合约里 `abi.decode` 的类型一字不差。** 工作流里写的是 `(uint256[], bytes32[], uint256[], uint256)`，合约里解的也得是 `(uint256[], bytes32[], uint256[], uint256)`，顺序、类型、数组，一个都不能差。改一边的时候，另一边也要跟着改。这个检查点，模拟的时候就能测出来，别等到部署了才发现。

## 七、怎么验证跑通了

合约部署好了、工作流也写好了，怎么知道整条路是通的？按下面三步查：

**第一步，本地模拟跑一遍。**

```
cre workflow simulate --target staging-settings --config config.staging.json main.ts --broadcast
```

不加 `--broadcast`，模拟只在本地算，不真的写链；加了才会把报告发到 Mock Forwarder、再调你的合约。模拟跑通的标志是日志里没有报错，并且 Mock Forwarder 那边收到了报告。

**第二步，去 Sepolia 浏览器上查合约。**

打开你的 `NewsConsumer` 合约页面，看 `s_topStories` 里是不是有了 5 条新闻、`s_lastUpdated` 是不是更新了。再打开 Hacker News 的 `topstories.json` 对一下：合约里第一条的 `id`，是不是就是当前榜单的第一条。两个 ID 对得上，说明从 API 到合约的整条路都通了。

**第三步，验证标题哈希对不对。**

拿榜单上某条新闻的标题，自己算一次 keccak256，再和合约里存的 `titleHash` 对一下。对得上，说明标题从 API 到合约没有被改过；对不上，先查工作流里算哈希的那一步——标题前后是不是多了空格、编码方式是不是和合约约定的一样。

验证的时候顺便想一想：如果这是生产环境，榜单多久更新一次才合理？新闻 App 可能 30 分钟一次就够了，交易相关的榜单可能要更快。更新频率不是技术问题，是成本问题：**每写一次链，都是一笔 Gas。** 48 篇算过这笔账——写链的 Gas 由工作流关联的密钥出，调得越勤，烧得越快。

## 八、费用与部署：两件必须先说清楚的事

写到这里，有两件事必须先说清楚，免得读者照着做的时候踩到意料之外的地方。

**第一，CRE 目前没有公开的按次价格表。**

Chainlink 至今没有公布 CRE 每次执行收多少钱，官方文档里也没有 CRE 的计费页面。能确定、能写进文章的费用事实只有一条：**上链写操作要付 Gas**，这笔 Gas 由工作流关联的密钥出，测试网上用的是从水龙头免费领的 Sepolia ETH。至于 DON 执行本身收不收费、收多少，官方还没公布，本文不编数字。47、48 篇的结论在这里同样适用：别信任何“每次执行约 X LINK”的说法，那都是没来源的。

**第二，部署到生产 DON 需要申请批准，不是人人立即能部署。**

能无批准做的事有三件：在 app.chain.link 开户、装 CLI、用 SDK 写工作流并本地模拟——模拟会真实调用线上 API 和公开的 EVM 链，全流程都能在本地跑通。但要把工作流部署到 DON 上生产运行，需要申请（`cre account access`，或访问 app.chain.link/cre/request-access）。对初学者来说，这意味着：照着这篇能在本地跑通全流程，但上生产要等批准，不能写成“人人立即能部署”。

顺带提一句 CRE 最近的动向：2026 年 11 月 28 日，Chainlink 宣布 CRE 全面支持 Solana，可以读 Solana 的账户状态、监听程序事件；2026 年 11 月 19 日，Chainlink 与瑞银（UBS）宣布用 CRE 在以太坊上为代币化结构性票据做发行与生命周期管理的生产试点。CRE 已经不只是 EVM 的东西，也已经进了机构的生产试点——不过那是机构试点，不是公开产品，初学者先从 Sepolia 测试网练起。

## 九、经常踩的坑

**一次请求想拿到标题列表。**

Hacker News API 是两步走：先拿 ID 列表，再逐条拿详情。只调一次 `topstories.json` 就想拿标题，拿到手的只是一串数字。

**拿中位数共识去算字符串。**

中位数只能对数字算，标题是字符串。共识要放在数字上，或者比“大家算出来的结果是不是一样”；具体用哪个聚合器，以 SDK 参考为准，别凭记忆写函数名。

**把完整标题存上链。**

标题长度不定、Gas 贵，链上存的是 ID + 标题哈希 + 分数，不是标题全文。想看标题原文，去 Hacker News 上按 ID 查。

**有的新闻没有 `url` 字段。**

站内提问帖没有原文链接，写代码的时候别假设 `url` 一定存在，先判断再用。

**`time` 是 Unix 时间戳，不是日期字符串。**

`1795820789` 这样的数字是秒数，显示的时候要先换算成日期，别直接把它当日期显示。

**Cron 表达式写成 5 段。**

CRE 的 Cron 是 6 段（秒、分、时、日、月、周），最短 30 秒。`*/30 * * * *` 是 5 段的 Linux 写法，CRE 里要写成 `0 */30 * * * *`。47 篇讲过这个坑，新闻工作流每 30 分钟一次，正好再检查一遍。

**报告编码类型和合约解码对不上。**

工作流里 `encodeAbiParameters` 写的是 `(uint256[], bytes32[], uint256[], uint256)`，合约里 `abi.decode` 也得是这个顺序和类型。两边差一个，模拟的时候就会失败。改一边的时候，另一边也要跟着改。

**触发太勤，白白烧 Gas。**

榜单 30 分钟更新一次就够了，Cron 设成每 30 秒跑，就是每 30 分钟里有 59 次在重复写同一张榜单。每次写链都要 Gas，练手的时候还好，部署到生产就是真金白银。触发频率跟着数据的更新速度和应用的需要走。

**模拟用的 Forwarder 和生产用的搞混。**

模拟用 MockKeystoneForwarder，生产用 KeystoneForwarder，Sepolia 上是两个不同的地址。部署生产前必须换掉，换错了报告就送不到你的合约。

---

## 总结

- 新闻上链练的是“一张列表怎么上链”：数据从天气那篇的一个数，变成了一条条的新闻，编码、存储和读取的方式都跟着变。
- Hacker News API 公开免费、不用密钥：`topstories.json` 先拿 ID 列表（最多 500 个），再对每个 ID 调 `item/<id>.json` 拿标题、分数、作者和时间，两步走。
- 标题是字符串，中位数共识对它没用：共识要放在数字上，或者比“大家算出来的结果是不是一样”；具体聚合器以 SDK 参考为准，别凭记忆写函数名。
- 链上存证明，不存全文：存新闻 ID、标题的 keccak256 哈希和分数，不存完整标题；想看标题原文，去 Hacker News 上按 ID 查，或者拿标题重算哈希来对照。
- 消费端合约是 49 篇套路的换装版：`NewsConsumer` 继承 `ReceiverTemplate`，`_processReport` 里解码 `(uint256[], bytes32[], uint256[], uint256)`，先清空旧榜单再写入新的 5 条；报告编码的类型必须和合约解码一字不差。
- 部署的时候构造函数传 Forwarder 地址：模拟用 MockKeystoneForwarder、生产用 KeystoneForwarder，Sepolia 地址部署前再核对一次，别搞混。
- 费用与部署有两件必须先说清楚的事：Chainlink 至今没有公布 CRE 的按次价格表，写链的 Gas 由工作流关联的密钥出；部署到生产 DON 需要申请批准，本地模拟不需要批准，全流程都能在本地跑通。
- 容易踩的坑：一次请求想拿标题列表、拿中位数共识算字符串、把完整标题存上链、假设每条新闻都有 `url`、把 Unix 时间戳当日期、Cron 写成 5 段、报告编码和合约解码对不上、触发太勤烧 Gas、模拟与生产的 Forwarder 搞混。

---

## 下一篇是第 52 篇：

[[blog/y7blog-web3-53]]

新闻应用跑通了，下一篇是这个系列的收官篇：从零理解一个 Web3 dApp 是怎么构建出来的。前端、钱包、RPC、合约、Oracle、CRE、外部 API、区块链——把前面 51 篇讲过的零件全部串起来，拼成一张完整的图，再附一张 52 篇的学习路线图。

---

*参考资料：Chainlink CRE 总览（2025-11-04 上线，2026-10-19 更新，2026-11-28 核对，https://docs.chain.link/cre）；Chainlink CRE 入门第二部分：取链下数据（HTTP 能力、runInNodeMode、中位数共识，2026-11-28 核对，https://docs.chain.link/cre/getting-started/part-2-fetching-data-ts）；Chainlink CRE 入门第四部分：写回链上（runtime.report、evmClient.writeReport，CalculatorConsumer Sepolia 地址，2026-11-28 核对，https://docs.chain.link/cre/getting-started/part-4-writing-onchain-ts）；Chainlink CRE 消费端合约开发指南（IReceiver、ReceiverTemplate、模拟与生产 Forwarder 地址，2026-11-28 核对，https://docs.chain.link/cre/guides/workflow/using-evm-client/onchain-write/building-consumer-contracts）；Chainlink Functions → CRE 迁移指南（Functions 主网 2026-06-30 关闭，迁移对照表，2026-11-28 核对，https://docs.chain.link/cre/reference/clf-migration-go）；Chainlink CRE 发布说明（CLI v1.40.0 最新，2026-11-28 核对，https://docs.chain.link/cre/release-notes）；Chainlink CRE 支持 Solana（2026-11-28 发布，https://docs.chain.link/changelog/cre-full-solana-support--onchain-read-and-log-trigger-a1d1e）；Hacker News API 官方文档（topstories.json、item/&lt;id&gt;.json，无密钥、无速率限制声明，https://github.com/HackerNews/API）；Hacker News API 实测（topstories 返回 500 条 ID，50672565 号新闻标题与分数，2026-11-28，https://hacker-news.firebaseio.com/v0/topstories.json）；Chainlink CRE API 交互指南：GET 请求（HTTP 请求默认 5 秒超时、最长 10 秒，2026-11-27 核对，https://docs.chain.link/cre/guides/workflow/using-http-client/get-request-go）。*
