# sillytavern-config

TauriTavern / SillyTavern 的配置与资源备份仓库。

## 目录

| 路径 | 内容 |
|---|---|
| `css/user.css` | 酒馆自定义样式（原作者 KAKAA 的完整样式 + 本机补丁） |

## 恢复方法

把 `css/user.css` 放回这里：

```
/sdcard/Android/data/com.tauritavern.client/data/_css/user.css
```

该目录需要 root 权限才能读写。写入后重启酒馆生效。

注意：`appearance.json` 和 `themes/` 里的主题文件都不是自定义样式入口，只改样式认 `_css/user.css` 这一个文件。

## 样式构成

`user.css` 分两部分：

1. **前半部分**是原作者 KAKAA 的完整样式，未做删改。
2. **末尾 `v5` 段**是本机追加的补丁，作用是去掉左侧导航条的底色。

关于 v5 段的一个坑：只对 `.st-rail-item`（含 hover / is-active / ::before）设 `background: transparent` 是**无效**的，因为真正铺底的是外层容器 `.st-rr-panel` / `.st-rail-tail`。所以补丁必须先清容器的背景，再清按钮。

## 署名与许可

样式原作者：**KAKAA**（Discord: `@rech0_viixi`）

- 发布社区：类脑 ΟΔΥΣΣΕΙΑ
- 发布社区：旅程 ΟΡΙΖΟΝΤΑΣ
- 许可协议：**CC BY-NC-SA 4.0**

二改分享需注明原作者；禁止任何形式的商用及以商用为目的的引流。
