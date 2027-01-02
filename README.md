# travel-h5

Vue 3 + Vite + Vant 移动端 H5，核心能力是**行程推荐**与**多模态流式对话**。

## 技术栈

| 类别 | 选型                                        |
| ---- | ------------------------------------------- |
| 框架 | Vue 3.5、Vue Router 4、TypeScript           |
| UI   | Vant 4（自动按需引入）                      |
| 构建 | Vite 8                                      |
| 网络 | Axios（REST）+ 原生 `fetch`（SSE 流式对话） |
| 内容 | marked + DOMPurify（Markdown 渲染）         |

## 快速开始

```bash
npm install
npm run dev      # 开发：默认代理 /api → http://localhost:5000
npm run build    # 类型检查 + 生产构建
npm run preview  # 预览构建产物（无 /api 代理）
```

开发时需本地后端监听 `5000` 端口（见 `vite.config.ts` 中的 `server.proxy`）。**`npm run preview` 只有静态预览，没有挂 `/api` 代理**——预览态请求会 404；联调请用 `npm run dev`，或 Docker/Nginx 反代。`vite.config.ts` **未设** `server.host`（默认只绑 `localhost`）——同网手机打不开本机 dev；真机联调需 `vite --host` / 配 `server.host`，且非 localhost 的 HTTP 下 Geolocation 常被浏览器拦截。

## 分层架构

```
入口 (index.html → main.ts)
  └─ 应用壳 (App.vue：router-view + van-tabbar)
       └─ 页面 Views
            ├─ Chat / Plan 组件
            ├─ Chat / Plan Composables（业务编排）
            └─ API 模块 (auth.ts / travel/*)
                 ├─ HTTP 客户端 (axiosRequest + fetch SSE)
                 │    └─ 后端 /api → :5000
                 └─ 工具层 (auth / clientId / markdown / geo / compress)
```

依赖关系示意：

```mermaid
flowchart TB
  entry[入口 main.ts] --> shell[App.vue 壳]
  shell --> views[Views 页面]
  views --> chatUI[Chat / Plan 组件]
  views --> composables[Chat / Plan Composables]
  views --> api[API 模块]
  chatUI --> composables
  composables --> api
  composables --> utils[工具层]
  api --> http[HTTP 客户端]
  api --> utils
  http --> backend[后端 :5000]
  http --> utils
```

## 目录结构

```
src/
├── main.ts                 # 应用入口
├── App.vue                 # 路由出口 + 底部 TabBar
├── router/index.ts         # 路由定义
├── views/                  # 页面
│   ├── Home.vue            # 推荐入口（表单 → /detail）
│   ├── Chat.vue            # 流式对话（核心）
│   ├── Profile.vue         # 我的
│   ├── Login.vue           # 登录注册
│   ├── Detail.vue          # 行程详情 / 流式生成
│   └── PlanRecords.vue     # 行程记录列表
├── components/
│   ├── chat/               # 对话 UI
│   └── plan/               # 规划加载 / 结果 / 错误态
├── composables/
│   ├── chat/               # 对话业务编排
│   └── plan/               # 规划 SSE 合并、超时、错误分类
├── api/
│   ├── axiosRequest.ts     # Axios 实例与拦截器
│   ├── auth.ts             # 鉴权 API
│   ├── errors.ts           # ApiError / 响应错误映射
│   ├── sse.ts              # SSE JSON 消费
│   └── travel/             # 行程域 API（按能力拆分）
│       ├── index.ts
│       ├── recommend.ts / recommendStream.ts
│       ├── chat.ts / conversations.ts / plans.ts
│       ├── upload.ts / location.ts / types.ts
└── utils/
    ├── auth.ts             # Token 会话
    ├── clientId.ts         # X-Client-Id
    ├── markdown.ts         # Markdown 安全渲染
    ├── imageCompress.ts    # 图片压缩
    ├── geolocation.ts      # 定位
    └── debounce.ts
Dockerfile / nginx.conf     # 静态资源 + /api SSE 反代
```

## 路由与页面

| 路径       | 名称    | 页面        | 职责             | TabBar |
| ---------- | ------- | ----------- | ---------------- | ------ |
| `/`        | home    | Home        | 推荐入口 / 表单  | 显示   |
| `/chat`    | chat    | Chat        | 流式对话（核心） | 显示   |
| `/profile` | profile | Profile     | 用户信息 / 登出  | 显示   |
| `/login`   | login   | Login       | 登录注册         | 隐藏   |
| `/detail`  | detail  | Detail      | 行程详情         | 隐藏   |
| `/plans`   | plans   | PlanRecords | 行程记录列表     | 隐藏   |

`App.vue` 根据 `route.meta.hideTabbar` 控制底部导航显隐；Tab 文案为「首页 / 对话 / 我的」。路由使用 **`createWebHistory`**（`import.meta.env.BASE_URL`），直链 / 刷新依赖 Nginx `try_files … /index.html`（见 Docker 节）；本地 `vite` dev 自带 history fallback。**无路由鉴权守卫**——匿名可用全站；登录为可选增强（合并数据 / 个人页）。

## API 面

### 鉴权 `api/auth.ts`

- `register` / `login` / `fetchMe` / `logout`

请求自动附带当前 `clientId`（与 `X-Client-Id` 同源）。成功时后端 `data` 含：

| 字段 | 说明 |
|------|------|
| `token` / `user` | JWT 与公开用户信息；`persist` 写入 localStorage |
| `mergedConversations` | 本次合并的匿名会话数；`Login.vue` 大于 0 时 toast「登录成功，已同步 N 个会话」（注册合并同文案） |
| `mergedPlans` | 后端同样返回；**前端 `AuthResult` 未声明、UI 未展示**，但规划仍会合并进账号 |

`fetchMe` → `GET /auth/me`；`logout` 调 `POST /auth/logout` 后无论成败都 `clearAuthSession`。`clearAuthSession` **只清** `travel-auth-token` / `travel-auth-user`，**保留** `travel-client-id`（以及可能残留的 `travel-last-conversation-id`），以便登出后匿名身份连续。

### 行程与对话 `api/travel/*`

从 `@/api/travel` 统一导出（`index.ts`）。

**REST（Axios）**

- `fetchPlans` / `fetchPlanDetail` / `deletePlan` — 行程记录
- `fetchConversations` / `fetchConversationDetail` / `updateConversation` / `deleteConversation` — 会话管理（UI 主路径）
- `createConversation` — API 已导出，**新建对话 UI 不调用**（本地清空后首轮 `streamTravelChat` 省略 id，由后端创建）
- `uploadTravelImage` — 图片上传
- `reverseGeocodeLocation(lat, lon)` — `GET /api/travel/location/reverse`；成功形状 `{ lat, lon, city, displayName }`

**规划记录**（`api/travel/plans.ts` → `/travel/plans`）：

| API | 返回 |
|-----|------|
| `fetchPlans` | `PlanSummary[]`：`id` / `city` / `days` / `totalBudget` / `title` / `createdAt` / `updatedAt` |
| `fetchPlanDetail(id)` | `PlanDetail` = Summary + `plan: TravelPlan`；无数据抛错 |
| `deletePlan(id)` | 无 body；成功后列表页本地 filter 掉该项 |

`title` 由后端派生（`{city}行程规划 · {days}天`）。`PlanRecords` 点进详情走 `/detail?id=` → `usePlanLoad` 读 `fetchPlanDetail`（不再 SSE）。生成规划时需带同一 `X-Client-Id`，否则 `done` 可能无 `id`、记录列表为空。

**生成成功不写 `?id=`**：与 Chat 首轮 `done` → `bindConversationId` 写回 `/chat?id=` 不对称——规划页地址栏仍是 `/detail?city&budget&days`。刷新当前页会按参数**再跑一轮 SSE**，不是读已落库记录。已保存的规划只在「规划记录」里点开 `/detail?id=`。`Detail` 只在 `onMounted` 调 `loadPlan`，同一组件实例上改 query 也不会重载。

**规划记录页**（`PlanRecords.vue`）：进页 `fetchPlans`；离开 `onUnmounted` 会 abort 列表请求（避免卸载后 toast）。删除走 `showConfirmDialog` → `deletePlan` → 本地 filter；返回优先 `history.back()`，无历史则 `/`。列表时间列渲染 **`createdAt`**（`YYYY-MM-DD HH:mm`），不是 `updatedAt`；后端列表排序却是 `updated_at DESC`——今日新建时两戳相同看不出差别，若日后有更新路径，展示时间与排序可能分叉。

**会话 PATCH**（`updateConversation` → `PATCH /travel/conversations/:id`）：

| 字段 | 用法 |
|------|------|
| `title?` | 重命名；前端先 trim，空串本地拦截；输入框 `maxlength=40`；后端超长为 `slice(0, 40) + "…"`（落库最长 41 字符） |
| `pinned?` | 置顶 / 取消置顶；`useChatHistory.togglePinConversation` 取反后写回 |

列表：服务端已按 `pinned DESC, updatedAt DESC`；抽屉打开后 `sortConversations` 再排一次（同规则）。摘要含 `preview`（最近消息文本或 `[图片]`），但抽屉 UI **只渲染 `title`**——改 UI 前勿当漏绑。

**SSE（原生 `fetch`）**

- `streamTravelRecommend` → `POST /api/travel/recommend`，经公共 **`consumeSseJson`（`api/sse.ts`）**  
  事件：`stage` / `meta` / `day` / `budget` / `done` / `error`（限流带 `retryAfter`）。`stage` → `connecting` 升为 `waiting_ttft`；若首个可合并事件是 `meta`/`day`/`budget`（跳过 `stage`），则**直接**进 `streaming`（仍会清掉连接计时器）。
- `streamTravelChat` → `POST /api/travel/chat`，**自建 ReadableStream 解析**（**不**走 `api/sse.ts`）  
  按 SSE 回调 `chunk`；可传 `conversationId` 续聊，省略则后端新建并在 `done` 中回传 id。`done.content` 兼容对象 `{ conversationId, content, usage? }` 或纯字符串；仅当尚无 chunk 文本时才用 `content` 回填。

**Chat 流结束但没有 `done`**：`streamTravelChat` 在 reader 结束后仍 `return { content, conversationId }`，**不抛错**。已有 chunk 则保留助手气泡、不 toast；首轮 `conversationId` 仍空，地址栏不写 `?id=`，下一轮会再建会话。规划 `streamTravelRecommend` 相反：无 `done` 当失败（「生成旅游规划失败」）。排障「对话看起来说完了但历史里像新开一条」先看 Network 里 SSE 是否缺 `done`。

**聊天请求可选字段**（`streamTravelChat` / `ChatLocationPayload`）：

| 字段 | 说明 |
|------|------|
| `attachments` | `{ id, type: "image" }[]`，最多 3 |
| `sceneHint` | `spot_sign` / `ticket_itinerary` / `food_menu` |
| `location` | `{ lat, lon, accuracy?, city?, displayName? }`；仅在 `needsUserLocation(text)`，或 **已有附件且** `sceneNeedsLocation(sceneHint)` 时尝试定位后附带 |

`lat`/`lon` 为数字才会被后端接受；`city`/`displayName` 来自前端 `reverseGeocodeLocation`，失败时仍可只传坐标（后端可能再逆地理一次，失败 soft-fail）。

**规划载荷形状**（与后端 `recommendPrompt` / `TravelPlan` 对齐，见 `api/travel/recommend.ts`）：

| 事件 / 字段 | 形状 |
|-------------|------|
| `meta` | `{ city?, days?, totalBudget? }` |
| `day` | `{ day, date, morning, afternoon, evening }`；时段含 `spot` / `duration` / `ticket` / `transportation` / `description` |
| `budget` | `{ accommodation, food, transportation, tickets, other }`（数字） |
| `done` | 完整 `TravelPlan`；可能含 `id`、`tips`、`warnings`；`success === false` 时前端抛错 |

`applyRecommendEvent`（文件 `mergePlanEvent.ts`）：按 `day` 号覆盖同日；`done` 整包替换局部合并结果。

**聊天 `done`**：见上；`usage`（上下文窗口统计）目前未展示。

**上传**：选图时即 `compressImageFile` + `uploadTravelImage`（`addImageFiles`，**不是**点发送才上传）。multipart field `file`（Axios 须去掉默认 `Content-Type`，让浏览器带 boundary）；成功返回 `{ id, url, mime, width?, height? }`。`url` 为后端相对路径 `/api/travel/uploads/files/<id>`，经 Vite/Nginx 同源反代可读；后端对该 GET **无鉴权**且 `Cache-Control` 约一年 immutable。随后 chat 只传 `{ id, type: "image" }`（最多 3）。常见失败文案来自后端：MIME 不符、>5MB、缺 `file`、附件非当前 owner。

**压缩完成前无 pending 行**：「上传中禁用发送」此时不生效。选图后立刻点发送：有文案则本轮 **不带图** 发出去，缩略图随后才出现在输入区；无文案会 toast「请输入问题或添加图片」。`MAX_ATTACHMENTS_PER_SEND=3` 只按当前数组算余量，压缩尚未入列时连点选图可以超过 3 张，后端再拒。等缩略图进入 `uploading`/`ready` 再发。一次选多张会 **串行** `compressImageFile` + `uploadTravelImage`（`for...await`）；任一仍为 `uploading` 就禁用发送，总等待≈各张耗时之和。`uploadTravelImage` 虽支持 `signal`，`addImageFiles` **不传**；离开 Chat / 点掉缩略图都取消不了 in-flight 压缩上传。

### HTTP 客户端 `api/axiosRequest.ts`

- `baseURL: /api`
- REST `timeout: 120000`（120s）
- 请求拦截：注入 `Authorization: Bearer <token>`、`X-Client-Id`
- 成功拦截：**HTTP status 必须 `=== 200`**（其它 2xx 也会当失败），且 body `status` 缺省或为 `ok`
- 失败映射（`ApiError.fromStatus`）：`429`→`rate_limited`；`401`→`auth`；`408`/`504`→`timeout`；`≥500`→`server`；其余 `unknown`（**不**清本地会话）
- Axios 响应拦截器在 HTTP `401` 时额外调用 `clearAuthSession`；SSE 的 `fetch` 路径（chat / recommend）即使拿到 `401`/`auth` 也**不会**清 Token
- 成功分支现有调试残留：`console.log("response", response)`（`axiosRequest.ts`）；联调噪音来源，上线前可删，不影响错误映射

开发代理（`vite.config.ts`）：`/api` → `http://localhost:5000`，`timeout` / `proxyTimeout` 为 `0`，避免长 SSE 被 Vite 掐断。Chat SSE 错误多为原始 `Error`（无 `ApiError.kind`）；规划 SSE 才映射 `RATE_LIMITED` / `PARSE_FAILED`。断网时对话 toast 往往是浏览器原文 `Failed to fetch`，不会改写成规划页的「网络异常…」；`finally` 里助手占位也会变成「抱歉，Failed to fetch」。

## Chat 模块数据流

`Chat.vue` 组装四个 composable：发送走 SSE，会话/历史走 REST。

```mermaid
flowchart TB
  Chat["Chat.vue"] --> Composer[ChatComposer]
  Chat --> MessageList[ChatMessageList]
  Chat --> HistoryDrawer[ChatHistoryDrawer]
  Chat --> Send[useChatSend]
  Chat --> Conversation[useChatConversation]
  Chat --> History[useChatHistory]
  Chat --> Scroll[useChatScroll]

  Composer --> Send
  MessageList --> Conversation
  HistoryDrawer --> History

  Send --> Stream[streamTravelChat SSE]
  Send --> UploadGeo[upload / geo]
  Conversation --> ConvAPI[conversation REST APIs]
  History --> ConvAPI
```

| Composable            | 职责                                          |
| --------------------- | --------------------------------------------- |
| `useChatConversation` | 当前会话绑定、历史消息加载、路由同步          |
| `useChatSend`         | 输入草稿、附件、场景快捷入口、流式发送 / 停止 |
| `useChatHistory`      | 会话列表抽屉、长按菜单、置顶 / 内联重命名 / 删除 |
| `useChatScroll`       | 贴底滚动与用户上滑打断                        |

**会话路由契约**：加载 / 续聊以 `/chat?id=` 为准（`router.replace` 同步）。「新对话」只做本地 `resetToEmptyChat`（清消息、清 query），**不**调 `createConversation`；首条消息省略 `conversationId`，后端创建后经 `done` → `bindConversationId` 写回路由。

**首轮绑定只等 `done`**：`conversationId` 仅从 SSE `done` 取出后 `bindConversationId`。区分两种「中断」：

- **页内停止**（`stopGeneration`）：组件仍挂载，已展示 partial / 用户气泡留在当前页；首轮 id 仍为 `null` 时下一轮发送仍省略 id——后端会再建一个会话（服务端在开流前就可能已落库）。历史抽屉里会看到两条，**当前页仍像同一聊**。
- **离开页面卸载**：`App.vue` 无 `keep-alive`；`onUnmounted` 只 abort，组件状态随卸载销毁。再进无 `?id=` 的 `/chat` 是空会话；只有后端已落库且带 id 才能从历史拉回。勿把「气泡留在内存」套到卸载路径。

续同一条须等 `done` 写回 `?id=`，或从历史点开那条已落库会话。

**TabBar「对话」≠ 新会话**：底栏 `to="/chat"` 会清掉 query `id`，但 `useChatConversation` 对空 id **直接 return**——Chat 若仍挂载，内存里的 `conversationId` / 消息列表不变，后续发送仍续聊旧会话。真正清空：点「新对话」、刷新 `/chat`、或离开 Chat 再进（unmount 后 remount）。`travel-last-conversation-id` 仍只写不读。

**生成中切会话不对称**：抽屉点选其它会话 / 「新对话」在 `sending` 时会 toast「请先停止当前生成」并拒绝；但路由 `/chat?id=` 变化（浏览器前进后退、深链）走 `loadConversation`，会 **`abortSending()`** 再加载目标会话——与离开页面的 unmount abort 同类，不会被抽屉那道闸拦住。

**快切会话竞态**：`loadConversation` 的 `finally` **无条件**把 `loadingHistory` 置 false、并把模块级 AbortController 置空（不像 `PlanRecords` / `usePlanLoad` 按 signal 身份判断）。快切 A→B 时，A 的 `finally` 会提前放开输入；B 的详情返回后整表赋值 `messages`，可能盖掉已插入的用户气泡。顶栏「历史」只在 `sending` 时禁用，加载中仍可再点开会话。排障「切会话后刚发的消息消失」先看这次竞态。

**点选历史不清草稿**：「新对话」会 `clearSendDraft`（输入、附件、`sceneHint`）。从抽屉点选另一会话 **不会** 清草稿，未发送的文字/图片/场景提示会带到目标会话再发。附件 id 属当前 owner 不属会话，对端一般能引用；要空输入请先清附件或点「新对话」。

`useChatSend`：发出后 `thinking=true` 直至首个 chunk；按钮切换为「停止」→ `AbortController.abort()`，**保留已展示 partial**，不弹错误 toast。发送顺序：先插入用户气泡并清空输入/附件 →（可选）`getUserLocation` → 再 `POST /chat`。注意：「停止」（`stopGeneration`）只 `abortStream()`，**不** bump `sendSeq`、**不** `clearSendState`；若仍在「正在获取位置…」，定位 Promise **不会**被取消，定位结束后发现已 abort 则 **本轮不发到后端**，列表会留下无回复的用户气泡（附件也已清空，需重输/重选）。在定位 Promise 结束前 `sending` 仍为 true（`finally` 才清），输入禁用、无法再发——与路由 `abortSending`（立刻 `abortPendingRequest` + `clearSendState`）不对称。

**定位完成后才看 abort**：写 `userLocation` / 失败 toast「未能获取位置…」发生在 `sendSeq` / `controller.signal.aborted` 判断**之前**。失败 toast 另有门闩：仅 `location === null` **且** `attachments.length === 0` 才弹出；本轮有附件时定位失败静默。定位阶段点「停止」、或路由 `/chat?id=` 变化触发 `abortSending`，仍可能随后出现定位芯片或失败 toast。路由 abort 走 `clearSendState`，只清 `sending`/`thinking`，**不清 `locating`**——切到目标会话后，旧定位结束前仍可能显示「正在获取位置…」。**定位中离开 Chat** 同样不取消 `getUserLocation`；失败 toast 在 abort 判断前弹出，因此回到首页/「我的」后仍可能冒出「未能获取位置…」（成功路径主要暖内存 `cached`，对已卸载 UI 无芯片效果）。

对话 SSE **没有**规划页那套 12s 连接 / 总时长超时——首包前后端还可能落库与 `prepareChatContext`（摘要），前端只显示「AI 正在思考中」；需要上限只能靠「停止」或离开页面 abort。无文案但有 ready 附件也可发；Composer **Enter**（非 Shift）触发发送——`ChatComposer` 用 `@keydown.enter.exact.prevent`，**未**判断 `event.isComposing`；中文 IME 确认候选词时可能误发送，或单独 Enter 被 `preventDefault` 吞掉（`canSend` 为 false 时仍 prevent、只是不 `emit('send')`）。Shift+Enter 仍可换行。助手 Markdown 更新另经 rAF 合并（与滚动 rAF 独立）。

**空流 / 失败占位**：`finally` 里若本轮未产生助手气泡且非用户 abort，仍会 `upsertAssistant` 一条占位——有 `failMessage` 则「抱歉，{msg}」，否则「暂时没有生成内容，请稍后再试。」；abort 不弹 toast、不补这条占位。

**流中途 `error` 且已有 chunk**：`chat.ts` 遇到 `type: "error"` 会 `throw`；`useChatSend` catch 后 toast 后端文案。若此前 `onChunk` 已 `upsertAssistant`（`assistantId !== null`），`finally` **不会**改写成「抱歉，…」，半截气泡保留。占位只发生在本轮还没有任何助手气泡时；勿把「说到一半失败留下半截」误判成用户 abort。

**离开 Chat 页**：`Chat.vue` `onUnmounted` 会调用 `abortPendingRequest` + `abortLoadRequest`（并 `disposeScroll` / `disposeHistory`）。正在流式生成时直接返回/切路由 = 中止 SSE。组件无 `keep-alive`，卸载后 UI 状态清空——再进无 id 的 `/chat` 看不到刚才的 partial；是否与后端落库对齐取决于服务端 abort 语义（见后端 README）。页内「停止」才会把 partial 留在当前页。

无效 `/chat?id=`（详情 404/失败）：toast 后 `resetToEmptyChat`（清消息与路由 id）。

`useChatScroll`（`composables/chat/useChatScroll.ts`）：距底 ≤ `BOTTOM_THRESHOLD`（80px）视为贴底并置 `stickToBottom`；用户上滑后内容更新不再自动滚。流式 chunk 经 `requestAnimationFrame` 合并为一帧最多滚一次；`scrollTop` 即时赋值（避免 `smooth` 排队误判），并在下一帧再贴一次以适配 Markdown 布局结算。强制滚底传 `{ force: true }`（如切会话）。

**`listRef` 契约**：滚动容器必须把 composable 返回的 `listRef` 绑到 DOM（`ref="listRef"` 且从 `useChatScroll()` 解构出同名变量）。**现状缺口**：`Chat.vue` 模板有 `ref="listRef"`，但 script 解构漏了 `listRef` → composable 内恒为 `null`，贴底 / 滚动监听静默失效。修滚动问题先查这处接线。

历史抽屉交互（`useChatHistory`）：长按 **`LONG_PRESS_MS = 480`** 弹出菜单 → 置顶、重命名、删除；长按后约 350ms 内吞掉合成 click，避免误进会话。菜单 UI 是 `ChatContextMenu`：**`Teleport` 到 `body`**（非 scoped 样式），避免被抽屉 `overflow` 裁切；点遮罩关闭。重命名为行内输入：**Enter 或 blur 提交** / Esc 取消；删除当前会话会重置到空聊并清路由。流式 **`sending` 中**点选其它会话或点「新对话」都会 toast「请先停止当前生成」并拒绝；顶栏「历史」按钮亦 `:disabled="sending"`（路由 `id` 变化仍会 abort，见上）。`travel-last-conversation-id` 仅在绑定/清空时 **写入或删除**，进页**不会** `getItem` 自动恢复——恢复靠 `/chat?id=` 或历史抽屉点选。列表 `fetchConversations` **不**传 AbortSignal（与规划记录页离开即 abort 相反）；关抽屉或离开 Chat 后仍可能 toast「加载历史失败」，连点打开可能用旧响应盖新列表。

## 行程规划模块

`Home.vue` 校验表单后跳转 `/detail?city&budget&days`；`Detail.vue` 通过 `usePlanLoad` 拉流或读历史。

```mermaid
flowchart LR
  Home[Home 表单] -->|query| Detail[Detail.vue]
  Detail --> Load[usePlanLoad]
  Load -->|有 id| REST[fetchPlanDetail]
  Load -->|无 id| SSE[streamTravelRecommend]
  SSE --> Merge[applyRecommendEvent]
  Merge --> UI[PlanLoading / PlanResult / PlanErrorState]
```

**Home 入口（`Home.vue`）**

| 点 | 行为 |
|----|------|
| 目的地 | `placeholder` 写「请选择或输入城市」，但字段 **`readonly`**——只能点开 `van-area`（`columns-num=2`，取最后一级），**不能键入**名单外城市（如大理）。`@vant/area-data@2.1.0` 市级名带「市」（`北京市`/`广州市`）；港澳为 `香港岛`/`澳门半岛`，**不是**热门芯片的 `北京`/`香港`。该字符串原样进入 `/detail?city=` 与 recommend SSE（升级城市包需升该依赖） |
| 热门城市 | 写死 8 城短名：北京/上海/广州/深圳/成都/杭州/西安/重庆；点选填入 `destination`。与地区选择器字符串不一致属预期 |
| 跳转防抖 | `debounceLeading(..., 1500)`：首次立即 `router.push`，1.5s 内重复点击忽略 |
| 校验 | 目的地非空；预算数字且 ≥ 100；天数 1–30（与后端一致）。**仅 Home 表单**做区间校验；Detail / `usePlanLoad` 只拦缺参（`invalid_params`），不复验预算/天数上下限 |

| 模块 | 职责 |
|------|------|
| `usePlanLoad` | 连接超时、块空闲检测、总时长、限流倒计时、Abort |
| `applyRecommendEvent` | 把 `meta` / `day` / `budget` / `done` 合并进局部 `TravelPlan` |
| `classifyError` / `hints` | 错误种类与用户可读提示 |
| `timeouts.ts` | 常量：连接 12s、块空闲 15s、首包慢 8s；总超时 ≈ `30s + days×20s` |

`PlanLoadState`：常见路径 `connecting` →（`stage`）`waiting_ttft` / `slow_ttft` → `streaming` / `idle_gap` → `success` | `failed` | `rate_limited`（**无** `canceled` 态）。也可 `connecting` →（首个 `meta`/`day`/`budget`）直接 `streaming`，**跳过** TTFT hint 阶段；此时连接 12s 计时器已因离开 `connecting` 失效。`cancelLoad` → `loadState = failed` + `errorKind = canceled`；触发源包括「取消生成」按钮，以及 Detail 导航「返回」里的 `goBack()`（先 `cancelLoad` 再 `router.back`）。生成路径用 `totalTimeoutMs(days)`；历史路径虽传入总时长 **30s**，但 `loadHistory`（REST）在成功前**不会**离开 `connecting`（无 `stage` 事件），故会被连接超时 **12s** 先 abort——30s 总时长对历史详情实际不可达。

**超时谁会真正 abort**（`usePlanLoad.startClocks`）：

| 计时 | 行为 |
|------|------|
| 连接 `CONNECT_TIMEOUT_MS`（12s） | **仅当**仍为 `connecting` 时 `abort`（含历史详情：成功前一直 `connecting`） |
| 总时长 | **abort**（生成用 `totalTimeoutMs(days)`；历史虽设 30s，通常已先被 12s 连接超时打断） |
| `SLOW_TTFT_MS`（8s）→ `slow_ttft` | **只改 hint**，不掐流；仅停留在 `waiting_ttft`/`slow_ttft` 时有意义 |
| `CHUNK_IDLE_MS`（15s）→ `idle_gap` | **只改 hint**，不掐流 |

**`idle_gap` 与后端心跳**：`onEvent` 对**每条** SSE 事件（含 `stage`）都会 `lastEventAt = Date.now()`。后端 `/recommend` 约每 **3s** 发 `stage:generating`（`HEARTBEAT_MS`），短于前端 `CHUNK_IDLE_MS`（15s）。因此只要 HTTP 流还在、心跳还在，LLM 长时间不出 `meta`/`day`/`chunk` 时，`idle_gap` /「连接较慢，仍在生成…」**几乎不会出现**——计时器被心跳不断重置。该 hint 主要覆盖「流断心跳」类空档，不要用它判断模型是否在吐字。

因此卡在 `waiting_ttft` / `streaming` 时要等**总超时**才会失败，不是 15s 空闲就断。历史详情卡住则按 **12s** 连接超时失败。若首包直接是 `meta`/`day`，用户可能看不到「检索景点…」类 TTFT 文案，属预期。

**重试清空 partial**：`Detail` / `PlanResult` / `PlanErrorState` 的 `@retry` 都调 `loadPlan`；入口处会把 `planData = null` 再重连 SSE/REST。流式已展示的行程会先消失，属预期。

**Detail 展示优先级**（`Detail.vue`）：`isPending && !planData` → `PlanLoading`（仅生成态显示「取消生成」，`show-cancel="!isHistoryView"`）；一旦有 `planData`（含流式 partial）→ **`PlanResult`**（可带 `streaming` / `failed` 提示条），不再只显示 Loading；仅无数据且失败时才 `PlanErrorState`。`PlanResult` 在 `plan.tips` / `plan.warnings` 非空时分别渲染「实用提示」「注意事项」（通常随 `done` 完整出现）。

**错误映射**（`recommendStream` → `ApiError`）：`RATE_LIMITED` → `rate_limited`（`retryAfter` 缺省 **12**）；`PARSE_FAILED` → `server`；其它 SSE `error` → `unknown`。HTTP 非 2xx（含 `401`）经 `apiErrorFromResponse` → `ApiError.kind`（`401`→`auth`），**不**调用 `clearAuthSession`。缺 query 参数进 Detail → `invalid_params`（不可重试）。**越界深链**（如 `budget=50` / `days=31`）：Home 拦得住，但直接打开 `/detail?city&budget&days` 时参数为 truthy 仍会进 SSE；后端先发 `stage` 再抛「预算需不少于 100 元」/「旅行天数需在 1–30 天之间」。该 SSE `error` 无 `RATE_LIMITED`/`PARSE_FAILED` → 前端 `unknown`，生成态标题走「规划引擎暂时不可用」，**丢掉**后端原文——排障核地址栏与 Network 里 SSE `error.message`。纯卸载（`onUnmounted`，如系统返回键未走 `goBack`）只把 `abortCause` 标为 `user` 并 abort（catch 直接 return），**不**写 `failed`/`canceled`；「取消生成」与 Detail `goBack()` 会先 `cancelLoad` → `errorKind = canceled`。

**加载提示**（`buildHint`，随 `loadState` / `elapsedMs` 变化；实现：`composables/plan/hints.ts`）：

| 状态 / 时机 | 用户看到的大致文案 |
|-------------|-------------------|
| `rate_limited` | 「请 N 秒后再试」；倒计时中禁用重试按钮 |
| `connecting` / 前 2s | 「正在连接规划引擎…」 |
| `waiting_ttft` / `slow_ttft`（未满 8s） | 「正在为{城}检索景点和交通信息…」 |
| 已满 8s、未满 20s（且非 streaming / idle_gap） | 「{N} 天行程生成中，通常需要 15–30 秒」（无天数则「行程生成中，请稍候」） |
| `streaming` | 「正在安排{城}的行程…」 |
| `idle_gap` | 「连接较慢，仍在生成…」 |
| ≥20s 仍 pending | 「高峰期生成较慢…」；可建议减少天数 |
| `failed` + `timeout` | 超时文案（天数越多越提示减少天数） |
| `failed` + `network` | 「网络异常，请检查连接后重试」 |
| `failed` + `auth` | 「登录已过期，请重新登录」 |
| `failed` + `invalid_params` | 「缺少必要参数…」；重试禁用 |
| `failed` + `errorKind=canceled` | 「已取消生成」+ 保留城市/天数/预算摘要 |
| 历史详情加载中 | 「正在加载规划记录...」 |

## 鉴权与匿名合并

| 本地键 | 用途 |
|--------|------|
| `travel-client-id` | 稳定 `X-Client-Id`（`utils/clientId`；优先 `crypto.randomUUID`，不可用时回退 `client-${Date.now()}-…`） |
| `travel-auth-token` / `travel-auth-user` | JWT 与用户缓存（`utils/auth`） |
| `travel-last-conversation-id` | 绑定会话时写入；**当前 UI 不读它恢复**，恢复靠 `/chat?id=` |

本地 `AuthUser`（`utils/auth.ts`）：`{ id, account, nickname, createdAt }`，来自登录/注册/`fetchMe` 的公开 `user`，**不是** JWT payload（JWT 仅 `sub`/`account`）。

登录 / 注册（`api/auth.ts`）会把当前 `clientId` 一并提交；后端合并匿名会话与规划后返回 token + `mergedConversations` / `mergedPlans`。Axios 拦截器始终带上 Bearer（若有）与 `X-Client-Id`；`401` 清本地会话。登出调 `/auth/logout` 后仍清本地（网络失败也清）。REST 错误经 `api/errors.ts` 归类为 `timeout` / `rate_limited` / `network` / `auth` / `server` / `unknown`（`ApiError.kind`）。

**旅行域不会因坏 Token 清会话**：Chat / 规划 / 上传走后端 `optionalAuth`——过期或错误 Bearer **不 401**，同一 `X-Client-Id` 改查匿名切片（列表像被清空），本地仍显示已登录，Axios 也不会 `clearAuthSession`。规划页「登录已过期」文案因此很难出现。会触发 Axios `401`→`clearAuthSession` 的路径包括：`GET /auth/me`（Profile `fetchMe`）、以及 **`POST /auth/login` / `register` 失败**（账号或密码错误也是 401）。已登录用户打开 `/login` 输错密码会被清会话——不是只有「我的」会踢下线；排障先核 Network 里是哪条 401。

约束与后端一致：账号为大陆手机号或邮箱；密码 ≥ 6；注册可选昵称（`Login.vue` 客户端先拦空账号与短密码；昵称输入框 `maxlength=20`）。提交时 **账号 `trim`、密码不 trim**（与后端一致：首尾空格会留在密码里，长度按含空格计算）。`Login.vue` 仅根据 `mergedConversations` 提示同步会话——规划合并无单独 toast，可在「规划记录」页确认。`AuthResult` 类型也未声明 `mergedPlans`，即便响应带了该字段前端也会忽略。

**登录回跳**：`/login?redirect=<path>`；成功后 `router.replace`，缺省 `/profile`。`Profile` 未登录时推送 `redirect=/profile`。`redirect` 须为字符串 query；当前不做 open-redirect 白名单（仅站内相对路径由调用方保证）。

## 多模态场景快捷入口

Chat 空态（`ChatMessageList`，`messages.length === 0`）分两块——**仅空会话渲染**；首轮发出后快捷入口与 FAQ 芯片消失，续聊无法再点选 `sceneHint`（除非历史点选后草稿里还留着未发的 hint）。

**拍照问问**（`CHAT_SCENE_SHORTCUTS`）：

| sceneHint | 文案 | 默认预填 |
|-----------|------|----------|
| `spot_sign` | 景点/路牌 | 帮我看看这是哪里，值不值得去 |
| `ticket_itinerary` | 门票/行程 | 帮我识别这张票/行程单的关键信息 |
| `food_menu` | 美食/价目 | 按这份菜单帮我推荐，兼顾预算 |

**常见问题**（`CHAT_FAQS`）：四条文案芯片（北京景点 / 上海美食 / 成都三日游 / 旅行保险）；点击 `faqClick` → `sendMessage(问题文案)`，**不是**独立发送通道。会带上当前 ready 附件和已选 `sceneHint`（若刚点过「拍照问问」）；`spot_sign` / `food_menu` 且已有附件时仍可能走场景定位。发出后清空输入、附件、`sceneHint`。FAQ 文案本身通常不命中 `needsUserLocation`。

`useChatSend`：选快捷入口 → 设 `sceneHint`；**仅当草稿为空**才预填文案，并 toast「请添加图片后发送」。已有输入时 **只改 `sceneHint`**——发出去的是原草稿 + 新场景加权（与 FAQ 不同：FAQ 立刻发送，但仍会带走当前附件/`sceneHint`）。`spot_sign` / `food_menu` **仅当本轮已有附件**时才经 `sceneNeedsLocation` 尝试定位（纯文本 + `sceneHint`、无附件则不 geo，除非文案命中 `needsUserLocation`）。结构化抽取在服务端（需 `ENABLE_SCENE_PIPELINE=1`）。

**待发附件**（`PendingAttachment`）：`uploading` → `ready` / `error`。任一附件仍在 `uploading` 时 Composer **只禁用发送**（`canSend`；toast「图片上传中，请稍候」）——输入框与选图按钮的 `disabled` 仅看 `sending \|\| loadingHistory`，**上传中仍可改文案、再点选图**；`addImageFiles` 同样不因 `uploading` 早退，可再开一轮串行压缩/上传。存在 `error` 项须先移除再发（toast「请移除上传失败的图片后再发送」）。仅 `ready` 且带 `uploaded` 的 id 会进请求体。

**气泡时间只有时刻**：`formatTime` 输出 `HH:MM`（跨日同刻无法区分）；历史回放与新发消息共用。

H5 `composables/chat/scenes.ts`：类型对齐 + `maskOrderNo` / `parseBudgetFromText` / `SCENE_ANSWER_OUTLINE`。**当前无其它模块 import**——实装在服务端；前端改展示/脱敏前勿当死代码删掉契约。

## 横切能力

| 能力       | 实现                                                     |
| ---------- | -------------------------------------------------------- |
| 鉴权       | `utils/auth` Token 存取；拦截器注入 `Authorization`      |
| 客户端标识 | `utils/clientId` → 请求头 `X-Client-Id`                  |
| 多模态     | `imageCompress` → `uploadTravelImage` → `sceneHint` 加权 |
| 内容渲染   | `marked`（GFM + `breaks`）+ `DOMPurify` → `renderMarkdown`；渲染前先把 `\r\n` 与字面 `\\n` 规范成真换行；消毒不可用时 **fail-closed** 转义为纯文本+`<br>` |
| 定位       | `utils/geolocation`：按需 `getUserLocation`；`enableHighAccuracy: false`（偏 Wi-Fi/蜂窝粗定位）；GPS 超时 8s；反查走 Axios（默认 120s）；缓存 10min；GPS 失败可回退过期缓存 |

**图片压缩**（`utils/imageCompress.ts`，发送前强制走）：

| 约束 | 值 |
|------|----|
| 允许 MIME | JPEG / PNG / WebP |
| 每轮附件上限 | `MAX_ATTACHMENTS_PER_SEND = 3` |
| 压缩后大小 | ≤ 5MB（与后端 `MAX_UPLOAD_BYTES` 对齐） |
| 长边 | ≤ 1600px |
| 输出 | 一律 JPEG，质量起 0.8，超限逐步降到 ≥0.4；透明图铺白底 |

**何时附带定位**（`needsUserLocation`，避免进页弹权限）：

- 文案命中 `EXPLICIT_LOCATION_RE`（「附近 / 当前位置 / 当地 / 这附近 / **周边 / 周围 / 本地**」等）→ **立刻** `return true`，**不看** `NAMED_CITY_RE`。因此「上海本地美食」「北京周边」仍会弹 GPS；或
- 问天气/出行类（天气、下雨、穿衣、适不适合出门等）且**未**命中 `NAMED_CITY_RE`（`utils/geolocation.ts` 内固定名单：国内省会/热门城 + 东京/首尔/曼谷等常见出境城）

**不是「任意点名城市」都跳过**：名单外的目的地（如大理、桂林、丽江、张家界）问天气/适不适合出门时，**仍会**弹定位；显式位置词路径则连名单内城市也不跳过。只有天气分支才用名单短路。场景快捷入口 `spot_sign` / `food_menu` **仅在已有附件时**尝试定位（见上）。

**芯片 vs 请求体**：Composer 芯片要 `userLocation?.city` 才显示（`locating` 转圈除外）。有城市的定位成功后芯片会粘滞（不自动清）；但请求是否带 `location` 仍按上表每轮重算——普通闲聊即使芯片还在，body 也可能不含坐标。仅有坐标、无 `city` 时芯片不出现，消息仍可只带坐标发出。

**定位预算拆分**：浏览器 GPS `timeout` / `GEO_TIMEOUT_MS` 为 **8s**；`enableHighAccuracy: false`（不求高精度 GPS）；`maximumAge` 与内存缓存 TTL 均为 10min；并发合并为单次 inflight。成功拿到坐标后 `enrichWithCity` → `reverseGeocodeLocation`（Axios，**默认 120s**，无更短超时），故「正在获取位置…」可能远超 8s。粗定位成功时「附近」问答可能偏到相邻街区，属预期。GPS 抛错时 `getUserLocation` 仍可能 `return cached`——**即使缓存已过 TTL**——表现成短暂「错城市」；完全无缓存则返回 `null`。失败只打 warn，chat 仍可只带坐标或完全不带 `location`。

**反查失败仍写缓存**：`enrichWithCity` catch 后返回无 `city` 的坐标对象，`getUserLocation` 仍把它写入 10min 内存 `cached`。成功路径的缓存命中在 `withCity` 时还要求 `cached.city`——Chat 始终 `getUserLocation({ withCity: true })`，因此 TTL 内有 coords-only 缓存时仍会重新跑 GPS + 反查，「正在获取位置…」可能反复拉满；芯片也不出现（无 `city`）。例外：GPS `catch` 是**无条件** `return cached`（不看 `withCity` / `city` / TTL）——若后续 GPS 再失败，会直接回退这份 coords-only 缓存并**跳过反查**。刷新 / 重开页可清内存缓存。

**Profile 菜单**：进页调 `fetchMe` 刷新缓存用户；失败清本地会话。已通路由——「规划记录」→ `/plans`，「历史对话」→ `/chat`（进空聊页，**不**自动打开历史抽屉）。「我的收藏 / 设置 / 关于我们」仍 toast「功能开发中」。顶栏返回是裸 `router.back()`——**没有** Chat / Login / Detail / PlanRecords 那套 `history.length > 1` 再回退首页的兜底；直链打开 `/profile` 再点返回可能离开 SPA。

## Docker

多阶段构建（`Dockerfile`）：builder 为 `node:20-alpine`，依赖安装用 **`npm ci`**（需提交 `package-lock.json`）；runtime 为 **`nginx:1.27-alpine`**，拷入 `nginx.conf` 与 `dist`。`try_files` 回退 `index.html`（SPA）；静态资源 `expires 7d` + immutable。`HEALTHCHECK`：间隔 30s / 超时 3s / 启动宽限 5s / 重试 3，用 `wget` 探测 `/`（SPA `index.html`，不是后端 `/api/heartbeat`）。

`/api/` 反代到后端服务名 `server:5000`（见 `nginx.conf`）。SSE 相关指令：

| 指令 | 值 | 作用 |
|------|-----|------|
| `proxy_http_version` | `1.1` | 长连接 |
| `proxy_buffering` | `off` | 禁反代缓冲 |
| `proxy_cache` | `off` | 禁缓存 SSE/API |
| `proxy_read_timeout` / `proxy_send_timeout` | `3600s` | 长流不掐断 |
| `chunked_transfer_encoding` | `on` | 分块传输，配合流式 |

**请求体上限**：`nginx.conf` **未**设 `client_max_body_size`，Nginx 默认 **1m**。H5 压缩后允许到 5MB、后端 `MAX_UPLOAD_BYTES` 也是 5MB——Docker 下 1–5MB 的图会在反代处 **413**，本地 `npm run dev`（无这层 Nginx）却可能成功。生产请把 `/api/` 上限调到 ≥5MB（建议略留余量）。

```bash
docker build -t travel-h5 .
# 需与后端处于同一网络，且后端容器 / 服务名为 server
docker run --rm -p 8080:80 travel-h5
```

与后端联调的最小 Compose 见 `travel-agent-server` README「Docker」节——**后端服务名必须叫 `server`**。本地开发不必起 H5 容器：`npm run dev` + 本机后端 `:5000` 即可。

## 故障排查

| 现象 | 排查 |
|------|------|
| 开发时对话 / 规划卡住或中断 | 确认后端在 `:5000`；Vite proxy 超时已关，勿再套一层会缓冲 SSE 的代理 |
| 规划页一直 connecting | 12s 连接超时会 abort；检查网络与后端 `/api/heartbeat` |
| `/detail?id=` 历史详情约 12s 失败 | 预期：历史 REST 成功前 `loadState` 一直是 `connecting`，先触发 12s 连接超时（不是文案里的 30s 总时长） |
| 没看到「检索景点…」就直接出行程 | 预期：首个可合并事件若是 `meta`/`day`/`budget`，会跳过 `waiting_ttft` 直接 `streaming` |
| 卡在 waiting_ttft / streaming 很久 | `slow_ttft` / `idle_gap` **不** abort；要等总超时（≈`30s+days×20s`） |
| 模型很久不出字却看不到「连接较慢」 | 预期：后端每 3s `stage` 心跳也会刷新 `lastEventAt`，`idle_gap`（15s）几乎不会触发；只要流还在就等总超时 |
| 点重试后已显示的行程没了 | 预期：`loadPlan` 先把 `planData` 置空再重连 |
| `rate_limited` 倒计时 | 后端 SSE `error.code === RATE_LIMITED`；`retryAfter` 缺省 12s，倒计时内按钮禁用 |
| 进 Detail 立刻「缺少必要参数」 | query 无 `id` 且缺 `city`/`budget`/`days`（`invalid_params`） |
| Detail 显示「规划引擎暂时不可用」但 Network 是预算/天数文案 | 预期：Detail 不复验 Home 的 ≥100 / 1–30；越界深链先入 SSE，无码 `error` → `unknown`，hint 不用后端 `message` |
| 离开 Detail 后算取消而非超时 | 预期：导航「返回」走 `goBack`→`cancelLoad`→`errorKind=canceled`；纯 `onUnmounted` abort 不落 `failed`/`canceled`（也不落 timeout） |
| `PARSE_FAILED` 显示「规划引擎暂时不可用」 | 前端把该码映射为 `server` kind，走通用失败文案 |
| 中文输入法按 Enter 直接发出去 / 候选词确认异常 | 预期：Composer Enter 无 `isComposing` 判断且 `.prevent`；Shift+Enter 换行不受影响 |
| 行内重命名 IME 确认就提交了 | 预期：`onRenameKeydown` 的 Enter 同样无 `isComposing`；blur 也会 `commitInlineRename` |
| 对话说到一半失败：toast 了但气泡半截 | 预期：已有 chunk 时保留 partial，不补「抱歉」占位；abort 才不 toast |
| Docker 下 `/api` 502 | Compose 中后端服务名须为 `server`，与 `nginx.conf` 一致 |
| 已登录去 `/login` 输错密码后会话丢了 | 预期：登录 401「账号或密码错误」经 Axios 拦截器 `clearAuthSession`；不是只有 `fetchMe` 会清 |
| 登录态丢失 | Axios **任意** HTTP `401` 会清 Token（含登录/注册失败、`/me`）；**Profile `fetchMe` 任意失败**（网络/超时/5xx）也会 `clearAuthSession`；`logout()` finally 同样清。SSE `fetch` 401 **不会**清；核对后端 `JWT_SECRET` / 网络 |
| 密码含首尾空格登录失败 | 预期：`Login.vue` 只 trim 账号，密码原样提交；与后端「密码不 trim」一致 |
| 续聊看不到「拍照问问」/ FAQ | 预期：芯片只在 `messages.length === 0` 渲染；首轮后无法再点选 `sceneHint` |
| 登录态聊天突然「Conversation not found」/ Invalid attachment | Token 已过期：SSE 仍带 Bearer，后端 `optionalAuth` 变匿名；登录态 `conversationId` / 附件不在匿名切片 → HTTP 404/400。**不清 Token**（与 Axios 401 不同）。先开「我的」触发 `fetchMe` 或重登 |
| 登录后看不到匿名会话 / 规划 | 确认注册登录请求带了同一 `travel-client-id`；换浏览器或清 localStorage 会丢匿名侧数据 |
| 登录 toast 只提会话、规划却已在 | 预期行为：UI 只读 `mergedConversations`；`mergedPlans` 仍由后端合并，打开规划记录页核对 |
| 登录后跳错页 | 检查 `?redirect=`；缺省进 `/profile`；Profile 入口会带 `redirect=/profile` |
| Home 连点进了两次 Detail | 1.5s 内应被 `debounceLeading` 吞掉；若仍重复查是否绕过了 `onStartPlan` |
| 登录后旧附件 Invalid attachment | 后端不合并 uploads；须重新上传（与会话/规划合并无关） |
| 图片 URL 可开但发送报 Invalid attachment | 读文件接口不校验 owner；chat 引用须属当前登录/匿名身份，登录后勿复用登录前匿名上传 id |
| 场景快捷入口无结构化结果 | 后端默认关闭场景管线；需服务端 `ENABLE_SCENE_PIPELINE=1` + Vision 模型 |
| 发图报 `Invalid attachment` | 附件须属当前 owner；登录后勿引用登录前匿名上传的 id，或重新上传 |
| 上传被拒 | 仅 JPEG/PNG/WebP，≤5MB，字段名 `file`；压缩后再传（`imageCompress`） |
| 一次选太多图 | 前端每轮最多 3 张（`MAX_ATTACHMENTS_PER_SEND`） |
| 流式时滚不到底 / 乱跳 | 先查 `Chat.vue` 是否从 `useChatScroll` 解构并绑定了 `listRef`（现状漏绑则静默失效）；上滑后 `stickToBottom=false` 是预期；贴底阈值 80px；勿改成 `scrollIntoView({behavior:'smooth'})` |
| 助手气泡挤成一行 | `renderMarkdown` 会把字面 `\\n` 转成真换行；若仍挤一行查上游是否未转义或 DOMPurify 失败走了纯文本 |
| 有定位无城市名 | 反查 502/超时；消息仍可发送，仅缺 `city`/`displayName`；查后端出站与 Nominatim UA |
| 反查失败后每次发送都重新转圈很久 | 预期：无 `city` 的坐标仍写入缓存，但成功路径 `withCity` 命中要 `cached.city`；Chat 每轮重跑 GPS+反查，芯片也不显示。若 GPS 再失败则无条件回退该缓存并跳过反查 |
| 「正在获取位置」远超 8s / 点停止仍转圈 / 发不出下一条 | 预期：8s 只约束 GPS；反查走 Axios 120s；「停止」不取消 `getUserLocation`、不立刻清 `sending`；定位结束前输入仍锁，本轮不 POST，会留下无回复用户气泡。路由 abort 才会立刻 `clearSendState` |
| 停止/切会话后仍出定位芯片或「未能获取位置」toast | 预期：写 `userLocation`/toast 在 abort 判断之前；失败 toast 仅无附件时；路由 `abortSending` 不清 `locating` |
| 离开 Chat 后在首页/我的仍 toast「未能获取位置」 | 预期：定位 Promise 不随卸载取消；失败 toast 在 abort 判断前；成功只暖缓存 |
| `npm run preview` 下 `/api` 全 404 | 预期：proxy 只挂在 `vite` `server`；预览无代理，联调用 `dev` 或 Docker |
| 手机打不开本机 `npm run dev` | 预期：未设 `server.host`，默认只绑 localhost；需 `--host`，并注意非 localhost HTTP 下定位权限 |
| Home 提示「可输入」却敲不出字 | 预期：placeholder 文案 vs `readonly`；只能地区选择器 / 热门芯片 |
| 上传中仍能改字 / 再选图 | 预期：`uploading` 只禁用发送；输入与选图不锁，可叠加新一轮上传 |
| 聊天气泡时间像「只有几点」 | 预期：`formatTime` 仅 `HH:MM`，无日期 |
| 「附近」定位偏到隔壁街区 | 预期：`enableHighAccuracy: false` 粗定位 |
| `/plans` 时间与排序对不上 | 预期：列表展示 `createdAt`，后端按 `updated_at` 排序 |
| 直链 `/profile` 点返回退出站点 | 预期：Profile `goBack` 无 history 兜底（对比 PlanRecords） |
| 一次选多张图上传很久才可发 | 预期：串行压缩+上传；任一 `uploading` 即禁用发送 |
| 首轮未 `done` 就离开再进，气泡没了 | 预期：无 keep-alive，卸载清空 UI；页内停止才会保留气泡；续聊靠历史 id |
| 对话一直「思考中」、规划超时逻辑对不上 | 预期：chat SSE **无**客户端连接/总时长超时；首包前后端可能摘要；只能「停止」或离开页面 |
| Docker 上传 1–5MB 图 413、本地却成功 | 预期：H5 Nginx 默认 body 1MB；需提高 `client_max_body_size` |
| 登录态下会话/规划突然变空 | Token 过期后旅行域不 401；先开「我的」触发 `fetchMe` 清会话，或核 `/api/auth/me` |
| 定位失败却带了旧城市 | 预期：GPS 失败可回退过期 `cached`；`getUserLocation({ force })` 存在但 UI 未暴露，只能刷新/重开页清内存缓存 |
| 浏览器不弹定位 | 文案须命中 `needsUserLocation`，或场景入口 **且已有附件**；HTTPS / 本机权限需已允许 |
| 点名了城市仍弹定位 | 预期：`NAMED_CITY_RE` **只**短路天气/出行分支；文案含「本地/周边/周围」等显式词时名单内城市也会弹 GPS。大理/桂林等名单外城市问天气仍会定位 |
| 场景入口纯文本不带定位 | 预期：`sceneNeedsLocation` 还要求 `attachments.length > 0` |
| `/plans` 列表为空 | 生成时未带 `travel-client-id`，或 SSE `done` 无 `id`（落库失败）；与登录合并用同一 clientId |
| 点开记录无详情 | `fetchPlanDetail` 404：记录属其他 owner，或匿名/登录身份切换后 client 不一致 |
| 置顶后顺序乱 | 前端与后端均为置顶优先 + `updatedAt` 降序；刷新抽屉会重新 `fetchConversations` |
| 重命名失败 | 空标题本地拦截；输入框 maxlength=40；后端空串 400；超长落库为 40 字 + `…` |
| 进 Chat 没有上次会话 | 预期：须带 `/chat?id=` 或从历史抽屉打开；`travel-last-conversation-id` 不会自动恢复 |
| 从 `/chat?id=` 点底栏「对话」像新开页却仍续旧聊 | 预期：TabBar 只清 query；Chat 未卸载时内存会话仍在；要空聊用「新对话」或刷新 |
| 芯片还显示城市，请求却无 location | 预期：芯片粘滞；body 只在 `needsUserLocation` / 有附件+场景入口时带上 |
| 点「新对话」却调了 createConversation | UI 不会调；首轮 SSE 省略 id 即可 |
| 停止生成后气泡半截 | 预期：abort 保留 partial，与后端可能落库部分助手消息一致 |
| 首轮停止后再发变成两条历史 | 预期：`done` 前未 `bindConversationId`；下一轮省略 id，后端再建会话 |
| 对话看起来说完了但下一句又新开会话 | 预期：流正常结束但缺 `done` 时 Chat **不抛错**、也不绑 id；规划缺 `done` 才会失败 |
| 点了常见问题却带了图 / 场景提示 | 预期：FAQ 复用 `sendMessage`，发出前会带上 pending 附件与 `sceneHint` |
| 热门城市和地区选择器生成的 city 不一样 | 预期：芯片是短名（`北京`），选择器是 area-data 原文（`北京市`/`香港岛`）；对一下地址栏 `city=` |
| 对话断网 toast 是英文 Failed to fetch | 预期：Chat 用原始 `Error.message`；规划页才映射「网络异常…」 |
| 刚生成完规划一刷新又开始跑 | 预期：地址栏仍是 `city/budget/days`，不会改成 `/detail?id=`；落库结果从规划记录进 |
| 快切会话后刚发的消息消失 | 预期：旧 `loadConversation` 的 `finally` 提前放开输入；新详情整表盖 `messages` |
| 选图立刻发送却没带图 | 预期：压缩入列前无 pending，发送闸不拦；等缩略图 uploading/ready 再发 |
| 点历史会话后草稿/图还在 | 预期：仅「新对话」清草稿；点选不清输入/附件/`sceneHint` |
| 关历史抽屉仍 toast 加载失败 | 预期：`fetchConversations` 不 abort；与规划记录页不同 |
| 生成结束却出现「暂时没有生成内容」 | 预期：无助手 chunk 且非 abort 时 `finally` 补占位气泡 |
| 生成中点历史会话 / 「新对话」无反应 | 预期：须先点「停止」；否则 toast「请先停止当前生成」 |
| 生成中浏览器后退切到别的 `/chat?id=` 流断了 | 预期：路由 `id` 变化走 `loadConversation`→`abortSending`，抽屉闸拦不住 |
| 点了场景入口文案没变 | 预期：草稿非空时只改 `sceneHint`，不覆盖输入 |
| 重命名点别处就提交了 | 预期：行内输入 **blur** 与 Enter 一样 `commitInlineRename`；Esc 才取消 |
| 点了场景入口却发不出去 | 入口只预填文案；须再加图（或改文案后纯文本发）；上传中/失败图会拦发送 |
| 登出后 clientId 变了 | 预期：登出保留 `travel-client-id`；只有清站点数据才会换匿名身份 |
| 选图后很久才可发 | 预期：选图即上传；等 `ready` 再发，不是点发送才上传 |
| `/chat?id=` 打不开旧会话 | 详情失败会 toast 并重置空聊；核对 owner / id |
| REST 偶发「请求失败」但像 2xx | Axios 成功拦截要求 **恰好 200** + body `ok` |
| `/plans` 删除后仍在 | 确认对话框是否取消；成功应本地 filter；刷新仍在则查 `DELETE /plans/:id` 与 owner |
| Markdown 变成纯文本 | `DOMPurify` 未初始化时 fail-closed；浏览器环境应有 `window` |
| Profile 显示未登录但有 Token | `fetchMe` 失败会清会话；核对后端 `JWT_SECRET` / Token 是否过期 |
| 控制台刷屏 `response` | 预期：`axiosRequest` 成功拦截残留 `console.log`；可删不影响逻辑 |
| 离开 Chat 后流突然停 | 预期：`onUnmounted` abort 发送与加载请求 |
| Docker SSE 被缓存/整包 | 查 `nginx.conf`：`proxy_buffering off`、`proxy_cache off`、`chunked_transfer_encoding on` |
| Docker 下刷新 `/chat` / `/detail` 404 | 须走 SPA：`try_files $uri $uri/ /index.html`；勿只反代 `/api` 而把前端静态配成纯文件 |
| 历史长按菜单被裁切 / 点不到 | 菜单应 Teleport 到 `body`；若改回抽屉内渲染会被 `overflow` 裁掉 |
| `docker build` 缺 lockfile | builder 跑 `npm ci`，须有 `package-lock.json` |
