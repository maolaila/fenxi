# 商户分支功能地图：BY8321-AOK

- 生成时间：2026-08-03 16:32:48 +0900
- 来源：远端分支 `origin/BY8321-AOK`
- 分支提交：`22e5e5d71` / 2026-07-20 10:33:11 +0900 / 修复系统公告翻页加载卡住问题
- 对照基准：`origin/BY-Demo-H5V2-PC`（三点 diff，记录共同祖先到商户分支 tip 的变化）
- 有效端覆盖：pc、h5-v2
- 废弃端说明：`h5/` 已废弃，只记录历史差异，不作为后续开发依据。

## 结论摘要

- 有效端差异文件：9 个；涉及功能域：聊天室/私聊、个人中心/账户、接口/状态/工具、首页/导航/版面、未归类路径。
- 扫描到新增/变更颜色值：#ddd, #ec0022。

## 手工补充记录

- 2026-12-07 / H5-v2 隐藏「更换主题」：技术支持要求隐藏设置里的「更换主题」入口（只适配经典彩票版面）。`h5-v2/src/views/personal-center/child_modal/mysetting/mysetting.vue` 注释掉该行，`/myTheme` 路由保留。提交 `ec2628bc8` 已推送，与 97bf37f69 一起待发布；Vue 模板编译通过，未构建/部署。

- 2026-10-26 / PC 个人报表预设日期切换：个人报表为 `HistorySelect` 补上受控 `v-model` 状态。此前子组件的默认选项一直停留在“今天”，选择昨天/本周后再次点“今天”被 Select 视为未变化，未触发日期区间更新，页面仍查询旧范围。修改 `pc/src/views/personalCenter/child_modal/report/report.vue`；未改接口和统计口径。静态 diff 检查通过；未运行构建/测试，未推送/部署。

- 2026-09-25 / H5-v2 修改资金密码：接口返回 `207` 时不再触发全局 `/503` 维护页；仅此请求跳过全局维护跳转，由页面弹窗提示“旧密码连续输入错误，请联系客服”。其他接口仍沿用原 `207` 维护处理；仅提交成功码 `0` 才提示成功并返回个人信息页。影响 `h5-v2/src/api/user.js`、`h5-v2/src/utils/request.js`、`h5-v2/src/views/personal-center/child_modal/mysetting/reset_pay_pwd/reset_pay_pwd.vue`。Node 14 下 Vue 模板编译/脚本语法及 `git diff --check` 通过；未执行整站构建或真实接口验证。

| 端 | 功能域 | 已确认功能 | 影响路径 | 记录 |
| --- | --- | --- | --- | --- |
| pc | 彩票/投注/开奖、个人中心/账户 | 投注记录点击可撤注单后直接撤单，不再弹出二次确认；保留禁撤配置、跟单限制、防连点和成功刷新。 | pc/src/views/personalCenter/child_modal/record/record.vue | ../pc/manual-BY8321-AOK-direct-cancel-bet-2026-08-05.md |
| pc、h5-v2 | 彩票/投注/开奖 | 有元/角/分选择的投注界面按当前用户记住上次选择；再次打开/投注后沿用，缺失或非法值仍为元。PC 常规彩票与六合彩独立玩法、H5-v2 高级投注均覆盖；不改投注金额换算与接口。 | pc/src/utils/bettingUnitPreference.js、pc/src/views/buyLottery/child_modal/shared/children_modal/add_note.vue、pc/src/views/buyLottery/child_modal/liuhe/child_modal/{hexiao,lianma,lianwei,lianxiao,zhongyi}.vue、h5-v2/src/utils/bettingUnitPreference.js、h5-v2/src/views/buy-lottery/child_modal/balls/share/balls_modal.vue | Node 14 定向回归及 PC/H5-v2 生产构建通过；线上待验收。 |

## 客服/测试核对清单

| 功能域 | 建议核对点 |
| --- | --- |
| 聊天室/私聊 | 聊天室入口、开奖互动、私聊、撤回、消息展示。 |
| 个人中心/账户 | 个人中心、账户资料、设置、消息、会员相关入口。 |
| 接口/状态/工具 | 接口参数、Vuex 状态、公共请求/工具函数影响范围。 |
| 首页/导航/版面 | 首页首屏、导航菜单、banner、热门入口、底部/侧边栏版面。 |

## 端差异总览

| 端/范围 | 文件数 | 新增行 | 删除行 | 代表路径 |
| --- | --- | --- | --- | --- |
| pc | 9 | 521 | 28 | pc/src/utils/privateMessageMute.js<br>pc/src/utils/request.js<br>pc/src/views/chatRoom/chatLeft/itemList.vue<br>pc/src/views/chatRoom/chatLeft/messageList.vue<br>pc/src/views/chatRoom/chatMain/index.vue<br>pc/src/views/layout/index.vue<br>pc/src/views/personalCenter/child_modal/information/information_system.vue<br>pc/test/regression/announcement-cache.regression.js<br>...另 1 个路径见完整清单 |

## 功能域地图

| 功能域 | 文件数 | 涉及端 | 代表路径 |
| --- | --- | --- | --- |
| 聊天室/私聊 | 4 | pc | pc/src/utils/privateMessageMute.js<br>pc/src/views/chatRoom/chatLeft/itemList.vue<br>pc/src/views/chatRoom/chatLeft/messageList.vue<br>pc/src/views/chatRoom/chatMain/index.vue |
| 个人中心/账户 | 3 | pc | pc/src/utils/privateMessageMute.js<br>pc/src/views/chatRoom/chatLeft/messageList.vue<br>pc/src/views/personalCenter/child_modal/information/information_system.vue |
| 接口/状态/工具 | 2 | pc | pc/src/utils/privateMessageMute.js<br>pc/src/utils/request.js |
| 首页/导航/版面 | 2 | pc | pc/src/views/chatRoom/chatMain/index.vue<br>pc/src/views/layout/index.vue |
| 未归类路径 | 2 | pc | pc/test/regression/announcement-cache.regression.js<br>pc/test/regression/information-system-loading.regression.js |

## 文件类型分布

| 类型 | 文件数 |
| --- | --- |
| 页面 | 5 |
| 工具/混入 | 2 |
| 其他 | 2 |

## 主题色/展示资源线索

- 颜色值：#ddd, #ec0022

无。

## 基准选择记录

| 候选基准 | 有效端文件数 | 废弃 h5 文件数 | 总文件数 | 共同祖先 | 共同祖先时间 |
| --- | --- | --- | --- | --- | --- |
| origin/BY-Demo-H5V2-PC | 9 | 0 | 9 | eba25950c857 | 2026-06-22 09:59:39 +0900 |
| origin/BY-Demo | 954 | 0 | 958 | e7bcc7ad0a61 | 2023-12-12 17:15:34 +0800 |
| origin/master | 4197 | 3 | 4205 | b7335bc10372 | 2020-08-03 10:12:19 +0800 |

## 最近商户分支提交

| 提交 | 日期 | 说明 |
| --- | --- | --- |
| 22e5e5d71 | 2026-07-20 | 修复系统公告翻页加载卡住问题 |
| ec71bbef0 | 2026-07-20 | 修复：取消 PC 公告接口成功响应缓存 |
| d801e32ce | 2026-07-16 | feat(pc): add per-user private message mute for BY8321 |
| 38acb54a7 | 2026-07-16 | feat(pc): make BY8321 red packet draggable |
| 3f9ba2b11 | 2026-06-29 | fix: play private chat notice for BY8321 |

## 完整文件级差异清单

| 状态 | 端 | 类型 | 功能域 | 新增行 | 删除行 | 原路径 | 路径 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A | pc | 工具/混入 | 个人中心/账户、聊天室/私聊、接口/状态/工具 | 57 | 0 |  | pc/src/utils/privateMessageMute.js |
| M | pc | 工具/混入 | 接口/状态/工具 | 0 | 6 |  | pc/src/utils/request.js |
| M | pc | 页面 | 聊天室/私聊 | 33 | 1 |  | pc/src/views/chatRoom/chatLeft/itemList.vue |
| M | pc | 页面 | 个人中心/账户、聊天室/私聊 | 32 | 1 |  | pc/src/views/chatRoom/chatLeft/messageList.vue |
| M | pc | 页面 | 首页/导航/版面、聊天室/私聊 | 21 | 0 |  | pc/src/views/chatRoom/chatMain/index.vue |
| M | pc | 页面 | 首页/导航/版面 | 139 | 1 |  | pc/src/views/layout/index.vue |
| M | pc | 页面 | 个人中心/账户 | 19 | 19 |  | pc/src/views/personalCenter/child_modal/information/information_system.vue |
| A | pc | 其他 | 未归类路径 | 95 | 0 |  | pc/test/regression/announcement-cache.regression.js |
| A | pc | 其他 | 未归类路径 | 125 | 0 |  | pc/test/regression/information-system-loading.regression.js |

## 生成依据

- 分支：`origin/BY8321-AOK`
- 基准：`origin/BY-Demo-H5V2-PC`
- 完整命令：`git diff --name-status --find-renames origin/BY-Demo-H5V2-PC...origin/BY8321-AOK -- .`
- 有效端：`pc/`、`h5-v2/`
- 废弃端：`h5/`

## 2026-09-28 PC/H5 融云旧 token 有限重连

- 按用户本轮更正，仅同步 8321-澳客网 `BY8321-AOK`；未操作 8315 分支。
- 从演示站 `402a97bc1` cherry-pick，生成 `475d669e0`；补充旧 SDK 兼容提交 `8571c86dc`。已推送，`git ls-remote origin refs/heads/BY8321-AOK` 与本地 HEAD 均为 `8571c86dc73a4ef3efc0217985b699979c255eee`。
- PC/H5 断开后优先复用已有 token，按 5/10/20 秒最多重试三次；只在 SDK 明确返回 token 无效或过期时限一次补取。并发连接合并，主动退出/被踢/封禁停止，退出取消旧身份恢复任务。
- 保留 PC 5.7.7、本商户 H5 5.4.3 SDK；兼容旧 ConnectionStatus 的断开/被踢/封禁码，过滤未定义的 token 错误码，避免普通网络失败被误判为 token 过期。未升级 SDK。
- 影响：两端 `src/utils/rongyun.js`、`src/store/modules/rongyun.js`，H5 Socket/刷新 mixin/房间列表，PC 全局 Socket/聊天室连接生命周期，以及定向回归脚本。商户主题、版面、功能开关、私聊静音和投注定制不变。
- 验证：专用 Node v14.21.3 严格未处理拒绝模式下，新旧 SDK 定向回归全部通过；8 个修改脚本 Babel 编译及刷新 mixin 语法检查通过，范围 diff 检查通过。未做整站生产构建、真实融云/用户网络复验或部署。原有未提交的 PC theme.less 保留。


## 2026-11-02 PC/H5 会员资料查询数字用户 ID（已撤回）

- 用户反馈 `/api/v2/user/queryUserInfo` 收到 `userId="kf"`，后台 NumberFormatException。源码确认 PC/H5 聊天资料弹窗直接使用 `content.user.id`，其生成来源为聊天身份 `chatUser.uid`；H5 私聊资料页也直接使用资料对象 `id`。
- 修复：资料查询优先读取发送者/用户对象明确的正整数 `userId`，兼容原有纯数字 `id`；无合法数字 ID 时不请求，不把账号/别名转换成数字或替换为当前登录用户。数字字符串保留原值，避免长 ID 精度损失。PC 无可查询 ID 时不显示无限加载。
- 影响：`pc/src/utils/profileUserId.js`、`h5-v2/src/utils/profileUserId.js`、PC `chatRoom/chatMain/components/userInfo.vue`、H5 `chat/chat/dialog/detailMsg.vue` 和 `vipInfo/index.vue`；覆盖引用这些组件的版面，主题色/开关/配置未改。与演示站核对三个调用组件原实现一致，仅向 8321 分支交付。
- 验证：Node v14.21.3、实际 Vue 2.5.21 初始化/响应式定向回归、三组件 Vue 2.5.21 模板编译、Babel 脚本检查及本次范围 diff 检查通过。覆盖别名拒绝、数字 ID 优先、旧数字 id、长整数及非法值。未整站构建、未生产部署或真实接口联调；现场消息中的 kf→业务数字 ID 映射待用户提供脱敏消息确认，不能宣称现场资料查询已验收。
- 代码已提交推送 `62ec16d1172e6a4a694d21537df672267b990439`，`git ls-remote` 与本地 HEAD 一致。商户生产发布由发布负责人处理。原有 `pc/static/css/theme.less` 未提交内容保留。


## 2026-11-02 H5 未登录不初始化融云（已撤回）

- 用户提供 okw8a.com H5 未登录首页抓包截图：POST `/api/v2/chat/registerRongYunAccount` 请求携带 UUID 形式 rongYunUserId，外层 code=200，内层 code=500/msg=userId不能为空。源码确认 Socket.created 无条件连接；store 对空用户执行游客注册，标识来自缓存或 window.uuid()，不是平台会员 userId。不能仅据截图推断后端数据库查询过程。
- 按用户要求，仅 8321 H5 改为取得登录用户 userId 后才启动融云：Socket 按 userId 监听身份变化，未登录不 dispatch 连接；store 连接/游客注册/取 Token 入口拦截无 userId，正常连接只取会员 Token。退出断开后不重连游客，Token 与系统配置等待期间身份变化取消旧连接，旧 Token 响应不提交；连接成功后的入房/会话列表处理增加登录判断。
- 路径：h5-v2/src/components/Socket/index.vue、h5-v2/src/store/modules/rongyun.js、h5-v2/tests/rongyunReconnect.test.js。已核对演示站差异，未更改 PC、其他商户、主题/版面/control.js 或后端；此前资料查询修复独立保留。
- 验证：Node v14.21.3 的融云恢复回归通过，覆盖游客无请求/无 SDK 连接、登录/退出、有限重连与失效 Token 刷新、旧身份响应取消；实际 Vue 2.5.21 初始化/登录/退出响应式及模板编译通过；本次范围 diff 检查通过。未整站构建、未生产部署或线上验收，生产发布由商户负责人处理。
- 代码 e5ab8a6226872a2949a1c422a93b90887fe5107c 已推送 origin/BY8321-AOK，远端 SHA 已核对一致。原有 pc/static/css/theme.less 未提交内容保留。


## 2026-11-02 按用户要求撤回 userId 前端改动

- 用户确认 userId 为空由后端处理，要求撤回本次前端改动。已完整撤回 62ec16d11（资料查询数字 ID 校验）与 e5ab8a622（H5 登录后才初始化融云），上方两节仅保留历史记录，不代表当前功能。
- 撤回提交 5796e9ba1 已推送 BY8321-AOK；提交树与改动前 e8270dff0 完全一致，范围 diff 检查通过。恢复原资料查询和游客注册流程；未重新构建或生产部署。原有 pc/static/css/theme.less 未提交内容保留。8367 旧期计划限制未撤回。


## 2026-11-02 H5 中奖通知移至屏幕中部

- 用户要求中奖弹框下移，避免遮挡开奖号码和倒计时。前后端/配置判断：Socket 通知样式写死 top:20%，未发现后台或 control.js 位置配置；属于前端展示问题。已核对演示站差异，仅本商户调整。
- 仅 LOTTERY_ORDER 通知调用 openNotice(extra.message,false,true)，新增 noticeIsPrize 响应式标记及 prize-notice 类，以 position:fixed/top:50%/translate3d(-50%,-50%,0) 居中。其他 openNotice 调用默认清除标记，仍保持原 20% 位置；未改标题、点击详情、关闭按钮、5 秒自动关闭及今日不再提示逻辑。
- 影响 h5-v2/src/components/Socket/index.vue；PC、其他商户、公共 MyDialog、后台/资源配置不改。此前撤回的 userId/游客流程保持原状。
- 验证：Node14/实际 Vue2.5.21 模板编译与中奖/普通通知标记切换、LESS 编译及范围 diff 通过；使用实际组件样式的本地布局 mock 在 320×568、375×667、390×844、414×896 居中且不与模拟顶部开奖区重叠。mock 背景为简化投注布局，不是线上完整页面或真实融云验收；未整站构建/生产部署。
- 代码 31925104cb60afdd725ba0eb66ef2ea50348d994 已推送 origin/BY8321-AOK，远端 SHA 与本地一致。商户发布负责人发布 H5 包后需实机复验。原有 pc/static/css/theme.less 未提交内容保留。


## 2026-11-10 PC/H5 修改资金密码旧密码连续错误改为弹窗

- 需求：前台修改资金密码时旧密码多次输错会跳维护页、提示错误；要求 PC/H5 不跳转，弹窗提示“旧密码连续输入错误，请联系客服”。
- 归属判断：该场景接口 `/api/v2/user/setPayPwd` 返回 `207`（见 2026-09-25 记录），PC/H5 公共响应拦截器写死把 `207` 当系统维护跳 `/503`；未发现后台或 control.js 配置控制该跳转，属前端处理。后端以 207 表示锁定的语义未改。
- H5-v2：2026-09-25 已实现（`skipMaintenanceRedirect` + `reset_pay_pwd.vue` 弹窗），本次核对当前分支仍生效，未改动。H5 首次设置资金密码 `set_pay_pwd.vue` 无旧密码，不涉及。
- PC：`pc/src/utils/request.js` 的 207 分支支持请求级 `skipMaintenanceRedirect`；`pc/src/views/personalCenter/child_modal/account/modify_password.vue` 仅资金密码修改请求带该标记，返回 207 时 `$Modal.warning` 弹窗提示上述文案，不跳转、不清表单；成功码 0 才提示成功。登录密码修改及其他接口 207 维护处理不变；`modifyFundPwd.vue`（首次设置）不涉及。
- 未覆盖：提现等场景输错资金密码是否也返回 207 未确认，未改动；如现场仍跳维护页需提供抓包。
- 验证：Node v14.21.3 下模板编译（模板未改）、脚本解析、axios 0.17.1 自定义 config 透传 mock（带标记 207 不跳、未带标记仍跳）及 `git diff --check` 通过。未整站构建、未真实账号复现；商户生产发布由发布负责人处理。
- 代码 `aef6485d5164c8aa51b96a8098c0072842480e86` 已推送 origin/BY8321-AOK，远端 SHA 与本地一致。


## 2026-12-06 H5 更换主题色后刷新模板丢失

- 现象：线上 okw0.com 的 control.js 中 `pageTemplate` 仅 temp/temp1/temp7，temp1（彩票，index 2）为 selected 默认，`isShowSwitchTemplate=false`。用户在 个人中心-设置-更换主题 选颜色（如玫瑰红）后刷新，首页变成默认 vHome，快三投注页 `.vLayout2 .ksans` 绿底（`buy_lottery.vue`）消失变白。
- 前后端归属：纯前端本地存储缺字段，不涉及接口。首次进站 localStorage 无主题，`App.vue` mounted 的 `changTemplate` 因同模板直接 return 不写存储；`h5-v2/src/store/modules/theme.js` 的 `changTheme` 只把 `{...存储, ...颜色}` 写入，结果只有 primaryName/primaryColor/isDark/linearGradient，没有 key/name/index。刷新后 `getCurrentTemplate()` 把它当 pageTemplate，index 为空走默认版面；`App.vue` 按 name 匹配补救也因 name 为空失效；`utils/less.js` 的 `less_init` 在无 key 时使用 selected 模板颜色，用户所选颜色在 CSS 里也丢失。
- 后台可配置结论：control.js 配置本身正确（temp1 selected），不是 control.js/后台配置问题，未改资源仓库 control.js。
- 修复（仅 h5-v2，PC 未改）：`changTheme` 合并时先带入当前 `state.pageTemplate`（安全兜底 `{}`），存储含 key/name/index；`getCurrentTemplate()` 在存储主题既无 key 也无 name 时与 selected 模板合并（判断不用 index，经典模板 temp 无 index 不被误判），已存坏数据的老用户刷新即恢复版面；`less_init` 无 key 时仍用 selected 模板 key，颜色变量用 `{...selected, ...存储主题}` 保留用户颜色。`changTemplate` 其他逻辑不变。
- 影响文件：`h5-v2/src/store/modules/theme.js`、`h5-v2/src/utils/less.js`、新增 `h5-v2/test/regression/theme-template-storage.regression.js`。
- 验证：专用 Node v14.21.3 运行定向回归 6 个场景全部通过（无存储首次进站行为不变；首次选色存储 key=temp1/index=2/name；选色后刷新 index 2 且颜色保留；老坏数据刷新恢复 index 2、less 颜色保留、再换色补齐字段；经典 temp 选色不误判；已存 temp7 保持）。同脚本对改动前代码在“首次选色”场景失败，确认复现。@babel/parser 7.22.7 解析与 babel-core 6.26.3（preset-env + object-rest-spread）转译通过，`git diff --check` 通过。改动为纯 JS store/工具逻辑，未使用 Vue API。未整站构建、未真机/线上复验。
- 代码提交 `97bf37f690e4704ce88d854c32c3a1d87dbc8612` 已推送 origin/BY8321-AOK，`git ls-remote` 与本地 HEAD 一致。商户生产发布由发布负责人处理，发布后需实机复验选色+刷新。
- 演示站 `BY-Demo-H5V2-PC` 的 `changTheme`、`getCurrentTemplate` 与 `less_init` 无 key 回退写法相同（演示站另有 temp8/temp9/经典罂粟红迁移逻辑），本次未改演示站。