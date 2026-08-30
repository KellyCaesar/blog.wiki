# 功能模块

## 文章系统

- **全文搜索**：基于 [Pagefind](https://pagefind.app/) 的客户端搜索，构建末尾索引 `dist/` HTML；排除规则见 `pagefind.yml`。
- **文章系列**：frontmatter `series` / `seriesOrder` 归入系列，`/series/` 页面聚合展示并支持上一篇/下一篇。
- **密码文章**：`password` / `passwordHint` 字段加密内容。
- **RSS** 与 **OpenGraph 图片**：OG 图在构建时生成（`siteConfig.post.generateOgImages`，构建耗时长，本地调试可关闭）。
- **分享海报**：文章页生成分享图（`sharePoster`）。
- **上次编辑提醒**：超过 `outdatedThreshold`（天）显示"上次编辑"卡片。
- **i18n**：UI 支持 简中 / 繁中 / 英 / 日 / 俄 / 韩（`src/i18n/`）。
- **布局切换**：文章列表支持单列列表 / 多列网格 / 瀑布流，见 `siteConfig.postListLayout`。

## 音乐播放器（硬约束！）

> ⚠️ 整个应用**只能有一个 `<audio>` 元素**，由 `MusicManager.astro` 持有并通过 `CustomEvent` 广播状态。所有 `MusicPlayer` 视图只是监听状态。**不要新增第二个 audio 元素。**

- 播放器配置：`src/config/musicConfig.ts`。
- 歌词 / 音源：bangumi 音乐条目的 `audioUrl` / `lrcUrl` / `tracks` 字段（见 [[Content|内容创作]]）。
- 音频下载工具：`scripts/fetch-music/`（多平台搜索下载、批量下载、lrc 提取，见 [[Commands|命令速查]]）。

## 游戏库（`/games/`）

按平台（Steam / Switch / Xbox / Epic / PlayStation）展示游戏库，支持时长、最近游玩、成就进度。

- 开关：`siteConfig.pages.games`；数据：`src/content/games/game-platforms.json`。
- **Steam 自动同步**（可选）：在 `src/config/gamesConfig.ts` 的 `sync.steam` 填 `steamId`/`apiKey`，或用环境变量 `STEAM_ID` / `STEAM_API_KEY`（推荐，避免 Key 进仓库）。`achievementFetchLimit` 控制成就抓取上限，`excludeAppIds` 排除游戏。
- Epic / Xbox / Switch 暂无自动同步，手动维护 JSON。
- 展示设置：`display.defaultPlatform` / `sortBy` / `showAchievements` / `gamesPerPage`。

## 影视和音乐（`/movies-games/`）

来自 `bangumi` 内容集合的 `real`（影视）与 `anime`（动画）条目；`doubanId` 配置后构建时自动同步豆瓣评分（`pnpm douban-ratings`）。音乐页 / bangumi / VNDB 页面各自有 `siteConfig.pages.*` 开关。

## 动态与说说

- **动态**（`/dynamic/`）：本地 Markdown 或对接 [Memos](https://www.usememos.com/) 实时数据源（`dynamicConfig.ts`），支持置顶同步与图片附件。
- **说说**（moments）：图文记录，支持标签、位置、设备信息。

## 其他站点功能

| 模块 | 配置 | 说明 |
| :-- | :-- | :-- |
| 评论系统 | `commentConfig.ts` | 留言板与文章评论 |
| 书签导航 | `booknavConfig.ts` | `/booknav/` 分组书签 |
| 看板娘 | `pioConfig.ts` | Live2D（l2d-widget）与 Spine 模型，构建后自动裁剪资源 |
| 樱花特效 | `effectsConfig.ts` | 落花等动画 |
| 公告 | `announcementConfig.ts` | 站点公告条 |
| 打赏 | `sponsorConfig.ts` | 赞赏码 |
| 友链 | `friendsConfig.ts` | 友链页 |
| 统计分析 | `analyticsConfig.ts` | 访问统计 |
| 字体管理 | `fontConfig.ts` | 前台字体选择器，构建时子集化 |
| 背景壁纸 | `backgroundWallpaper.ts` | 横幅 / 全屏 / 透明 / 纯色四种模式 |
| 显示设置面板 | `displaySettingsConfig.ts` | 控制前台可切换项 |
| 页脚 | `footerConfig.ts` + `FooterConfig.html` | HTML 内容注入，完全自定义 |

## 本地 admin 编辑器

```bash
pnpm admin   # 启动 admin/server.js
```

浏览器里的本地博客编辑器，方便不碰命令行时写文章、发动态。

## 图标系统

图标为 `icons-data.json` + `@iconify/svelte/offline` 本地离线方案（icon 集合：fa7、material-symbols、mingcute、simple-icons 等）。**勿改回 astro-icon 运行时请求**；可疑图标可用 `scripts/scan-invalid-icons.cjs` 扫描。

## 页面过渡（Swup）

页面切换动画基于 Swup。以下 DOM ID 被注册为替换容器（在 `astro.config.mjs`），改布局时不要随意改名：

```
#banner-overlay-container  #banner-dim-container  #category-bar-wrapper
#swup-container  #left-sidebar-dynamic  #right-sidebar-dynamic
#floating-toc-wrapper
```
