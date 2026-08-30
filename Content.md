# 内容创作

所有内容都是 `src/content/` 下的 Markdown / MDX / YAML / JSON 文件，由 `src/content.config.ts` 定义的内容集合（Content Collections）加载，字段有 Zod schema 校验——**字段写错会在构建时报错**。

## 内容集合总览

| 集合 | 目录 | 用途 |
| :-- | :-- | :-- |
| `posts` | `src/content/posts/` | 博客文章 |
| `spec` | `src/content/spec/` | 关于 / 友链 / 留言板等单页 |
| `dynamic` | `src/content/dynamic/` | 动态（一个文件一条） |
| `moments` | `src/content/moments/` | 说说 / 记录 |
| `bangumi` | `src/content/bangumi/` | 书籍 / 动画 / 音乐 / 游戏 / 影视收藏 |
| `life` | `src/content/life/` | 生活记录 |
| `routines` | `src/content/routines/` | 日常规划 |
| `notebooks` | `src/content/moments/notebooks/` | 笔记本 |
| `album` | `src/content/album/` | 相册 |
| `games` | `src/content/games/` | 平台游戏库（JSON） |
| `changelog` | `src/content/changelog/` | 站点更新日志 |

本地草稿可放 `src/content/posts/Sample/`（已被 `.gitignore` 忽略）。

## 博客文章 frontmatter

```yaml
---
title: 文章标题                # 必填
published: 2026-08-30         # 必填，发布日期
updated: 2026-08-31           # 可选，更新日期
description: 摘要文字
image: ./cover.jpg            # 封面图；或填 "api" 启用随机封面
tags: [Foo, Bar]
category: 分类名
lang: zh-CN                   # 仅当文章语言与站点语言不同时设置
draft: false                  # true 则不发布
pinned: false                 # 置顶
comment: true                 # 是否允许评论
password: ""                  # 设置后文章加密
passwordHint: ""              # 密码提示
series: "系列名"              # 归入 /series/ 的文章系列
seriesOrder: 1                # 该篇在系列中的顺序
sourceLink: ""                # 原文链接
licenseName: ""               # 自定义许可证
author: ""                    # 自定义作者
---
```

## 动态

```bash
pnpm new-d 今天心情不错，出去吃了一顿火锅
```

一个 Markdown 文件对应一条动态，frontmatter：

```yaml
---
published: 2026-07-15 16:15:29
pinned: true      # 置顶
location: China   # 位置
---
```

正文支持 Markdown。也支持对接 [Memos](https://www.usememos.com/) 作为实时数据源，在 `src/config/dynamicConfig.ts` 配置 `memos` 选项。

## 番组收藏（bangumi）

文件放在 `src/content/bangumi/`（支持 md / yaml），核心字段：

```yaml
---
title: "聪明镇"
name_cn: 中文译名              # 可选
category: "real"              # book | anime | music | game | real
subcategory: "tv"             # movie | tv | anime | documentary（影视/动画用）
status: 2                     # 1想看 2看过 3在看 4搁置 5抛弃
image: ./cover.webp           # 封面
doubanId: 35896166            # 豆瓣条目 ID，构建时自动抓评分
score: 8.5                    # 自定义评分（可代替 doubanId）
comment: "一句话短评"
tags: []
published: 2026-07-01
---
```

- 配了 `doubanId` 的条目，构建时自动从豆瓣抓评分（缓存 `src/constants/douban-ratings.json`，豆瓣挂了不中断构建），卡片与详情页展示评分并可跳转豆瓣。
- **封面图防盗链**：豆瓣 CDN（doubanio）有防盗链（418/403），封面请下载到本地与条目文件 co-locate，用相对路径引用，不要直链豆瓣图床。
- 影视条目走 `category: real` + `subcategory: tv/movie/documentary`；条目正文可写在 Markdown 部分，点击卡片进入 `/bangumi/{slug}/` 详情页。

### 音乐专辑与曲目

音乐类条目（`category: music`）额外支持：

```yaml
artist: 周杰伦
genre: pop                     # 大类别，见 src/config/musicGenreConfig.ts
musicType: album               # album | single | ep
audioUrl: ./audio/01.flac      # 音源直链
lrcUrl: ./lyrics/01.lrc        # 歌词
tracks:                        # 专辑曲目（字符串或对象）
  - name: 晴天
    url: ./audio/qingtian.mp3  # 音源，可选
    lrc: ./lyrics/qingtian.lrc
    metingId: "..."            # Meting 音源，可选
    link: https://...          # 外链，可选
---
```

详情页点击播放会自动解析直链。音频文件可用 `scripts/fetch-music/` 的 Python 脚本下载（见 [[Commands|命令速查]]）。

## 说说（moments）与相册（album）

- **moments**：`published` 必填，可选 `author`、`avatar`、`images`（数组）、`tags`、`location`、`device`。
- **album**：`title`、`date` 必填，可选 `cover`、`subtitle`、`location`、`photos`（支持字符串或 `{src, alt, caption}` 对象）、`tags`、`draft`。

## 生活记录（life / routines / notebooks）

- `life`：生活记录，字段按用途宽松（label/title/date/status、笔记本字段、规划字段、足迹字段等，均有默认值）。
- `routines`：日常规划项，`name` 必填，`time`、`description`、`icon`（emoji）、`color`。
- `notebooks`：笔记本元数据（`name`、`title`、`cover`、`summary`、`tags`）。

## 游戏库（games）

数据在 `src/content/games/game-platforms.json`，顶层按平台分组：`steam` / `switch` / `xbox` / `epic` / `playstation`（空数组的平台不显示 tab）。字段均可选（`name` 必填）：`hours`+`minutes` 叠加算总时长、`cover`、`last_played`、`store_url`、成就进度等。Steam 平台可配置 API Key 自动同步，同步脚本只更新实时数据、保留手写字段。详见 [[Features|功能模块]]。

## 更新日志（changelog）

```yaml
---
version: 1.15.0     # 按批次递增
date: 2026-08-30
type: feature       # feature | improvement | fix | removal
description: 中文一句话概括本次变更
---
```

**写日志的约定**：只记录用户可见的功能/结构变化（新增/优化/修复/移除）；纯内部改动（format、注释、文档、CI 配置）和**纯内容改动**（新增文章、收藏条目等）不写日志。
