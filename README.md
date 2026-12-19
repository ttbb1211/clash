# clash

自用 Clash / sing-box 规则配置仓库，为自建订阅转换后端（subconverter）提供远程配置（远程分流规则）。

## 在用文件

| 文件 | 用途 | 引用方式 |
|---|---|---|
| [ACL4SSR_Online_Full.ini](https://raw.githubusercontent.com/ttbb1211/clash/refs/heads/main/ACL4SSR_Online_Full.ini) | Clash / mihomo（OpenClash）订阅转换配置 | 订阅转换的 SUBCONFIG 参数 |
| [ACL4SSR_Online_singbox.ini](https://raw.githubusercontent.com/ttbb1211/clash/refs/heads/main/ACL4SSR_Online_singbox.ini) | sing-box 订阅转换配置 | 订阅转换的 SBSUBCONFIG 参数 |

> 其余文件（`ACL4SSR_Online.ini`、`qichiyu.ini`、`wukong.ini`、`*.list`）为历史留存，当前不再使用。

## 规则说明

两个配置均基于 [ACL4SSR](https://github.com/ACL4SSR/ACL4SSR) 在线规则版修改，`ruleset` 指向的上游 `.list` 文件在每次订阅转换时实时拉取。

### ACL4SSR_Online_Full.ini（Clash 主配置）

相对 ACL4SSR_Online_Full 原版的定制：

- 删除不需要的分流：广告拦截（`BanAD`）、网易云音乐、微软 Bing
- 微软云盘（OneDrive）并入 Ⓜ️ 微软服务
- 国内媒体、哔哩哔哩 → 🎯 全球直连
- 巴哈姆特 → 🌍 国外媒体
- 电报消息 → 📲 电报信息（组名与 ACL4SSR 标准一致，避免策略组引用缺失）
- Ai平台 → 💬 OpenAi
- 新增 `cdt均衡` 组（`select`），放在策略组列表末尾，避免被其他组名匹配干扰
- 新增 `📱 TikTok` 组（`select`），规则插在 `ProxyMedia.list` 之前，确保 first-match-wins 先命中

保留的分流组：🚀 节点选择、♻️ 自动选择（url-test 自动测速）、📲 电报信息、📹 油管视频、📺 奈飞视频、💬 OpenAi、📱 TikTok、🌍 国外媒体、🐟 漏网之鱼、🎮 游戏平台、Ⓜ️ 微软服务、📢 谷歌FCM、🍎 苹果服务、🎯 全球直连、🛑 全球拦截、🍃 应用净化、`cdt均衡`。

#### cdt均衡

节点名含连续 `cdt`（不区分大小写）的节点自动进入该组，专用于流媒体。组本身是 **select 组**，同一时刻只走选中的那一个节点，由软路由脚本每 5 分钟按各 CDT 账号已用流量切换（脚本在软路由本地，不在本仓库）。

| 项 | 值 |
|---|---|
| 组类型 | `select` |
| 节点过滤 | `(?i)cdt` —— 节点名含连续 `cdt` 即入组（如 `🇭🇰 香港cdt-1 reality`、`🇭🇰 香港cdt-2 reality`、`🇭🇰 香港cdt-3 hy2`） |
| 引用位置 | 🚀 节点选择 第 3 顺位；📹 油管视频、🌍 国外媒体、🐟 漏网之鱼 **第 1 顺位（默认走它）** |
| 在配置中的位置 | 策略组列表**末尾**（第 78 行） |

对应配置行（`ACL4SSR_Online_Full.ini` 第 78 行）：

```ini
custom_proxy_group=cdt均衡`select`(?i)cdt
```

> ⚠️ 节点过滤 `(?i)cdt` 是硬编码，**依赖节点命名**：节点名必须含连续 `cdt` 才会进组，改名后该组会变空，需同步调整过滤词。
>
> ℹ️ 均衡（按流量选节点）由软路由脚本完成，不依赖 subconverter 的 `load-balance` 参数；节点名带 `cdt-N` 编号的会映射到同名 CDT 账号的已用流量。

#### 📱 TikTok（避开香港出口）

TikTok 于 2020 年退出香港市场，对香港 IP 硬性 302 到 `/about?lang=en` 介绍页，不返回内容流。实测：

| 节点 | 结果 |
|---|---|
| 🇭🇰 香港出口 | ❌ 302 → `/about`，title = `About \| TikTok` |
| 🇸🇬 新加坡出口 | ✅ 正常首页 |
| 🇰🇷 首尔出口 | ✅ 正常（首次遇 WAF 挑战页，浏览器自动过） |
| 🇺🇸 圣何塞出口 | ✅ 正常首页 |

组定义（`ACL4SSR_Online_Full.ini` 第 68 行）：

```ini
custom_proxy_group=📱 TikTok`select`[]🚀 节点选择`.*
```

默认值为 🚀 节点选择，该组第一顺位是 ♻️ 自动选择（url-test），香港延迟最低必然胜出，因此**首次使用需手动切到首尔/新加坡/圣何塞**，OpenClash 会记住选择。

收录域名（14 条）：

| 类型 | 域名 | 说明 |
|---|---|---|
| KEYWORD | `tiktokcdn` | 兜底，覆盖 `tiktokcdn-eu.com` / `tiktokcdn-us.com` 等未列举的 CDN 变体 |
| SUFFIX | `tiktok.com` | 主站 |
| SUFFIX | `tiktokv.com` / `tiktokv.us` | App API |
| SUFFIX | `tiktokcdn.com` / `tiktokcdn-eu.com` / `tiktokcdn-us.com` | 视频 CDN（后两个显式列出，不依赖 KEYWORD 兜底） |
| SUFFIX | `byteoversea.com` | 海外字节 |
| SUFFIX | `ibytedtos.com` / `muscdn.com` / `ipstatp.com` / `tik-tokapi.com` | 字节 CDN、音乐 CDN、上报埋点、API 备用域 |
| SUFFIX | `ttwstatic.com` | 网页版静态资源 CDN |
| SUFFIX | `musical.ly` | 旧域名 |

> ℹ️ `ibytedtos.com` / `muscdn.com` / `ipstatp.com` / `tik-tokapi.com` 四个顶级域实测在公共 DNS 均无 A 记录，常见子域也解析不到，当前加进来属于规则完整性储备，不影响现有体验。

> ⚠️ `bytedance.com` / `bytedance.net` 是字节国内域名（抖音、西瓜），仍走 🎯 全球直连，**不要拉入本组**。

### ACL4SSR_Online_singbox.ini（sing-box 配置）

- 针对 sing-box 1.12+ 移除了 GEOIP 规则（`GEOIP,CN` / `GEOIP,LAN`），避免导入报错
- 精简了部分分流（去广告相关规则已注释）
- 漏网之鱼默认走代理线路
- **不含 `cdt均衡` 组**：sing-box 内核只有 `selector` / `urltest` 两种策略出站，没有与 Clash `select` 对应的按流量均衡机制，均衡能力仅在 Clash / mihomo 侧生效
- AI 分流组名为 `💬 Ai平台`（Clash 侧为 `💬 OpenAi`），两端命名不同
- 含 `📱 TikTok` 组（与 Clash 侧同名），规则同样插在 `ProxyMedia` 之前

## ⚠️ 重要提醒

- **请勿用 ACL4SSR 上游原版覆盖 `ACL4SSR_Online_Full.ini`**，上游原版会把已删除的广告拦截/网易音乐等规则加回来，且部分策略组名与订阅端不匹配会导致 Clash 内核校验失败。
- 该配置被以下订阅服务引用，修改后无需重新部署订阅前端（转换时实时拉取）：
  - Global-Reach 主订阅（SUBCONFIG / SBSUBCONFIG 环境变量）
  - cf-workers-sub 备用订阅（SUBCONFIG 环境变量）

## 引用地址

```
# Clash（OpenClash 等）
https://raw.githubusercontent.com/ttbb1211/clash/refs/heads/main/ACL4SSR_Online_Full.ini

# sing-box
https://raw.githubusercontent.com/ttbb1211/clash/refs/heads/main/ACL4SSR_Online_singbox.ini
```
