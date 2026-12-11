# nim-uts-sdk-demo

网易云信 IM / 独立聊天室 `nim-uts-sdk`（UTS 插件）的 uni-app x 演示工程。一套代码可编译到 Android / iOS / 鸿蒙三端。

> 当前版本：1.0.3-beta2。三端统一使用 `initNIMSDKJson(options): Promise<...>` 初始化；登录支持 `login` 与
> `loginWithProviders`（iOS 的动态 token provider 受桥接限制，需传 `null` 使用静态 token）。

## 功能

- 初始化 `nim-uts-sdk`（`initNIMSDKJson`，Android / iOS / 鸿蒙统一 Promise 形态）
- 登录 / 动态 token 登录（`login` / `loginWithProviders`，iOS 走静态 token 路径）
- 登录 / 登出 / 登录状态监听
- 首页选择 **IM** 或 **Chatroom** 两个入口
- Chatroom：独立聊天室初始化、登录、进入 / 退出聊天室（不依赖 IM 登录）
- Chatroom 会话：收发文本 / 图片 / 音频 / 视频消息，查询历史消息，监听消息和客户端状态
- Chatroom 成员管理：成员查询、角色修改、拉黑、禁言、临时禁言、踢人、按标签查询/禁言，并监听成员事件
- Chatroom 队列管理：queueInit / Offer / Poll / Peek / List / Drop / BatchUpdate，并监听队列事件
- Chatroom 登录信息配置优先、本地缓存兜底；提供“清空本地填写”，公开配置默认留空
- IM 用户、好友、本地会话、消息、群 5 个常用模块接口测试
- 页面底部展示接口调用和查询返回结果
- 页面顶部监听状态区域展示监听回调内容

## 开发者首次配置

拉到代码后，需要自行配置以下内容才能跑通：

### 0. 安装 nim-uts-sdk 插件（必装）

本仓库已将 `uni_modules/nim-uts-sdk` 加入 `.gitignore`，克隆后工程里**没有这个插件**。

请使用 **1.0.3-beta2 及以上**的本地插件版本：该版本包含独立聊天室 API、三端统一的 `initNIMSDKJson` 入口，
以及消息 / 好友等公共方法内部的 `any -> 原生类型` 归一化逻辑（`createTextMessage`、`sendMessage`、
`getMessageList`、`addFriend` 等）。**市场版旧插件没有这些能力**，直接导入会编译失败或出现跨桥类型错误。

把 `uni_modules/nim-uts-sdk` 指向包含上述能力的本地插件目录（软链接或直接拷贝均可）：

```sh
ln -s /path/to/nim-uts-sdk/uni_modules/nim-uts-sdk uni_modules/nim-uts-sdk
# cp -R /path/to/nim-uts-sdk/uni_modules/nim-uts-sdk uni_modules/nim-uts-sdk
```

### 1. 云信账号信息（必填）

公开仓库不提交真实凭据。默认配置文件 `pages/common/demo-config.uts` 中所有字段都为空：

```uts
export const DEMO_APP_CONFIG : DemoAppConfig = {
	appKey: '',
	accountId: '',
	token: '',
	chatroomId: '',
	chatroomNick: ''
}
```

运行时直接在页面的输入框里填写即可。回填顺序是：**先用 `DEMO_APP_CONFIG` 中的非空字段；某个字段为空时，
才读取本机上一次保存的值**。这样临时联调可以直接改 `DEMO_APP_CONFIG`，公开仓库保持为空时则复用本机输入。

Demo 会把五个字段保存在本机 Storage（iOS 使用异步接口，Android / Harmony 使用同步接口），下次打开页面自动回填，
不需要重复填写。Chatroom 初始化页提供“清空本地填写”按钮。也可以临时修改这个文件进行本地调试，
但提交前必须把真实值清空。

> 脱敏说明：公开仓库中的 `DEMO_APP_CONFIG` 必须保持为空；本机缓存只用于 Demo 回填，不会提交到 Git。
> Token 输入框默认按密码显示。本地 Storage 不是加密保险箱，请只使用测试账号，并在共用设备上及时清空。

| 字段 | 说明 |
| --- | --- |
| `appKey` | 在[云信控制台](https://app.netease.im/)创建应用后获取；IM 与 Chatroom 共用 |
| `accountId` | 测试账号的 accid |
| `token` | 对应 accid 的 token |
| `chatroomId` | 独立聊天室 roomId；只在 Chatroom Demo 使用 |
| `chatroomNick` | 进入聊天室时的昵称；留空则使用 accountId |

> ⚠️ 不要提交真实 `appKey / accountId / token`。如果这些值曾被提交到公开仓库，请立即在云信控制台轮换 token，并清理 Git 历史中的旧值。

首页只负责选择 **IM** 或 **Chatroom**：

- IM 页保留原有“先初始化、再登录”的流程，登录后可进入用户 / 好友 / 会话 / 消息 / 群页面。
- Chatroom 页先初始化独立聊天室客户端，再填写账号、Token、roomId 进入聊天室；不依赖 IM 登录。

> iOS 的同步 Storage 桥接在部分 uni-app-x 版本会抛错，Demo 在 iOS 下使用 `uni.setStorage` / `uni.getStorage`
> 异步读写并在页面加载时回填；Android / Harmony 使用同步 Storage。写入发生在输入框内容变化时，不要求先登录成功。

### 2. 模块测试说明

#### IM

从首页进入 **IM**，初始化并登录成功后，可以继续进入以下模块：

| 模块 | 说明 |
| --- | --- |
| 用户 | 获取用户列表、云端获取用户、搜索用户、更新自己资料、用户监听 |
| 好友 | 获取好友列表、按账号获取好友、添加好友、删除好友、好友监听 |
| 本地会话 | 获取会话列表、创建会话、删除会话、置顶会话、本地会话监听 |
| 消息 | 查询消息、创建文本消息、发送消息、消息监听 |
| 群 | 创建群、获取已加入群列表、获取群资料、获取群成员列表、群监听 |

#### Chatroom

从首页进入 **Chatroom**：

1. 填写 appKey，点击“初始化”，通过 `V2NIMChatroomClient.newInstance()` 创建聊天室客户端。客户端、监听器、进房参数统一使用 V2NIM 前缀。
2. 填写账号 ID、Token、聊天室 ID；昵称可空。
3. 点击“进入聊天室”调用独立聊天室 `enter`，点击“退出聊天室”调用 `exit`。
4. 进入成功后可直接打开以下 Chatroom 页面：

| 页面 | 主要 API | 相关事件 |
| --- | --- | --- |
| 收发消息 | `V2NIMChatroomMessageCreator.createTextMessage/createImageMessage/createAudioMessage/createVideoMessage`、`sendMessage`、`getMessageList`、`getMessageListByTag` | `V2NIMChatroomListener.onReceiveMessages/onSendMessage`；`V2NIMChatroomClientListener.onChatroomStatus/onChatroomEntered/onChatroomExited/onChatroomKicked` |
| 成员管理 | `getMemberListByOption`、`getMemberByIds`、`getMemberListByTag`、`getMemberCountByTag`、`updateMemberRole`、`setMemberBlockedStatus`、`setMemberChatBannedStatus`、`setMemberTempChatBanned`、`setTempChatBannedByTag`、`kickMember`、`updateSelfMemberInfo` | `V2NIMChatroomListener.onChatroomMemberEnter/onChatroomMemberExit/onChatroomMemberRoleUpdated/onChatroomMemberInfoUpdated/onChatroomTagsUpdated/onChatroomInfoUpdated/onChatroomChatBannedUpdated/onSelfChatBannedUpdated/onSelfTempChatBannedUpdated` |
| 队列管理 | `queueInit`、`queueOffer`、`queuePoll`、`queuePeek`、`queueList`、`queueDrop`、`queueBatchUpdate` | `V2NIMChatroomQueueListener.onChatroomQueueOffered/onChatroomQueuePolled/onChatroomQueueDropped/onChatroomQueuePartCleared/onChatroomQueueBatchUpdated/onChatroomQueueBatchOffered` |

每个 Chatroom 子页面都会在 `addChatroomListener` / `addQueueListener` 之后把回调事件追加到页面的事件区域，
可以直接对照事件名观察触发顺序。

> 音频 / 视频消息需要设备本地文件路径。Demo 提供路径输入框，便于在不同平台上直接填入相册、文件选择器或录音模块返回的真实路径；图片消息使用 `uni.chooseImage` 选择。

IM 与 Chatroom 共用同一个 appKey；如果当前进程已经用相同 appKey 初始化过 IM，Chatroom 页会复用
已初始化的 SDK，不会重复初始化。

列表类接口拉取成功后，会自动把第一条数据回填到后续操作使用的输入框。例如本地会话页获取会话列表后，会把第一条 `conversationId` 填入“会话 ID”，后续可以直接点击置顶或删除。

### 3. 鸿蒙运行配置（鸿蒙端必填）

`manifest.json` 的 `app-harmony.distribute.signingConfigs` 字段值已留空，需要本机生成：

1. 在 HBuilderX 顶部菜单登录 DCloud 账号。
2. 打开 `manifest.json` → `app-harmony` 配置页，点击"重新生成"调试证书（或直接"运行 → 运行到鸿蒙"，HBuilderX 会自动生成并回填 `certpath / profile / storeFile / keyPassword / storePassword`）。
3. `compatibleSdkVersion` 保持 `"5.0.5(17)"`：云信鸿蒙 SDK `@nimsdk/nim` 要求 `minCompatibleSdkVersion = 17`，低于 17 会报 `00306004 Specification Limit Violation`。
4. `bundleName` 默认 `uni.app.UNI1997414`，如需改成自己的包名，同时要在 AGC 控制台匹配对应证书。

### 4. Android / iOS

- Android：`manifest.json` 的 `app-android` 段用默认配置即可，无需额外证书（debug keystore 由 HBuilderX 自动管理）。如果要实际调用 UTS 插件的原生能力，需要制作并使用**自定义基座**；标准基座只能编译，插件原生依赖不会生效。
- iOS：首次运行需在 HBuilderX 里配置开发者证书 / profile，同样需要使用包含 `nim-uts-sdk` 的自定义基座。

## 运行

在 HBuilderX 中打开本工程：

- 运行 → 运行到 Android / iOS / 鸿蒙

首次运行鸿蒙前，建议清掉旧产物避免 profile 合并冲突：

```sh
rm -rf unpackage/dist/dev/app-harmony
```

### 蒸汽模式（vapor）注意事项

本工程 `manifest.json` 已开启 `uni-app-x.vapor`，并指向本地插件源码（`uni_modules/nim-uts-sdk`）。
蒸汽模式下页面逻辑层是 JS，UTS 插件与页面之间要跨桥，因此页面侧需要遵循下面的约定；本工程已全部按此适配。

#### 1. 页面不能 import 插件导出的枚举对象

`export enum V2NIMXxx {...}` 这类对象在**生产打包 / 自定义基座**下不会进入 uts 代理导出表：

- 运行（dev）模式正常：插件走 uts2js 直接编译，枚举可用；
- 云打包 / 自定义基座会报 `"V2NIMLoginStatus" is not exported by ...uni_modules/nim-uts-sdk?uts-proxy`。

页面侧因此不再 import 任何枚举对象，枚举入参一律传**数字**（数值取自 `utssdk/types/Enum.uts`）：

```uts
const LOGIN_STATUS_LOGINED : number = 1
if (status == LOGIN_STATUS_LOGINED) { /* ... */ }
```

个别接口（如群、好友）的枚举参数已在插件内部做数字归一化，页面直接传数字 / 对象字面量即可，见第 5 节。

#### 2. 初始化：使用 `initNIMSDKJson`

**嵌套在对象字面量里的类实例过桥后会退化成 `UTSJSONObject`**，所以不能把 `SDKOptions` 实例塞进
`initNIMSDK({ options: ... })`：

```uts
// ❌ 运行时可抛：java.lang.ClassCastException: UTSJSONObject cannot be cast to SDKOptions
initNIMSDK({ options: new AndroidSDKOptions(), success: ..., fail: ... })
```

Android / iOS / 鸿蒙三端统一改用 `initNIMSDKJson(options): Promise<NIMResult<UTSJSONObject>>`：
配置走 JSON，结果走 Promise（成功 `code = 200`、`data = null`，失败也 resolve），页面不再传回调参数：

```uts
initNIMSDKJson({ appKey: appkey.value } as UTSJSONObject).then((res) => {
	if (res.code == 200) {
		// 初始化成功
	} else {
		// res.code / res.desc 为失败原因
	}
})
```

字段按平台对齐：Android 用 `AndroidSDKOptions` 字段、鸿蒙用 `HarmonySDKOptions` 字段、
iOS 用当前 `IOSSDKOptions` 已支持的字段（`appKey`、`apnsCername`、`pkCername`、`v2`、`useV1Login`、`enableV2*`）。
iOS 对 `serverConfig` / `mixPushConfig` / `authProvider` 等对象回调类字段以及 `avoidNosAccelerationBuckets`
会明确返回失败，不会静默丢弃。

#### 3. 登录：`login` + JSON option

SDK 已撤回 `loginJson`：Android 的 `login` 实现本身接收 `UTSJSONObject` 并解析数字枚举，
其它端继续接收 typed option。页面统一传对象字面量即可：

```uts
loginService.login(accountId, token, { syncLevel: 0 })
```

动态 token / 第三方回调鉴权用 `loginWithProviders`，provider 必须作为**顶层函数参数**传入：

| 平台 | provider 回调 | 说明 |
| --- | --- | --- |
| Android / 鸿蒙 | 支持 | 传 `tokenProvider` / `loginExtensionProvider`，原生在需要时同步取 token |
| iOS | 不支持 | iOS 桥接层没有回调返回值通道，传非 null provider 会明确返回 `code = 2003`；请传 `null` 走静态 token 登录 |

```uts
// iOS：provider 传 null（静态 token）
loginService.loginWithProviders(accountId, token, { authType: 1, syncLevel: 0 } as UTSJSONObject, null, null)

// Android / 鸿蒙：provider 作为顶层回调
loginService.loginWithProviders(accountId, token, { authType: 1, syncLevel: 0 } as UTSJSONObject, (id: string): string => token, null)
```

#### 4. 消息：公共方法内部做 JSON 归一化

当前 SDK 不再提供 `*Json` 系列，而是把 `sendMessage` / `replyMessage` / `getMessageList` 等公共方法的
入参改为 `any`，插件内部用 `messageFromBridge` / `sendParamsFromBridge` 等函数判断入参是
`UTSJSONObject` 还是原生对象，再逐字段还原：

```uts
const message = new V2NIMMessageCreate().createTextMessage(text)
messageService.sendMessage(message, conversationId, null, null)
messageService.getMessageList({ conversationId, limit: 20 })
```

页面不需要再手动转 `UTSJSONObject`，也不需要区分 Android / 其它端。

#### 5. 群 / 好友：公共方法接收 `any` 并做字段级归一化

群接口当前也已改成 `any`：`teamType`、群成员查询 option、`createTeam` 参数等都可以直接传数字 / 对象字面量，
插件内部会归一化成原生枚举与强类型参数：

```uts
const service = new V2NIMTeamService()
service.createTeam({ teamType: 1, name: 'demo', memberLimit: 100 }, null, null, null)
service.getTeamInfo(teamId, 1)
service.getTeamMemberList(teamId, 1, { limit: 20 })
```

好友接口同理：`addFriend` 的 `params` 已改为 `any`，插件内部会把数字 `addMode` 归一化成原生枚举：

```uts
friendService.addFriend(accountId, { addMode: 2, postscript: 'hi' })
```

#### 6. 其它

- 当前 SDK 的跨桥策略是：`initNIMSDKJson` 单独处理初始化，Message / Friend / Team 等公共方法接收 `any`
  并在插件内做字段级归一化；`loginJson`、`addFriendJson`、消息 `*Json`、群 builder 以及 Setting / Storage 等
  `*Json` 镜像都已移除或不再需要。
- 三端初始化已统一为 `initNIMSDKJson`（Promise），页面不再按平台拼 `SDKOptions`；
  当前平台差异只剩「iOS 不支持 provider 回调」这一处，已在第 3 节说明。
- 若真机遇到枚举入参抛 `ClassCastException`，说明对应接口还没有在插件内做字段级归一化，
  需要在插件侧补 `*FromBridge` / `*FromJson` 转换，而不是在页面侧硬转类型。
- 蒸汽模式下页面自身即可滚动，根节点 `scroll-view` 的 `scroll-y` 属性会告警，可按需改回 `view`。
- 本地运行到 Android App 基座时，HBuilderX 会重新编译页面与 UTS 插件；发行 / 独立安装包需要重新出包，
  仅更新 wgt 不会更新插件原生代码。

## 目录结构

```
.
├── pages/index/index.uvue           # 首页：选择 IM / Chatroom 入口
├── pages/im/im-init.uvue            # IM：初始化 + 登录 + 模块入口
├── pages/chatroom/chatroom-init.uvue    # Chatroom：初始化 + 进入/退出 + 模块入口
├── pages/chatroom/chatroom-message.uvue # Chatroom：文本/图片/音频/视频消息、历史和监听
├── pages/chatroom/chatroom-member.uvue  # Chatroom：成员查询/管理/事件
├── pages/chatroom/chatroom-queue.uvue   # Chatroom：队列操作/事件
├── pages/common/chatroom-session.uts   # Chatroom 跨页面会话状态
├── pages/common/chatroom-toast.uts     # Chatroom 操作结果提示
├── pages/common/demo-config.uts     # 公开配置（默认留空，禁止提交真实凭据）
├── pages/common/demo-sdk-state.uts  # 进程内 SDK 初始化状态，供 IM/Chatroom 共用
├── pages/common/demo-utils.uts      # Demo 公共工具：输入框缓存封装
├── pages/user/user.uvue             # 用户模块常用接口
├── pages/friend/friend.uvue      # 好友模块常用接口
├── pages/local-conversation/     # 本地会话模块常用接口
├── pages/message/message.uvue    # 消息模块常用接口
├── pages/team/team.uvue          # 群模块常用接口
├── uni_modules/nim-uts-sdk/      # 云信 IM UTS 插件（已被 .gitignore 忽略，见上方"安装 nim-uts-sdk 插件"）
│   ├── utssdk/
│   │   ├── app-android/          # Android 桥接
│   │   ├── app-ios/              # iOS 桥接
│   │   ├── app-harmony/          # 鸿蒙桥接
│   │   ├── index.d.ts            # 类型声明
│   │   └── interface.uts         # 跨端接口
│   └── readme.md                 # 插件使用说明（初始化/服务清单/命名差异）
└── manifest.json                 # 工程配置（签名信息需本机生成）
```

## 进一步文档

- 插件初始化与服务清单：见 `uni_modules/nim-uts-sdk/readme.md`
- 云信 IM 客户端 API：https://doc.yunxin.163.com/messaging2/client-apis?platform=client
