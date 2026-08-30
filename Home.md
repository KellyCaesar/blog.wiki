# LXBlog Wiki

> **LXBlog** — Daniel Wang 的个人博客 · [lovelongxin.me](https://lovelongxin.me) · 主仓库 [Dani3lWang/lxblog](https://github.com/Dani3lWang/lxblog)

LXBlog 是一个基于 **Astro 7 + Svelte islands** 的内容驱动静态博客。项目在开源主题的代码基础上做了大量本地化与功能扩展：内容集合（文章、动态、说说、相册、笔记本、番组收藏、平台游戏库等）、全局音乐播放器、Steam 游戏库同步、豆瓣评分接入、更新日志、本地 admin 编辑器等。内容以 Markdown / MDX 撰写，配置集中在 `src/config/*`，构建产物为纯静态 HTML。

## 快速导航

| 页面 | 内容 |
| --- | --- |
| [🚀 快速开始](QuickStart) | 环境要求、克隆安装、本地启动 |
| [⌨️ 命令速查](Commands) | 全部 pnpm 命令与脚本一览 |
| [🔧 配置说明](Configuration) | `src/config/*` 全量配置详解与页面开关 |
| [📝 内容创作](Content) | 11 个内容集合的字段与写法 |
| [🧩 Markdown 扩展](Markdown) | 数学公式、Mermaid、提醒块、GitHub 卡片等扩展语法 |
| [🎵 功能模块](Features) | 搜索、评论、音乐播放器、游戏库、看板娘等 |
| [☁️ 部署指南](Deployment) | 静态托管 / Cloudflare Workers / 环境变量 |
| [🏗️ 构建流水线](BuildPipeline) | `pnpm build` 背后的脚本链与生成产物 |
| [🔄 上游同步](UpstreamSync) | 与上游主题仓库同步更新的工作流 |
| [❓ 常见问题](FAQ) | 高频踩坑与解决方案 |

## 仓库与分支

| 分支 | 用途 |
| --- | --- |
| `kelly` | 站点主干，推送到此分支即触发 Cloudflare 自动部署上线 |
| `develop` | 功能开发分支，从 `kelly` 切出，完成后合并为一个功能级提交回 `kelly` |
| `master` | 上游同步基线，由 GitHub Actions 每日自动跟随上游 |

## 技术栈

Astro 7 · Svelte 5 · Tailwind CSS 4 · TypeScript · Stylus · Biome · pnpm 11 · Pagefind · Expressive Code

## 来源致谢

本项目基于 MIT 协议的开源博客主题深度定制而来：原始模板为 [saicaca/fuwari](https://github.com/saicaca/fuwari)，二次开发主题为 [CuteLeaf/Firefly](https://github.com/CuteLeaf/Firefly)。感谢原作者的贡献。

> 说明：上游主题仅作为代码来源在致谢中保留，**不是**本站的名称与品牌——本站与本 Wiki 统一使用 **LXBlog**。
