# FGO 助手 · Android 下载

国服 Fate/Grand Order 非官方玩家工具，与游戏运营方无关联。

**[下载 v0.19.8 正式安装包](https://github.com/Rexng17/fgo-fuzhu/releases/download/v0.19.8/FgoAssistant-v0.19.8.apk)**　[更新说明](https://github.com/Rexng17/fgo-fuzhu/releases/tag/v0.19.8)　[核对 SHA-256](https://github.com/Rexng17/fgo-fuzhu/releases/download/v0.19.8/SHA256SUMS)

[权限与隐私](PRIVACY.md) · [反馈问题](https://github.com/Rexng17/fgo-fuzhu/issues) · [私密报告安全问题](SECURITY.md)

适用于 Android 8.0 及以上。可在本机编排技能、换人和出牌，按宝具等级与礼装筛选助战，试算单场羁绊收益。

**冠位混编**　在「模式选择」中选择「柱子战 · 冠位混编」。需要助手自动选择助战时，请先在首页选「1场自动」试跑。首次出现冠位编队说明或魔术礼装升级提示时，可能需要手动关闭并重新校验。

**补刀设置**　在「编排」中选一面，在「出牌顺序」下方点头像设置主选和备选。快速执行补普通卡和额外回合自动补刀都会使用这个顺序。未设置时按从左到右补齐。

## 安装与升级

从上方链接下载 APK。安装后显示为「Fgo助手」，包名为 `com.fgo.threewaves`。建议在两场战斗之间覆盖安装，保留本机编排、命名配置和礼装素材。系统提示签名冲突时请先检查原安装包来源，直接卸载可能丢失数据。旧版供留档，系统通常不允许直接降级。

国服玩家使用杀阶刑部姬二技能、术阶美狄亚三技能前，请先完成对应强化关卡。v0.18.18 载入旧编排时会将这两招改为全体效果，不再等待选人。若上一场已经释放过技能，请先完成该场。

## 第一次使用

1. 在首页选普通或戴冠模式。进入「编排」，选好从者、助战、每面技能和三张指令卡。换人后按新的前排位置选宝具。
2. 如需估算羁绊，打开「羁绊礼装计算器」，填入基础值，锁定必须保留的位置，再点「自动填充」。核对结果后点「写回编排」。没有本机礼装素材时可选「仅写从者」。换人后检查技能顺序。
3. 在设置中开启「出击前核对从者、御主服装与礼装」。需要自动替换我方从者时，再开「从仓库自动选人」。请事先配好礼装和御主服装，仓库保持六列常规布局。
4. 建议首次将连续出击设为 1 场，关闭自动补充行动力。按应用提示开启无障碍服务与画面读取权限，手动进入目标关卡的助战选择页，先点「观察」再启动。助手不会从游戏首页自动寻找关卡。

无障碍服务可执行手势、截屏和读取窗口内容。仅在需要自动操作时开启，用完可在系统设置中关闭。使用在线分享前请检查编排和礼装图片，选择可信的 HTTPS 服务。

识别不符时先暂停，检查游戏画面和配置，再按提示重新校验。日志和截图可能含个人配置与游戏信息，提交问题时请先检查内容。

## 版本记录

| 正式版 | 主要变化 | 下载 |
| --- | --- | --- |
| [v0.19.8](https://github.com/Rexng17/fgo-fuzhu/releases/tag/v0.19.8) | 冠位混编助战识别、技能提速与续战检查 | [APK](https://github.com/Rexng17/fgo-fuzhu/releases/download/v0.19.8/FgoAssistant-v0.19.8.apk) |
| [v0.18.19](https://github.com/Rexng17/fgo-fuzhu/releases/tag/v0.18.19) | 按从者补刀、选卡页识别和换人优化 | [APK](https://github.com/Rexng17/fgo-fuzhu/releases/download/v0.18.19/FgoAssistant-v0.18.19.apk) |
| [v0.18.18](https://github.com/Rexng17/fgo-fuzhu/releases/tag/v0.18.18) | 国服强化技能与旧编排选人修正 | [APK](https://github.com/Rexng17/fgo-fuzhu/releases/download/v0.18.18/FgoAssistant-v0.18.18.apk) |
| [v0.18.17](https://github.com/Rexng17/fgo-fuzhu/releases/tag/v0.18.17) | 羁绊写回、礼装删除、仓库自动选人 | [APK](https://github.com/Rexng17/fgo-fuzhu/releases/download/v0.18.17/FgoAssistant-v0.18.17.apk) |
| [v0.18.16](https://github.com/Rexng17/fgo-fuzhu/releases/tag/v0.18.16) | 竖屏布局、礼装卡图、截图导入从者 | [APK](https://github.com/Rexng17/fgo-fuzhu/releases/download/v0.18.16/FgoAssistant-v0.18.16.apk) |

每个版本的发布页都附有 `SHA256SUMS`。请下载以 `.apk` 结尾的文件，GitHub 自动生成的 Source code 压缩包仅包含此下载仓库的说明。
