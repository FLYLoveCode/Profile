# Profile — 自用代理分流配置

个人自用的代理客户端分流配置与脚本仓库，主要配合自建节点与优选 IP 订阅使用。

> ⚠️ 本仓库不存放任何节点凭据：节点 UUID、订阅链接（含 token）、密码等敏感信息请勿提交到公开仓库。

## 文件索引

| 文件 | 用途 | 状态 |
| --- | --- | --- |
| [FlClash.js](FlClash.js) | FlClash / Mihomo 覆写脚本（优化版，含自建节点自动分组、DNS 分流、移动网络调优） | ✅ 在用 |
| [FlClash-README.md](FlClash-README.md) | FlClash.js 的优化说明与导入步骤 | ✅ |
| [ClashForWindow.yaml](ClashForWindow.yaml) | Clash for Windows 配置 | ⚠️ 已停用，被 FlClash 取代 |
| [Fly.conf](Fly.conf) | Loon / Surge 类分流配置（2023） | ⚠️ 旧配置，未再更新 |
| [QuantumultX.conf](QuantumultX.conf) | Quantumult X 配置（2023） | ⚠️ 旧配置，未再更新 |
| [Rules/](Rules/) | 分流规则集（.list）：Emby、GitHub、Global、Google、Microsoft、Spotify、Streaming、StreamingSE、Telegram、Twitter、YouTube | ✅ |
| [icon/](icon/) | 策略组图标 | ✅ |

## 快速使用

### FlClash 覆写脚本

在 FlClash 中添加覆写脚本，填入 raw 直链：

```
https://raw.githubusercontent.com/FLYLoveCode/Profile/main/FlClash.js
```

配合自己的订阅使用；脚本会自动识别名字含 `VPS美国🇺🇸` 的自建节点并归入「自建节点」自动测速分组。细节见 [FlClash-README.md](FlClash-README.md)。

### 规则集

`Rules/` 下的 `.list` 可通过 raw 直链引用，例如：

```
https://raw.githubusercontent.com/FLYLoveCode/Profile/main/Rules/YouTube.list
```

## 说明

- 文件路径保持不变，避免已引用的 raw 直链失效；旧配置仅标注状态，不删除。
- 优选 IP 订阅由自建订阅器生成，链接含 token，不提交到本仓库。
