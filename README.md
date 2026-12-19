[![Setter · 从一份歌单到整套视频包装，DJ LOOP CHOKE 开发的 Mac 应用](docs/setter.jpg)](https://scratchshifu.com/setter)

<p align="center">
  <strong><a href="https://github.com/harrychen501-debug/Setter/releases/latest/download/Setter-mac.zip">下载 Mac 版</a></strong>
  &nbsp; · &nbsp;
  <a href="https://scratchshifu.com/setter">官网演示</a>
  &nbsp; · &nbsp;
  <a href="https://github.com/harrychen501-debug/Setter/releases/latest">更新记录</a>
  &nbsp; · &nbsp;
  <a href="https://scratchshifu.com/en/setter">English</a>
  &nbsp; · &nbsp;
  <a href="https://scratchshifu.com/ja/setter">日本語</a>
</p>

**Setter** 帮 DJ 把一场混音做成一套风格统一的图片。粘贴歌单，排好哪几首一起混，就能按出场顺序导出透明歌曲信息图，再给整场 Set 做一张发布封面。剪辑时，把图片拖到对应片段上即可。

> **系统要求**　Apple 芯片 Mac，macOS 13 或更新版本。已安装的用户可从菜单栏选择 **Setter → 检查更新…**。

## 哪几首一起混，一眼就能看清

按 **⌘ V** 粘贴文字或歌单截图，核对后按 **⌘ Enter** 导入。每批最多 24 首。Setter 先查本机音频文件，读取艺人、曲名和封面。遇到同名歌曲或不同的 Remix，可以打开候选列表自己选。

把歌曲拖到同一行，排成单曲、两首或三首组合。拖动组号调整出场顺序，同一首歌可以出现在多组里。

![歌曲信息页里有 12 首歌曲、6 组混音，左侧预览 Stronger 与 Studio54 的双曲信息图](docs/mixes.jpg)

## 给你的频道留一套模板

用自动布局起稿，或在自由布局里拖动专辑、主副标题、DJ 署名、曲数和 Setter 标志。每个元素都能单独开关、缩放和改色。可以上传自己的 Logo，添加文字、图片和图形，也能只保留一面专辑墙。

横屏把专辑排在人物旁边，竖屏把它们排在下方。四种画幅各自记住排版和裁切设置，一次就能全部保存。下一场只要换上新歌单、标题和背景。

![合集封面编辑器中的网格吸附、可添加元素、独立颜色和五档大小](docs/editor.jpg)

## 一次导出横屏和竖屏

歌曲信息图是透明 PNG，文件名带组号和曲名。合集封面可以带背景、透明底，也可以两种都导出。每次导出会新建一个文件夹。

| 画幅 | 9:16 | 3:4 | 16:9 | 4:3 |
| --- | ---: | ---: | ---: | ---: |
| PNG 尺寸 | 2160 × 3840 | 2880 × 3840 | 3840 × 2160 | 3840 × 2880 |

![四个画幅同时选择带背景和透明底，一次导出八张图](docs/export.jpg)

## 安装与更新

- **首次安装**　下载 [Setter-mac.zip](https://github.com/harrychen501-debug/Setter/releases/latest/download/Setter-mac.zip)，解压后把 Setter 拖进「应用程序」。目前没有 Apple Developer ID 签名和公证，首次打开时 macOS 可能提示无法验证开发者。
- **已有应用**　先导出正在编辑的作品。选择 **Setter → 检查更新… → 一键更新**，完成后退出并重新打开。更新前会校验下载包，并在本机保留上一版。
- **本机曲库**　音乐在外接硬盘上时，可以使用「音乐目录」指定文件夹。截图识别和音频标签读取都在 Mac 上完成。启用联网匹配后，本地查找完成且没有找到对应曲目时，Setter 才会自动发送曲名和已有的艺人名进行检索。截图和音频文件不会上传。

<details>
<summary><strong>English quick start</strong></summary>

Setter turns a DJ setlist into transparent track overlays and cover artwork. It runs on Apple silicon Macs with macOS 13 or later.

1. Paste a setlist or a screenshot with **⌘ V**. Check the titles and artists, then press **⌘ Enter**. Setter looks for artwork in your local music files first.
2. Drag one, two or three tracks onto each row. Reorder rows to match the mix.
3. Design a cover for each aspect ratio. Save your layouts, then export 4K PNGs with a background, transparency, or both.

[Download for Mac](https://github.com/harrychen501-debug/Setter/releases/latest/download/Setter-mac.zip) · [Watch the demo](https://scratchshifu.com/en/setter)

The app is not signed with an Apple Developer ID or notarized by Apple. macOS may show a warning on first launch. Existing users can choose **Setter → Check for Updates…**.

</details>

---

**DJ LOOP CHOKE**　·　[Scratch Shifu](https://scratchshifu.com/)　·　[反馈问题](https://github.com/harrychen501-debug/Setter/issues)

此仓库提供应用下载、使用说明和更新文件。
