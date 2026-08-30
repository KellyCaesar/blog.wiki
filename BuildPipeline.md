# 构建流水线

`pnpm build` **不是**单纯的 `astro build`，而是串联了一整条数据同步与后处理脚本链：

```text
generate-github-card-data.ts → generate-lqips.ts → generate-douban-ratings.ts
→ generate-vndb-covers.ts → sync-games.ts → astro build
→ prune-pio-assets.ts → subset-fonts.ts → minify-inline-scripts.ts → run-pagefind.ts
```

## 各脚本职责

| 顺序 | 脚本 | 职责 |
| :-- | :-- | :-- |
| 1 | `generate-github-card-data.ts` | 抓取 GitHub 仓库 stars/forks 等数据 → `src/constants/github-card-data.json`（文章内 GitHub 卡片离线渲染） |
| 2 | `generate-lqips.ts` | 遍历 `src/`、`public/` 图片，用 sharp 生成 2×2 渐变占位数据 → `src/constants/lqips.json`；增量追加并清理已删除项 |
| 3 | `generate-douban-ratings.ts` | 同步豆瓣评分 → `src/constants/douban-ratings.json`（本地缓存增量更新；`--refresh` 强制重抓；豆瓣不可用时保留旧数据不中断构建） |
| 4 | `generate-vndb-covers.ts` | 同步 VNDB 封面（`downloadCovers` 开启时） |
| 5 | `sync-games.ts` | 从 Steam API 同步游戏时长 / 成就 → `game-platforms.json`（只更新实时数据，保留手写字段） |
| 6 | `astro build` | 主体静态构建 |
| 7 | `prune-pio-assets.ts` | 裁剪看板娘模型资源 |
| 8 | `subset-fonts.ts` | 字体子集化（按实际用到的字符裁剪字体文件） |
| 9 | `minify-inline-scripts.ts` | 压缩内联脚本 |
| 10 | `run-pagefind.ts` | 索引 `dist/` HTML 生成客户端全文搜索（排除规则见 `pagefind.yml`） |

## 生成产物：不要手改！

以下文件是**构建生成物**，手改会被覆盖：

- `src/constants/lqips.json`
- `src/constants/douban-ratings.json`
- `src/constants/github-card-data.json`

需要更新时跑对应命令（`pnpm lqips` / `pnpm douban-ratings` / `pnpm github-cards`），而不是直接编辑。

## 其他构建期事实

- 图标系统为 `icons-data.json` + `@iconify/svelte/offline` 本地离线方案，**勿改回 astro-icon 运行时请求**。
- `sharp` / `esbuild` / `swup` / `workerd` 的依赖构建脚本由 `pnpm-workspace.yaml` 的 `allowBuilds` 放行。
- 本地验证构建结果用 `pnpm preview`（预览 `dist/`）。
