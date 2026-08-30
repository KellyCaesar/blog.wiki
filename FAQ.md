# 常见问题

## npm / yarn 安装失败？

包管理器被 `preinstall` 钩子锁定为 pnpm（`only-allow pnpm`），`npm install` / `yarn install` 会直接失败，请使用 pnpm ≥ 11。

## pnpm install 提示依赖构建脚本被忽略？

pnpm 11 默认阻止依赖的构建脚本。项目已在 `pnpm-workspace.yaml` 的 `allowBuilds` 放行 esbuild / sharp / swup / workerd。若新增依赖需要构建脚本，记得在 `allowBuilds` 中补充。

## 改了 Callouts 主题不生效？

`siteConfig.post.rehypeCallouts.theme` 修改后**必须重启 dev server**。

## 文章封面加载 403 / 418？

豆瓣等图床有防盗链。封面图请下载到本地，与内容文件 co-locate 后用相对路径引用（如 `image: ./cover.webp`），不要直链 doubanio CDN。VNDB 封面可开 `vndb.downloadCovers` 让构建期落地到本站。

## 手改了 lqips.json / douban-ratings.json / github-card-data.json 被覆盖？

这三个都是构建生成物，**不要手改**。用 `pnpm lqips` / `pnpm douban-ratings` / `pnpm github-cards` 重新生成。详见 [[BuildPipeline|构建流水线]]。

## 页面关了导航还显示 / 打开是 404？

页面开关 `siteConfig.pages.*` 关闭后路由 404 并从 sitemap 剔除。若导航与页面状态不一致，检查 [[Configuration|顶部导航四处同步约定]]：navBarConfig、LifeNavTabs.astro、pages 开关、astro.config.mjs sitemap filter 四处必须一致。

## 构建很慢？

常见原因：`generateOgImages: true`（OG 图片渲染耗时，本地调试建议关）、`src/` 下图片过多（sharp 处理慢）、字体子集化。可先用 `pnpm dev` 开发，部署构建交给 CI。

## astro check 报一堆类型错误（Record<string, unknown> 擦除类型）？

内容集合 schema 要用**命名 schema + `ZodType<T>` 注解**（参考 `src/content.config.ts`），不要退回宽泛的 `Record<string, unknown>` / 匿名 schema——那会让推断出的类型被擦除，引发大量 check 错误。

## biome format 之后代码报语法错误（@ts-nocheck 失效）？

`format` 会执行 `assist.organizeImports` 重排 import，可能把 frontmatter 首行的 `@ts-nocheck` 移进 import 组导致失效。**format 后检查 `.astro` 文件顶部的 `@ts-nocheck` 位置**，必要时手动移回。

## 如何核对线上是不是最新部署？

本站走 Cloudflare git 集成自动部署（推 `kelly` 即上线）。核对时看线上特征（如更新日志页最新版本号），不要只看本地构建。

## 有自动化测试吗？

没有。验证靠 `pnpm check` + `pnpm preview` 手动检查。
