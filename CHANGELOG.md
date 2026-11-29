# Changelog

## 0.3.3 — 2026-11-30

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
