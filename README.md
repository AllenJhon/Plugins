# Allen插件源

Notisland 液态玻璃背景（jinsb）

灵动岛通知 Notisland（YangJiiii 版，★推荐）背景改为半透明液态玻璃，合并 Hann 的 GlassIsland 做法：对 `SBSystemApertureContainerView` 的两个 key-line 背景视图调用 SpringBoard 自带 `sbh_applyClearGlass` / `sbh_applyGlass`。

版本 `1.0-zh2-glass3`：修复测试开关锁存（打开即触发示例并自动复位，锁存状态装/重载也会触发一次）。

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
包 SHA256：`f65a5b0b794562b2e0edfea541cb255e0d1a039b3f063a0630a9aa8f52cb9de4`
