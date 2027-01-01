# Allen插件源

Notisland 液态玻璃背景（jinsb）

灵动岛通知 Notisland（YangJiiii 版，★推荐）背景改为半透明液态玻璃，合并 Hann 的 GlassIsland 做法：对 `SBSystemApertureContainerView` 的两个 key-line 背景视图调用 SpringBoard 自带 `sbh_applyClearGlass` / `sbh_applyGlass`。

版本 `1.0-zh2-glass9`：半透明深色毛玻璃胶囊（blur + 深色填充 + 圆角，无高光描边）；通知收回 idle 时胶囊隐藏，不残留轮廓。

## 设置
- 液态玻璃背景：开关，默认开
- 玻璃不透明度：10–100%，默认 60%
- 玻璃样式：清透 / 常规，默认清透
- 关玻璃开关或关插件，恢复黑色灵动岛

勿与原版 Notisland、GlassIsland 同时启用。iOS 27。

## jinsb 源
```
https://raw.githubusercontent.com/AllenJhon/Plugins/main/repo.json
```

来源：https://raw.githubusercontent.com/007over/jinsb-zh/main/repo.json
包 SHA256：`69adca5cdc227e37843229653d4251f8b005d92a7db34aaaf5bacd345be224e3`

## 插件列表
- 灵动岛通知 · Notisland（液态玻璃背景）`1.0-zh2-glass9`
- 状态栏胶囊 · ★最优 双卡胶囊 · DuoBar `1.2.4-zh7`（Lober26 · 007over汉化）：电量、双卡信号、Wi-Fi/蜂窝类型，电量环按电量变色、VPN 时网络文字/Wi-Fi 变绿；勿与其他 DuoBar 同时启用
- 彩色角标 · ColorBadge `1.3.2-zh3`（YV5B0 · 007over汉化）：角标跟随 App 颜色（国产 App 色表 + 未收录取图标主色），也可统一颜色
