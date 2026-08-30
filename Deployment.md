# 部署指南

## 默认：静态输出

默认构建为纯静态站点（`dist/`），可直接托管到 Vercel / Netlify / Cloudflare Pages / GitHub Pages 等。

各平台通用配置：

| 项 | 值 |
| :-- | :-- |
| 框架预设 | `Astro` |
| 根目录 | `./` |
| 输出目录 | `dist` |
| 构建命令 | `pnpm run build` |
| 安装命令 | `pnpm install` |

> 注意 `pnpm build` 包含数据同步脚本（豆瓣/Steam/GitHub 卡片等外网请求），部署平台需允许外网访问；抓取失败一般不会中断构建（评分等有本地缓存兜底）。

## Cloudflare Workers 适配器

`astro.config.mjs` 根据环境变量切换适配器：

```bash
CF_WORKERS=1 pnpm build
```

开启后使用 `@astrojs/cloudflare` 适配器（`prerenderEnvironment: "node"`），配合仓库根的 `wrangler.jsonc` 部署到 Cloudflare Workers。

## 本站实际部署方式

- Cloudflare **git 集成自动部署**：推送到 `kelly` 分支即自动构建上线，无需本地跑 wrangler。
- 核对部署状态时用线上特征（页面内容/版本号）确认，而不是依赖本地构建结果。

## 环境变量

| 变量 | 作用 |
| :-- | :-- |
| `CF_WORKERS` | 设为 `1` 时启用 Cloudflare Workers 适配器 |
| `PUBLIC_PAGES_<KEY>` | 覆盖页面开关（如 `PUBLIC_PAGES_FRIENDS=true`），KEY 为 `siteConfig.pages` 的键名大写 |
| `STEAM_ID` / `STEAM_API_KEY` | Steam 游戏库自动同步（推荐用环境变量，避免 Key 进仓库） |

## bangumi / VNDB 数据模式

`siteConfig.bangumi.mode` 与 `siteConfig.vndb.mode` 均支持：

- `"static"` — 构建时抓取并静态渲染，部署后数据不随访问更新，但性能最好；
- `"dynamic"` — 浏览器端实时请求 API，始终展示最新数据。

VNDB `downloadCovers: true` 时构建期会把封面下载压缩到 `public/vndb-covers/`，由本站服务器提供（规避防盗链）。
