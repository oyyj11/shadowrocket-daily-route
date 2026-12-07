# Johnshall 懒人配置 · Meta 与 AI 美国版

固定下载地址：

https://raw.githubusercontent.com/oyyj11/shadowrocket-daily-route/main/Lazy-Meta-AI-US.conf

## 导入

1. Shadowrocket → 配置 → ＋ → 粘贴上方链接下载并启用。这是新文件，更新旧 DailyRoute 文件不会切换到此配置。
2. 首页全局路由选「配置」。在「指定服务美国」组确认选择「美国节点」，并确认美国组内至少有一个有效节点。
3. 新增或更新订阅节点后，名称包含美国、美國、🇺🇸、US、USA 或规则支持的美国城市名称的节点会被地区筛选纳入。无候选节点时先将「指定服务美国」选为 REJECT，再修复订阅或名称，不要把其他地区节点改名伪装成美国。此配置没有为指定服务添加其他地区或直连回退。
4. 断开后重连，检查 Meta、ChatGPT 和 Gemini 的请求日志是否命中「指定服务美国」并最终选择美国节点。名称筛选和延迟测试均不能验证真实出口国家或服务可用性。

## 覆盖与限制

- Meta：Meta AI、Facebook、Messenger、Instagram、Threads、WhatsApp，以及 Oculus/Quest、Workplace 等已列明的主要域名与子域名。补充 Meta AS32934 的 IP 直连目标匹配到美国代理组。此处没有加入无关的 muse.ai。
- OpenAI：ChatGPT、API、Sora、静态资源、文件域名及已有 LiveKit 规则。专用域名优先走美国；不把整个共享云服务商 ASN 都强制转到美国。
- Gemini：引用 SynlenceLab 的 Gemini 远程规则集，优先于通用 AI 和 Google 规则；该上游清单也包含部分其他 Google AI 服务。
- 规则按域名/IP 识别，不是 iOS 按 App 全部进程分流。未来新增域名、共享第三方服务、未覆盖的裸 IP 连接可能需要补充，不能承诺旗下所有软件每条连接永久全覆盖。
- 国内分流、其他服务选择及网络参数沿用下载的 Johnshall 原配置。原配置含 STUN 响应改写、代理 QUIC 阻断及直连 DNS 失败转代理。本次未改变这些参数，建议对照测试微信语音/视频，不承诺修复之前的通话问题。
- 普通分流不需要开启 HTTPS 解密或安装证书。本配置不包含节点凭据。
- 上游默认苹果服务直连。这不是以前的 APNs 代理版；本次也未添加 OKX 台湾专项规则。

## 更新

- 节点订阅：在 Shadowrocket 首页更新，新增美国节点不需修改每条服务规则。
- 规则集：继续使用上游远程规则集，刷新后取得上游内容。
- 整份配置：保留本文件自己的 update-url，使用「更新配置」或客户端后台更新。不要将更新地址换回 Johnshall 原版，否则会丢失本次定制。
- 本文件是基于下载时上游版本的定制快照；当前未设置自动合并 Johnshall 主配置变更。GitHub 上该文件变化后，客户端才能下载到变化；本地分组选项可能被整份更新重置。

## 来源与许可

基础配置：Johnshall / Shadowrocket-ADBlock-Rules-Forever，https://johnshall.github.io/Shadowrocket-ADBlock-Rules-Forever/lazy_group.conf 。保留上游注释，改编配置沿用 CC BY-SA 4.0，https://creativecommons.org/licenses/by-sa/4.0/ 。本文件许可声明针对该独立配置，不改变仓库其他文件的许可。

Gemini 远程规则：https://github.com/SynlenceLab/SynlenceRule/tree/main/Rules/Shadowrocket/Gemini 。Meta 域名范围参考该仓库 Meta/Facebook 规则，仅加入主要服务域名，未照搬大量拼写相似域名。OpenAI 参考本仓库既有规则及 https://help.openai.com/en/articles/9247338-network-recommendations-for-chatgpt-errors-on-web-and-apps 。

改动：新增指定服务美国组与优先规则、收紧美国节点名称筛选、校正上游规则中策略组引用的大小写、加入独立更新 URL。已做域名匹配、组引用、地区筛选和优先级静态检查，未做 iPhone 实测。
