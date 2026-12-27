# 来源与许可清单

本仓库部分分流规则集镜像自上游，逐项标注如下。未列出的名单为本仓库自维护。许可文本链接见文末。

| 文件 | 上游来源 | 许可 | 说明 |
|---|---|---|---|
| Apple_All_No_Resolve.list、Microsoft.list、Telegram.list、Epic.list、Sony.list、Steam.list、Nintendo.list、YouTube.list、Netflix.list、Disney.list、Spotify.list、TikTok_Global.list、GitHub_Proxy.list、BiliBili.list、ChinaMedia.list、GlobalMedia_All_No_Resolve.list、Proxy_All_No_Resolve.list、ChinaMax_All.list、eBay.list | [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script) | GPL-2.0（README 另有禁公众号/自媒体转载等声明） | 文件头保留 AUTHOR 与仓库链接，每日同步上游 |
| ChinaMax_All.list（删改标注） | 同上 | GPL-2.0 | 删除 2 条：`IP-CIDR,43.158.0.0/15`、`IP-CIDR,43.160.0.0/11`（腾讯新加坡段，避免 Bybit 流量被直连规则覆盖）；同步时保持剔除 |
| reject-domainset.conf、reject-nonip.conf | [SukkaLab/ruleset.skk.moe](https://github.com/SukkaLab/ruleset.skk.moe) / [SukkaW/Surge](https://github.com/SukkaW/Surge) | AGPL-3.0 | 文件头 License/Homepage/来源声明完整保留，每日同步上游 |
| OpenAI.list | [EAlyce/conf](https://github.com/EAlyce/conf) | MIT | 删改：剔除 137 条已被本仓库独立 Claude/Gemini/Grok 名单与 SiriAI 名单覆盖的规则；同步时保持剔除 |
| AdGuard.list | [TG-Twilight/AWAvenue-Ads-Rule](https://github.com/TG-Twilight/AWAvenue-Ads-Rule) | GPL-3.0 | 文件头保留 Homepage/License，同步上游版本 |
| Google.list、ChinaCIDR.list | [Rabbit-Spec/Surge](https://github.com/Rabbit-Spec/Surge) | 上游未附 LICENSE，README 称自用备份、自行同步 | 文件头保留 AUTHOR/REPO，每日同步上游 |
| PikPak.list | [deezertidal/Surge_Module](https://github.com/deezertidal/Surge_Module)（yfamilys.com） | 上游未附 LICENSE，未见禁止转载声明 | — |
| APNs.list、Amap.list、Bybit.list、Claude.list、Emby.list、Gemini.list、GitHub.list、Grok.list、MeiTuan_Rider.list、MetaAI.list、PayPal.list、Pinduoduo.list、TaobaoFlashBuy.list、Tesla.list、TikTok.list、Twitter.list、WeChat.list | 本仓库自维护 | — | TikTok.list 为抖音名单（故意命名）；GitHub.list 为原有名单 |

## 许可文本

- GPL-2.0：https://www.gnu.org/licenses/old-licenses/gpl-2.0.html
- GPL-3.0：https://www.gnu.org/licenses/gpl-3.0.html
- AGPL-3.0：https://www.gnu.org/licenses/agpl-3.0.html
- MIT：https://choosealicense.com/licenses/mit/
- Apache-2.0：https://www.apache.org/licenses/LICENSE-2.0
