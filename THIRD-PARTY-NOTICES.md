# 第三方声明 / Third-Party Notices

本仓库的 `mirror/` 目录是对下列上游文件的**原样镜像**（未修改内容），`modules/apps5.sgmodule` 的规则从下列上游整理而来。版权归各上游作者所有。

| 上游 | 许可证 | 本仓库涉及的文件 |
| --- | --- | --- |
| [fmz200/wool_scripts](https://github.com/fmz200/wool_scripts) | GPL-3.0 | `mirror/blockAds.module`、`mirror/scripts/coolapk.js`、`modules/apps5.sgmodule` 的网盘/携程/汽车之家规则 |
| [kokoryh/Script](https://github.com/kokoryh/Script) | **未声明许可证** | `mirror/scripts/12306.js`、`modules/apps5.sgmodule` 的 12306 脚本引用、网盘活动接口规则 |
| [app2smile/rules](https://github.com/app2smile/rules) | MIT | `mirror/app2smile-bilibili.sgmodule`、`mirror/app2smile-adsense.sgmodule` |
| [VirgilClyne/GetSomeFries](https://github.com/VirgilClyne/GetSomeFries) | GPL-3.0 | `mirror/GetSomeFries-General.sgmodule`、`mirror/GetSomeFries-HTTPDNS.Block.sgmodule` |

## 许可证含义（就本仓库的使用方式而言）

- **GPL-3.0**（fmz200、GetSomeFries）：允许复制、修改、再分发，条件是衍生作品同样以 GPL-3.0 发布并保留版权声明。本仓库因此整体采用 GPL-3.0，见 `LICENSE`。
- **MIT**（app2smile）：允许任意使用与再分发，保留版权与许可声明即可。
- **未声明许可证**（kokoryh/Script）：默认保留所有权利。本仓库镜像其脚本**仅用于本人设备上的模块引用**，不主张任何权利；如需公开再分发，请先取得上游作者许可。

## 关于 fork

以上仓库均为 GitHub 公开仓库，技术上都可以 fork。fork 与镜像的区别：

- **fork**：保留上游提交历史，可向上游提 PR，GitHub 提供「Sync fork」按钮；一个 fork 只能对应一个上游。
- **镜像**（本仓库做法）：把多个上游的文件汇集到一个仓库，便于手机端只订阅少量链接；不保留提交历史。

本仓库的目的（多上游汇聚到一处）用 fork 做不到，因此选择镜像；各文件的许可证与归属在此逐项列明。