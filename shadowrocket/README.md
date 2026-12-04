# Shadowrocket 日常分流与 DNS 修正版

直接导入地址：

```text
https://raw.githubusercontent.com/majimedesu/rule/main/shadowrocket/lazy-dns.conf
```

小火箭 → 配置 → 右上角 ＋ → 粘贴上述地址 → 下载 → 使用配置。
首页全局路由选择“配置”，选择自己已有的可用节点，断开后重新连接。
本文件没有节点、订阅密钥或个人设备凭据，不能单独提供代理服务。

## 2026-12-04 服务分组更新

已补充原项目 lazy_group.conf 中的 17 个服务分组和 6 个地区节点组。
微软服务、苹果服务、哔哩哔哩、谷歌、AI、YouTube、Netflix、TikTok、游戏平台等可分别选择线路。
更新并使用配置后，可在首页下拉打开分组，或进入配置 ⓘ → 代理分组。
默认分流方向保持上一个版本：微软走当前代理，苹果与哔哩哔哩直连；可按需要手动切换。
地区组根据节点名称筛选，某地区组为空时应使用 PROXY（首页当前节点）或检查自己订阅的节点命名。
原有 34 个规则集均保留，DNS 加固和三个检测域名的优先代理规则也保留。
服务单独选择地区节点时，默认 DNS-over-PROXY 仍使用首页当前节点；不保证每个服务的 DNS 出口都与其分组节点完全一致。
分组来源：https://johnshall.github.io/Shadowrocket-ADBlock-Rules-Forever/lazy_group.conf

## 本次修正

- browserleaks.com、browserleaks.net、browserleaks.org 及其子域名在规则最前面明确走代理，覆盖远程 China.list 的主站直连条目。
- 默认 DNS 使用 Cloudflare/Google DoH 并通过当前所选节点发送。
- 备用 DNS 同样使用代理内 DoH，替换 system；不使用“清空备用项”的方式，因为留空仍可能回到系统 DNS。
- 直连域名和节点地址使用阿里固定 IP DoH；节点地址解析不依赖尚未连接的代理。
- 删除 Apple/iCloud 的系统 DNS 特例，扩展常见硬编码普通 DNS 的接管地址。
- 原有 34 个远程规则集、国内外分流、IPv6 开关及其他非 DNS 设置继续保留。

这不是“只修改检测站点”的版本：默认、备用、直连、节点四类 DNS 路径均已明确设置。
国内直连域名及节点地址由阿里 DoH 查询，是本配置有意保留的路径；因此不承诺所有域名都只交给海外 DNS。
原版没有专门广告拦截规则，本版也没有额外添加去广告模块。

## 验证与边界

2026-12-03 在电脑环境下核对了配置结构、三条优先覆盖规则、原分流保留情况，以及六个 DoH 端点的有效 DNS 应答和 TLS 证书验证。
本版尚未在作者的 iPhone 上运行验证。导入后请在规则模式分别用 Wi-Fi 和蜂窝网络打开 https://browserleaks.com/dns 重新测试。
同时检查网页出口及 DNS 列表；无法仅凭静态文件保证所有应用自带加密 DNS、系统特殊流量及代理故障场景均无泄露。
节点故障时，依赖代理的查询可能失败；不要为恢复连接而随意加回 system。

## 更新与来源

本文件为 2026-12-03 基于原版生成的修改快照，不会自动合并 Johnshall 后续对完整配置的修改。
仍引用原版的远程规则集，规则集内容在小火箭更新规则时获取；三个测试域名的本地覆盖优先保留。

原作：Johnshall / Shadowrocket-ADBlock-Rules-Forever。
原配置：https://johnshall.github.io/Shadowrocket-ADBlock-Rules-Forever/lazy.conf
修改者：majimedesu。修改日期：2026-12-03。
原作与本修改版配置采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)，详见 LICENSE.txt。
DNS 语法参考：[LOWERTOP 的 Shadowrocket 使用手册](https://github.com/LOWERTOP/Shadowrocket#dns-over-proxy)。
