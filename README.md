# clash-modules

自用 Clash / ProjectClash（App Store id 6794257189）模块仓库。所有文件都是模块（`.sgmodule` / `.module`），在 Clash 里作为「模块链接」添加。

## 怎么用

1. Clash → 首页左上角配置名 → 配置中心 → 模块 → 右上角 ⊕ → 粘贴下面的链接 → 点「添加」。
2. 添加后默认开启、立即生效；证书装好后 `[MITM]` 里的域名才会真正解密。
3. 上游有更新时，本仓库每 6 小时自动同步；手机上长按模块 → 「更新」即可拿到新版。

## 本仓库自建模块

| 模块 | 链接 | 说明 |
| --- | --- | --- |
| 五应用去广告 v2 | `https://raw.githubusercontent.com/iydjjjjjj/clash-modules/main/modules/apps5.sgmodule` | 百度网盘 / 携程 / 12306 / 汽车之家（Edifier Connect 无现成规则）。解密 11 个主机 |

## 上游镜像（原样同步，未修改）

| 文件 | 链接 | 上游 |
| --- | --- | --- |
| blockAds 全量 | `.../main/mirror/blockAds.module` | fmz200/wool_scripts |
| coolapk 脚本 | `.../main/mirror/scripts/coolapk.js` | fmz200/wool_scripts |
| 12306 脚本 | `.../main/mirror/scripts/12306.js` | kokoryh/Script |
| B站 | `.../main/mirror/app2smile-bilibili.sgmodule` | app2smile/rules |
| AdSense | `.../main/mirror/app2smile-adsense.sgmodule` | app2smile/rules |
| GetSomeFries 通用 | `.../main/mirror/GetSomeFries-General.sgmodule` | VirgilClyne/GetSomeFries |
| HTTPDNS 屏蔽 | `.../main/mirror/GetSomeFries-HTTPDNS.Block.sgmodule` | VirgilClyne/GetSomeFries |

把 `...` 换成 `https://raw.githubusercontent.com/iydjjjjjj/clash-modules`。


## 单 App 模块（2026-12-03 全网比对后新增）

| 模块 | 链接 | 覆盖 |
| --- | --- | --- |
| 酷安 Plus | `.../main/modules/coolapk-plus.sgmodule` | 开屏 main/init、首页 indexV8、信息流 dataList、帖子详情与评论、热搜置空、链接跳转还原 |
| 漫步者 Edifier Connect | `.../main/modules/edifier.sgmodule` | 唯一公开规则：走马灯公告接口 |

## 全量开屏合集（可选，覆盖上百个 App）

`.../main/mirror/gys619-StartUpAds.sgmodule`（72 KB / 438 个主机，含酷安、携程、12306、汽车之家、漫步者）

代价：438 个域名全部解密。只想解决个别 App 时用上面的单 App 模块。

## 同步机制

- `upstream.json`：上游 URL → 本地路径的清单，改这里就能增减同步项。
- `.github/workflows/sync.yml`：每 6 小时拉一次，内容有变就提交；也可在 Actions 页手动触发。
- 镜像文件保持上游原文，不加改写，便于比对。

## 版权

镜像文件版权归各自上游作者所有，用途为个人设备订阅；如需再分发请回到上游仓库查看其许可证。`modules/apps5.sgmodule` 为本仓库整理，规则来源在各段注释中标明。