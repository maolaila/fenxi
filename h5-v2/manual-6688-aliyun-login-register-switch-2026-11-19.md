# 2026-11-19 阿里云验证按后台登录/注册开关分别生效（6688 + 演示站）

- 现象（客服/后端截图）：后台 `ALIYUN_CAPTCHA_CONFIG` 为 `openStatus=1`、`loginOpen=1`、`registerOpen=0`，6688 H5 注册页仍显示“请点击按钮进行行为验证”。演示站后台同样配置（`ALIYUN_CAPTCHA_WEB_REGISTER_ENABLE=0`）可复现。
- 归属：后台已按场景配置，前端未读取——前端问题。6688 `ea0bbbf7b` 起、演示站 `1e7706ef8` 起，阿里云只看 `openStatus`；旧组件 `YI_DUN_VAILD_CONFIG.register.captchaFlag` 也按 `openStatus` 生成，注册页因此显示行为验证。11-10 之前的演示站（如 `b1e3601ed`）按 `loginOpen`/`registerOpen`→设备字典→`openStatus` 判断，即后端所说“上一个版本是好的”。
- 规则（修复后）：`openStatus` 总开关；登录看 `loginOpen`，注册看 `registerOpen`；未配置时沿用 `openStatus`（演示站分支在此之前还会看设备字典 `ALIYUN_CAPTCHA_{WEB|IOS|ANDROID}[_REGISTER]_ENABLE`，6688 未接设备字典）。请求拦截按接口判断：`/user/register` 与注册短信 `smsYunXinPhone` type 8 用注册开关，其他用登录开关。场景、地域、前缀仍取后台值。图形验证码、短信验证码本身逻辑未改。免费试玩在 6688 仍按登录开关（演示站分支原逻辑按注册）。
- 6688 `BY8315-6688-h5`：`e6ba90a0ae7d22ba325455f2dbcb9561714c2bb8`，PC/H5 `utils/aliyunCaptcha.js`、`utils/request.js`，H5 `views/register/registerMixin.js`，新增 `h5-v2/tests/aliyunPurposeSwitch.test.js`。Node v14.21.3：新测试及 `aliyunSceneFromConfig`、`captchaVisibility`、`authConfigRefresh`、`loginPasswordRule` 通过。已推送，`git ls-remote` 一致；6688 生产环境未部署，由商户发布负责人处理。
- 演示站分支 `BY-Demo-H5V2-PC`：`a5e643cf48ec50c2f5f51220ac7e73aa98ecaf8d`，恢复 `b1e3601ed` 的分场景判断（含设备字典）并加注册短信 type 8 用途；保留 `1e7706ef8` 的 `$systemConfig` 归一化与兼容层后台场景。`authPolicy.test.js` 改回分开关期望并加用途断言，`aliyunSceneFromConfig.test.js` 沙箱补 `authPolicy`；四项测试通过。已推送，远端一致；未整站构建、未发布（演示站线上为 6688 包）。
- 演示站发布（6688 `e6ba90a0a` 构建）：主工作区 `output/8315-demo-release-20261109/` 换入 5 个文件重新构建（H5 Vue 2.5.21；PC Vue 2.7.14，与 11-09 6688 PC 包一致）。包 `h5-6688-e6ba90a0a.zip` 760 个、`pc-6688-e6ba90a0a.zip` 543 个文件（不含 H5 `configstatic`、PC `pc/`）。备份 `pc|wap/_rollback_before_e6ba90a0a_20261119-165922/`；服务器逐文件核对一致；H5 入口写 `?v=0.1.9-6688-20261109`（`h5-index-6688-e6ba90a0a-cachebust.html`）。公网手机 UA 入口与该文件逐字节一致（`app.88074e88.js`），桌面 UA 为 PC `app.1aeefd57b964ed0dfa63.js`，两个 app 文件 SHA256 与构建一致；共享 configstatic 仍为 by315，未改。
- 线上复验（375px，后台 `loginOpen=1`、`registerOpen=0`）：H5 注册页不再显示行为验证，显示图形验证码；登录页显示“请点击按钮进行行为验证”。在浏览器面板中点击登录验证条未见滑块弹出，未确认原因（可能为面板缩放下的点击位置），待人工测试；未提交真实登录/注册，未测 PC 页面。

## 2026-12-01 后台"注册验证码/登录验证码"开关生效（数字验证码）

- 反馈（业主群 16:17，Daebak）：后台"网站常用配置 → 注册需求信息 → 注册验证码"关闭，前端 PC/H5 注册页仍显示并要求数字验证码。截图：阿里云总开关开、WEB/iOS/Android 登录与注册开关全关，注册验证码"不显示"。Arlo：注册验证码显示也不影响注册。
- 归属：前端。后台已下发系统配置 `REGISTER_CAPTCHA_ENABLE` / `LOGIN_CAPTCHA_ENABLE`（及 `ALIYUN_CAPTCHA_CONFIG.registerCaptcha/loginCaptcha`，演示站页面实取确认；6688 同后台未能直接取证，本机 IP 被地区限制）。演示站 10-14 `30c90299d`（`utils/authPolicy.js`）已读这两个开关；6688 未合入（09-22 曾决定"注册验证码简化暂缓"），6688 只按阿里云开关决定：阿里云关 → 一律显示数字验证码且必填。
- 范围：6688 后台关闭版面切换（PC/H5 `isShowSwitchTemplate:false`），资源仓库 by315 选中 PC `temp9`（`views-v10`）、H5 `temp6`（`views6` + 共用 `views/login`、`views/register` mixin）。按用户要求登录、注册一起补；仅移植验证码开关部分，不搬演示站的注册密码强度规则（6688 09 月已按业主要求定过密码规则）。
- 改动 `df96ea6815d27f98b45b63298d08f2b92d3ef999`（`BY8315-6688-h5`）：
  - 新增 PC/H5 `src/utils/authPolicy.js`：Vue 2.5.21 兼容响应式状态（`new Vue({data}).$data`），`updateAuthPolicy` 合并更新（PC 按需取键的配置不覆盖已有开关），`graphicCaptchaEnabled(kind)` 只有明确 "0" 才关闭（配置未到或缺省保持原行为），`omitDisabledGraphicCaptcha` 登录/注册请求去掉 `checkCode`。
  - 两端 `aliyunCaptcha.js` `normalizeSystemConfigObject/List` 同步开关；两端 `request.js` 登录/注册守卫先按开关去掉 `checkCode`。
  - H5：`views/login/loginMixin.js`、`views/register/registerMixin.js` 的 `isYzm` 加开关，按钮可用条件、提交参数、加载数字码只在显示时处理；`mixins/initGtCapthca.js` 默认 `isYzm` 按路由加开关；`views6`、`views` 注册按钮高亮补"两种验证都不显示"情况。
  - PC：`views-v10/layout/components/BaseHeader.vue`（头部登录框，提交校验改为显示数字码时才要求）、`views-v10/login/index.vue`、`mixins/register.js`（v10 注册页）的 `isYzm` 加开关。其他 PC 版面未改（线上不可切换）。
  - 测试：新增 `h5-v2/tests/captchaSwitch.test.js`（两端开关默认/关闭/旧字段兜底/合并更新、请求去 checkCode、Vue 2.5.21 响应式、H5 两个 mixin 与 PC 三处 isYzm、改动模板编译），旧代码失败；5 个旧测试沙箱补 import 去除与新函数桩。
- 验证：Node v14.21.3 + Vue 2.5.21 下 25 个 H5 测试中 23 个直接通过；`captchaFlowState` 原有失败；`aliyunCaptchaRetry` 断言全过但 jsdom 联网导致进程挂住超时（原有现象）。PC/H5 生产构建通过、产物 Vue 2.5.21。本地 6688 包接演示站接口（演示站配置注册/登录验证码均关）：H5 注册页（views7 演示配置）与 PC `temp9` 登录页 `login10`、注册页 `register10`（临时副本换用资源仓库 by315 线上 PC control.js）把阿里云模拟为关闭后，`isYzm=false`、无数字验证码输入框，控制台无本次相关报错。PC 头部登录框、真实注册/登录提交未实测（不在演示站创建账号）。
- 交付：已推送 `origin/BY8315-6688-h5`，远端一致；未发布，由用户安排运维。演示站无需改动（已有）。
