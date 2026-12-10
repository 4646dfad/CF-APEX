# 特约赞助
[超实惠机场](https://d222.d222.xyz/register?code=rc9pidAK)   [最稳定机场](https://www.beupisp.com/register?code=SNv4qxwq)
[作者油管频道](https://www.youtube.com/@SHITOUGE)
[TG粉丝群](https://t.me/ROTOGE)
[新代码发布群](https://t.me/ROTOGEGE)
# CF APEX · IP 优选控制台

**一套自托管的 Cloudflare 边缘网络控制台：面板负责下发策略，桌面端与手机端负责真实测速。**

中文界面 · 真实 TCP/TLS/HTTP 探测 · 一键部署到自己的 Cloudflare 账号 · Windows 与 Android 双端同源

![panel](https://img.shields.io/badge/panel-1.8.12-2f6feb)
![desktop](https://img.shields.io/badge/desktop-1.0.45-2f6feb)
![android](https://img.shields.io/badge/android-1.1.41-34a853)
![platform](https://img.shields.io/badge/platform-Windows%20%7C%20Android-555)
![node](https://img.shields.io/badge/node-%E2%89%A522-339933)

---

## 这是什么

CF APEX 由两部分组成，各自独立运行，通过一个 API Key 串起来：

| 组件 | 形态 | 跑在哪 | 职责 |
| --- | --- | --- | --- |
| **面板** | 单个 Worker 脚本（也可走 Pages） | 你自己的 Cloudflare 账号 | 保存候选 IP 池、决定下发多少条/哪些地区/哪些端口、生成各客户端格式的配置、提供登录口令 |
| **优选器** | Windows 桌面程序 / Android 应用 | 你的本机网络 | 真实建连测速、筛掉不可用地址、把结果一键写回面板 |

**为什么要分两端**：面板跑在 Cloudflare 边缘，它无法知道「从你家宽带出发哪个 IP 快」。测速必须发生在你的网络里，面板只负责按策略分发。所以本项目的核心不是「一个 IP 列表」，而是**测速 → 回填 → 下发 → 客户端拉取**这条闭环。

---

## 核心能力

### 面板（Cloudflare Worker 1.8.12）

- **单文件部署**：一个 `.js` 就是全部，无构建、无外部依赖；Pages 版本只含根级 `_worker.js`
- **内置候选池**：开箱自带 289 条地址，也可导入自有 IPv4 / IPv6 列表并保留备注名
- **下发策略可调**：条数 1–1000（默认 100）、按地区轮询打散、入口端口勾选、仅 TLS 端口、ALPN 协商（h2 / http1.1）
- **多格式导出**：通用 URI 列表、Base64 编码列表、YAML（路由类客户端）、sing-box JSON（含 selector / urltest，原生域名置首条，规避 GUI 启动期首条超时）、Surge / Quantumult X 片段
- **链接治理**：下发链接可一键轮换（旧链接立即失效），支持 3–24 位自定义路径段
- **登录口令**：PBKDF2-SHA256 + 随机盐，KV 只存哈希与盐、不存明文；每次打开面板都要重新验证（刷新也需重输，不提供长期免登录）
- **状态接口**：`api/state` / `api/limit` / `api/auth/*` 全部带同源校验，供客户端做健康检查

### 优选器（Windows 1.0.45 / Android 1.1.41）

- **真实测速**：TCP 建连、TLS 握手（含证书校验）、HTTP `/cdn-cgi/trace` 取实际 Colo、可选下载测速（默认 4 MiB，上限 16 MiB）
- **稳定性复核**：达标节点默认追加 3 次间隔复核，取最大延迟而非平均值，避免均值掩盖尖峰
- **一键部署**：填 Cloudflare API Token + Account ID，自动建 KV、上传脚本、绑定自定义域名、可选 Pages；也可以只更新已有项目
- **项目管理**：列表记录已部署项目，支持改域名（从账号现有 zone 里选，自动清冲突 DNS 并回读状态）、改密码（需旧密码）、重置密码（忘记密码时清空后到面板重设）
- **账号安全**：Token / 口令走加密凭据库；自动保存的配置快照一律不含口令与登录密码
- **结果回填**：优选结果按面板地址与 Key 上报，也支持 CFNext 通道上传

---

## 快速开始

```text
① 部署面板      优选器 →「部署」→ 填 API Token / Account ID → 选 Worker 或 Pages → 设面板登录口令
② 本机测速      优选器 →「IP 优选」→ 选地区与参数 → 开始 → 得到可用地址
③ 回填并拉取    优选器 →「上报」→ 填面板域名 + Key → 手机上打开面板 → 复制或扫码导入客户端
```

三步里只有第 ① 步需要 Cloudflare 账号，②③ 都在本机完成。

**面板也可以手工部署**：把 `CFAPEX-worker.1.8.12.js` 粘贴进 Workers 编辑器，绑定一个 KV 命名空间为 `K`，环境变量 `A` 设为你的访问口令，即可使用。

---

## 目录结构

```text
优选器/
├─ desktop-app/          Windows 客户端
│  ├─ Launcher.cs        窗口宿主 + 本机接口分发（/desktop-api/*）
│  ├─ CloudflareDeploy.cs 部署 / 域名 / 密码 / KV 等 Cloudflare API 调用
│  ├─ dist/CF-APEX.html  界面唯一维护源（Windows 与 Android 共用）
│  ├─ package.ps1        编译 → 内嵌界面 → 签名 → 自检
│  └─ runtime-fixes.test.mjs 源码级契约回归（16 项）
├─ android-app/          Android 客户端（Java + WebView，minSdk 26）
│  ├─ src/com/cfapex/optimizer/  MainActivity / PanelApi / CloudflareDeploy …
│  ├─ android-bridge.js  页面与本机能力的桥接层
│  ├─ ui.dat             加密后的界面资源（AES-256-GCM）
│  └─ build.ps1          prepare → 测试 → aapt2 → R8 → 打包 → 对齐 → 签名
├─ builtin/              内置候选 IP 快照与来源清单
├─ tools/                面板构建、版本号、各类校验脚本
├─ server.mjs, lib/      早期本地 Node 测速服务（保留，供脚本化调用）
└─ tmp/                  构建中间产物与界面基线
```

> 面板源码为单文件 `worker.panel.js`，构建产物落在 `dist/`，与桌面端解耦。

---

## 构建与验证

**Windows**

```powershell
cd desktop-app
.\package.ps1      # node 回归 → 生成引擎 → csc 编译 → 签名 → 桌面 HTTP/WS 自检
```

**Android**

```powershell
cd android-app
.\build.ps1        # 约 15 秒出 universal / arm64-v8a / armeabi-v7a 三包
```

**面板**

```bash
node tools/build-cfapex-mainline.mjs   # 产出 5 份逐字节一致的脚本 + Pages zip
node tools/verify-panel-*.mjs          # 专项校验，主线合计 41 项
```

三端都是「改完必须能跑通全套校验」的节奏：PC 33 项、Android 启动链路 13 项、面板主线 41 项。断言只随语义调整，不放宽、不删除。

---

## 当前版本

| 组件 | 版本 | 说明 |
| --- | --- | --- |
| 面板 | 1.8.12 | 395,750 B，Pages 包 132,097 B |
| Windows | 1.0.45 | 10,535,096 B，单文件绿色版 |
| Android | 1.1.41 (versionCode 43) | 三包同签名，可覆盖升级 |

完整变更记录见仓库内 `更新日志-*.md`。

---

## 说明与边界

- 本项目面向**自己拥有或已获授权的** Cloudflare 账号与网络环境，用于管理自有边缘资源、观察线路质量。
- 面板不采集任何使用者数据；候选池、口令、配置都留在你自己的 KV 与本地存储里。
- 请遵守你所在地区的法律法规以及 Cloudflare 的服务条款。作者不对使用方式与后果负责。
- 仓库未附开源许可证，默认保留所有权利；需要二次分发或商用请联系作者。

---

## 常见问题

**面板部署完打不开 / 报 522**
域名还残留着指向 `*.workers.dev` 的橙云 CNAME，Cloudflare 会把它当普通源站回源。优选器「项目管理 → 改域名」会自动清掉同名冲突记录并绑定 `production` 环境，绑完再回读状态。

**填了面板密码还是连不上**
先确认填的是「面板登录口令」（部署时环境变量 `A` 的值），不是 Cloudflare API Token。1.0.41 起客户端会先查 `api/auth/state` 判断面板处于未初始化 / 需登录 / 已登录哪一种，再决定是否发登录请求。

**Pages 部署报 `[8000066] fail_open`**
1.0.42 曾把整个 production 配置回传，连带带上了 `fail_open`；1.0.45 起改为剔除该键、只提交 production，不再触发。

**下发条数怎么设**
面板「下发数量」填 1–1000，留空回退 100。条数越多，客户端首轮测速的握手次数越多，按自己的套餐与耐心调。
