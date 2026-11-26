# wyy · 个人档案站

一个 Markdown 驱动、带网页后台的静态博客：文章是仓库里的 `.md` 文件，每次推送后 Cloudflare 自动构建并全球分发。写文章不需要碰 HTML，也不需要命令行。

外观是一片夜空——星野、银河带和每两三秒划过的流星，全部由 Canvas 本地绘制，不加载任何图片或第三方库。

| 用途 | 地址 |
|---|---|
| 网站 | https://wyy.wuyuyong415.workers.dev |
| 归档 / 筛选 | `/list` |
| 证书 | `/certs` |
| 评论管理 | `/admin` |
| 写作后台 | https://app.pagescms.org |
| 托管控制台 | https://dash.cloudflare.com |

---

## 技术栈

| 环节 | 用了什么 | 说明 |
|---|---|---|
| 托管 | Cloudflare Workers 静态资源 | 免费、静态请求不计费不限量、自带 HTTPS |
| 接口 | 同一个 Worker 里的 `src/worker.js` | 只接管 `/api/*`，其余请求原样交给静态资源 |
| 数据库 | Cloudflare D1（SQLite） | 只存评论，表在首次请求时自动创建 |
| 仓库 | GitHub `wuyuyong415-star/wyy-archive` | Public，文章原文在这里 |
| 构建 | `build.mjs`（Node + marked + gray-matter） | 自写脚本，无框架依赖 |
| 网页后台 | Pages CMS | 通过 GitHub 应用授权，保存即提交 |
| 网址转换 | pinyin-pro | 中文标题自动转拼音 |
| 前端 | 原生 JS + Canvas | 没有框架、没有 CDN，全站零外部请求 |
| 部署 | wrangler v4 | 由 Cloudflare 构建服务调用 |

运行环境：Node ≥ 20（线上实际为 Node 24 / npm 10）。

---

## 目录结构

```
content/
  posts/            每篇文章一个 .md  ← 日常写作只碰这里
  site.json         站点名、网址、分区、项目、证书、联系方式  ← 偶尔改
src/
  post.html         文章页模板（含 {{TITLE}} 等占位符）
  pages/            首页 / 归档页 / 证书页 / 404
  admin.html        评论管理页（不进导航、noindex）
  worker.js         评论接口（/api/*），其余请求交还静态资源
public/
  assets/
    style.css       全站样式（含夜空色系、评论区、代码标签栏）
    site.js         前端逻辑：筛选、分页、搜索、热力图、导航
    sky.js          夜空背景：星野、银河带、流星（Canvas，无外部资源）
    comments.js     评论区渲染与提交
    favicon.svg
    uploads/        后台上传的图片
build.mjs           构建脚本：md + site.json → dist/
wrangler.jsonc      Cloudflare 部署配置（Worker 名、D1 绑定、静态资源）
.pages.yml          网页后台的字段配置
dist/               构建产物，每次构建整体重建，不要手改
```

构建后每篇文章输出到**站点根目录**的 `<slug>.html`，但对外统一用**无扩展名网址** `/slug`，见下面的「网址规则」。

---

## 路由

| 路径 | 内容 |
|---|---|
| `/` | 首页：最近更新、分区模块、项目、证书、更新热力图 |
| `/list` | 归档页：分区 / 标签 / 年份 / 关键词四种筛选叠加，可翻页 |
| `/certs` | 证书页，数据来自 `site.json` 的 `certs`，不是文章 |
| `/<slug>` | 文章页 |
| `/admin` | 评论管理（口令在浏览器本地） |
| `/api/*` | 评论接口，由 `src/worker.js` 处理 |
| `/feed.xml`、`/sitemap.xml`、`/robots.txt` | 构建时生成 |

站内链接一律写成无扩展名形式（`/list`、`/db-index`）。Cloudflare 静态资源会把 `/foo` 解析到 `foo.html`；老的 `/foo.html` 链接会自动 307 跳过去，所以外部旧链接不会失效。

---

## 内容模型

### 分区（section）

分区本身写在 `content/site.json` 的 `sections` 里，网页后台「站点设置 → 分区」也能改，所以可以自己增删和改名。当前的六个：

| 值 | 显示名 | 说明 |
|---|---|---|
| `certs` | 证书 | 独立页面 `/certs`，数据来自 `site.json` 的 `certs`，不是文章 |
| `notes` | 学习笔记 | 时间线列表 |
| `thoughts` | 思考 | 时间线列表 |
| `projects` | 项目 | 时间线列表；首页卡片数据来自 `site.json` 的 `projects` |
| `diary` | 日记 | 时间线列表 |
| `files` | 学习资料 | 时间线列表 |

文章头部 `section` 填上表中的**值**（不是显示名）。`name`、`desc`、`icon`、`color`、`unit`、`isNew` 都可以随便改，前端会自动读取。

### 文章头部字段

```yaml
---
title: 标题
date: 2026-11-20
section: notes
summary: 列表页和搜索结果里显示的一句话
tags:
  - 标签一
  - 标签二
minutes: 5          # 可省略，省略时按字数自动估算
slug: my-url        # 可省略，省略时按标题自动转拼音
draft: false        # 可省略，true 时构建跳过
---
```

正文就是普通 Markdown：代码块自动着色并带复制按钮，表格自动套横向滚动容器，`##` / `###` 自动生成右侧目录。

### 站点配置（site.json）

| 字段 | 作用 |
|---|---|
| `brand` / `brandNote` | 站点名、logo 后的小字 |
| `url` | 生成 canonical / sitemap / RSS 的绝对地址，结尾不要带斜杠 |
| `heroStats` | 首页顶部数字取哪些分区，填分区 `id` |
| `feedLimit` | 首页「最近更新」显示几条 |
| `social` | `github` / `email`，留空则页脚不显示对应链接 |
| `sections` | 分区列表 |
| `projects` | 首页项目卡片 |
| `certs` | 证书页数据 |

---

## 写作流程

### 方式一：网页后台（推荐）

1. 打开 https://app.pagescms.org，GitHub 登录
2. 选仓库 `wuyuyong415-star/wyy-archive`，分支 `main`
3. 左侧「文章」→ 添加条目，填标题、日期、分区、摘要，正文写 Markdown
4. 「站点设置」→ 可以在后台改站点名、网址、分区、项目、证书，不用手写 JSON
5. 保存 → 自动提交到仓库 → Cloudflare 约 1 分钟后重新构建上线

修改已发布文章同理，点「编辑」即可。插图先在「媒体」上传（落在 `public/assets/uploads/`），再插入正文。

### 方式二：本地

1. 在 `content/posts/` 新建 `.md`，文件名用英文（如 `my-first-post.md`）
2. 按上面的格式写头部和正文
3. `npm install`（首次）→ `npm run build`
4. 直接打开 `dist/index.html` 预览（纯静态，双击即可）
5. `git add -A && git commit -m "新文章" && git push`，等自动构建

### 网址规则

按优先级取：

1. 头部写了 `slug: my-url` → `/my-url`
2. 否则取文件名
3. 文件名含中文时自动转拼音 → `为什么索引必须有序.md` → `/wei-shen-me-suo-yin-bi-xu-you-xu`
4. 万一转不出有效字符 → `/post-<日期>`
5. 撞车时自动加序号：`/my-url-2`

改网址等于换链接，已发布的文章尽量不要改 `slug`。

---

## 本地构建

```bash
npm install
npm run build     # md + site.json -> dist/
```

构建会打印文章清单和产物数量，未到期的定时文章会单独列出。`dist/` 每次被整体删除重建，不要在里面直接改东西。

## 部署

在 Cloudflare 里是 **Compute → Workers & Pages → 该 Worker → 连接 Git 仓库**的托管构建模式：

- 构建命令 `npm run build`，部署 `npx wrangler deploy`，静态资源目录 `./dist`
- `main` 分支每次有推送就自动构建并部署

**不要再在控制台手动拖文件上传**，那样会和 Git 构建互相覆盖。

`wrangler.jsonc` 里几个关键项：

| 项 | 值 | 说明 |
|---|---|---|
| `name` | `wyy` | 必须与 Cloudflare 上的 Worker 名一致，否则部署到别处 |
| `main` | `src/worker.js` | 有 Worker 脚本后，静态资源靠 `assets.binding` 取 |
| `assets.binding` | `ASSETS` | 代码里用 `env.ASSETS.fetch()` 交还静态请求 |
| `assets.not_found_handling` | `404-page` | 未命中的路径返回 `dist/404.html`，而不是 Worker 的默认响应 |
| `d1_databases` | `DB` → `wyy-comments` | 评论库，`database_id` 是那串 UUID |

---

## 评论

文章页底部有评论区，匿名昵称即可发言，**发出去立刻显示**，你可以在 `/admin` 里把不合适的隐藏掉。

站点本来是纯静态的，为了评论多出三个部件：

| 部件 | 位置 | 作用 |
|---|---|---|
| Worker 脚本 | `src/worker.js` | 只接管 `/api/*`，其余请求原样交给静态资源 |
| D1 数据库 | Cloudflare → 存储和数据库 → D1 | 存评论；表在第一次请求时自动建 |
| 管理口令 | Worker 运行时变量 `ADMIN_TOKEN` | 打开 `/admin` 用的密码 |

### 一次性配置（只做一遍）

1. Cloudflare 控制台 → **存储和数据库 → D1 SQL 数据库 → 创建**，名字填 `wyy-comments`
2. 创建后复制 **Database ID**，填进 `wrangler.jsonc` 的 `database_id`（整段 UUID 用复制粘贴，别手抄）
3. 加管理口令，二选一：
   - 命令行（推荐，会提示你粘贴值）：`npx wrangler secret put ADMIN_TOKEN`
   - 控制台：Worker → **设置 → 变量和机密 → 添加**，类型选「机密」，名称 `ADMIN_TOKEN`

之后每次 `git push`，Cloudflare 会同时部署 Worker 和静态资源。

> **坑：`ADMIN_TOKEN` 必须加在「运行时」变量里。**
> 「构建 → 变量和机密」里加的是构建期环境变量，`npm run build` 时能读到，但 Worker 跑起来读不到，管理接口会一直返回 503「服务端未配置管理口令」。判断依据就是这个 503：说明代码没问题，是变量加错了位置。

### 接口

| 方法 | 路径 | 说明 |
|---|---|---|
| `GET` | `/api/comments?post=<slug>` | 某篇文章的公开评论（已隐藏的不返回） |
| `POST` | `/api/comments` | 发表评论，返回 201 |
| `GET` | `/api/admin/comments` | 全部评论（含已隐藏），需口令 |
| `POST` | `/api/admin/hide` | 隐藏 / 恢复一条，需口令 |

管理接口认两个位置的口令：请求头 `x-admin-token`，或 `?token=`（方便 curl 调试）。口令校验是逐字符异或比较，不会因为响应时间泄露前缀。口令状态分三种，对应不同错误码，方便排查：未配置 → 503，没带 → 401，不对 → 403。

### 防垃圾评论

- 表单里有一个对真人不可见的蜜罐字段，填了就当成功但不入库
- 同一 IP 10 分钟内最多 3 条（IP 只存 SHA-256 前 12 位，不存原文）
- 昵称 20 字、正文 1000 字上限，控制字符会被清掉
- 仍然漏进来的，去 `/admin` 点「隐藏」

`/admin` 不进导航、不进 sitemap、`robots.txt` 里也 Disallow 了，但**它本身没有登录系统**——靠你不知道口令就进不去。口令只存在你浏览器的 localStorage 里，不会出现在网址里。

---

## 站点自带的功能

构建和前端脚本已经实现，改内容时不用管：

| 功能 | 在哪里 | 说明 |
|---|---|---|
| 夜空背景 | 全站 | 星野 + 银河带 + 流星，Canvas 本地绘制；固定种子，每次打开是同一片星空 |
| 流星 | 全站 | 每 2~3 秒一组（一道或两道），角度分陡 / 常规 / 掠射三档，带轻微转向 |
| 归档筛选 | `/list` | 分区 chip、标签云、年份、关键词四种筛选可叠加，状态同步到网址 |
| 分页 | `/list` | 每页 10 条，`PAGE_SIZE` 在 `site.js` 顶部 |
| 全站搜索 | 首页搜索框 | 输入即时过滤「最近更新」，**回车**跳到归档页做全站搜索；`Ctrl / ⌘ + K` 聚焦 |
| 代码高亮 + 复制 | 文章页 | 按语言给注释 / 字符串 / 关键字 / 数字上色，右上角一键复制 |
| 更新热力图 | 首页 | 按文章 `date` 真实统计最近 14 周 |
| 文章目录 | 文章页右侧 | 由正文 `##` / `###` 自动生成，滚动高亮 |
| 主题标签 | 首页 | 从所有文章的 `tags` 聚合，按出现次数排序 |
| RSS | `/feed.xml` | 摘要 + 分区，可直接订阅 |
| 站点地图 | `/sitemap.xml` | 给搜索引擎用；`/robots.txt` 里已指向它 |
| 404 页 | `dist/404.html` | `not_found_handling: "404-page"` 已配好，深层路径也能正确加载样式 |
| 分享卡片 | 所有页面 | 构建时注入 `og:*`、canonical、favicon、theme-color |
| 手机导航 | 全站 | ≤820px 显示汉堡菜单 |
| 定时发布 | 构建时 | `date` 填未来日期的文章，到日子之前构建会跳过 |

定时发布依赖「到那天有新的构建」——如果仓库那天没有推送，它不会自动出现。想准时上线就设个提醒当天推一次。

### 背景的性能与可访问性

- 画布只画一层，30fps 上限，标签页切到后台自动暂停
- 星数按面积算（390 宽约 126 颗，1440 宽约 500 颗），移动端不会爆
- 尊重 `prefers-reduced-motion`：系统开了「减少动态效果」就只画静态星空，不闪烁、不划流星
- 想调流星频率、亮度、角度：都在 `public/assets/sky.js` 顶部的 `spawnMeteor` 和 `loop` 里

---

## 注意事项

**仓库是公开的。** 所有 `.md` 原文任何人都能直接看到。`draft: true` 只控制「不发布」，不控制「不可见」——日记之类不想公开的内容不要放进这个仓库。

**证书的「验证」列。** 显示「待补充」说明 `site.json` 里那张证书的 `url` 还是空的或 `#`。填上机构查询页地址后会自动变成可点的「验证 ↗」。分类填 `exam` / `contest` / `course` 才会归到对应 chip。

**加粗符号要留空格。** Markdown 的 `**` 紧贴中文标点时不生效：

- 错误：`问题是：**为什么？**哈希表` → 星号原样显示
- 正确：`问题是：**为什么？** 哈希表`

**图片路径。** 后台插图可能写成 `public/assets/uploads/x.png`，而 `public/` 不进入站点根。构建时会自动改写为 `/assets/uploads/x.png`，一般无需处理；如果图片仍 404，检查正文里的路径是否写成了其他前缀。

**中文标题的网址。** 自动转拼音，不是中文原文。想要指定网址就填 `slug`。

**新增依赖要写进 `package.json`。** 线上构建只按 `package.json` 安装，本地装了没提交会构建失败。

**D1 的 `database_id` 不要手抄。** 抄错一个字符，部署时报 `D1 database not found`，很容易被误判成权限问题。

**没有访客统计。** 纯静态站不经过自有代码，Cloudflare 不统计请求。需要 PV/UV 得自己插入一段 Web Analytics 的 JS。

**国内访问速度。** `workers.dev` 无境内节点，速度和本地服务器 + ICP 备案不在一个量级，这是这套免费方案的固有短板。

---

## 迁移

内容全是纯文本文件存在 Git 仓库里，随时可以整体搬到任何支持静态托管的平台（Vercel、Netlify、Cloudflare Pages、自己的服务器）——`npm run build` 之后把 `dist/` 丢过去即可，不锁定供应商。

评论是唯一绑死 Cloudflare 的部分：换平台要么另接一套评论服务，要么把 `src/worker.js` 和 D1 一起迁走。不需要评论时，删掉文章页模板里的评论区容器和 `/api/*` 路由即可，其余部分仍是纯静态。
