# 夏洛熙的学习笔记

一份个人学习记录：每周整理人工智能领域的阅读与思考，外加深度长文。基于 Astro，支持 Cloudflare Pages 或服务器 Nginx 静态部署。

## 本地预览

```bash
npm install
npm run dev
```

## 发一期周报

在 `src/content/weekly/` 新建一个文件，文件名用期数，例如 `003.md`：

```md
---
issue: 3                       # 期数，网址会是 /weekly/3/
title: 本期标题
from: 2026-11-20               # 本期覆盖的起止日期
to: 2026-11-26
items:
  - title: 条目标题
    category: 产品             # 研究 / 产品 / 动态 / 文章
    featured: true             # 放进「本周重点」（可选）
    date: 2026-11-21           # 发生日期（可选）
    summary: 一两句摘要（可选）
    url: https://原文链接（可选）
    source: 来源名称（可选，不填显示域名）
---

这里写「本周观察」，几段话说说这周的主线。
```

### 配图

每期封面会自动生成：左边是期数，右边每个小方块代表一条资讯，颜色是分类，大方块是「本周重点」。每条资讯默认显示分类插图。

想换成自己的图，把图片放进 `public/images/`，再在文件里填上路径（也可以填网址）：

```md
cover: /images/005-cover.jpg   # 本期封面，建议宽高比 8:3
coverAlt: 封面图说明
items:
  - title: ……
    image: /images/005/04.jpg   # 这一条的配图
    imageAlt: 图片说明
    imageCredit: blog.google    # 图片来源，显示为「图片：blog.google」
```

目前的配图取自原文页面的分享图（og:image），已下载到 `public/images/期数/`，从自己的服务器加载。这些图片的版权属于原网站，页面上都注明了来源；如果有人要求删除，删掉图片文件和对应的 `image` 行即可。

期数最大的一期会显示在首页，其余自动进入「往期」。还没写完的一期在开头加 `draft: true`，就不会发布。

## 写长文

在 `src/content/posts/` 新建 `.md` 文件：

```md
---
title: 标题
description: 一句话简介
date: 2026-11-26
---

正文……
```

站名、简介、页脚链接在 `src/site.ts` 里改；正式域名在 `astro.config.mjs` 里改。

## 部署到 Cloudflare Pages

- 构建命令：`npm run build`
- 输出目录：`dist`

## 更新 Ubuntu 服务器

正式地址为 `https://www.xialuoxi.top`。已有 Nginx 和 HTTPS 配置的服务器，可在拉取源码后执行：

```bash
cd /opt/ai-news-blog-source
git pull --ff-only
sudo bash scripts/deploy.sh
```

部署脚本会安装锁定的依赖、构建并更新 `/var/www/ai-news-blog/` 下的静态文件，不改动 Nginx 域名和证书配置。服务器需要先安装 Node.js 24 和 Nginx。默认正式地址可以用 `SITE_URL` 环境变量覆盖。

如果之前按部署说明在服务器手工修改过 `src/site.ts`，先保存这份修改，再拉取（修改会保留在 Git stash 中，不自动恢复旧名称）：

```bash
git stash push -m before-ui-update -- src/site.ts
git pull --ff-only
sudo bash scripts/deploy.sh
```

## 绑定正式域名与 HTTPS

将 `www.xialuoxi.top` 的 A 记录指向服务器公网 IP `47.97.184.168`，安全组放行 TCP 80、443。
然后执行以下脚本，为新域名添加独立的 Nginx 站点并申请证书（按提示输入联系邮箱）：

```bash
sudo bash scripts/bind-domain.sh
```

此脚本不删除或覆盖旧域名的站点配置；新域名使用独立的证书。绑定完成后访问 `https://www.xialuoxi.top`。
