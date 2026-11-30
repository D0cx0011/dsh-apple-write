# Changelog

## 0.4.0 — 2026-11-30

**计数口径改了：对外只报「未完成」。** 这是行为变更，所以进 0.x 的次版本号。

### 为什么

一份真实列表在服务端有 **241 条资源**，手机上是 **13 行**——因为 iOS 把已完成的全隐藏了。之前 `reminder_list_items` 渲染成「匹配 13 条 / 共 239 条」、`reminder_lists` 报「239 条」，于是有会话把 239 当成待办总量，围绕两百多件事做规划。数字本身没错，错在它不是用户看到的那个数字。

### 改了什么

- `reminder_list_items`：`total` 现在是**当前范围**的条数（默认只算未完成 → 13，传 `includeCompleted` 才是全部）；新增 `open`，`completed` 只在显式要已完成时出现。渲染头改成 `Reminders：13 条未完成`。
- `reminder_lists`：每个列表报 `open` / `completed` / `total`，渲染成 `Reminders ★（13 条未完成，设备末次写入 2026-11-30 10:02（今天））`。原来那个 239 不再出现在任何输出里。
- `reminder_lists` 去掉 `probeSync` 开关：设备静默与配额**总是**报。会让会话看到数字的开关不该是 opt-in——忘了传就是错误认知的来源。代价只是每张 VTODO 列表一次 REPORT（原来那一次 PROPFIND 现在换成 REPORT，请求数不变）+ 一次配额查询。
- `apple_targets`：同样报 `open`，`Reminders[13 条未完成 2026-11-30]`。
- `resolveCollection` 的多候选报错也从「N 条」改成「N 条未完成（另有 M 条已完成、App 里不显示）」。
- 顺带清掉两处仍然写着「缺 X-APPLE-SORT-ORDER 就不显示」的过时注释（`createTodo` 里那段），以及 `reminder_sort` 描述里「iCloud 无排序属性」的旧说法。

### 测试

- 断言改成口径本身：`open`/`completed`/`total` 三数分开、渲染头必须是「4 条未完成」、`Reminders ★（5` 这类原始计数**不得出现**在渲染里、多候选报错文案带「未完成」。
- 148 个请求。


## 0.3.6 — 2026-11-30

读得到「已完成」这个标签，也读得到它是什么时候被勾的。

### 新增

- `reminder_list_items` 的条目多一个 **`completedAt`**：`COMPLETED` 属性的 ISO 时刻（`2026-11-30T10:02:47Z`）。已完成条目在渲染里显示成本地时间 `已完成 11-30 18:02`。
  三项一起构成 App 上那个「已完成」标签：`STATUS:COMPLETED` → `done`，`PERCENT-COMPLETE:100` → 100%，`COMPLETED:<时刻>` → `completedAt`。只有 Apple 客户端会写 `COMPLETED`，第三方写入不会伪造它。
- `listTodos` 多返回 `completed` 原始戳。

### 修正

- `reminder_sort` 上方那段注释还在说「iCloud 不存排序属性、X-APPLE-SORT-ORDER 是否被 App 采纳未知」——0.3.2 就已经证伪了，注释没跟着改，现在改成如实描述（存得住，但只有在 App 把排序方式设成「手动」时才被采纳）。

### 测试

- 新增已完成夹具：断言 `done`、`completedAt` 的 ISO 形态、渲染里的「已完成 MM-DD HH:mm」，以及**不传 `includeCompleted` 时已完成条目默认不出现**。157 个请求。


## 0.3.5 — 2026-11-30

结案：不是写入格式，是 **iCloud 空间满了以后设备同步静默停摆**。

### 确认

- 用户清出一部分 iCloud 空间后，手机在 `2026-11-30 10:02:47–10:02:58` 一口气把冻结期间攒下的条目全部落库，并把 11-29 写进去的那批（含两条探针）在同一分钟内勾成已完成——它们在 11-22 到 11-30 之间一直是「服务端有、手机没有」。
- 旁证：僵尸列表 `提醒` 里出现了一条 `LAST-MODIFIED:20261129T181500Z` 的条目——手机 11-29 18:15 就在本地改好了，直到 11-30 才上传。设备端确实积压了十小时的未同步编辑。
- 所以空间耗尽时 iCloud **不会**让写入失败：PUT 照常 200/204、列表照常读回，只有设备同步停住。这也解释了为什么 0.3.3 会把「新写的都没出现」误判成属性缺失——那段时间新写的恰好全部落在停摆窗口里。

### 新增

- `reminder_lists` 的 `probeSync` 多报一项 `quotaAvailableBytes`。`DAV:quota-available-bytes` 只由 calendar-home 发布（principal 与 CalDAV 根都不发布），一次 PROPFIND。低于 200 MB 时渲染里直接标「快满了」；设备静默时优先建议清空间，而不是先去动同步开关。实测该账号清完空间后剩 1.00 GB。
- 现场清理：两条 `[probe]` 探针已删除。

### 测试

- 新增 quota 断言：不传 `probeSync` 不发这个请求；传了报字节数、按 MB/GB 渲染、低于 200 MB 标「快满了」。149 个请求。


## 0.3.4 — 2026-11-30

撤回 0.3.3 那条错误结论，换成能直接判定故障在哪一侧的工具。

### 撤回：「缺 X-APPLE-SORT-ORDER 所以手机不显示」

**这条是错的。** 0.3.3 把一个巧合当成了因果，现按证据撤回：

- 同一张列表里，11-13 / 11-17 用**完全相同格式**建的 11 条（同样的 PRODID、同样的 UTC `DUE:`、同样没有 `LAST-MODIFIED`）手机端正常显示，其中 7 条在 11-13 … 11-22 被在手机上勾选完成——勾选把 PRODID 改写成 `-//Apple Inc.//iOS 26.x//EN`，这是「它真的到达过手机」的硬证据。
- 11-29 18:27 之后建的 7 条一条都没出现，且其中两条特意写成 `DUE;VALUE=DATE`、另两条写成 UTC `DUE:`，与可见那批的格式一致——所以不是格式问题。
- 全表 241 条属性清点：`X-APPLE-SORT-ORDER` 在 225 条 Apple 写入的条目里 205 条有、20 条没有；而那 7 条已完成、确实显示过的插件条目里 **0 条**有它。**缺它照样显示。**
- 真正的时间断点只有一个：**Apple 客户端在这个列表上的最后一次写入是 `2026-11-22 14:48:30`**，之后再没有过。设备不再回写 = 它的下行同步停了，此后服务端发生什么都不再到达手机。

结论：写入一直是正常的，问题在设备侧同步停摆。新条目落槽位这个行为保留（Apple 自己也写，带上更原生），但不再声称它决定可见性。

### 修复

- **`writeOrder` 会撞号（真 bug）**：原来从 1 开始编号，而列表里已完成的那批 Apple 条目正好占着 1…n，于是重编号会造出重复槽位——实测这张列表的 16 条未完成条目里有 11 条撞号。现在从「全列表最大槽位 + 1」起分配一段连续区块，返回值多一个 `orderRange: {from, to}`，渲染里回报占用的区间。
- **`reminder_lists` 新增 `probeSync`**：直接回答「设备还在读这张列表吗」。判据是**带 Apple PRODID 的条目中最新的那条 `LAST-MODIFIED`**——只有 Apple 自家客户端写这个属性，第三方 PUT 从不写。实测该列表 `phoneLastWrite = 20261122T144830Z`、静默 7 天，一眼看出故障侧。列表静默 ≥2 天时输出里带 ⚠ 与处置步骤。默认关闭（每张 VTODO 列表要多一次 REPORT）。
- `listTodos` 多返回 `prodid` / `lastModified`。
- `caldav.js` 新增 `envelopeField()`：原来的 `field()` 只查 VTODO 组件体内，拿不到 VCALENDAR 层的 `PRODID`。

### 测试

- `writeOrder` 断言改为「接着列表里已有的 40 往下排 41…45」，并验 `orderRange`。
- 新增 `probeSync` 断言：不传不探测；传了报 `phoneLastWrite` / `phoneSilentDays`；渲染带「设备末次写入」与 ⚠。
- 148 个请求（原 139）。


## 0.3.3 — 2026-11-30（根因结论已被 0.3.4 撤回）

> 保留原始记录，不重写历史。**下面这段「根因」是错的**，正确结论见 0.3.4。

修一个真实事故：插件写进去的提醒，服务端一条不少，**手机上的提醒事项 App 里一条都不显示**。

### 根因

Apple 提醒事项把手动顺序存在每条 VTODO 的 `X-APPLE-SORT-ORDER` 里。一份活列表（234 条）的实测：
带这个属性的条目全部正常显示；11-30 那批新写的 5 条没有这个属性，App 里就一条都不出现。
把两组的属性做了逐项比对，**唯一的差别就是它**（其余 UID / DUE / STATUS / VALARM / PRODID 全一致）。

所以不是网络、不是凭据、不是缺 VALARM（补齐后仍不可见）、也不是批量/单条的写法差异
（单条重建同样不可见）—— 是缺了一个"在这张列表里排第几"的编号。

### 修复

- `buildVCalendar` 支持 `sortOrder`，`createTodo` 在调用方没指定时自动取「当前最大值 + 1」，
  新建的提醒一律带着 `X-APPLE-SORT-ORDER` 落库。
- `reminder_add_many` 只列一次列表，据此算出批内连号（原来每条都要多打一次 REPORT）。
- `listTodos` 现在返回 `sortOrder` 字段，调用方不用再逐条 GET 才能看到顺序值。
- `nextSortOrder(collectionUrl)`：取下一个可用槽位。

### 现场处置

对出问题的那张列表：把 15 条未完成条目按截止时间重新编号成 1…16（含补齐缺号），
5 条"隐形"的条目现在都有槽位了。

### 测试

- selftest 断言：新建条目的报文里必须带 `X-APPLE-SORT-ORDER`，且排在 `BEGIN:VALARM` 之前。
- 批量路径断言批内连号。

## 0.3.2 — 2026-11-22

把「排序」从只读视图变成真的能改列表顺序。

### 新增

- **`reminder_sort` 的 `writeOrder`**：把排好的顺序写进每条提醒的 `X-APPLE-SORT-ORDER`。
  这个属性就是 Apple 提醒事项存「手动顺序」的地方——在一份 234 条的活列表上实测，
  204 条带这个属性（整数 5…200，步长 1）。
- `patchVCalendar` 支持 `sortOrder`：替换而不是追加，且插在第一个子组件之前（VALARM 不能被打乱）。

### 实测

- 对真实账号的 Reminders 列表（10 条未完成）跑了一次 `writeOrder: true`：写入 1…10，
  回读顺序与截止时间顺序一致，闹钟与备注原样保留。

## 0.3.1 — 2026-11-22

跟着 DSH 升到 0.2.2-rc.5 做的一次维护 + 一个新工具。

### 新增

- **`reminder_sort`**：把一份列表按时间排好并分桶返回（已过期 / 今天 / 明天 / 本周 / 以后 / 无日期），
  可换个排序键（`by: 'title'`）或倒序。`fillDue: true` 会把「写在标题里的日期」搬进真正的 `DUE`
  字段。默认 dry-run，必须显式 `dryRun: false` 才写；单次最多 50 条。
- `scripts/compat-check.mjs`（`npm run compat`）：把当前安装的 DSH 里 `app.asar` 中的
  `@deepseek-ai/*` 解到临时目录，用**它自带的那份** `dsh-tools` 跑一遍 `apply()`，确认每个工具
  都能注册。DSH 一升级就跑这条，不用猜 semver。

### 维护

- 针对 DSH **0.2.2-rc.5** 复验：12 个工具在真实的 `dsh-tools@0.2.2-rc.5` 上全部注册成功
  （`defineTool` / `output.schema` / `output.render` 契约未变），bundle patch 层照常注入，
  `--dump-config` 里能看到 `# == dsh-apple-write`。
- devDependencies 对齐到 `dsh-tools@0.2.2-rc.5` / `schemastery@3.19.0`，`npm test` 现在跑在
  当前 SDK 上，而不是半年前那份。
- 行为变化提示：`presentCall()` 在 0.2.x 里只对 Host 本地消费方有效，Web Client 改为自己从
  参数和结果派生卡片，所以工具卡片样式由客户端决定，插件侧不再影响它。

## 0.3.0 — 2026-11-16

首个准备发布的版本。相对内部原型 0.2.0，重点是把「能写」变成「写坏了能修、重跑不重复、闹钟真的响」。

### 新增

- `reminder_add_many` 的 `skip_existing` 改为按 **标题 + 到期日** 判重（原来只看标题，会把同名不同周的两条吞掉一条）。
- `reminder_remove_many`：一次删多条（uid 或精确标题），逐条报告 removed / notFound / failed。
- `reminder_add` / `reminder_add_many` 支持 `alarm`（VALARM）：`"15m"` / `"1h"` / `"2d"` / `"0"`（到点）。
- `reminder_update` 支持 `new_alarm` / `clear_alarm`；`complete: true` 现在同时写 `STATUS:COMPLETED` 和 `COMPLETED:<UTC>`。
- `contact_list`（CardDAV `addressbook-query`，一次取回全部名片）与 `contact_remove`（同名歧义拒绝）。
- `reminder_list_items` 报告每条是否带闹钟。
- `apple_targets` 只在两条通道都关掉时才不注册；输出里不再有假的 `notes` 通道。

### 修复

- **瞬时断连会直接把工具调用打死**：iCloud 在短时间内收到一串请求时会直接断 TCP，实测第 8 个请求报 `fetch failed`。现在传输层失败会退避重试（最多 2 次，250/700 ms），401/403/404 这类"服务器真的回答了"的结果**不重试**；列表活跃度探测也从并发改成串行。
- **浮动时间被当 UTC 换算**：iPhone 自己创建的提醒存的是没有 `Z` 的本地时间，读回时被 +8 小时。现在带 `Z` 才换算。
- **折行（folded）资源解析**：读侧按物理行解析，超过 75 octet 的标题被截断；改标题时只替换第一行。现在先 unfold 再解析 / patch。
- **属性操作不区分组件**：改备注会打到 VALARM 通知正文上。现在所有属性操作限定在 VTODO 这一层。
- **新属性插在子组件之后**（违反 RFC 5545 §3.6）：现在插到第一个子组件之前。
- **REPORT 失败被吞成「没有找到」**：401/403/5xx 会被报成「这条不存在」。现在保留首个错误。
- **`timeoutMs` 只是标签**：10 个工具都不接收 `exec.signal`。现在整条链路透传到 `fetch`。
- CalDAV 侧补齐 `.icloud.com → .icloud.com.cn` 区域回退。
- 资源 href 拼接归一化尾斜杠。
- `deleteTodo` / `deleteContact` 带 `If-Match`；412 明确报「读取后被改过，未删除」。
- `buildVCalendar({ completed: true })` 不再产生两条 `STATUS`。
- `probe.mjs` 改读 `vtodoDeclared`。
- `unescapeText` 改成单趟替换。
- 401 发生在跨源重定向之后时给出明确提示。

### 文档

- `README.md` 改成双层结构：前半给普通用户，后半是技术参考。

### 打包

- 补 `LICENSE`（MIT）、`CHANGELOG.md`、`.gitignore`、`scripts.test` / `prepublishOnly`。
- `engines.dsh` 修正为 `>=0.1.5-rc.1`。
- `files` 带上 LICENSE / CHANGELOG；`npm test` 直接可跑。

### 移除

- IMAP 备忘录通道（从未实现）不再出现在工具面、README 与 `apple_targets` 输出里。

## 0.2.0 — 内部原型

CalDAV VTODO + CardDAV vCard 两条写通道，8 个工具：`reminder_add`、`reminder_add_many`、`reminder_lists`、`reminder_list_items`、`reminder_remove`、`reminder_update`、`contact_add`、`apple_targets`。
