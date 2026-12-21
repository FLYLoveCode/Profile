# FlClash 覆写脚本（优化版）

基于 [n0de-sudo/Perfect-Rules](https://github.com/n0de-sudo/Perfect-Rules) 的 `Clash/FlClash.js`（原作者 n0de-sudo）优化，保留原有分组架构与远程规则集，针对广东揭阳中国移动宽带 + 自建 VLESS+WS+TLS（Cloudflare 优选 IP）节点调优。

## 优化了什么

### 修 bug
- **fake-ip 网段冲突**：原 `172.19.0.1/16` 与 TUN 地址 `172.19.0.1/30`、局域网段冲突，改为 Mihomo 默认 `198.18.0.1/16`。
- **nameserver-policy 键名错误**：`geolocation-!cn` 改为 `geosite:geolocation-!cn`，否则国外域名分流策略不生效。
- **机场保留分组悬空引用**：自动清理指向已删除分组/节点的引用并去重，避免 Mihomo 因引用不存在而拒绝整份配置；空分组自动移除。
- **地区正则误判**：`UK`、`SIN`、`HKG` 加单词边界；业务分组的 `ai` 正则加边界，不再把 Thailand/Dubai 误判为 AI 分组。

### DNS（防泄漏/污染）
- 删除已废弃的 `fallback`/`fallback-filter`，统一用 `nameserver-policy` 分流：国内域名走阿里 DoH + 腾讯 DoH，国外域名走 Cloudflare/Google DoH。
- 开启 `respect-rules`：DNS 查询本身遵守路由规则（国外 DoH 走代理、国内直连）；`direct-nameserver-follow-policy` 同步策略。
- `default-nameserver` 增加 223.6.6.6，移动宽带下引导解析更稳。
- fake-ip 过滤增加 STUN、`+.msftncsi.com` 和 `+.xflygo.top`（自建节点/订阅域名必须解析真实 IP，避免代理拨号到 fake-ip 形成回环）。
- DNS 监听改 `0.0.0.0:1053`（原 53 端口易冲突/需权限），TUN 劫持改 `any:53`。

### 自建节点分组
- 新增「自建节点」url-test 分组：自动识别名字含 `VPS美国🇺🇸`/`自建` 或服务器域名为 `xflygo.top` 的节点（直连 + 10 个优选 IP），在直连与优选 IP 之间自动选最快入口；这类节点不再混入「美国」机场分组。
- 「一键代理」和所有服务分组（AI/YouTube/Google 等）都包含「自建节点」；只有自建节点的订阅里它自动排第一。脚本内不含任何节点凭据。

### 测速与稳定性（移动网络）
- url-test 间隔 300s → 180s，容差 50ms → 80ms：移动网络抖动大，容差加大减少频繁切换，间隔缩短让失效优选 IP 更快被淘汰；保留 `lazy` 省电。
- keep-alive 间隔/空闲 30s → 15s，应对移动 NAT 映射快速过期，保活 WS 长连接。
- 新增 QUIC 回退规则：代理流量 UDP/443 直接 REJECT-DROP，迫使浏览器/App 回退 TCP/TLS（VLESS+WS 承载 UDP 很差）；国内 QUIC 已被 CN 规则直连，不受影响。
- `find-process-mode` 改 `strict`（原 `always` 移动设备耗电/卡顿）；日志级别 `error` → `warning` 便于排查；TUN `auto-detect-interface` 开启；GEO 数据开启每日自动更新。

### 地区识别
- 增加国旗 emoji 识别（🇭🇰🇹🇼🇯🇵🇸🇬🇰🇷🇺🇸🇨🇦🇬🇧），兼容中文/英文/机场代码/国旗四种命名。

## 怎么在 FlClash 里用

1. 先在 FlClash 添加你的订阅（机场订阅和/或自建优选 IP 订阅）。
2. 打开「配置」→「覆写」→「脚本」，新建脚本，把 `FlClash-optimized.js` 的全部内容粘贴进去，保存。
3. 在订阅的覆写设置里启用这个脚本，更新订阅后生效。
4. 分组里选「一键代理」即可；想用自建节点，在「一键代理」或对应服务分组里选「自建节点」，它会自动在直连/优选 IP 间选最快。

## 注意事项

- 脚本会接管 DNS/TUN/分组/规则，订阅自带的分组只保留自动选择/故障转移/全部节点三类，其余由脚本重建。
- 规则集仍从原作者仓库 jsDelivr CDN 拉取（每日更新），首次加载需能访问该 CDN。
- IPv6 默认关闭（防出口不一致）；如需 IPv6，把脚本里两处 `ipv6: false` 改为 `true` 并补 fake-ip-range6。
- QUIC 回退如影响某个必须用 UDP/443 的应用，删掉脚本里 `AND,((NETWORK,UDP),(DST-PORT,443)),REJECT-DROP` 那行。
- 已用 Node 做语法校验和模拟配置测试（混合机场+自建、纯自建、空配置三种情况均通过）。
