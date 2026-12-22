# Telegram 超级私聊防骚扰转发机器人

这是一个运行在 Cloudflare Workers 上的高级 Telegram 私聊防骚扰转发机器人。免费、免维护、带可视化控制台，并支持 Cloudflare Turnstile 人机验证拦截机器号骚扰。

## ✨ 核心特性

* 🛡️ **Cloudflare Turnstile 人机验证：** 新访客先过 CF 验证弹窗（带签名链接，10 分钟有效），通过后 7 天内免重复验证；未配置 Turnstile 时自动退回 Emoji 算术验证。
* 📱 **双轨菜单与控制台：** 自动识别管理员身份，管理员菜单包含全部管理命令，访客只能看到 `/start`。
* 🚫 **黑名单 / 白名单面板：** `/banlist`、`/whitelist` 查看名单、翻页、单人解封/移出、一键清空（带二次确认）；拉黑自动记录昵称、原因和日期。
* 🔍 **用户状态查询：** `/check 用户ID`（或从菜单点 `/check` 后输入 ID）查看是否在黑名单、是否已验证、是否在白名单，并可一键拉黑/解封。
* 🆕 **新访客与编辑提醒：** 有人通过人机验证、或访客编辑已发消息时，管理员立即收到通知（带查看状态/拉黑按钮）。
* 🔕 **全自动免打扰模式：** 一键开启 DND、纯文本拦截模式、拦截通知开关（共 13 个防御开关，全部可在面板里调）。
* 👥 **微型 CRM 管理：** 支持设置访客备注、查看历史消息记录。
* 🛠️ **全能运维：** 全局广播（自动跳过黑名单）、自定义欢迎语、自动回复关键词、阅后即焚、拦截记录一键清空。
* ⚠️ **温和拦截策略：** 发链接先警告、累计 3 次才拉黑；刷屏限流 10 秒 10 条、相册只算一条，减少误伤正常访客。

## 🚀 一键部署

只需点击下方按钮，即可免费部署到你的 Cloudflare 账户（无需服务器）：

[![Deploy to Cloudflare Workers](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/ioiy/TG-BOT)

> 💡 **提示：** 部署过程中，页面会提示你输入 `BOT_TOKEN` 和 `ADMIN_ID`（`TURNSTILE_SITE_KEY`、`TURNSTILE_SECRET_KEY` 可以先留空，见下方第 2 步）。并在最后的设置页提示你授权创建一个 KV 命名空间（用于存储聊天数据）。

## 🛡️ 配置 Turnstile 人机验证（推荐）

1. 部署完成后，记下你的 Worker 域名（形如 `tg-super-bot.你的子域.workers.dev`，或你绑定的自定义域名）。
2. 打开 Cloudflare 控制台左侧 **Turnstile** → **Add widget（添加小组件）**：
   - 名称随意，例如 `tgbot`；
   - 区域选 **Rest of World**（China 区域为企业版功能，免费账号不要选）；
   - 主机名填你的 Worker 域名（只填域名，不要带 `https://` 和路径）；
   - 模式选 **Managed（托管）**，创建后复制 **Sitekey** 和 **Secret key**。
3. 回到 Worker → **设置 → 变量和密钥**，添加两个变量：
   - `TURNSTILE_SITE_KEY` = Sitekey（类型：变量）
   - `TURNSTILE_SECRET_KEY` = Secret key（类型：密钥）
4. 保存/部署后，用一个未加白名单的账号给机器人发消息测试：应收到「🛡️ 人机验证」按钮，点开完成 CF 验证后即可正常对话。

> Turnstile 免费版验证次数不限量（最多 20 个小组件、每个最多 10 个主机名），个人使用完全免费。未配置 Turnstile 时机器人会自动使用内置 Emoji 算术验证，不影响运行。
>
> 注意：启用 Turnstile 后，之前用 Emoji 验证通过的旧访客需要重新过一次 CF 验证（白名单和管理员不受影响）。

## 🛠️ 部署后初始化 (必做)

一键部署成功后，**你必须进行一次初始化**来绑定 Webhook 和生成菜单。

请在浏览器中访问你刚刚部署好的 Worker 域名，并在末尾加上 `/init`：

https://你的worker域名.workers.dev/init

当浏览器页面显示 `✅ 初始化成功!`，请在 Telegram 中重新进入你的机器人，点击菜单，即可看到专属管理面板！

> 之后每次更新代码部署后，点一次机器人菜单里的 `/settings` 即可同步最新管理员菜单，无需再访问 `/init`（`/init` 不会重置你调好的防御开关）。

## 📋 管理员命令一览

| 命令 | 功能 |
|---|---|
| `/chat` | 呼出联系人面板，锁定单聊 |
| `/end` | 退出锁定单聊模式 |
| `/settings` | 核心防卫功能与配置控制中心（同时同步管理员菜单） |
| `/stats` | 查看系统运行状态数据 |
| `/blocklog` | 查看近期拦截详情溯源（可一键清空） |
| `/banlist` | 查看黑名单名单（翻页 / 解封 / 一键清空） |
| `/check` | 查询用户状态（黑名单 / 验证 / 白名单） |
| `/whitelist` | 查看白名单名单（移出 / 一键清空） |

## 🔐 安全提醒

- `BOT_TOKEN` 和 `TURNSTILE_SECRET_KEY` 请用「密钥（Secret）」类型保存在 Worker 变量里，不要写进代码、不要发到公开场合；截图分享设置页前注意遮挡。
- 如果 token 不慎泄露，去 @BotFather 发送 `/revoke` 换新 token，更新到 Worker 变量后，再访问一次 `https://你的Worker域名/init` 重新绑定 Webhook。
