# 更新记录 (Changelog)

## [2.0.7] - 修复正式版顶栏管理按钮不显示（dev 正常）

### 修复

- **正式版顶栏「卡比」管理按钮不再缺席**：正式版以 `@run-at document-idle` 注入，通常早于
  B 站新版首页（Vue SPA）渲染出顶栏；此时 `.right-entry__main / .right-entry` 还不存在，
  `addBlacklistManagerButton()` 只 `console.warn` 就返回，**没有任何重试**。而观察器只观察
  信息流容器（主页 `#feedchannel-main`），顶栏不在其子树内、等不到顶层 mutation，
  于是按钮永久不出现。dev 加载器要先经 `GM_xmlhttpRequest` 拉包再 `eval`，天然晚几百毫秒，
  反而躲过了这个竞态 —— 这就是「dev 版一切正常、正式版看不到功能图标」的根因。
  现在：
  - 容器缺失时改为**排队重试**（`scheduleHeaderButtonRetry` 轮询等容器出现）；
  - 新增 `installHeaderButtonMountHooks()`：`load` 事件 + 0/500/1500/3000/8000ms 错峰补挂；
  - 非播放页的 8s 兜底巡检、播放页的 2.5s 定时器也各补一次 `addBlacklistManagerButton()`
    （函数幂等，已有按钮会提前返回），即使 header 被重渲染顶掉也能自愈；
  - 容器缺失告警只打一次，避免重试路径刷控制台。
- 实测（dev 构建）：主页顶栏按钮正常单实例挂载（角标计数正常）、控制台无新增告警；
  `check:build` / 冒烟检查 / `node --check` 全通过。

## [2.0.6] - 修复多语言改动导致主页功能失效

### 修复

- **主页重新可用**：上一轮「多语言支持」把 `isCurrentPageMain()` 改成“必须命中语言前缀”，
  但 `getLangPrefixes()` 只返回 `/zh-Hans`、`/en`、`/ja` 等**非空前缀**，没有默认语言的空前缀。
  于是默认主页路径 `/`（以及 `/index.html`）不再被识别为主页，`initializeScript()` 走到
  “不支持的页面”直接 `return` —— 主页上插件完全不初始化（无面板、无观察器、不屏蔽卡片）。
  现在 `getLangPrefixes()` 把 `zh-Hans` 映射为空字符串，并新增 `getLangPrefix()` /
  `stripLangPrefix()` 统一处理语言前缀；`isCurrentPageMain/Video/Category/Ranking` 都改为
  “去掉语言前缀后再判断”，默认语言与 `/en/`、`/ja/` 等本地化路径判定口径一致。
- 实测（dev 构建）：主页 `kind=main`、34 张卡片全部判定、命中黑名单的卡片正常隐藏；
  搜索页等其它页面判定与屏蔽无回归。

## [2.0.5] - 多语言支持与播放页修复

> 该版本当时未单独记录条目，此处按提交补记（`5c9328f bilibili/en supply`、
> `5a8d335 多语言支持`、`0941c32 修复video页`）。

### 变更

- 新增多语言（i18n）支持：首页/播放页等按语言前缀（`/en`、`/ja`、`/zh-Hant` 等）适配；
  其中“默认语言无前缀”的处理缺陷在 2.0.6 修正。
- 英文站点（bilibili/en）相关适配。
- 播放页相关修复。

## [2.0.4] - 预覆盖防闪烁 + 行为一致性修复

### 修复

- **删除黑名单规则后不再只影响被点的那一张卡**：新增 `rejudgeAllVideoCards()`——
  删除规则（精确 / 正则 / 分类标签 / 视频标签）后会清掉卡片装饰与三张去重表并重判整页，
  所有被该规则屏蔽的卡片立即恢复显示。「屏蔽原因」按钮的 tooltip 也改为与实现一致的
  「从黑名单删除该规则，并重判本页卡片」（旧文案声称"不影响黑名单规则"，与实际行为相反）。
- **修改面板配置后立即生效**：`onGlobalConfigSaved(key)` 会对 15 个影响判定/外观的配置项
  （屏蔽类型开关、显示方式、加载时隐藏、flagAlwaysFetchTName 等）触发整页重判，
  不再需要刷新页面；`logLevel` / 面板滤镜 / 悬停延迟等纯外观项不触发。
- **队列异常中断后自动续跑**：`processVideoCardQueue` 的 `finally` 在队列仍有残留时
  重新唤醒一次，修复「一次异常后剩余卡片永远停在未处理模糊态」。
- **非播放页每 8 秒兜底巡检**：重连被整站替换的观察根 + 强制全量扫描一次，
  修复「观察器绑到游离节点后新卡片不再被屏蔽」（此前只有播放页有重连与周期扫描）。
- **空间页整页灰度改用全屏 `backdrop-filter` 遮罩**：不再给 `document.body` 加 `filter`，
  管理面板不再被一起灰掉，B 站吸顶栏与管理面板的 `position: fixed` 恢复视口基准。
- **1.x `flagKirby` 迁移真正生效**：旧判据 `blockDisplayMode === undefined` 在默认值合并后
  永不成立（迁移是死代码），改为「存储里原本没有 `blockDisplayMode` 键」才迁移。
- **网络拦截对齐 DOM 侧行为**：补 `flagInfo` 闸门（关掉「标题/UP主名」后不再删推荐条目）；
  读取响应 body 失败时退回原始响应，避免把成功的页面请求包装成 reject。
- **拒绝空正则**：`//` 会被编译成「匹配一切」的 `new RegExp("", "i")`，现在解析阶段直接判无效。
- **`markAllVideoCardsPending` 补配置闸门**：关闭「加载时立即隐藏」或处于「取消屏蔽」时，
  进入播放页不再先把卡片糊一遍。
- **顶栏按钮重试不再永久卡死**：`waitForContainer` 增加超时回调，15s 超时后复位
  `headerButtonRetryScheduled`，按钮重试路径可再次生效（仅剩观察器兜底的问题已消除）。
- **统计刷盘不再丢增量**：先确认 `GM_setValue` 成功再推进快照，写失败时下轮重算重试。

### 工程

- 新增 `npm run check:build`（`scripts/check-build-integrity.js`）：零依赖的构建完整性检查，
  断言产物包含源码全部顶层标识符与 `defaultGlobalPluginConfig` 全部配置键（拦截
  `stripComments` 误删代码）、发布产物不含 dev 调试入口、`@version` 与 package.json 一致。
- 新增 `npm run verify`：`build → check:build → node --check → git diff --exit-code -- dist`，
  把「源码改了但产物没重建」从人眼负责变成命令级拦截。
- **接口缓存治理**：10 分钟 TTL 命中/过期即删、每个缓存 Map 上限 400 条（超出淘汰最旧）、
  失败结果写入 60 秒负缓存 —— 长会话下缓存不再单调增长，也不会对同一个失效 BV 反复发请求。
- **面板局部刷新**：新增黑名单规则只刷新对应那一个列表，不再重建整个「插件配置」页
  （此前每加一条规则都会清空未保存的输入并抖动一次）。
- **接口限速串行化**：全局 50ms 最小间隔改为 Promise 链串行获取，
  并发调用（卡片队列 + 自动连播）不会再同时放行。
- **编辑器类型护栏**：新增 `jsconfig.json` + `types/globals.d.ts`（声明 `GM_*` /
  `unsafeWindow` / `__DSH_DEV__`）。src 没有 import/export，TS 会把全部模块视为同一全局作用域，
  编辑器打开即可提示「未定义变量 / 拼写错误」；跑完整检查需自行 `npx tsc -p jsconfig.json`。
- **已知限制（未修）**：搜索页顶部「UP主精选」横排卡的作者链接在卡片节点之外，
  名称类规则对这类卡片不生效（既有行为，已在 `getVideoCardInfo` 注释说明原因与不可取的做法）。

### 修复（瀑布流“闪烁”）

- **新出现的卡片/广告从第一帧起就被遮盖**：此前"未处理"遮盖依赖 JS 在
  `MutationObserver` 回调 / 下一轮扫描里给元素写内联 `filter`；而瀑布流卡片（尤其**广告类**
  卡片：它们要等 `blockMainPageAds` 的 200ms 合并调度才被处理）是先插入并绘制、稍后才被罩住，
  肉眼就是"亮一下再变糊"的闪烁。
  现在改为**CSS 预覆盖**（与播放页广告同一思路）：
  - 卡片：`html.bilibili-blacklist-page-*` + `html.bilibili-blacklist-pending-cover`，用
    `:not([data-bl-card-done])` 罩住"还没判定完"的卡片；判定提交时打 `data-bl-card-done` 摘罩。
  - 主页/搜索页/排行榜广告：新增 `html.bilibili-blacklist-main-ad-pending` + `:not([data-bl-ad-done])`；
    `blockMainPageAds` 改为走 `resolveAdElement`（先打已判定标记，再按显示模式遮蔽），
    预覆盖与正式遮蔽之间不再有空档。
  - 页面类型类在**求值期**就写到 `<html>` 上（不等 DOMContentLoaded）；
    重判、取消屏蔽、改配置时同步预覆盖类，避免重判期间亮一下。
- **回退一次“已移除卡片收尾”**：出队时跳过 detached 卡片不再清 pending 滤镜/标记已处理 ——
  节点被 B 站复用回插时会因为"已处理"而永远不糊（或因为清过滤镜而亮一帧），保持原样更安全。
- dev 构建新增 URL 标记 `#bl-flash-probe`：新插入的卡片/广告若在任何检查点（插入时 / 下一帧 / +150ms）
  没有被遮盖，会打印 `[FLASH][dev]` 到控制台，便于以后回归这个现象。

### 修复（预覆盖“永久模糊”）与浏览器测试钩子

- **修复预覆盖“永久模糊”**：`markCardPendingDone` 以前只给 `getRealVideoCardElement()` 归一后的
  元素打“已判定”标记，而 CSS 预覆盖命中的是**卡片选择器** —— 两者不是同一个元素时（搜索页真实元素
  是父级、主页部分卡片是外层 `.feed-card`），CSS 罩子永远摘不掉，整页卡片会一直保持模糊。
  现在卡片元素与真实元素都会打标记；并在 `scanAndBlockVideoCards` 里加了兜底：
  凡是已判定/已屏蔽的卡片都会补打标记（扫描本身是周期性的，可自愈）。
- **dev 新增浏览器测试钩子**：`#bl-mute`（强制暂停并静音所有音视频，测试视频页必须带）、
  `#bl-cover-audit`（3s/10s 打印预覆盖/队列状态）。工程级测试约定见仓库根 `AGENTS.md`。

## [2.0.3] - 管理面板半透明滤镜改为可选

### 新增

- **「插件配置 → 外观与滤镜 → 面板半透明滤镜」开关 + 可拖动透明度滑块**
  （配置键 `flagPanelGlass` / `panelGlassOpacity`）：
  - 开启后管理面板半透明、透出页面内容并叠加 `backdrop-filter: blur()` 背景模糊；
  - 透明度滑块范围 `0.2 ~ 1`、步进 `0.05`，**拖动中实时生效**（`input` 事件只改内存配置），
    **松手才落盘**（`change` 事件才写存储）——避免拖动过程中高频写存储；
  - 滑块旁边显示百分比，并配一个「重置」按钮恢复默认透明度；
  - 下限刻意取 `0.2`：再低面板里的文字与列表就看不清了；
  - 取值范围仍由 `src/data/settings.js` 的 `SETTING_CONSTRAINTS` 提供，面板不写死 min/max。
- **开关关闭时滑块与「重置」按钮置灰禁用**（`disabled = true`，并在 `title` 里说明
  「先开启面板半透明滤镜再拖动」），开启后恢复可用；改完**立即生效，无需刷新页面**。

### 变更

- **默认外观变化：管理面板从半透明变为完全不透明，需要时在插件配置里开启。**
  2.0.2 及以前面板常开 `opacity: .85` + `backdrop-filter: blur(8px)`；现在这套毛玻璃外观
  只在「外观与滤镜 → 面板半透明滤镜」开启时生效，**想保留旧观感的用户请手动把它打开**
  （旧的 `0.85` 已作为 `panelGlassOpacity` 的默认值保留，开启后与旧版一致）。
- **为什么默认关闭**：面板的用途是看清并操作黑名单，半透明会让面板文字与背后的页面内容
  叠在一起，在浅色/深色主题下都可能降低可读性；毛玻璃属于观感偏好，不该当作所有人的默认外观。
- **实现方式**：样式表里只留 `opacity: var(--bilibili-blacklist-panel-opacity, 1) !important`
  与 `blur(var(--bilibili-blacklist-panel-blur, 0.01px)) !important`，实际值由
  `applyPanelGlassStyle()` 写在面板的内联样式上（开关与滑块都只改这两个变量）。
  关闭时的模糊用 `0.01px` 而非 `0px`：Chromium 里 `blur(0px)` 与完全不启用 `backdrop-filter`
  在合成层上不完全等价，极小值可避免「关闭后仍留副作用」。
- 该变量作用于**整个面板（含全部子元素，这是 `opacity` 的语义）**，与卡片「未处理」遮盖
  （`src/core/core.js` 的 `PENDING_FILTER_STYLE`）、空间页整页灰度是两回事，改动时不要混在一起。

## [2.0.2] - 修复版

### 修复

- **恢复用户空间页的整页灰度**：`2.0.1` 移除了空间主人命中黑名单时的 `document.body`
  灰度类与 `.bilibili-blacklist-grayscale` 规则，导致对被屏蔽 UP 的空间页（`space.bilibili.com`）
  不再有任何整体视觉提示。现已恢复为 `2.0.1` 之前的行为：
  - `src/pages/pages.js`：`addBlockButtonToUserSpace` 按屏蔽状态增删
    `document.body` 上的 `bilibili-blacklist-grayscale`；
  - `src/ui/styles.js`：恢复 `.bilibili-blacklist-grayscale { filter: grayscale(95%) }`。

  这是**有意保留**的行为，请勿以「会误伤合集/收藏夹」为由再次移除（这正是 `2.0.1` 的改动）。
  已知代价：`favlist` / 合集页中与该 UP 无关的视频一并变灰；`filter` 为 `position: fixed`
  的后代建立包含块，B 站吸顶栏改为随页面滚动；插件管理面板同样变灰。若要消除这些副作用，
  应改为全屏 `backdrop-filter` 遮罩层，而不是删掉灰度。

## [2.0.1] - 修复版

### 修复

- **竖屏视频不再漏判**（影响「屏蔽竖屏视频」与自动连播跳过）：
  手机竖拍的视频 B 站按「横屏尺寸 + `rotate=1`（顺时针旋转 90° 显示）」上报，
  早期版本只取 `width/height`、忽略 `rotate`，会把这类视频算成横屏（例如
  `1920x1080 + rotate=1` 算成 1.78）—— 于是它们既不会被屏蔽，也不会被自动连播跳过。
  现在改为按**显示方向**换算宽高比后再比阈值；卡片判定、自动连播、网络拦截三处共用同一实现。
- **自动连播的切换不再“假成功”**：播放器的 `changeVideo` / `switchVideo` 等方法多数返回
  `undefined`，旧逻辑把「返回值不等于 false」当成切换成功就直接返回，既不点推荐卡片、
  也不跳转 —— 表现就是“遇到该跳过的视频没有任何反应”。现在改为调用后核对当前 BV
  真的变了才算成功，否则回落到「点推荐卡片 → 直接跳转」，保证最终一定离开被屏蔽的视频。

### 变更

- **用户空间页取消整页灰度**：空间主人命中黑名单时，旧版会给 `document.body` 加
  `filter: grayscale(95%)`，把「我追的合集/收藏夹」里与该 UP 无关的视频一起灰掉。
  现在只保留 UP 名旁的「已屏蔽 / 屏蔽」按钮与名字删除线，不再覆盖页面内容。
- **dev 产物与发布产物分文件**：`npm run build:dev` 输出 `dist/bilibili-blacklist.dev.user.js`
  （`@name` 带 ` -Dev` 后缀、不写 `@downloadURL/@updateURL`），不再覆盖入库的发布产物；
  油猴加载器（`test/bilibili-blacklist.dev.user.js`）已同步指向新文件名。

### 工程（对使用者无感，但影响后续维护）

- **消除重复知识**，同类规则收敛为单一真源：屏蔽类型元数据（`src/domain/block-types.js`）、
  配置默认值与取值约束（`src/data/settings.js`）、分类标签/视频标签/竖屏判定（`src/domain/matchers.js`）、
  统计字段与面板设置项（由上述真源派生）。
- **`ui.js` 拆分为 8 个模块**（styles / icons / card-buttons / overlay / header-button /
  stats-display / panel / settings-panel），并新增 `scripts/check-bundle.js`（`npm run check`）：
  零依赖地把构建产物装载起来做冒烟检查（整包求值、顶层声明无重复、初始化到面板建成为止）。
- **队列异常兜底**：判定队列不再因为单张卡片的异常而永久停摆（异常时按“放行”收尾并继续）。
- 构建产物行尾统一为 LF；构建时校验 `src/` 下每个 `.js` 都已登记，漏登记直接报错。

## [2.0.0] - 合并重写版

本版把 **bilibili-blacklist-remake 0.8.0（AI 完全重写版）的全部功能合并回本工程**。
工程目录、包名、`@name`、`@namespace`、git 仓库与发布产物名一律沿用旧版，
总版本号从 `1.2.4` 直接跳到 `2.0.0`；remake 目录自本版起冻结为只读归档（见
`../bilibili-blacklist-remake/ARCHIVED.md`）。

### ⚠️ 升级须知

- **脚本身份未变**：`@name Bilibili-BlackList`、`@namespace https://github.com/HeavenTTT/bilibili-blacklist`，
  Tampermonkey 会自动把 1.x 升级到 2.0.0，旧的黑名单与配置**原样保留**（GM 存储 key 未改动：
  `exactBlacklist` / `regexBlacklist` / `tNameBlacklist` / `globalConfig` / `tagNameList` / `tLastTime`）。
- **旧 `flagKirby` 自动迁移**：1.x 的「遮挡被屏蔽视频」布尔开关会被读成
  `blockDisplayMode = kirby`（开启）或 `hide`（关闭），随后改由新的三态下拉控制。
- **网络拦截默认关闭**：`flagNetworkIntercept` 默认 `false`，保持 1.x「只动 DOM、不动请求」的边界；
  需要时可在面板「插件配置 → 网络与性能」开启。
- **如果你装过 Remake 版**：请卸载 `Bilibili-BlackList Remake` 脚本，它与本版功能重复。
- **权限变化**：`@grant` 新增 `unsafeWindow`（1.x 代码其实一直在用却未声明）与 `GM_registerMenuCommand`；
  首次升级时油猴可能会重新询问权限。

### 新增功能（来自 remake）

- **视频标签屏蔽**：通过 `/x/tag/archive/tags` 读取视频标签，支持在卡片上直接添加规则；
  面板新增第 5 个标签页「屏蔽标签」；音乐标签（`tag_type=bgm/music` 或带 `music_id`）与话题标签
  （`tag_type=topic` 或名称以 `#` 开头）不展示、不参与匹配。
- **动态页支持**（`t.bilibili.com`）：以整条动态 `.bili-dyn-list__item` 为屏蔽单位。
- **排行榜/热门页支持**（`/v/popular/rank…`、`/v/popular`、`/ranking…`）。
- **网络拦截**（可选，默认关闭）：在 Fetch 层改写首页推荐、相关推荐等 4 个接口的响应，
  命中黑名单的条目直接不下发；判定只复用卡片判定的缓存，不额外发请求。
- **按天持久化的屏蔽统计**：今日 / 近 7 天 / 累计屏蔽与拦截、7 日趋势柱；面板头部可折叠明细
  （屏蔽原因 6 项 + 网络与请求 6 项 + 累计与趋势 6 项）。
- **按类型独立的显示模式**：全局 `blockDisplayMode`（模糊遮盖 / 模糊遮盖加卡比 / 隐藏卡片）
  + 「标题/UP主名 / 广告 / 分类标签 / 视频标签 / 竖屏 / 软广(CM)」6 个可单独覆盖的下拉。
- **屏蔽原因可视化 + 一键放行**：卡片显示具体原因（`屏蔽原因: UP: xxx` / `标签: xxx` / `视频标签: xxx`）；
  UP 名精确匹配与分类/视频标签命中的原因可点击，删除该条规则并只重判这张卡片。
- **卡片标签汇总按钮**：不再逐个渲染标签按钮，改为「分类 N / 标签 M」两个汇总按钮 + 悬停浮层。
- **列表模糊搜索**：精确匹配 / 正则匹配 / 屏蔽分类 / 屏蔽标签四个列表新增搜索框。
- **正则增强**：支持 `/pattern/flags` 写法、编译缓存、非法正则跳过并告警。
- **判定中视觉反馈**：新卡片先用 CSS `filter` 轻微模糊（不插 DOM、不改结构），判定完成后统一提交。
- **油猴菜单**：显示/隐藏顶部管理按钮、打开管理面板。
- **搜索页翻页 / 切视频即时识别**：包装 `history.pushState/replaceState` + `popstate`，
  翻页后重置卡片处理状态并补扫，切 P 也能正确触发自动连播处理。
- **开发体验**：`npm run build:dev` / `npm run dev` 产出带调试入口的 dev 构建
  （`window.__blacklistExpose`、`#bl-open-panel` 面板自检、`#bl-probe-fields` / `#bl-probe-dom` 字段与 DOM 勘查），
  **发布构建不含**任何调试代码；dev loader 支持双 URL 交替 + 最多 6 次重试 + 页面角标诊断。

### 修复（来自 remake）

- **竖屏屏蔽不再被计入「分类标签」**：1.x 里 `type === "vertical"` 会 `countBlockTName++`，
  导致面板上 `总数 = 各类型之和` 永远对不上；现在竖屏有独立计数。
- **取消/恢复屏蔽时回退计数**：新增 `data-bl-block-type` 标记，卡片恢复显示时按原类型回退，
  不再出现「卡片恢复了、计数还在涨」。
- **解析不到 UP 名/标题的卡片不再被误屏蔽**：1.x 会以「卡片已被隐藏」为由强制继续屏蔽，
  并留下 `blockType = "none"` 的不计数状态；现在一律放行显示。
- **view 接口异常不再造成批量误屏蔽**：1.x 的 `catch` 分支缺 `return`，异常时返回 `undefined`
  会被调用方当成「解析失败 → 按屏蔽处理」；现在返回 `null` 并重试一次后放行。
- **分类/视频标签解析失败按「放行」处理**：重排到队列末尾重试一次，再次失败放行（1.x 是按屏蔽）。
- **播放页不再临时改写用户的自动连播配置**：1.x 启动时会把 `flagSkipBlockedAutoplay` 置 `off`、
  2.5 秒后在定时器里恢复，导致面板显示与实际持久化值被临时状态覆盖；已彻底移除。
- **顶栏管理按钮在 B 站改版后失效**：导航项容器已从 `.right-entry` 迁到 `.right-entry__main`，
  且新版导航项**不是 `<li>`**，1.x 的「`li` 数量 > 6」就绪判断永远为假，函数每次都在插入前静默
  `return`，按钮整体消失。现改为优先取 `.right-entry__main`（旧宿主兜底），
  就绪判断改为「容器内已出现 `a, li, .right-entry__item`」。
- **卡片按钮在 B 站重渲染后失效**：改为统一事件委托（`data-up-name` / `data-tag-name` +
  文档捕获阶段一个监听 + `findCardForButton()` 反查卡片）。
- **观察器在页面内切换视频后失效**：`#right-container` 可能被整体替换，1.x 会把观察器绑在游离节点上，
  此后新卡片与新广告全部漏处理；新增 `ensureObserverAttached()` 自动重连。
- **搜索页翻页后屏蔽延迟十几秒**：修复三处叠加原因 —— 出队时跳过已从 DOM 移除的旧卡片、
  只有真正发生网络请求才限速、接口请求加 5 秒 `AbortController` 超时。
- **主页判断漏了 hostname**：`t.bilibili.com/` 的 pathname 也是 `/`，1.x 会把它当主页
  （用主页选择器扫动态，一张卡都命中不到）；现在要求 `hostname === "www.bilibili.com"`。
- **正则每张卡片都 `new RegExp`**：非法正则会让整段屏蔽逻辑抛错中断；改为编译缓存 + 跳过告警。
- **精确匹配黑名单增删不对称**：匹配忽略大小写，但增删用 `includes` / `indexOf`（区分大小写），
  会产生只差大小写的重复项、且按不同大小写删不掉；现在统一走同一个查找函数。
- **`blockedVideoCards` 永不清理**：翻页/无限滚动后计数虚涨，`toggleShowAllBlockedVideos`
  还在操作已移除的节点；新增 `pruneDisconnectedBlockedCards()`。
- **面板首次打开计数标题为空**：创建面板后立即刷新一次。
- **「解析不出标签」的卡片永远拿不到标签组**：改为先 `ensureBlockContainerOnCard()` 保证容器存在。
- **队列判定条件放宽**：从 `upName && videoTitle` 放宽为 `upName || videoTitle`，
  只有 UP 名（或只有标题）的卡片也能按规则命中。
- **分区表缓存节流自相矛盾**：1.x 是 6000ms，注释却写「24 小时」；现在按 12 小时执行，
  并新增 feed（热门/排行榜）增量更新，用独立的 `tFeedLastTime` 12 小时节流。

### 新增设定：插件日志分级开关

- 面板「插件配置 → 网络与性能」新增 **`插件日志`** 下拉框（配置键 `logLevel`），三档：

  | 选项 | 取值 | 包含 |
  | --- | --- | --- |
  | 完全关闭（**默认**） | `off` | 除错误与告警外，插件不输出任何日志 |
  | 关键信息 | `info` | 分页初始化、脚本装载、自动连播跳转/停止等用户能感知的动作 |
  | 全部 | `verbose` | 再加上缓存刷新、观察器重连、每次网络拦截的过滤结果等过程性细节 |

- **错误与告警不受本开关影响**：所有 `console.error` / `console.warn` 调用点**保持原样、
  不经过日志模块**，因此永远输出。出问题时不会因为"日志关了"而什么都看不到。
- 实现：新增 `src/utils/logger.js`，提供 `blInfo()` / `blVerbose()` 两个分级入口
  （每次调用时读一遍级别，因此**改配置立即生效、无需刷新页面**）。
  全库 `console.log` 从 **43 处收敛到 1 处**（logger 自身的实现），其余全部改为分级调用：
  关键信息 18 处、过程细节 25 处。
- 详细档走 `console.debug`：它在 DevTools 默认的 "Info" 级别下不显示，
  想看时把 Console 级别切到 "Verbose" 即可，属于额外的一层过滤。
- 取值非法时（历史配置或手改）由 `storage.js` 回落到默认的 `"off"`。
- `src/utils/logger.js` 在 `build.config.json` 的模块顺序里紧跟 `storage.js`
  （分级函数是函数声明、有提升兜底，但排在配置之后语义更清楚）。

### 新增设定：首次进入播放页不执行自动连播处理

- **首次进入播放页（冷启动打开某个 `/video/` 链接）时，不执行「自动连播遇到被屏蔽视频」的
  任何动作**（不跳过、不停止播放）。用户从站外点进来、或在地址栏打开一个被屏蔽的视频，
  说明他是有意要看这个视频的，此时不该由插件抢先把它跳走或停掉。
- 只有当他**真的让 B 站往下走**了才恢复处理：点击「接下来播放 / 相关推荐」里的卡片，
  或自动连播切到下一个视频 —— 也就是 `watchVideoSwitch()` 检测到 BV 真的变化的那一刻，
  由它把抑制解除。
- 实现：`autoplay.js` 新增运行期标志 `suppressAutoplaySkip`（`check()` 开头直接返回），
  `pages.js` 的 `initializeVideoPage()` 置 `true`、`watchVideoSwitch()` 置 `false`。
  **只用一个标志，全程不改 `globalPluginConfig`** —— remake 时期移除过旧版那种
  「临时把 `flagSkipBlockedAutoplay` 改成 `"off"`、2.5 秒后再改回来」的做法，
  因为它会让面板显示的与实际持久化的配置短暂不一致；本次刻意不重复那个错误。
- 抑制只作用于自动连播模块：卡片屏蔽、广告、分类/视频标签判定等一律不受影响。
  该视频本身若命中黑名单，它在推荐列表里的卡片**照常被遮挡**（这是「标记」而不是「跳走」）。
- 实测（真实播放页）：冷启动打开 `/video/BV1uv411q7Mv`，走到
  `视频播放页屏蔽功能已启动（header 已正常）` 全程未触发任何连播动作；
  随后点击「接下来播放」里的一张卡片，输出
  `检测到页面内切换视频，广告重新覆盖并等待新元素: BV1jQ4y1s7j2`（该日志位于解除抑制之后），
  确认切换后处理已恢复。

### 本版额外修复（合并时发现）

- **油猴菜单「显示/隐藏顶部管理按钮」只能关、开不回来**：`addBlacklistManagerButton()` 的存在性判断用的是
  `querySelector(...)`（只看元素在不在 DOM 里，不看是否被隐藏），而
  `toggleHeaderButtonVisibility()` 关闭时只是 `btn.style.display = "none"` —— 元素还留在 DOM 里，
  于是再次打开菜单时 `querySelector` 仍然命中、函数直接 `return`，那个元素永远停在隐藏状态。
  现在关闭时**把元素摘掉**（`btn.remove()`），后续调用才能重新创建；打开时若元素不存在则补建。
  这个 bug 在 remake 里就有，不是合并弄丢的。
- **油猴菜单「打开黑名单管理面板」在不支持的页面上静默失效**：它只在 `managerPanel` 已存在时才动作，
  而 `/bangumi/`、`/account/*` 这类页面会在 `initializeScript()` 创建面板之前就 `return`，
  菜单项点了毫无反应。现在改为按需 `createBlacklistPanel()`（该函数自身幂等），任何页面都能打开面板。
- **油猴菜单缺少授权时完全无提示**：`initTampermonkeyMenu()` 原本在
  `typeof GM_registerMenuCommand !== "function"` 时静默 `return`，导致「菜单里没有这两项」这种情况
  既无日志也无从判断。现在会明确 `console.warn`，并说明这是油猴在脚本更新后未重新批准新增 `@grant`
  （1.2.4 只声明了 3 个 grant，2.0.0 才加入 `GM_registerMenuCommand`）导致的、以及解决办法
  （删除脚本后重新安装）；注册成功时也会打一行确认日志。

- **视频页顶栏管理按钮过早插入被顶掉（回归修复）**：remake 末期那次「修复顶栏管理按钮在 B 站改版后失效」
  只改了 `ui.js`，把就绪判断从 `querySelectorAll("li").length <= 6 → return`
  （**>6 个导航项才算渲染完**）放宽成 `if (!rightEntry.querySelector("a, li, .right-entry__item")) return`
  （**容器里有任意一个导航项就算就绪**）。旧的 `li > 6` 阈值虽然脆，却顺带挡住了视频页的过早插入；
  放宽之后就丢掉了这层保护 —— 视频页顶栏异步渲染，脚本启动时 `.right-entry__main` 里往往已有
  1~2 个骨架导航项，判断当场放行，按钮被插进尚未渲染完的 header，随后 Vue 重渲染整块容器把它顶掉。
  现在：① `pages.js` 的启动阶段对视频页**不再**立即挂载（只由「5s 静默 + 等 `.right-entry` 就绪」
  之后的回调负责）；② 闸门放进 `addBlacklistManagerButton()` **内部**
  （`if (isCurrentPageVideo() && !videoHeaderReady) return`），因为观察器的兜底重挂
  （`scheduleHeaderButtonRefresh`）触发时机与静默期无关，只靠调用点过滤拦不住它；
  ③ 新增 `scheduleHeaderButtonRetry()`：容器已出现但导航项还没渲染完时，用
  `waitForContainer(".right-entry__main, .right-entry", …, 250, 15000)` 轮询补挂 ——
  这种状态下 B 站不一定会再触发 DOM 变更，只靠观察器兜底可能永远等不到。
- **排行榜页识别漏了热门页**：`isCurrentPageRanking()` 原本只匹配 `/v/popular/rank`，
  漏掉 `/v/popular` 与 `/ranking`；现在用锚定前缀 `/^\/(v\/popular(\/rank.*)?|ranking)/` 覆盖。
- **排行榜卡片只在 core.js 的选择器里**：观察器的 `INCREMENTAL_CARD_SELECTOR` 漏了
  `.rank-item / .video-card / .rank-card`，这些卡片只能靠首屏 600ms 那一次全量扫描处理。
  现在两者共用 `RANKING_CARD_SELECTOR`；只在排行榜页追加，避免 `.video-card` 在其它页面过于宽泛。
- **视频页顶栏未就绪时面板数字全冻结**：`refreshBlockCountDisplay()` 原本整个函数提前 `return`，
  把面板标题与统计明细一并跳过，顶栏超时兜底路径（最长 21s）下面板完全不更新；
  现在提前返回只保护顶栏角标。
- **`scripts/dev.js` 加载器地址推导顺序错误**：`LOADER_URL` 在第 38 行调用了第 40 行才定义的
  `pkgName()`，且 `pkg` 变量那时还不存在（靠函数提升才没崩）；已改为由 `package.json` 的 `name` 稳定推导。

> 上面第 1 条由浏览器实测确认：在真实播放页上按钮挂载于顶栏（导航项第 2 位、`listitem "6"`），
> 点击可正常开/关管理面板，多次点击与多次重渲染后依然在；`#bl-open-panel` 自检 20 项 PASS。

### 有意移除的旧版实现

以下都是旧版的 bug 或已被取代的实现，**按 remake 处理，不再保留**：

| 旧版实现 | 为什么不保留 |
| --- | --- |
| 每张卡片无差别 `await sleep(200)` | 纯等待，一页 30 张白等 6 秒；现在只有真发请求才限速 |
| 观察器每批 mutation 各排一个全量重扫 | 切视频时的 mutation 风暴会排大量重复定时器；现在增量处理 + 合并调度 |
| 广告无去重标记、每批重查 9~10 个选择器 | 现在用 `data-bl-ad-done` 去重 + CSS 预覆盖 |
| `rescanVideoPageTimer` / `lastHandledBv` / 注释掉的 focus·blur 监听 / 观察器里被注释掉的按钮重挂 | 死代码；观察器里被注释掉的那行正是顶栏按钮消失的成因之一 |
| `hideAllCardsByTagName(tagName)` 的未使用参数 | 加一条规则会重隐**所有**标签命中卡片；死参数已去掉 |
| 日志前缀 `[bilibili-blacklist]` / `[Bilibili-Blacklist]` / `[bililili-blacklist]` 混用 | 统一为 `[🫥BlackList]` |
| 面板标题 `已屏蔽视频 (N = a + b + c + d)` | 算式与计数口径对不上；改为 `已屏蔽视频 N` + 可折叠明细 |
| 配置页单一标题「全局配置开关(部分功能刷新后生效)」与 `<hr>` 分隔线 | 改为 5 个分组标题（屏蔽类型开关 / 分类数据与缓存 / 显示方式 / 交互 / 网络与性能） |
| 面板 500px 宽、纯文本 `×` 关闭按钮 | 改为 600px（`max-width: 80%`）+ 毛玻璃 + SVG 关闭按钮 |
| 开发调试入口随发布构建注入 | 改为仅在 `--dev` 构建注入，发布产物不含 |

### 变更（工程）

- 构建系统改为**配置驱动**：模块顺序、userscript 元数据、输出文件名/目录集中在 `build.config.json`；
  `src/` 下所有模块改为纯顶层代码，由构建器统一包一个 IIFE（不再依赖 `main.js` 的特殊去包装逻辑）。
- `package.json` 新增 `build:dev` 脚本；`author` 保持 `HeavenTTT`，
  `contributors` 增加 `DeepSeek Harness (AI)`（本版功能由 AI 编写，免责声明见 README）。
- `scripts/dev.js` 默认双栈监听（`::`），递归监听不可用时降级为 500ms 轮询；
  加载器地址由 `package.json` 的 `name` 推导。
- `.gitattributes` 改为 `* text=auto eol=lf`，工作区统一 LF。
- `.gitignore` 补 `.venv/`、`*.log`、`.dsh-roleplay/`；**`dist/` 继续保持入库**
  （GreasyFork 533940 的 `@downloadURL` 指向它）。

---
## 归档：重写版历史（0.1.0 – 0.8.0）

> 以下记录来自已冻结的 `bilibili-blacklist-remake` 工程，内容原样保留供追溯。
> 其中 0.7.5 提到的 `src/storage/migration-data.js` 实际从未入库（已核实不存在），
> 它描述的旧黑名单迁移数据由 `test/testBlackList.json` 承载。

---

## [0.8.0] - 屏蔽原因可视化与一键取消（删除规则 + 刷新卡片）

### 变更
- **屏蔽原因显示具体内容**：被屏蔽的卡片不再显示「屏蔽」按钮（改为容器 `is-blocked` class 控制显隐，
  而非删除元素，避免重扫时按钮被重新加回），改为显示具体屏蔽原因按钮：
  - UP 名精确匹配 → `屏蔽原因: UP: xxx`；
  - 分类标签 → `屏蔽原因: 标签: xxx`；
  - 软广 / 竖屏 / 广告 → 类型文案；
  - 正则匹配 → `屏蔽原因: 正则匹配(无法定位具体规则,请在面板移除对应正则)`。
- **一键取消 = 删除黑名单规则 + 只刷新该卡片**：
  - 点击可取消的原因按钮（仅 UP 名精确匹配 / 分类标签支持）：
    1. 把对应规则从 `exactMatchBlacklist` / `tagNameBlacklist` 删除并持久化，面板列表同步刷新；
    2. 只对这张卡片做处理：恢复显示（撤销计数 / 移除原因与遮罩 / 清除隐藏样式）→ 重新入队完整判定，
       判定期间以 pending 模糊作为“重新检查中”的视觉反馈。
  - 重新判定时：若还有其它屏蔽原因（其它 UP 名规则 / 正则 / 其它标签 / 软广 / 竖屏 / 广告）
    会继续屏蔽并刷新为新原因；没有则保持显示 —— 满足“取消一次后重新完整检查”。
  - 正则匹配（无法定位具体规则）、软广、竖屏、广告不支持一键取消，仅展示原因。
- **队列判定对齐**：精确匹配命中即记录具体 UP 名；标签命中返回具体标签名（`getBlacklistedTagName`）；
  已有标签组的卡片（取消后重判）用缓存的接口数据补做 tname / 竖屏完整判定，不重复挂标签。

### 已知取舍
- 删除规则是全局的（黑名单本就如此）：取消某 UP 名的屏蔽会影响所有该 UP 名的卡片；
  卡片重判是按“被点击的那张 + 定时补扫/观察器”逐步进行的。
- 网络拦截层不改：命中黑名单的条目仍在推荐/相关接口响应层被删除，不生成卡片，因此没有取消入口。
- 遮挡模式为「隐藏卡片」时卡片不可见，无法点原因按钮；请先用面板「取消屏蔽」临时显示所有卡片再逐张操作。

## [0.7.7] - 播放页广告同节奏处理、切视频重处理、队列判定提速、搜索页翻页重置

本次包含两批改动：**播放页广告处理对齐视频卡片的三段式流程（覆盖 → 等初始化 → 判定）**，
以及**卡片队列判定分阶段提速 + 搜索页翻页状态重置**。

### 关键修复（队列 / 接口 / 搜索页）
- **搜索页翻页后屏蔽延迟十几秒**。三个原因叠加，全部处理：
  1. **旧卡片空转**：翻页后上一页遗留在队列里的卡片虽然已从 DOM 移除，循环照样给它们
     发一次接口请求 + 等一次 `processQueueInterval`，把新一页的卡片堵在队尾。
     现在出队时跳过 `isConnected === false` 的卡片。
     （刻意不做“清空队列”：已加过 pending 遮盖的卡片被清掉后就再没人给它 `clearPendingFilter`，
     会永久停在模糊态。）
  2. **无差别限速**：旧实现对每张卡片都 `await sleep(200)`，哪怕它压根没发请求，
     一页 30 张仅等待就要 6 秒。现在**只有真正发生网络请求时才限速**，
     纯本地判定的卡片立即处理下一张（连续 20 张会主动让出一次主线程避免长任务）。
  3. **接口请求没有超时**：一个挂起的请求会把整条串行队列永久卡死。
     现在用 `AbortController` 加 5 秒超时。
- **网络异常导致的误屏蔽**：`getBilibiliVideoApiData` 的 `catch` 分支**缺 `return`**，
  异常时返回 `undefined` 而非 `null`，会落到调用方的“解析失败”分支被当作应屏蔽处理。
  已修复为 `return null`。
- **解析不到 UP 名的卡片被误判为 tname 失败**：旧实现要求卡片上已存在按钮容器才挂标签组，
  没有容器的卡片永远解析不出标签 → 重试后被当作命中分类黑名单屏蔽。
  现在改用 `ensureBlockContainerOnCard()` 保证容器存在。

### 变更（队列判定与配置）
- **判定分两阶段，本地优先**（`processVideoCardQueue`）：
  - **阶段 A（零网络）**：软广链接 > UP主名精确匹配 > 正则匹配，命中即可直接提交，
    不发请求、不限速等待。`isBlacklisted` 拆为 `isExactBlacklisted` / `isRegexBlacklisted`，
    优先级在代码里显式表达。
  - **阶段 B（网络）**：只有阶段 A 未命中时，才请求 view 接口做分类标签 / 竖屏判定。
- **新增配置 `flagAlwaysFetchTName`（默认开启）**：
  - **开启**：阶段 A 已命中的卡片仍会补一次请求以显示分类标签按钮，但被放进**低优先级
    补标签队列**，等主队列判定完才处理 —— 标签始终可见，且不占用其它卡片的判定时间。
  - **关闭**：已命中的卡片不再请求接口，队列处理明显更快，代价是这些卡片上看不到分类标签。
  - 面板「插件配置」页新增「始终获取分类标签」开关。
- **搜索页翻页/换关键词处理**（`watchSearchPageChange`）：
  通过通用的 `installUrlChangeWatcher()`（`popstate` + `history.pushState/replaceState` 包装，
  另有 2s 低频比对兜底）识别翻页，随后重置 `processedVideoCards` / `tnameRetriedCards` /
  `seenCards`，清除卡片上可能被复用节点带过来的旧装饰（旧 UP 名按钮、旧分类标签、遮罩、
  隐藏样式），再立即重扫并在 400/1200/2500ms 补扫。
  页面标识只取 `keyword/page/order/duration/tids/search_type`，避免 B 站追加埋点参数时误触发。
- **撤销屏蔽时回退计数**：新增 `data-bl-block-type` 标记与 `unmarkBlockedCard()`，
  卡片被恢复显示时按原类型回退对应计数，避免面板上“总数 = 各类型之和”对不上。

### 变更（播放页广告与观察器）
- **播放页广告改为“先覆盖 → 等同样的初始化 → 再按选择行为屏蔽”**（与视频卡片一致的三段式）：
  - **P0 预覆盖**：`ads.js` 求值期即注入 CSS 规则并给 `<html>` 加
    `bilibili-blacklist-ad-pending`，用与卡片相同的 `PENDING_FILTER_STYLE`
    （`blur(8px) grayscale(0.5) opacity(0.4)`，`core.js` 单一真源）把广告位罩住。
    纯 CSS、不插 DOM、不改结构，因此不与 B 站 header 的 Vue 渲染竞争；**等待期内才被插入的
    广告位也会在出现瞬间自动被罩住**，这是 CSS 方案相对逐元素 JS 遮盖的关键优势。
  - **P1 等初始化**：不再单独处理，完全复用卡片那一套（`5s` + `.right-entry` 就绪），
    时序未做任何改动。
  - **P2 判定提交**：新增 `resolveVideoPageAds()`，按 `flagAD` +
    `displayModeAD`/`blockDisplayMode` 决定遮蔽形态（hide / blur / kirby），
    **全部判定完成后才解除预覆盖**，同帧提交，无闪烁。
    `blockVideoPageAds()` 保留为兼容包装。
- **切视频后重新处理广告（双触发）**：
  - `observer.js` 在同一次 `addedNodes` 遍历里同时收集**新卡片**与**新广告元素**，
    任一出现即合并调度一次广告处理；触发后走全量 `querySelectorAll`（由
    `data-bl-ad-done` 去重），因此广告被包在未知容器里没被直接匹配到也能处理到。
  - `pages.js` 新增 `watchVideoSwitch()` / `installVideoSwitchWatcher()`：
    包装 `history.pushState/replaceState` 并监听 `popstate`，**用 URL 里的 BV**
    （而非 `getCurrentBv()` 优先读的播放器，后者更新更晚）即时识别页面内切视频；
    切换瞬间由 `onVideoSwitchedAds()` 重新加上预覆盖，等观察到新元素后判定并解除，
    新页面没有广告插入时由 `1.5s` 兜底解除。
- **观察器加固**：`observer.js` 记录 `observedRoot`/`observedTarget`，新增
  `ensureObserverAttached()`；播放页 2.5s 兜底 tick 里检查观察根节点是否已被整体替换
  （切视频时 `#right-container` 可能被换掉，此前会导致观察器绑在游离节点上、新卡片与
  新广告全部漏处理），失效则自动重连。该 tick 同时补一次广告判定作为低频兜底。
- **广告独立的容器创建方法**：新增 `ensureAdBlockContainer()`（`ads.js`），
  不再走卡片专用的 `getBlockContainerHost()`（找 `.card-box` / `.bili-video-card`）。
  只在广告元素 `position` 为 `static` 时才补 `relative` 并打 `data-bl-ad-pos` 标记，
  已有定位上下文的广告位一律不动，避免破坏其浮动/绝对定位布局；仍复用
  `bilibili-blacklist-block-container-host` class，**“屏蔽原因: 广告”标签行为不变**。
- **调度合并**：观察器里“每批 mutation 各排一个 `setTimeout` 做广告全量重扫 + 重挂顶栏按钮”
  改为合并调度（`scheduleVideoAdProcessing` / `scheduleMainPageAdProcessing` /
  `scheduleHeaderButtonRefresh`），切视频时的 mutation 风暴不再产生大量重复定时器。
  主页/搜索页广告改为“出现新卡片或新广告元素时”触发，不再每批 mutation 无条件重扫。

### 已知取舍
- 若 `.right-entry` 始终不出现（`waitForContainer` 超时后不回调，本次按要求未改动该时序），
  播放页广告会与卡片一样**保持预覆盖状态**（模糊可见），而不是像以前那样完全裸露。
- `blockedVideoCards` 仍是强引用 Set，切视频后旧节点会累积（计数按要求保持累计，未清理）。

## [0.7.6] - AI 作者 / 免责声明，测试方法仅 dev 构建生效

### 变更
- **AI 作者与免责声明**：userscript 元数据 `@author` 改为 `DeepSeek Harness (AI)`；
  构建产物顶部加入**免责声明横幅**，强调本插件由 AI（DeepSeek Harness）自动编写，非人工逐行开发，
  使用前请自行评估风险。`README.md` 同步加入免责声明与作者说明；插件管理面板「插件配置」页底部也显示免责声明。
- **测试方法分离**：将原先写在 `src/main.js` 里的调试/测试入口（`__blockTestRun` /
  `restoreCardsForUp` / `window.__blacklistConfig` / `window.__blacklistInterceptors` /
  `window.__blacklistExpose`）迁移到独立的 **`src/debug/dev-test.js`** 模块。
- **仅 dev 构建注入**：`build.js` 新增 `--dev` 标志，dev 构建（`npm run dev` /
  `npm run build:dev`）会附加 `src.devModules`（即 `src/debug/dev-test.js`），
  并在 IIFE 内定义 `__DSH_DEV__`；发布构建（`npm run build`）**不会包含**任何测试方法。
- `scripts/dev.js` 改为调用 `node build.js --dev` 启动 dev 构建。
- `package.json` 新增 `build:dev` 脚本；`author` 更新为 AI 作者，保留原版贡献者。

## [0.7.5] - 修复启动崩溃/闪烁/按钮失效/重复标签，新增网络拦截/遮挡模式重构/排行榜支持

### 关键修复
- **构建顺序导致的启动崩溃**：`pages.js` 段“立即初始化”会同步调用
  `installNetworkInterceptors()`，而 `interceptor.js` 的 `var NET_INTERCEPT` 尚未求值
  （为 `undefined`），抛 `Cannot read properties of undefined (reading 'enabled')`，
  导致整个脚本 eval 失败、页面无任何功能。已将“晚注入立即初始化”移到 IIFE 末尾
  （`src/main.js`），确保所有模块求值完毕后再初始化。
- **`flagHideOnLoad` 闪烁（问题 1）**：`processCard` 改为只要开启“加载时立即隐藏卡片”，
  就对**所有**新卡片先 `visibility:hidden`（不再只对解析到 UP名/标题的卡片），
  交给队列判定后再统一显示/保持隐藏，避免“先显示后隐藏”造成的重排闪烁。
- **重复 Tname 按钮（问题 2）**：新增 `addTNameButtonToGroup()`，按文本去重
  `data.tname / data.tname_v2 / tid_v2 映射的 name / name_v2`，同一标签只留一个按钮。
- **部分卡片无法获取 Tname 导致不显示（问题 3）**：移除队列里“无法解析 UP名/标题就视为应
  屏蔽（保持隐藏）”的启发式；无法解析的卡片统一恢复显示，避免误伤/永久空白。
  同时 `getVideoCardInfo` 增加“指向用户空间的作者链接 / 指向 /video/ 的标题链接”兜底，
  提高不同卡片结构下的提取成功率。
- **屏蔽 UP 名按钮失效（问题 4）**：改为统一事件委托——所有“屏蔽/标签”按钮不再各自
  `addEventListener`，改由 `document` 捕获阶段的一个监听统一处理，用 `data-up-name` /
  `data-tag-name` 标明目标，`findCardForButton()` 反查所属卡片。B 站重渲染后依然有效，
  点击穿透也被 `stopPropagation` 阻止。
- **/video/ 播放页被屏蔽卡片闪烁且按钮全部失效（问题 5）**：依赖上述修复。按钮只在解析到
  UP 名时就创建（不再强求标题），队列按 `upName || videoTitle` 参与判定（缺标题也能按 UP
  名精确匹配），故“屏蔽按钮无效/缺失但确实符合屏蔽要求”的卡片可被正确识别并隐藏。
- 新增非破坏性自动化测试入口 `window.__blacklistExpose.testBlock100(n)`，配合
  `TEST_FLOW.md §9` 验证 100 次不同 UP 屏蔽全部生效。
- **tname 解析失败重试**（本次补充）：开启 `flagTName` 时，若 view 接口返回 `null` 或解析不出
  任何分类标签，卡片会先被**重排到队列末尾**重试一次（队列中仅它时相当于立即重试）；再次失败
  则**按屏蔽处理**（当作分类标签命中，直接遮挡/隐藏），避免因 API 偶发失败导致本应屏蔽的卡片
  漏网。用 `tnameRetriedCards`（WeakSet）记录已重试卡片，防止无限重试。

### 新增功能
- **网络拦截真正落地**（`src/network/interceptor.js`）：`NET_INTERCEPT.rewrite` 置为 `true`，
  `rewriteRecommendation()` 解析推荐/相关接口 JSON，按 `isBlacklisted(up, title)` 过滤
  `data.item` 与 `data`（数组）中的命中条目后再交回页面；`urlPatterns` 填入
  `wbi/index/top/feed/rcmd`、`wbi/index/feed`、`wbi/index/web/feed/rcmd`、
  `archive/related`。由新配置 `flagNetworkIntercept` 控制，默认开启。
- **遮挡方式重构**：`flagKirby` 布尔替换为全局 `blockDisplayMode`
  （`blur`=模糊遮盖 / `kirby`=模糊遮盖加卡比 / `hide`=隐藏卡片），并新增按屏蔽类型独立覆盖的
  `displayModeInfo` / `displayModeAD` / `displayModeTName` / `displayModeCM` /
  `displayModeVertical`（`inherit`=继承全局）；`hideVideoCard()` 通过
  `getEffectiveDisplayMode(type)` 决定遮罩或隐藏，`addDisplayOverlayToCard(card, mode)`
  支持仅模糊（不带卡比）模式。
- **排行榜页支持**：新增 `isCurrentPageRanking()` / `initializeRankingPage()`；
  `queryAllVideoCards()` 增加排行页卡片选择器（`.rank-item` / `.video-card` / `.rank-card`）。
- **首屏/页面内补扫**：主页、搜索、分类页在观察器挂载后延迟 `800ms` 补一次
  `scanAndBlockVideoCards()`；视频页恢复每 `2500ms` 定时补扫（内部有节流与去重），
  并调整“恢复自动连播配置”仅在用户未改过（`flagSkipBlockedAutoplay === "off"`）时才恢复。
- **旧版黑名单一次性迁移**：新增 `src/storage/migration-data.js`（由 `test/testBlackList.json`
  生成，含旧版精确/正则/分类标签黑名单），首次启动合并进现存储，写 `migratedOldBlacklistV1`
  标记避免重复合并。
- **数值配置校验**：`clampNumber` 校准 `blockScanInterval` / `processQueueInterval` /
  `verticalScaleThreshold`；把旧 `flagKirby` 迁移为 `blockDisplayMode`；校验
  `blockDisplayMode` 与各 `displayMode*` 的取值。
- **自动连播多P感知**：新增 `getCurrentCid()`，取播放器 / URL `p` 参数 / 选区面板当前分P信息，
  并入自动连播签名，切分P（BV/标题/UP 均不变）也能正确触发处理。
- **管理按钮/油猴菜单**：新增 `flagHeaderButton`（顶栏管理按钮显隐）与
  `initTampermonkeyMenu()`（`GM_registerMenuCommand`：切换顶栏按钮 / 打开管理面板）；
  观察器定时兜底重挂 `addBlacklistManagerButton()`。
- **UP 名清洗**：`getVideoCardInfo()` 去除 UP 名中“ · 时间/日期”后缀
  （如 `· 08-23`、`· 昨天`），保证精确匹配与“屏蔽按 UP 名”用的是干净名字；
  并新增“指向用户空间链接 / 指向 /video/ 链接”的标题与 UP 兜底。
- **开发加载器健壮性**：`scripts/dev.js` 默认双栈监听 `::`（对外展示 `localhost`）；
  `test` 加载器改用 `127.0.0.1` 优先、`localhost` 备用，最多 6 次重试/交替，并加页面角标诊断。

### 变更
- `src/main.js`：移出 `DOMContentLoaded` 包裹，改为模块求值末尾挂暴露对象与立即初始化；
  新增 `__blockTestRun` / `restoreCardsForUp`；`stats` 增加 `vertical`。
- `src/core/core.js`：`processCard` 立即隐藏逻辑重排；`getVideoCardInfo` 增加兜底选择器与
  UP 名时间后缀清洗；`hideVideoCard` 改用 `getEffectiveDisplayMode` / `addDisplayOverlayToCard`；
  新增排行榜页选择器、`fixMainPageLayout` 兼容 `visibility:hidden`；竖屏计数独立为 `countBlockVertical`。
- `src/core/video-data.js`：队列判定条件放宽为 `upName || videoTitle`；Tname 去重；
  新增 `tnameRetriedCards` 重试与失败按屏蔽处理；view 接口数据 10 分钟缓存。
- `src/ui/ui.js`：`createBlockUpButton` / `createTNameBlockButton` 去掉单按钮点击，改为
  `data-*` + 事件委托；新增 `setupCardButtonDelegation` / `findCardForButton`；
  遮挡模式下拉与各类型独立显示模式、`flagHeaderButton` / `flagNetworkIntercept` 开关；
  遮罩支持仅模糊模式。
- `src/storage/storage.js`：新增旧版黑名单迁移、数值配置 clamp 校验、`flagKirby`→
  `blockDisplayMode` 迁移与显示模式校验；新增默认配置项。
- `src/network/interceptor.js`：`rewrite` 置 `true`，`rewriteRecommendation()` 实际过滤
  推荐/相关接口响应；填入推荐/相关接口关键字。
- `src/autoplay/autoplay.js`：新增 `getCurrentCid()`，连播签名加入分P信息。
- `src/pages/pages.js`：`initializeScript` 调用 `setupCardButtonDelegation` /
  `initTampermonkeyMenu`，按 `flagNetworkIntercept` 安装网络拦截；移除过早的立即初始化
  （已移到 main.js 末尾）；新增排行榜页初始化；主页/搜索/分类页延迟补扫；视频页恢复 2.5s 定时补扫。
- `src/observer/observer.js`：定时兜底重挂 `addBlacklistManagerButton()`。
- `build.config.json`：`@grant` 增加 `GM_registerMenuCommand`；模块列表加入
- `scripts/dev.js`：默认双栈监听 `::`，展示地址用 `localhost`。
- `test/bilibili-blacklist-remake.dev.user.js`：`127.0.0.1`/localhost 交替 + 最多 6 次重试 +
  页面角标诊断；`@grant` 增加 `GM_registerMenuCommand`。
- `.gitignore`：忽略 `test/testBlackList.json` 与 `TEST_FLOW.md`（迁移数据/文档不再入库）。

## [0.7.4] - 修复面板计数标题不显示

### 修复
- `createBlacklistPanel()` 创建面板后立即调用 `refreshBlockCountDisplay()`，保证第一次打开面板时「已屏蔽视频 (…)」标题即有内容，无需先切到「屏蔽分类」标签

## [0.7.3] - 正则表达式增强

### 变更
- 正则改为**编译后缓存**复用，不再每张卡片都 `new RegExp`
- 支持 `/pattern/flags` 写法（可指定 `g i m s u v y`，默认 `i`）
- 无效/非法正则会自动跳过并告警，不再让整段屏蔽逻辑崩溃
- `g/y` 标志测试前重置 `lastIndex`，避免状态残留
- 面板「正则匹配」提示改为 `/pattern/flags` 形式并校验更严格
- README 补充正则示例与 MDN 链接

## [0.7.2] - 代码规整

### 变更
- 修复 `main.js` 引用未定义 `globalConfig`（应为 `globalPluginConfig`）的隐患
- 移除未使用的 `rescanVideoPageTimer`、`isPageCurrentlyActive`（含其 `visibilitychange`/`focus`/`blur` 关联注释）
- 移除队列中“页面不可见即暂停”的判断（按你的选择不保留）
- 为各模块补充文件头职责注释；清理临时修复、`#region`、`用户修改 2` 等开发注释
- `isBlacklisted` 增加 `upName`/`title` 空值兜底

## [0.7.1] - 按你确认调整

### 变更
- 标签名列表缓存更新间隔改为 **60 秒**（原代码 6 秒，注释 24 小时，按 60 秒执行）
- 观察器恢复为**增量**：只在 `addedNodes` 里找新插入的卡片处理，不做全量重扫（靠 `WeakSet` 去重）
- 队列串行限速间隔保留 **200ms**（`processQueueInterval`）

## [0.7.0] - 完整移植旧版插件功能

### 功能（按你确认的取舍）
- 广告屏蔽(`flagAD`)、分类标签屏蔽(`flagTName`，view 接口)、cm软广(`flagCM`)、竖屏屏蔽(`flagVertical`)
- 悬停临时显示(`flagHoverReveal`)、自动连播处理(`flagSkipBlockedAutoplay`)、用户空间页屏蔽按钮
- 按旧版“分页各自初始化”（主页 / 搜索 / 播放 / 分类 / 用户空间）
- 保留优化：视频页延迟 5 秒、队列串行限速、标签名列表缓存、主页屏蔽后布局修正
- 默认黑名单采用旧版列表
- 移除（未选）：视频页每 2.5 秒补扫、页面不可见暂停、只扫描有尺寸的新节点

### 结构调整
- 移植旧版 `storage / core / video-data / ui / pages / ads / observer / autoplay / utils` 模块
- 保留 `network/interceptor.js`（网络拦截占位，默认不启用）
- 控制台前缀统一为 `[🫥BlackList]`

## [0.6.0] - 实现屏蔽与插件界面（参考旧版）

### 功能
- **黑名单存储**（`src/storage/storage.js`）：精确 / 正则黑名单 + 全局配置，基于 GM 存储持久化
- **匹配**（`src/core/matcher.js`）：`isBlacklisted` 精确匹配 UP 名、正则匹配 UP 名 / 标题
- **屏蔽**（`src/core/block.js`）：
  - 卡片悬停显示「屏蔽」按钮，点击加入精确黑名单并立即屏蔽
  - 命中黑名单后按 `flagKirby` 选择“遮挡模糊层”或“直接隐藏”
  - 记录已屏蔽卡片，支持“临时取消屏蔽 / 恢复屏蔽”
- **界面**（`src/ui/ui.js`）：
  - 顶栏右侧（或右上角兜底）卡比入口 + 已屏蔽计数
  - 管理面板：精确匹配(UP名) / 正则匹配(UP/标题) / 插件配置
- 观察器改为：新卡片插入即「加屏蔽按钮 → 校验 → 屏蔽」

## [0.5.0] - 增量处理 + 网络拦截占位

### 功能
- `MutationObserver` 改为**增量处理**：只在新增卡片插入时即时提取 / 校验 / 屏蔽，不再做全量重扫
- 新增校验 + 屏蔽占位接口：`validateCard(card)` / `blockCard(card, el)`
- 不再保存卡片 `el` / 不再累积数组：
  - 用 `WeakSet` 记录已处理节点（弱引用，随 GC 释放）
  - 卡片信息只保留轻量 `{ bvid, title, up }`
  - 调试统计改为 `window.__blacklistStats = { processed, blocked }`
- 新增网络拦截模块 `src/network/interceptor.js`：拦截 Fetch / XHR（基于 `unsafeWindow`），按 URL 过滤，默认不启用，后续可 `window.__blacklistInterceptors.install()` 开启
- `@grant` 增加 `unsafeWindow`
- 屏蔽接口细化到“覆盖/隐藏”（`BLOCK_CONFIG.mode`）与「屏蔽 / 屏蔽原因」按钮占位（`applyCover` / `applyHide` / `addBlockControls` 等）
- 网络拦截增加 `NET_INTERCEPT.rewrite` 开关：`true` 时 Fetch 命中接口会用 `rewriteRecommendation()` 改写响应后再交给页面（当前改写入口为空实现，返回原文）

## [0.4.0] - 重命名为 Remake

### 变更
- 工程名由 `bilibili-blacklist-helloworld` 改为 `bilibili-blacklist-remake`
- 油猴脚本名 / 加载器名改为 `Bilibili-BlackList Remake`
- 构建产物改为 `dist/bilibili-blacklist-remake.user.js`
- 控制台日志前缀 `[HelloWorld]` 改为 `[🫥BlackList]`
- 调试数组 `window.__helloCards` 改为 `window.__blacklistCards`

## [0.3.0] - 模块化拆分

### 重构
- 将 `src/main.js` 按功能拆分为多个模块：
  - `src/config/selectors.js`：所有 CSS 选择器
  - `src/utils/query.js`：查询工具
  - `src/utils/log.js`：控制台日志输出
  - `src/core/cards.js`：卡片查找与字段提取
  - `src/observer/observer.js`：变动观察
  - `src/main.js`：主入口
- 各文件增加简体中文说明注释，各方法增加简单 JSDoc 注释
- `collectCards()` 现在返回**卡片本体 `el`**：每项为 `{ title, up, bvid, el }`，便于后续直接改卡片 / 添加按钮

## [0.2.0] - 卡片观察

### 新增
- 观察 B 站页面上的全部视频卡片，提取并打印 **标题 / UP 主名字 / bvid**
- 初次扫描 + `MutationObserver` 监听新增卡片（无限滚动 / SPA 加载），按 bvid 去重
- 结果数组暴露为 `window.__blacklistCards`

### 修复
- 所有 CSS 选择器集中到 `SELECTORS` 数组，便于统一修改
- 主页 `feed-card` 结构（`feed-card > bili-feed-card > bili-video-card`）下的标题 / UP 名识别修复
  - 标题：`h3.bili-video-card__info--tit`（优先用其 `title` 属性）
  - UP 名：`span.bili-video-card__info--author`（位于 `a.bili-video-card__info--owner` 内）

## [0.1.0] - 初始重写版

### 新增
- 从 `bilibili-blacklist` 完全重写而来的新分支工程
- 沿用相同的 build / dev 开发方式（`npm run build` / `npm run dev`）
- 更精细的构建管理：
  - userscript 元数据集中到 `build.config.json`
  - 模块合并顺序由 `build.config.json` 的 `src.modules` 管理
  - 输出文件名 / 目录由配置驱动
- 当前仅包含一个源码入口 `src/main.js`，向控制台打印 `hello world`
- 执行时机管理：
  - 新增 `@run-at document-idle`
  - `src/main.js` 增加 DOM 就绪 + B 站初始数据（`window.__INITIAL_STATE__`）就绪保护
- 新增 `@noframes`，避免 B 站视频页多子框架导致脚本多次执行

---

## [1.2.4 及更早] - 2025-12-04

### 重构变更
- 将原单一文件脚本拆分为多个模块，提高代码可维护性
- 创建了以下模块：
  - `src/main.js`: 主入口文件
  - `src/storage/storage.js`: 存储管理模块
  - `src/core/core.js`: 核心屏蔽功能模块
  - `src/core/video-data.js`: 视频数据获取模块
  - `src/ui/ui.js`: 用户界面模块
  - `src/observer/observer.js`: 变动观察器模块
  - `src/pages/pages.js`: 页面检测和初始化模块
  - `src/ads/ads.js`: 广告屏蔽模块
  - `src/utils/utils.js`: 工具函数模块
- 添加构建脚本 `build.js`，自动合并所有模块到单个文件
- 添加 `package.json` 配置文件
- 添加 `README.md` 说明文档

### 重构优点
- 代码结构更清晰，便于维护和扩展
- 各功能模块职责明确，降低耦合性
- 自动化构建流程，确保发布版本一致性
- 保留了原脚本的所有功能和特性
