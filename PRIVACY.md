# 千流（qianliu.com）官方浏览器扩展与 MCP 隐私政策

更新日期：2026 年 12 月 20 日 · 主站同源地址：[https://qianliu.com/privacy.html](https://qianliu.com/privacy.html)

这份说明讲千流（[qianliu.com](https://qianliu.com)）、千流官方浏览器扩展以及 `qianliu-mcp` 只读接口会处理哪些信息、用途与保存方式。不注册也可以浏览千流全站与使用浏览器扩展的核心功能。

## 一、浏览器扩展如何处理你的网页信息

1. **日常浏览零上传**：扩展每天静默拉取一份不含明文域名的离线哈希索引（约 7 KB，来自 `https://qianliu.com/api/v1/watch-prefixes.json`）存在你的浏览器本地。平时打开网页时只在本地内存比对哈希，**绝不收集、记录或向千流发送浏览历史**，扩展内也不包含任何第三方统计或广告脚本。
2. **仅在两种明确场景下向千流查询单个公网域名**：
   - 你访问的公网页面在主框架发生网络连接失败（或卡顿超时）且本地哈希命中千流受限/失联名单时，向 `qianliu.com/api/v1/alternatives` 请求该域名的替代方案；
   - 你主动点击工具栏千流图标时，向 `qianliu.com/api/v1/lookup` 发送当前公网页面的域名（**不发送路径与查询参数**；`localhost`、局域网 IP 及 `chrome://` / `edge://` / `about:` 等内部页会被本地拦截，绝不发出请求）。
3. **一键加到起始页**：只有在你主动点击「＋ 加到起始页」时，扩展才会复用浏览器里已有的千流登录会话，将当前条目的短码或你确认保存的私有网址提交到你的千流起始页。
4. **本地偏好不上传**：「自动救场」总开关与「不再提示的域名」列表只保存在你的浏览器本地存储（`chrome.storage.local`），不会上传到服务器。

## 二、主站账号与服务信息

- **注册与登录**：仅邮箱地址与用户名；密码仅保存单向加密摘要。
- **用户主动保存的内容**：你在起始页保存的书签格子（仅你本人可见，千流程序不会抓取你保存的私有网址）、以及你主动提交的收录申请与问题反馈。
- **服务器日志**：标准访问日志记录 IP、时间与请求路径，用于故障排查与防止滥用。
- **不出售、不向第三方转让用户数据**：我们不会向任何第三方出售或转让用户数据，法律法规要求或有权机关依法调取的除外。

## 三、注销、查询与联系我们

- 如需查询、更正信息或注销千流账号，请使用注册邮箱联系：**kefu@qianliu.com**（也可访问 [https://qianliu.com/feedback.html](https://qianliu.com/feedback.html)）。

---

# Privacy Policy (English) — Qianliu Browser Extension & MCP

Last updated: December 20, 2026 · Mirror of [https://qianliu.com/privacy.html](https://qianliu.com/privacy.html)

This policy describes how **Qianliu** ([qianliu.com](https://qianliu.com)), the official **Qianliu Browser Extension**, and the read-only **qianliu-mcp** service handle information. Core browsing, site archive lookup, and fallback alternative suggestions work without creating an account.

## 1. How the Browser Extension Handles Web Data

- **Zero background browsing uploads**: Once every 24 hours, the extension downloads a static ~7 KB salted SHA-256 domain prefix list (`https://qianliu.com/api/v1/watch-prefixes.json`) containing no plaintext user data. All routine navigation checks run strictly locally in memory against this offline list. **We never collect, log, or upload your browsing history.** The extension injects no content scripts into web pages (`<all_urls>` is not requested) and contains no third-party analytics or ad trackers.
- **On-demand single-domain queries only**: The extension sends a public domain name to `qianliu.com` in only two explicit cases:
  1. When a main-frame navigation fails with a network connectivity error (or stalls for 3 seconds) and the hostname matches the local offline watch list, it queries `https://qianliu.com/api/v1/alternatives` for accessible alternatives;
  2. When you explicitly click the toolbar icon on a public webpage, it queries `https://qianliu.com/api/v1/lookup` with **only the public domain name** (URL paths and query parameters are stripped; `localhost`, private LAN IPs, and browser-internal pages such as `chrome://` are blocked locally and never sent).
- **Optional Start Page bookmarking**: Only when you explicitly click "+ Add to Start Page" does the extension reuse your existing signed-in browser session on `qianliu.com` (`/account/brief.json`, `/account/start/add`) to save the current site or bookmark to your personal Start Page.
- **Local preferences stay local**: Your auto-rescue toggle and ignored-domain list are stored exclusively in `chrome.storage.local` and are never uploaded.

## 2. Data Use & Sharing Commitments

- User data is used strictly to provide the extension's core functionality (archive lookup, fallback alternatives, and optional personal Start Page syncing).
- **We never sell or transfer user data to third parties**, never use user data for advertising or purposes unrelated to the extension's single purpose, and never use user data for creditworthiness or lending purposes.

## 3. Data Deletion & Contact

- To request data access, correction, or account deletion, email **kefu@qianliu.com** from your registered email address (or visit [https://qianliu.com/privacy.html](https://qianliu.com/privacy.html)).
