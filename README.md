# Allen插件源

Notisland 液态玻璃背景（jinsb）

灵动岛通知 Notisland（YangJiiii 版，★推荐）背景改为半透明液态玻璃，合并 Hann 的 GlassIsland 做法：对 `SBSystemApertureContainerView` 的两个 key-line 背景视图调用 SpringBoard 自带 `sbh_applyClearGlass` / `sbh_applyGlass`。

版本 `1.0-zh2-glass6`：半透明深色毛玻璃胶囊（blur + 深色填充 + 高光描边 + 圆角）；高光描边只在通知展开/compact 显示，灵动岛收回 idle 后自动去掉描边与玻璃 rim，不残留轮廓。含 glass4 清黑底/gain map 与 glass3 测试开关修复。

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
