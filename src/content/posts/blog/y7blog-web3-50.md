---
title: 49｜如何创建 CRE 的消费端合约与工作流
published: 2026-11-25
pinned: false
draft: false
comment: true
description: 这篇动手创建一个能接收工作流数据的消费端合约。数据从工作流到链上的完整路线是：工作流先生成一份签过名的报告，交给 Chainlink 的 Forwarder 合约验签，再由它回调你合约里的 onReport。合约怎么写、模拟和生产用的 Forwarder 地址有什么区别、工作流那一头怎么接，照着这篇一步步来就能跑通。
image: https://www.y7img.ccwu.cc/file/1795745119868_y7blog-web3-50-1600.png
tags: [Chainlink, CRE, 智能合约, Solidity, Web3]
category: Web3
slug: blog/y7blog-web3-50
series: "区块链百科"
seriesOrder: 1
---

想象一下，你的工作流已经能在电脑上跑起来了：每 30 秒触发一次，调 API 拿到一个数字，算出结果。但结果只存在工作流的日志里，链上什么都没有。怎么让这个结果真正写进你的智能合约，让别的合约、别的用户都能读到它？

这就是消费端合约要解决的问题。**消费端合约就是你的智能合约里专门负责“接数据”的那一个。** 工作流算完数据，不会直接调用你的合约，而是先把数据打包成一份签过名的报告，交给 Chainlink 的 Forwarder 合约验签，验签通过后由 Forwarder 回调你的合约，把数据交到你手里。这篇就讲这个合约怎么写、工作流那一头怎么接，以及模拟和生产环境有什么区别。

> 💡 **先说清楚**：这篇是知识科普，不是投资建议。CRE 还在快速演进，本文按 2026 年 11 月 27 日核对的官方文档写；如果你照着动手，遇到和本文不一致的地方，以官方文档为准，先在测试网练手。Functions 已经退役，本篇讲的消费端合约是 CRE 的写法，和 Functions 时代的 Consumer 合约不是同一种东西。

---

## 一、先说清楚：CRE 的消费端合约，和 Functions 时代不是一回事

如果你是从 Functions 时代的老教程学过来的，脑子里对“Consumer 合约”会有一个现成的印象，先把这个印象拿出来对照一下，不然很容易把旧写法搬到 CRE 里。

Functions 时代的 Consumer 合约，是**主动发请求**的。你的合约继承 `FunctionsClient`，调用 `sendRequest` 把请求发给 Router，Router 转给 DON，DON 执行完再回调你合约里的 `fulfillRequest` 把结果送回来。整个过程是“合约问、链下答、再回调”，合约是发起方。发请求之前，你还要先开一个 Subscription、往里面充 LINK、把合约加进订阅的白名单，少一步请求都发不出去。

CRE 里这个方向完全反过来了。**合约不再主动发请求，而是被动等数据送上门。** 工作流在链下跑，触发器一到就执行，算完结果生成一份报告，报告经过 DON 共识、签名，再由 Forwarder 合约送到你的合约。你要做的不是发请求，而是写好一个能接报告的合约，告诉工作流“数据写到这个地址”。

|  | Functions 时代的 Consumer | CRE 的消费端合约 |
|---|---|---|
| 谁发起 | 你的合约调 `sendRequest` 主动发请求 | 工作流按触发器自动执行，合约被动接收 |
| 数据怎么回来 | DON 回调你合约的 `fulfillRequest` | Forwarder 回调你合约的 `onReport` |
| 要不要订阅 | 要，先开 Subscription、充 LINK、加白名单 | 不要，CRE 里没有订阅这个概念 |
| 中间经过谁 | Router 合约 | KeystoneForwarder 合约 |
| 费用谁出 | 订阅余额里扣 LINK | 写链的 Gas 由工作流关联的密钥出（48 篇讲过） |
| 合约要继承什么 | `FunctionsClient` | `ReceiverTemplate`（官方推荐）或自己实现 `IReceiver` |

所以如果你在网上搜到一篇标题带“Consumer 合约”的文章，开头就是 `FunctionsClient`、`sendRequest`、`fulfillRequest`，先看一眼日期——那是 Functions 时代的写法，照着它写，在 CRE 里是跑不起来的。CRE 的消费端合约只有一个核心动作：**实现 `onReport`，等 Forwarder 来调你。**

## 二、数据从工作流到链上，要走四步

在动手写代码之前，先把数据走的路线画清楚。这条路线一共四步，每一步都有它的道理：

```
工作流执行，算出结果
        ↓  ① 生成报告
把结果 ABI 编码，打包成一份签过名的报告
        ↓  ② 提交给 Forwarder
EVM 写能力把报告交给 Chainlink 的 KeystoneForwarder 合约
        ↓  ③ Forwarder 验签
Forwarder 检查报告上的签名，确认它真的来自可信的 DON
        ↓  ④ 回调你的合约
验签通过，Forwarder 调用你合约的 onReport，把数据交给你
```

为什么中间要隔一个 Forwarder，不让工作流直接调你的合约？三个原因。

第一，**共识**。工作流不是一台机器在跑，而是一整个 DON 网络，网络里的节点要先对“结果是什么”达成一致，再一起签名。直接调你的合约，就没法保证送上来的数据是整个网络认同的。

第二，**验签**。你的合约收到数据时，怎么知道这份数据真的来自 Chainlink，而不是随便哪个人伪造的？Forwarder 在链上验签，签名不对就直接拒掉，你的合约只需要信任 Forwarder 这一个地址，不用自己去验一堆签名。

第三，**可追溯**。每一份报告都带着工作流的身份信息——哪个工作流、谁是 owner。数据出了问题，能查到是哪一份报告、哪一个工作流写进来的，而不是一笔来历不明的交易。

这条路线还有一个实际的好处：**你的合约不用管工作流内部是怎么算的**。工作流调了几个 API、读了几条链、算了多久，你的合约都不关心，它只关心最后送来的那份报告里装着什么数据。这种“链下算、链上收”的分工，就是 45 篇讲过的 CRE 的基本思路。

## 三、IReceiver：Forwarder 和你的合约约好的接口

Forwarder 要回调你的合约，总得先约好“调哪个函数、传什么参数”。这个约定就是 `IReceiver` 接口：

```
interface IReceiver is IERC165 {
  function onReport(
    bytes calldata metadata,
    bytes calldata report
  ) external;
}
```

只有两个参数，但各有各的用处。

**`report` 是真正的数据。** 工作流算出的结果，经过 ABI 编码之后就装在这里。比如工作流算出一个温度是 26 度，`report` 里装的就是 `int256` 类型的 26。你的合约拿到 `report`，用 `abi.decode` 解出来，就能用了。

**`metadata` 是这份报告的“身份证”。** 它装的是工作流的身份信息，按 `abi.encodePacked` 打包：32 字节的工作流 ID、10 字节的工作流名字、20 字节的工作流 owner 地址，一共 62 字节。你的合约可以用它来判断“这份报告是不是我那个工作流发来的”。

这里有一个经常踩的坑，值得单独拿出来说：**生产环境里 `metadata` 的长度不是 62，而是 64。** 生产用的 KeystoneForwarder 传过来的 `metadata`，在 62 字节身份信息后面还多了 2 个字节，是报告的 `reportId`。如果你在自己的代码里写 `require(metadata.length == 62)`，生产环境会直接 revert，数据永远送不进来。官方的 `ReceiverTemplate` 模板没有写死这个长度，就是为了避开这个坑——自己实现接口的时候，别自己加这个检查。

另外，`IReceiver` 还继承了 `IERC165`。ERC165 是一个“接口声明”标准，你的合约通过它告诉 Forwarder“我支持 IReceiver 接口”。Forwarder 在回调之前会先查一下，确认你的合约确实能接报告，才把数据送过来。

## 四、动手：用 ReceiverTemplate 写第一个消费端合约

接口可以自己从头实现，但官方推荐的做法是继承 `ReceiverTemplate`——一个已经写好的抽象合约模板。它把验签、权限检查这些脏活累活都包了，你只需要实现一个函数：`_processReport`，也就是“拿到数据之后干什么”。

下面是一个最简单的例子：存一个温度值。

```
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

import { ReceiverTemplate } from "./ReceiverTemplate.sol";

contract TemperatureConsumer is ReceiverTemplate {
  int256 public s_currentTemperature;

  event TemperatureUpdated(int256 newTemperature);

  // 构造函数必须传 Forwarder 地址
  constructor(address _forwarderAddress) ReceiverTemplate(_forwarderAddress) {}

  // 只需要实现这一个函数：拿到报告之后干什么
  function _processReport(bytes calldata report) internal override {
    int256 newTemperature = abi.decode(report, (int256));
    s_currentTemperature = newTemperature;
    emit TemperatureUpdated(newTemperature);
  }
}
```

整个合约不到 30 行，真正属于你的业务逻辑只有 `_processReport` 里的三行：解码、存起来、发一个事件。剩下的事情——检查调用者是不是 Forwarder、支持 ERC165、管权限——模板都替你做了。

部署的时候，构造函数要传一个参数：**Forwarder 的地址**。这个地址就是你合约安全的第一道防线：`onReport` 只接受这个地址的调用，别人调了会直接 revert。所以部署之前，先要搞清楚你用的是哪个 Forwarder。

| 环境 | 用哪个 Forwarder | Sepolia 地址 |
|---|---|---|
| 本地模拟 | MockKeystoneForwarder | 0x15fC6ae953E024d975e77382eEeC56A9101f9F88 |
| 生产部署 | KeystoneForwarder | 0xF8344CFd5c43616a4366C34E3EEE75af79a74482 |

这两个地址千万别搞混。模拟的时候传生产地址，模拟调不通；生产的时候传模拟地址，你的合约就只认一个测试用的假 Forwarder，真正的工作流送来的报告会被拒掉。换环境的时候，地址也要跟着换——要么重新部署一个合约实例，要么调 `setForwarderAddress` 把已部署合约的 Forwarder 地址改过来。

部署本身没有特别的讲究，用你顺手的工具就行：Remix、Foundry、Hardhat 都可以。部署者就是合约的 owner，后面加权限检查、改配置，都要这个 owner 身份。

## 五、模拟和生产：同一套代码，两套走法

合约写好了，先别急着部署到生产。CRE 的流程是：**先在本地模拟跑通，再部署**。模拟和生产的走法不一样，主要差在三件事上。

### 1. 模拟用 Mock Forwarder，不提供工作流身份信息

本地模拟的时候，`cre workflow simulate` 会启动一个 MockKeystoneForwarder 来代替真的 Forwarder。它能帮你把“报告能不能送到合约、合约解码对不对”这件事测通，但它**不提供工作流的身份信息**，也就是 `metadata` 里的工作流 ID、owner 这些字段是没有的。

所以模拟的时候，有三件事不能做：

- 不要调 `setExpectedWorkflowId`
- 不要调 `setExpectedAuthor`
- 不要调 `setExpectedWorkflowName`

这三个校验都依赖身份信息，模拟环境给不出来，设了模拟就会失败。等部署到生产、真的 Forwarder 开始传完整身份信息了，再把这些校验加上。

### 2. 模拟默认不广播，加上 --broadcast 才会真的写链

`cre workflow simulate` 默认只在本地算，不往链上发交易。想看报告是不是真的能写进合约，要加 `--broadcast` 参数，模拟才会把报告发到 Mock Forwarder，再由它调你的合约。

### 3. 生产要补上权限校验

部署到生产之后，Forwarder 地址换成真的 KeystoneForwarder，身份信息也完整了，这时候就该把权限校验加上。模板提供了三层，可以按需叠加：

| 校验 | 怎么设 | 适合什么时候 |
|---|---|---|
| 只认这一个工作流 | `setExpectedWorkflowId(0x你的工作流ID...)` | 只有一个工作流会写这个合约，最严格 |
| 只认这个 owner 的工作流 | `setExpectedAuthor(0x你的地址...)` | 同一个 owner 的多个工作流都要写这个合约 |
| 再加工作流名字 | `setExpectedWorkflowName("my_workflow")` | 配合 owner 校验用，单独用不安全 |

注意最后一行：**工作流名字不能单独用**。名字在链上只存了 SHA256 哈希的前 10 个字节，碰撞是可能的；而且名字只在同一个 owner 名下唯一，不同 owner 可以起同一个名字。所以官方的模板里写死了：设名字校验之前，必须先设 owner 校验，不然直接 revert。

这三层是“纵深防御”：Forwarder 地址是第一道，拦住所有非 Chainlink 的调用；工作流 ID 或 owner 是第二道，拦住别的组织的工作流。练手的时候只设第一道就够了，生产环境建议至少再加一道。

## 六、工作流那一头：怎么把报告写到你的合约

合约这头写好了，工作流那一头也要接上线。接线分四步，沿用 46 篇的链上计算器例子——那个例子里已经有一个现成的消费端合约 `CalculatorConsumer`，部署在 Sepolia 上，地址是 `0x95e10BaC2B89aB4D8508ccEC3f08494FcB3D23cb`，专门用来接计算结果。

### 第一步：把消费端合约的地址写进配置

工作流要知道“数据写到哪”，这个地址放在配置文件里。比如 `config.staging.json`：

```
{
  "schedule": "*/30 * * * * *",
  "calculatorConsumerAddress": "0x95e10BaC2B89aB4D8508ccEC3f08494FcB3D23cb",
  "chainSelector": 16015286601757825753
}
```

`chainSelector` 是 Sepolia 的链选择器，固定值 `16015286601757825753`，工作流靠它知道要往哪条链写。

### 第二步：生成绑定

工作流是 Go 写的，合约是 Solidity 写的，中间需要一层“翻译”——绑定（binding）。把消费端合约的 ABI 文件放进项目，跑一条命令就能生成：

```
cre generate-bindings evm
```

这条命令会给每个合约生成两个文件：主绑定和一个 mock 绑定。更方便的是，如果你的报告数据是一个结构体，比如计算结果 `CalculatorResult`，绑定生成器会自动生成一个 `WriteReportFromCalculatorResult` 方法，编码和提交报告的活儿都替你包了。

### 第三步：工作流里生成报告、写报告

工作流的代码里，写链是两步：先生成报告，再提交报告。

```
1. 调 API、读链上数据，算出结果
        ↓
2. 把结果 ABI 编码，生成一份签过名的报告
   runtime.GenerateReport()
        ↓
3. 把报告提交给 Forwarder，Forwarder 再回调你的合约
   evmClient.writeReport()
```

用 TypeScript SDK 写也是一样的流程，只是函数名不同：`runtime.report()` 生成报告，`evmClient.writeReport()` 提交，提交的时候传 `receiver`（你的消费端合约地址）和 `gasConfig`（Gas 上限）。

### 第四步：模拟、验证、部署

跑 `cre workflow simulate --broadcast`，看报告能不能真的写进合约。验证的方法很直接：去 Sepolia 浏览器上查你的消费端合约，看存的值变了没有；或者调合约的读函数，比如 `CalculatorConsumer` 的结果查询，看是不是最新的计算结果。

模拟跑通了，再按 47 篇讲过的流程部署：`cre account access` 申请权限，`cre workflow deploy` 部署到 registry。部署之后，工作流就按 Cron 的节奏自己跑了，每次触发都会把新结果写进你的合约。

```
触发器（Cron 每 30 秒）
        ↓
工作流执行：调 math.js API 取随机数 → 读 Sepolia Storage 合约
        ↓
算出结果，生成签名报告
        ↓
EVM 写能力提交给 KeystoneForwarder
        ↓
Forwarder 验签 → 回调 CalculatorConsumer 的 onReport
        ↓
CalculatorConsumer 解码、存下结果
```

## 七、生产环境要多想一步：重放攻击

合约能收到数据了，生产环境还要再想一步：如果有人把一份合法的报告复制下来，再发一遍，会发生什么？

Forwarder 只验签名，不记“这份报告用过没有”。一份签过名的报告，理论上可以在任何一条认这套签名的链上重发，也可以在同一条链上失败重试之后再发一次。这就带来两种重放风险，官方文档里专门讲了怎么防。

### 跨链重放：同一份报告被发到另一条链

一份报告没有写死“只能发到 Sepolia”，任何人拿到它，都可以拿到另一条也认这个 DON 签名的链上重发。你的合约如果在多条链上都有部署，一份本来要发到 Sepolia 的付款报告，可能被重发到主网的合约上，造成重复付款。

防法是：**工作流在报告里嵌进目标链的 chainSelector，合约收到先核对**。比如报告里装了 `ChainSelector: 16015286601757825753`（Sepolia），合约解码之后先检查这个值是不是自己这条链的，不是就直接 revert。防的是“报告跑错链”，代价是在报告结构里多加一个 `uint64` 字段。

### 同链重放：失败的报告被“复活”

Forwarder 有个设计：一次投递失败了（比如你的 `onReport` revert 了），不会把这份报告标记为“已用”，之后条件恢复了，任何人都可以把同一份报告再提交一次。这本来是为了方便恢复，但也留了一个窗口：你的工作流已经对这次失败做了补救（比如重新算了一份新的发过去），旧报告又被别人重发进来，就会重复执行一次。

防法是：**报告里嵌进这次执行的计划时间戳，合约只接受比上次更新的报告**。工作流用触发器的计划执行时间（Cron 每次触发都有一个确定的时间点），合约存一个“上次接受的时间戳”，新报告的时间戳必须比它大才接受。这样一来，旧报告再怎么重发，时间戳都比不过已经接受过的那份，永远进不来。

这两个防法都不复杂，但都是“不写就没人替你防”的东西。练手的小合约可以先不管，**生产环境里只要报告会触发转钱、改状态这种有实际后果的操作，两个都应该加上**。

还有一种更彻底的架构，是把“接数据”和“业务逻辑”拆成两个合约，也就是官方文档里的**代理模式**：一个逻辑合约只管业务、不知道 Forwarder 的存在，只认代理合约的调用；一个代理合约继承 `ReceiverTemplate`，负责验报告、再把解码后的数据转给逻辑合约。这样业务逻辑可以独立升级、复用，换代理也不用动业务合约。合约复杂到一定程度之后，这个拆法值得考虑；刚开始学，一个合约写完就够了。

## 八、经常踩的坑

**把 Functions 的 Consumer 写法搬过来。**

继承 `FunctionsClient`、写 `sendRequest`、`fulfillRequest`，那是 Functions 时代的。CRE 的消费端合约继承 `ReceiverTemplate`、实现 `_processReport`，等 Forwarder 来调 `onReport`。两个时代的接口不一样，旧代码在 CRE 里跑不起来。

**模拟和生产的 Forwarder 地址搞混。**

模拟用 MockKeystoneForwarder（Sepolia 是 `0x15fC6ae953E024d975e77382eEeC56A9101f9F88`），生产用 KeystoneForwarder（Sepolia 是 `0xF8344CFd5c43616a4366C34E3EEE75af79a74482`）。部署到生产之前，先核对构造函数里传的是哪个；已经部署的合约可以用 `setForwarderAddress` 改，但改之前要确认 owner 身份。

**模拟的时候设了工作流身份校验。**

模拟环境不提供工作流 ID、owner 这些身份信息，`setExpectedWorkflowId`、`setExpectedAuthor`、`setExpectedWorkflowName` 在模拟里设了就会失败。这三个校验是生产环境才加的东西，模拟阶段别碰。

**在代码里写死 metadata 长度是 62。**

生产环境传过来的 `metadata` 是 64 字节，后面 2 个字节是 `reportId`。写 `require(metadata.length == 62)` 会在生产直接 revert。官方模板不检查这个长度，跟着模板走就没事。

**onReport 里写太复杂的逻辑。**

`onReport` 是 Forwarder 在一笔链上交易里调你的函数，Gas 是工作流关联的密钥在出，单笔交易 Gas 上限是 10,000,000（48 篇讲过的配额）。解码、存数、发事件，这类轻活没问题；但如果在里面再调别的合约、做循环、写大量存储，Gas 很容易超，超了整笔投递就失败。重的计算放工作流里做，合约只做“收下、存好”这两件事。

**工作流配置里忘了填消费端合约地址。**

合约部署好了，工作流的 `config.staging.json` 里没填 `calculatorConsumerAddress`，或者填错了地址，报告就会发到一个没人接的地方，或者发到别的合约上。部署工作流之前，先核对配置文件里的地址和链上部署的地址是不是同一个。

**只设工作流名字校验，不设 owner 校验。**

名字只存了哈希的前 10 个字节，而且只在同一个 owner 名下唯一。单独用名字校验，别人起个同名工作流就能绕过。模板也强制要求：设名字之前必须先设 owner。

---

## 总结

- CRE 的消费端合约和 Functions 时代不是一回事：Functions 是合约主动发请求、等 `fulfillRequest` 回调；CRE 是工作流自动执行、Forwarder 回调你合约的 `onReport`，合约被动接收，不用开订阅、不用充 LINK。
- 数据走四步：工作流生成签名报告 → EVM 写能力提交给 KeystoneForwarder → Forwarder 验签 → 回调你合约的 `onReport`。Forwarder 隔在中间，是为了共识、验签和可追溯。
- 约定的接口是 `IReceiver`，核心是 `onReport(metadata, report)`；`report` 是 ABI 编码的业务数据，`metadata` 是工作流的身份信息，生产环境里是 64 字节（62 字节身份 + 2 字节 reportId），别写死 62。
- 动手推荐继承官方的 `ReceiverTemplate`：构造函数传 Forwarder 地址，只实现 `_processReport` 写业务逻辑。Sepolia 模拟用 MockKeystoneForwarder `0x15fC6ae953E024d975e77382eEeC56A9101f9F88`，生产用 KeystoneForwarder `0xF8344CFd5c43616a4366C34E3EEE75af79a74482`。
- 模拟和生产走法不同：模拟不要设工作流 ID、owner、名字校验；生产换上真的 Forwarder 地址之后，再按需加上这三层校验，名字校验必须配合 owner 校验。
- 工作流那一头四步接线：配置文件里填消费端合约地址 → `cre generate-bindings evm` 生成绑定 → 工作流里 `GenerateReport` 生成报告、`writeReport` 提交 → `simulate --broadcast` 验证、再部署。官方的 `CalculatorConsumer` 已经部署在 Sepolia（`0x95e10BaC2B89aB4D8508ccEC3f08494FcB3D23cb`），可以直接拿来练手。
- 生产环境要防重放：报告里嵌 chainSelector 防跨链重放、嵌计划执行时间戳防同链失败重放；只要报告会触发转钱、改状态这类实际后果，两个都加上。
- 容易踩的坑：搬 Functions 旧写法、模拟和生产 Forwarder 地址搞混、模拟时设身份校验、写死 metadata 长度 62、onReport 里写太重逻辑、配置里忘填或填错消费端地址、只用名字做校验。

---

## 下一篇是第 50 篇：

[[blog/y7blog-web3-51]]

消费端合约和工作流都接上线了，下一篇就拿一个完整的例子练手：用 CRE 获取城市天气数据。从调天气 API、到把温度写进合约，再到怎么处理 API 密钥和调用频率，把前面几篇讲过的触发器、能力、配置、消费端合约拼成一个真正能用的小应用。

---

*参考资料：Chainlink CRE 消费端合约开发指南（IReceiver、ReceiverTemplate、模拟与生产 Forwarder 地址、重放防护，2026-11-27 核对，https://docs.chain.link/cre/guides/workflow/using-evm-client/onchain-write/building-consumer-contracts）；Chainlink CRE Forwarder 目录（Sepolia 生产 Forwarder 0xF8344CFd5c43616a4366C34E3EEE75af79a74482、模拟 Mock Forwarder 0x15fC6ae953E024d975e77382eEeC56A9101f9F88，2026-11-27 核对，https://docs.chain.link/cre/guides/workflow/using-evm-client/forwarder-directory-ts）；Chainlink CRE 链上写入指南（TypeScript SDK、runtime.report、evmClient.writeReport，2026-11-27 核对，https://docs.chain.link/cre/guides/workflow/using-evm-client/onchain-write/writing-data-onchain）；Chainlink CRE 入门第四部分：链上写入（CalculatorConsumer 合约 Sepolia 地址 0x95e10BaC2B89aB4D8508ccEC3f08494FcB3D23cb、生成绑定 cre generate-bindings evm，2026-11-27 核对，https://docs.chain.link/cre/getting-started/part-4-writing-onchain-go）；Chainlink CRE EVM 读写能力总览（EVM Write 流程、Forwarder 验签，2026-11-27 核对，https://docs.chain.link/cre/capabilities/evm-read-write）。*
