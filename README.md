# 个人学术主页

学术极简风个人主页，基于 Jekyll，托管在 GitHub Pages，**完全免费**。
布局参考 [academicpages](https://github.com/academicpages/academicpages.github.io)：顶部导航栏 + 左侧个人信息边栏。
包含 About、News（带发布时间，自动生成 RSS）、Publications、Talks & Posters、Blog、CV 六个页面，自动适配手机和深色模式。

---

## 一、填自己的信息（改这几个文件就够了）

| 要改什么 | 文件 |
|---|---|
| 名字、简介、研究方向、侧边栏信息、联系方式、链接、CV 页面的教育/经历/技能/奖项 | `_data/profile.yml` |
| 论文列表 | `_data/publications.yml` |
| News | `_news/` 文件夹，一条 news 一个文件 |
| 报告和海报 | `_data/talks.yml` |
| Blog 文章 | `_posts/` 文件夹，文件名 `年-月-日-标题.md`，格式和 news 一样 |
| 顶部导航栏 | `_data/navigation.yml` |
| 头像 | 把照片放进 `assets/img/`，然后改 `profile.yml` 里的 `photo` |
| CV | 把 PDF 放到 `assets/cv.pdf`，然后在 `profile.yml` 里填 `cv: /assets/cv.pdf` |
| 网站地址 | `_config.yml` 里的 `url`、`title` |

不需要的链接（比如 ORCID）留空 `""`，页面上就不会显示。

### News 文件格式
文件名：`年-月-日-简短英文.md`，例如 `_news/2027-01-05-paper-accepted.md`

```markdown
---
title: "Our paper was accepted at XXX 2027!"
date: 2027-01-05 14:30:00 -0500
---
（可选）更多细节，支持 Markdown，比如 [论文链接](https://...)。
```
首页显示最新 5 条，News 页面显示全部，按时间倒序排列。

---

## 二、免费发布到 GitHub Pages（只需做一次）

1. 注册或登录 GitHub。
2. 新建一个仓库，**名字必须是 `你的用户名.github.io`**，设为 Public。
3. 把这个文件夹的全部内容上传到仓库：
   - 最简单：仓库页面点 **Add file → Upload files**，把所有文件和文件夹拖进去，点 Commit。
     注意 `.pages.yml` 是隐藏文件，Windows 资源管理器里可能要先打开"显示隐藏的项目"。
   - 或者用命令行，在这个文件夹里依次运行：
     ```
     git init
     git add .
     git commit -m "Initial site"
     git branch -M main
     git remote add origin https://github.com/你的用户名/你的用户名.github.io.git
     git push -u origin main
     ```
4. 进入仓库 **Settings → Pages**，Source 选 **Deploy from a branch**，Branch 选 `main`、`/ (root)`，保存。
5. 等 1–2 分钟，打开 `https://你的用户名.github.io` 就能看到网站。
6. 把 `_config.yml` 里的 `url` 改成这个地址。

---

## 三、以后随时更新：用 Pages CMS 网页后台

1. 打开 https://app.pagescms.org ，用 GitHub 账号登录，授权访问你的网站仓库。
2. 选择 `你的用户名.github.io` 仓库，左边会出现五个栏目：
   - **News**：点 *Add an entry*，填标题、发布时间、内容，点 *Save* 就发布了。
   - **Blog**：写较长的文章。
   - **Talks & Posters**：增删报告和海报。
   - **Profile**：改个人信息和 CV 页面内容。
   - **Publications**：增删论文。
3. 保存后 1–2 分钟网站自动更新。手机浏览器也可以用。

每次修改 GitHub 都会记录时间和内容，在仓库的 *Commits* 里能看到全部历史。

---

## 四、其他

- **RSS 订阅地址**：`https://你的用户名.github.io/feed/news.xml`
- **自定义域名（可选）**：买好域名后，在仓库 Settings → Pages → Custom domain 里填写，再按提示到域名商那里加 DNS 记录。
- **本地预览（可选）**：需要先装 Ruby，然后运行 `bundle install`、`bundle exec jekyll serve`，再打开 http://localhost:4000 。不预览也完全不影响上线。
