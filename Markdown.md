# Markdown 扩展

本项目在 `astro.config.mjs` 里用自定义 `unified()` 处理器替换了 Astro 默认处理器，除 GitHub Flavored Markdown 外还内置了大量扩展语法。

## 插件链

- **remark**：`remarkMath`、`remarkReadingTime`、`remarkImageGrid`、`remarkExcerpt`、`remarkDirective`、`remarkSectionize`、`parseDirectiveNode`、`remarkMermaid`、`remarkPlantuml`
- **rehype**：`rehypeKatex`、`rehypeCallouts`、`rehypeSlug`、`rehypeMermaid`、`rehypePlantuml`、`rehypeFigure`、`rehypeExternalLinks`、`rehypeEmailProtection`、`rehypeComponents`（GitHub 卡片）、`rehypeAutolinkHeadings`、`rehype-code-group`

## 数学公式（KaTeX）

```markdown
行内公式 $E = mc^2$

$$
\int_{-\infty}^{\infty} e^{-x^2} \, dx = \sqrt{\pi}
$$
```

## Mermaid 流程图

````markdown
```mermaid
graph LR
  A[开始] --> B{判断}
  B -->|是| C[执行]
  B -->|否| D[结束]
```
````

配置见 `src/config/mermaidConfig.ts`（运行时由 `@mermanjs/web` 渲染）。

## PlantUML

配置见 `src/config/plantumlConfig.ts`（服务端渲染地址可配置）。

## 提醒块（Callouts / Admonitions）

支持 GitHub、Obsidian、VitePress、Docusaurus 四种风格主题，在 `siteConfig.post.rehypeCallouts.theme` 切换：

```markdown
> [!NOTE]
> 提示内容

> [!WARNING]+ 可折叠提醒（+ 默认展开，- 默认折叠）
> 内容
```

> ⚠️ **修改 callouts 主题后需要重启 dev server 才能生效。**
>
> `enablePythonMarkdownAdmonitions` 开启后兼容 Python-Markdown 风格 `!!!` / `???` 语法（仅 obsidian 主题下基本可用）。

## GitHub 仓库卡片

```markdown
::github{repo="saicaca/fuwari"}
```

数据构建时抓取并缓存到 `src/constants/github-card-data.json`（`pnpm github-cards`），站内离线渲染，不依赖运行时请求 GitHub。

## 图片网格

`remarkImageGrid` 支持把连续的图片段落渲染为网格相册排版。

## 增强代码块（Expressive Code）

- 折叠区块（collapsible-sections）、行号（line-numbers）、语言徽章（language-badge）、多语言 logo
- 代码组（`rehype-code-group`）支持多标签页切换
- 完整能力见 [expressivecode.com](https://expressive-code.com/)，主题配置在 `src/config/expressiveCodeConfig.ts`

## 其他自动处理

| 插件 | 效果 |
| :-- | :-- |
| `rehypeExternalLinks` | 外链自动加 `target="_blank"` / rel 属性 |
| `rehypeEmailProtection` | 邮箱地址自动防爬虫混淆 |
| `rehypeAutolinkHeadings` | 标题自动生成锚点链接 |
| `rehypeFigure` | 图片自动 figure 化（配合点击放大） |
| `remarkReadingTime` | 自动计算阅读时长 |
| `remarkSectionize` | 按标题层级包 `<section>` |
| `remarkExcerpt` | 自动提取摘要 |

## 扩展开发约定

新增图表类 Markdown 块（如新的图表渲染器）时，**建议照搬 `remarkXxx` + `rehypeXxx` 成对插件模式**：remark 负责解析语法节点，rehype 负责生成 HTML/组件，并在 `astro.config.mjs` 的插件链中按顺序注册。
