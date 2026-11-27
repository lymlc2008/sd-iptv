# 山东 SNM 移动 CDN  IPTV 播放清单

本地整理后的 VLC / 通用 IPTV 播放列表（M3U 格式，UTF-8 编码，已分组）。

## 频道概览（共 151 个）

| 分组 | 数量 |
| --- | --- |
| 央视 | 20 |
| 省级卫视 | 29 |
| 山东本地频道 | 75 |
| 全国数字频道 | 3 |
| 付费及特色频道 | 22 |
| 广播电台 | 2 |

## 文件

- `sd_snm_iptv.m3u` —— 最终播放清单，可直接用 VLC 打开，或在 IPTV 软件中通过网络地址导入。

## 网络导入地址

```
https://raw.githubusercontent.com/lymlc2008/sd-iptv/main/sd_snm_iptv.m3u
```

国内若 raw 域名较慢，可加加速前缀：
`https://gh-proxy.com/https://raw.githubusercontent.com/lymlc2008/sd-iptv/main/sd_snm_iptv.m3u`

## 使用说明

1. **本地播放**：把 `sd_snm_iptv.m3u` 拖进 VLC /  PotPlayer / 其他支持 M3U 的播放器。
2. **网络导入**：在手机/电视/盒子的 IPTV 软件里选择“URL 导入 / 网络播放列表”，粘贴上面的 raw 地址。
3. 频道源为山东移动 CDN，非山东移动宽带或外网环境下，个别频道可能卡顿或无法播放。

## 整理记录

- 已剔除外语频道（CGTN 主台及俄语/法语/西语/阿语/纪录，共 6 条）。
- 已剔除实测 404 死链 9 条。
- 已剔除低于 1080p 的标清（576）及低码率（4M）条目。
- 误标为“山东体育休闲”的 CHANNEL00000400 已更正为“山东文旅”。
