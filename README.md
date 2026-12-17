# Zihan Zhong · 个人学术主页

学术极简风个人主页，基于 Jekyll，托管在 GitHub Pages，**完全免费**。
布局参考 [academicpages](https://github.com/academicpages/academicpages.github.io)：顶部导航栏 + 左侧个人信息边栏，自动适配手机和深色模式。

## 常用入口

| 做什么 | 去哪里 |
|---|---|
| **看个人主页** | https://dodozhong.github.io |
| **发 News、写 Blog、改内容**（网页后台） | https://app.pagescms.org （用 GitHub 账号 dodozhong 登录） |
| 网站代码（就是这个仓库） | https://github.com/dodozhong/dodozhong.github.io |
| 别人订阅你的更新（RSS） | https://dodozhong.github.io/subscribe/ |

网站一共六个页面：About · News · Publications · Talks & Posters · Blog · CV（CV 在左侧边栏）。

---

## 一、发一条 News

1. 打开 https://app.pagescms.org ，选择仓库 `dodozhong.github.io`。
2. 左边点 **News** → 右上角 **Add an entry**。
3. 填三项：
   - **Title**：一句话标题，会显示在首页和 News 页面。
   - **Date**：发布时间。
   - **Details**（可选）：正文，可以写很长；列表里默认只显示前 3 行，读者点 **Read more** 展开。
4. 点右上角 **Save**。等 1–2 分钟，刷新网站就能看到。

首页显示最新 5 条 news，News 页面显示全部，按时间从新到旧排列。

## 二、写一篇 Blog

和发 News 一样，只是左边点 **Blog**。
Blog 适合写较长的文章，每篇都有自己的页面，列在导航栏的 **Blog** 页面里。

## 三、改其他内容

都在网页后台左边的栏目里：

| 栏目 | 管什么 |
|---|---|
| **Talks & Posters** | 报告和海报 |
| **Publications** | 论文；勾选 *Show on homepage* 的会显示在首页 |
| **Profile** | 名字、简介、研究方向、侧边栏信息、各种链接，以及 CV 页面的教育、经历、技能、奖项 |

---

## 注意事项

1. **保存后要等一会儿**：GitHub 需要 1–2 分钟重新生成网站。如果刷新后还是旧内容，电脑上按 **Ctrl+F5** 强制刷新，手机上关掉页面重新打开。
2. **这个仓库是公开的**：仓库里的所有文件和修改历史，任何人都能看到。**不要**放电话、住址、私人邮箱、成绩、未发表的论文等隐私内容。东西一旦提交，即使后来删掉，也能在历史记录里找回来。
3. **News / Blog 发布后尽量别删掉重建**：每条的网址是按第一次保存时的日期和标题生成的（就是文件名）。在后台改标题、改正文一般没问题；但删掉重建，或者文件名变了，旧网址就会失效，别人收藏或订阅里的链接会打不开。
4. **发布时间可以随便填**：填过去或未来的时间都会显示，列表按这个时间排序（时区是美国东部时间）。
5. **正文支持 Markdown**：`**加粗**`、`*斜体*`、`[链接文字](https://网址)`；段落之间空一行。
6. **后台改了，电脑上的文件夹不会自动更新**：如果以后要在电脑上直接改文件，先同步一下（在文件夹里运行 `git pull`），否则两边的修改可能冲突。
7. **出错了也不会把网站弄坏**：如果某次修改格式有误，GitHub 生成失败，线上会继续显示上一个正常的版本。可以在仓库的 **Actions** 页面看到失败原因，在 **Commits** 里看到每一次修改并恢复。
8. **换头像**：替换 `assets/img/avatar.png`。iPhone 桌面图标和浏览器标签页图标（`apple-touch-icon.png`、`favicon-32.png`）是单独裁出来的，换头像后也要一起换。

## 添加到 iPhone 桌面

用 **Safari** 打开 https://dodozhong.github.io → 点底部 **分享** 按钮 → **添加到主屏幕** → **添加**。图标就是头像。
如果之前已经添加过，要先删掉旧的再重新添加，图标才会更新。

---

<details>
<summary>文件结构（直接改文件时参考）</summary>

| 内容 | 文件 |
|---|---|
| 个人信息、CV 页面内容 | `_data/profile.yml` |
| 论文 | `_data/publications.yml` |
| 报告和海报 | `_data/talks.yml` |
| 顶部导航栏 | `_data/navigation.yml` |
| News | `_news/年-月-日-标题.md`，一条一个文件 |
| Blog | `_posts/年-月-日-标题.md`，一篇一个文件 |
| 网站设置（网址、时区、RSS） | `_config.yml` |
| 网页后台的栏目设置 | `.pages.yml` |
| 样式 | `assets/css/style.css` |
| 头像和图标 | `assets/img/` |

News / Blog 文件格式：

```markdown
---
title: "Our paper was accepted!"
date: 2027-01-05 14:30
---
正文（可选），支持 Markdown。
```

</details>
