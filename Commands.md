# 命令速查

以下命令均在项目根目录执行。

## 开发与构建

| 命令 | 说明 |
| :-- | :-- |
| `pnpm dev` / `pnpm start` | 在 `localhost:4321` 启动本地开发服务器 |
| `pnpm build` | 完整构建至 `./dist/`（含数据同步脚本链，见 [[BuildPipeline]]） |
| `pnpm preview` | 本地预览已构建的网站 |
| `pnpm check` | `astro check` 检查代码错误，**提交前必跑** |
| `pnpm type-check` | `tsc --noEmit --isolatedDeclarations` 类型检查 |
| `pnpm format` | Biome 格式化 `./src` `./scripts`（同时重排 import） |
| `pnpm lint` | Biome 检查并自动修复 |
| `pnpm astro ...` | 执行 `astro add`、`astro check` 等原生命令 |

> PR 前顺序：`pnpm check` → `pnpm format`。

## 内容创作

| 命令 | 说明 |
| :-- | :-- |
| `pnpm new-post <file>` | 在 `src/content/posts/` 生成新文章骨架 |
| `pnpm new-d <content>` | 创建一条动态（`new-dynamic` 完全等价） |
| `pnpm admin` | 启动本地博客编辑器（`admin/server.js`） |

## 数据同步（构建前也会自动执行）

| 命令 | 说明 |
| :-- | :-- |
| `pnpm lqips` | 重新生成 `src/constants/lqips.json`（图片渐变占位数据） |
| `pnpm github-cards` | 生成 GitHub 卡片缓存 `src/constants/github-card-data.json` |
| `pnpm douban-ratings` | 同步豆瓣评分（`--refresh` 强制重抓全部） |
| `pnpm sync-games` | 手动同步 Steam 游戏数据 |

## 音乐工具（Python，依赖 `mutagen`）

```bash
python scripts/fetch-music/fetch-lrc.py "晴天" "周杰伦" --md       # 搜索下载（音频+歌词+封面+博客md）
python scripts/fetch-music/fetch-lrc.py <本地M4A文件> --md         # 从本地 M4A 提取
python scripts/fetch-music/batch-download.py songs.txt --dry-run   # 歌单批量（先预览）
python scripts/fetch-music/extract-lrc.py <M4A>                    # 仅提取 .lrc，无需 ffmpeg
```

搜索下载按 腾讯 → 酷狗 → 网易 自动 fallback；`--md` 默认输出到 `src/content/bangumi/music/`。API 端点等可在脚本头部注释中配置。

## 上游同步

| 命令 | 说明 |
| :-- | :-- |
| `pnpm sync` | 同步上游更新并推送（`scripts/sync-upstream.sh push`） |
| `pnpm sync:local` | 同步上游更新（仅本地，不推送） |
| `pnpm sync:full` / `pnpm sync:full:local` | 全量同步变体 |

详见 [[UpstreamSync|上游同步]]。
