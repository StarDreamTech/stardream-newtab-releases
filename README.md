# 星梦启航 · 新标签页

[下载最新版 ZIP](https://github.com/StarDreamTech/stardream-newtab-releases/releases/latest/download/stardream-newtab.zip) · [发布记录与校验值](https://github.com/StarDreamTech/stardream-newtab-releases/releases) · [官网备用下载](https://stardreamfly.com/downloads/stardream-newtab.zip) · [隐私说明](https://stardreamfly.com/newtab-privacy.html)

适用于 Chrome 和 Microsoft Edge。可在应用、桌面、简洁、导航和热榜间切换，自动记住上次选择。点击顶部模式按钮可以切换模式、明暗外观，或进入「页面设置」「主题工坊」。

在同一个浏览器配置文件登录 [星梦启航](https://stardreamfly.com/?mode=simple&newtab=login)，打开新标签页即可使用主站的收藏、图标和收藏夹。点击导航卡片的星标会更新主站。选择「仅用本地」可以回到此前的快捷方式，清除账号收藏缓存并暂停同步。

![新标签页的青绿罗盘与简洁搜索界面](./preview.jpg)

## 应用桌面

没有保存模式时默认打开「应用」。左侧切换分组，点「新分组」从空白画布开始。右上角可以切换模式、明暗外观，点星标管理收藏。时钟旁的眼睛可以暂时隐藏组件。底部工具栏可以切到经典桌面、换主题或添加组件。

应用首页和经典桌面分别记住当前分组。下次打开会回到上次的位置。应用首页的卡片单独保存，其他分组和经典桌面共用。桌面保存在本机，升级请保留安装目录。

## 组件桌面

点击当前模式，切到「桌面」，在「添加组件 → 工具组件」选尺寸并添加。可选 JSON 整理、时间戳、URL、Base64、文本整理、Markdown 转图片、星笺的星码卡。直接拖动卡片排序，右键或长按可调整组件。主站与插件可以通过「桌面设置 → 备份与重置」手动导出和导入布局，导入会替换当前桌面。备份含便签、待办和快捷网址，请自行保管。

「主题工坊 → 外观」可以给主题搭配已有桌面，或另建开发工具、写作台、读资讯。默认只更换外观。主题与桌面的关联仅保存在本机，主题分享、更新不会传递个人桌面。重复应用复用已有桌面。

工具输入只在当前页面内存中，切换分组、离开桌面或刷新即清空。工具组件按需加载，PNG 绘制代码在点击导出时才加载。天气组件按城市坐标向 Open-Meteo 获取预报，手动搜索城市时向该服务发送地名。星梦脉冲用当前页临时编号查询在线人数。扩展没有新增浏览器权限。

## 主题工坊

[原始纯白](https://stardreamfly.com/#theme=plain) · [星夜回旋](https://stardreamfly.com/#theme=starry) · [向日葵](https://stardreamfly.com/#theme=sunflowers) · [星梦山谷](https://stardreamfly.com/#theme=valley) · [环星漫游](https://stardreamfly.com/#theme=orbit) · [极光湖畔](https://stardreamfly.com/#theme=aurora) · [琉璃花园](https://stardreamfly.com/#theme=prism)

星夜与向日葵采用梵高的公有领域画作，配合 SVG 绘制流动的星云、闪烁的灯火、花瓣光影与飘落的花瓣。画作随插件安装，可离线使用。开启系统的「减少动态效果」后，两幅画保持静止。页面设置中的「首页背景」会保留全部场景，已使用工坊主题时可预览新背景再应用。

点击上方模式按钮进入「主题工坊」，选模板调整外观和插槽，或在「AI 创作」复制提示词，粘贴生成的 JSON 或 SVG 源码预览。选择「原始纯白」可使用无动效、无插槽的纯色背景，深色模式下为暗底。点击弹窗外可取消预览。点「应用主题」保存在本机。主站和插件各自缓存，可用同一个链接分别导入。

[上传自己的主题](https://stardreamfly.com/#theme-upload) · [下载示例文件](https://raw.githubusercontent.com/StarDreamTech/stardream-newtab-releases/main/StarDream-example.json)

在工坊里点「上传主题」，或拖入一份星梦主题 JSON 文件（最大 2 MiB）。预览在本机完成。可继续编辑，选择「应用主题」改变首页，或在「分享」中下载主题文件、复制快照链接。登录后点「发布主题」可生成可更新的链接。导入别人的文件会得到独立副本。背景可选内置场景，也可在 JSON 的 `svg` 字符串中写入自绘图形、渐变和受限的 animate、animateTransform 动画。画作缓存在本机 IndexedDB，系统开启减少动态效果时显示静态画面。较大的主题可通过文件或发布链接分享。

[邀请朋友参与 AI 创作](https://stardreamfly.com/#theme-ai) · [月落星湖动态主题示例](https://raw.githubusercontent.com/StarDreamTech/stardream-newtab-releases/main/StarDream-moonlake.json)

在「AI 创作」里填入画面想法，复制提示词交给自己常用的 AI。也可复制邀请文案或保存带网址的邀请图。

工坊顶部的「复制链接」可以直接发给朋友。网址会定位到[外观](https://stardreamfly.com/#theme-studio)、[插槽](https://stardreamfly.com/#theme-slots)、[AI 创作](https://stardreamfly.com/#theme-ai)、[导入](https://stardreamfly.com/#theme-upload)或[分享](https://stardreamfly.com/#theme-share)。从插件复制的也是主站网址。本地未发布的修改不会自动写入链接。

「复制快照链接」固定当前设计。登录后可发布主题，原作者可以更新同一链接。接收者勾选「跟随更新」并应用后，可见页面订阅版本通知，按需获取新版。主题不支持脚本、外部资源、HTML 和内嵌图片。链接包含主题名、短句和画作源码，请勿填写隐私信息。

## 安装与更新

1. 下载 **stardream-newtab.zip**，解压到长期保留的文件夹。GitHub 自动生成的 Source code 文件只包含下载说明。
2. 在地址栏打开 `chrome://extensions` 或 `edge://extensions`，开启开发者模式。
3. 点「加载已解压的扩展程序」，选中含 `manifest.json` 的目录。打开新标签页，如浏览器询问，选择保留更改。

从 v1.2.0 起，打开新标签页时每天最多自动检查一次 GitHub 版本，设置里也能手动检查。更新时把新版文件覆盖到原目录，再到扩展管理页点「重新加载」。请保留原安装路径，卸载或更换目录可能导致本地收藏和偏好丢失。解压版不会自行替换程序。

## macOS 上使用 Homebrew

```sh
brew trust --cask stardreamtech/tap/stardream-newtab
brew install --cask stardreamtech/tap/stardream-newtab
```

旧版 Homebrew 如无 `trust` 命令，直接执行第二行即可。

按上面的第 2、3 步加载 `~/Library/Application Support/StarDream NewTab`。在选择文件夹窗口按 Command + Shift + G 可粘贴路径。以后执行下面的命令更新文件，再到浏览器的扩展管理页点「重新加载」。

```sh
brew update
brew upgrade --cask stardreamtech/tap/stardream-newtab
```

[星梦启航](https://stardreamfly.com/) · [反馈问题](https://github.com/StarDreamTech/stardream-newtab-releases/issues) · [星梦山谷插画来源](https://github.com/StarDreamTech/stardream-antigravity-theme)
