# 配置说明

## 配置即 API

- 所有用户配置都在 `src/config/*.ts`，统一从 barrel 文件 `src/config/index.ts` 导出。
- **新增配置类型时，必须同时在 `src/types/config.ts` 和 `src/config/index.ts` 登记**，组件才能导入。
- 每个配置文件头部都有完整的中文注释说明，改配置前先读注释。

## 配置文件总览

| 文件 | 职责 |
| :-- | :-- |
| `siteConfig.ts` | **站点核心**：标题、URL、语言、主题色、文章列表布局、bangumi/vndb、图像优化、页面开关 |
| `profileConfig.ts` | 侧边栏个人资料（头像、昵称、简介、社交链接） |
| `navBarConfig.ts` | 顶部导航链接、菜单、搜索配置 |
| `sidebarConfig.ts` | 侧边栏布局（单侧栏 / 双侧栏、组件顺序） |
| `footerConfig.ts` | 页脚配置（另有 `FooterConfig.html` 注入自定义 HTML） |
| `analyticsConfig.ts` | 统计分析接入 |
| `announcementConfig.ts` | 站点公告 |
| `backgroundWallpaper.ts` | 背景壁纸（横幅 / 全屏 / 透明 / 纯色） |
| `booknavConfig.ts` | 书签导航页 |
| `commentConfig.ts` | 评论系统 |
| `coverImageConfig.ts` | 文章封面图 |
| `displaySettingsConfig.ts` | 前台显示设置面板的开关 |
| `dynamicConfig.ts` | 动态页面（含 Memos 数据源对接） |
| `effectsConfig.ts` | 樱花等动画特效（`sakuraConfig`） |
| `expressiveCodeConfig.ts` | 代码高亮（Expressive Code） |
| `fontConfig.ts` | 字体管理（内置 / 自定义字体提供者） |
| `friendsConfig.ts` | 友链 |
| `galleryConfig.ts` | 相册 |
| `gamesConfig.ts` | 游戏库（Steam 同步与展示设置） |
| `licenseConfig.ts` | 文章许可证声明 |
| `mermaidConfig.ts` | Mermaid 图表 |
| `musicConfig.ts` | 全局音乐播放器 |
| `musicGenreConfig.ts` | 音乐大类别分类标准 |
| `pioConfig.ts` | 看板娘（Live2D `live2dWidgetConfig` / Spine `spineModelConfig`） |
| `plantumlConfig.ts` | PlantUML 图表 |
| `sponsorConfig.ts` | 打赏 |
| `FooterConfig.html` | 页脚自定义 HTML 片段（非 ts 文件） |

## 站点语言

编辑 `src/config/siteConfig.ts` 顶部：

```typescript
const SITE_LANG = "zh_CN";
```

支持：`zh_CN` 简体中文 · `zh_TW` 繁體中文 · `en` 英文 · `ja` 日文 · `ru` 俄文 · `ko` 韩文。

## 页面总开关（`siteConfig.pages.*`）

页面开关集中由 `resolvePageToggles` 定义，控制这些页面：

`friends` 友链 · `guestbook` 留言板 · `dynamic` 动态 · `gallery` 相册 · `booknav` 书签导航 · `bangumi` 番组计划 · `vndb` VNDB · `moments` 说说/记录 · `books` 书架 · `moviesGames` 影视和音乐 · `games` 游戏库 · `musicPage` 音乐页 · `changelog` 更新日志 · `notebooks` 笔记本 · `routines` 规划 · `places` 足迹 · `sponsor` 打赏

规则：

- 设为 `false` 后对应路由返回 **404**，且 `astro.config.mjs` 的 sitemap 过滤器会剔除它。
- 支持环境变量覆盖：`PUBLIC_PAGES_<KEY>`（KEY 大写，如 `PUBLIC_PAGES_FRIENDS=true`）。
- 部分开关关闭后，导航菜单项会自动隐藏。

## ⚠️ 顶部导航四处同步约定

新增 / 调整任何页面或功能时，必须同步检查以下四处，保持一致：

1. `src/config/navBarConfig.ts` — 顶部导航"记录"菜单与 LinkPresets
2. `src/components/pages/life/LifeNavTabs.astro` — 页面内记录 tab 栏
3. `siteConfig.pages.*` — 页面开关（关闭时路由 404 + sitemap 剔除）
4. `astro.config.mjs` 的 sitemap filter

涉及改名时（如"影视和音乐"），还需要同步 5 个 i18n 语言文件的对应文案。

## 图像优化

`siteConfig.imageOptimization`：

- `formats`：`"avif"` / `"webp"` / `"both"`（推荐 `webp`，构建快、兼容好）
- `quality`：压缩质量 1–100，推荐 70–85
- `noReferrerDomains`：为指定域名图片添加 `referrerpolicy="no-referrer"`，可解决部分防盗链 403 问题

注意：Astro 只优化 `src/` 下的图片，`src/` 下图片越多构建越慢；封面等图建议与内容文件 co-locate 用相对路径引用。
