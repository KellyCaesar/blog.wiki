# 快速开始

## 环境要求

| 依赖 | 版本 | 说明 |
| --- | --- | --- |
| Node.js | ≥ 22.23 | |
| pnpm | ≥ 11 | 由 `packageManager: pnpm@11.22.0` 锁定 |
| Python（可选） | 3.x | 仅 `scripts/fetch-music/` 音乐下载脚本需要 |

> ⚠️ **包管理器被 `preinstall` 钩子锁定为 pnpm**（`only-allow pnpm`）：`npm install` / `yarn install` 会直接失败。

## 安装与启动

```bash
# 1. 克隆仓库
git clone git@github.com:Dani3lWang/lxblog.git
cd lxblog

# 2. 安装依赖（pnpm 11 默认阻止依赖构建脚本，
#    已在 pnpm-workspace.yaml 的 allowBuilds 放行 esbuild/sharp/swup/workerd）
pnpm install

# 3. 启动开发服务器
pnpm dev
```

浏览器打开 `http://localhost:4321` 即可预览。

## 配置站点

编辑 `src/config/` 目录下的配置文件，最常用的几个：

- `siteConfig.ts` — 站点标题、URL、语言、主题色、页面开关等（核心）
- `profileConfig.ts` — 侧边栏个人资料
- `navBarConfig.ts` — 顶部导航
- `sidebarConfig.ts` — 侧边栏布局

完整清单见 [[Configuration|配置说明]]。

## 写第一篇文章

```bash
pnpm new-post my-first-post   # 在 src/content/posts/ 生成文章骨架
```

frontmatter 与内容集合的完整写法见 [[Content|内容创作]]。

## 构建与预览

```bash
pnpm build      # 完整构建（含数据同步脚本链，见构建流水线）
pnpm preview    # 本地预览 dist/
```

> 注意 `pnpm build` 不是单纯的 `astro build`，前后还串联了数据同步、字体子集化、搜索索引等脚本，详见 [[BuildPipeline|构建流水线]]。

## 提交规范

- 无自动化测试，验证靠 `pnpm check` + 手动 `pnpm preview`。
- PR / 提交前顺序：**`pnpm check` → `pnpm format`**。
- Commit 遵循 Conventional Commits（`feat:` / `fix:` / `refactor:` / `docs:` …），正文用中文。
- 功能开发在 `develop` 分支小步提交，完成后合并为一个功能级提交进 `kelly`。
