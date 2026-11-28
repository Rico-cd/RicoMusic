# RicoMusic 官网（单文件版）

**只有 `index.html` 一个文件。** 所有样式、脚本、截图都内联在里面，
双击就能打开，发给别人也能直接看 —— 不依赖任何目录、不需要服务器。

---

## 发一个新版本

用编辑器打开 `index.html`，**最上面那段 `CONFIG`** 就是全部要改的东西：

```js
var CONFIG = {
  downloadUrl:
    "https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/all/…",
  versionName: "2.25.1",
  versionCode: 96,
  apkFile: "RicoMusic-v2.25.1.apk",
  sizeBytes: 17322135,
  updateDate: "2026-11-28",
  changelog: "改了什么什么、再一条、再一条"
};
```

| 字段 | 说明 |
|---|---|
| `downloadUrl` | 飞书云盘文件的下载直链。**每次发新版换这一条就行** |
| `versionName` | 显示成 `v2.25.1`，出现在导航按钮、版本徽章、更新卡、邮件标题里 |
| `versionCode` | 显示成 `build 96` |
| `apkFile` | 安装包文件名（纯展示） |
| `sizeBytes` | 字节数，页面自动换算成 `17.3 MB` |
| `updateDate` | 显示成 `2026-11-28` |
| `changelog` | 用顿号「、」分隔，页面自动拆成条目列表 |

改完存盘，刷新页面就生效。

> 怎么拿飞书下载链接：在飞书云盘里右键文件 → 分享 → 复制链接，
> 或者从「更新信息」表里那条已有的直链复制。链接里带 `version=` 参数，
> 换文件后要重新复制一次。

---

## 部署到 GitHub Pages

因为只有一个文件，比之前更简单：

1. GitHub 新建 **public** 仓库；
2. 把这个 `index.html` 拖进去（网页上传即可，或 `git push`）；
3. 仓库 **Settings → Pages → Deploy from a branch → main / (root) → Save**；
4. 一分钟後访问 `https://<用户名>.github.io/<仓库名>/`。

以后更新：改完 `CONFIG` 重新上传 / push 一次。

---

## 本地预览

**直接双击 `index.html`** 就行 —— 页面里没有任何 `fetch`，`file://` 下所有功能都正常。

想用本地服务器也可以（单纯为了看 `http://` 下的表现）：

```bash
python -m http.server 8080
```

---

## 页面上有什么

- 首屏：版本徽章（跟着 `CONFIG` 走）、下载按钮、三项数据
- 9 + 1 张功能卡 + 技术标签
- 心屿专区、十种刷歌模式（桌面三列 / 手机单列）
- 截图墙：桌面自动轮播（悬停暂停），手机两列网格
- ESP32 歌词副屏实拍
- 最新版本卡：版本号、更新日期、更新日志、安装包信息、下载按钮
- 7 条 FAQ
- 反馈区：`3438894163@qq.com`，mailto 自动带版本号 + 一键复制

---

## 附：目录里那些"用不到"的文件夹

改成单文件后，下面这些**已经不被引用**了，留着只是素材备份：

```
assets/            图标与截图的原文件（webp）
data/version.json  旧的版本信息文件
downloads/         旧的本站安装包（17 MB）
scripts/           旧的同步脚本与本地服务器
cloudflare/        可选：把版本改成实时读取用的中转
start.bat          旧的本地预览启动器
.github/           可选：Actions 定时同步（默认关闭）
```

要彻底瘦身，只保留 `index.html` 和本 README 就够。
（注意：`downloads/latest.apk` 有 17 MB，留在仓库里会白占空间。）
