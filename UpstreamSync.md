# 上游同步

本项目 fork 自开源主题，需要定期同步上游的功能更新与修复。

## 远端约定

| 远端 | 地址 | 用途 |
| :-- | :-- | :-- |
| `origin` | `git@github.com:Dani3lWang/lxblog.git` | 自己的仓库，日常提交推送到这里 |
| `upstream` | `https://github.com/CuteLeaf/Firefly.git` | 上游主题仓库，只用于同步更新 |

## 分支架构

| 分支 | 角色 |
| :-- | :-- |
| `kelly` | 站点主干，推送到此分支即触发 Cloudflare 自动部署 |
| `develop` | 功能开发分支，从 `kelly` 切出，用完可重置 |
| `master` | 上游同步基线，GitHub Actions 每天 08:00 自动 fast-forward 跟随上游 |

## 同步命令

```bash
pnpm sync            # 同步上游更新并推送（scripts/sync-upstream.sh push）
pnpm sync:local      # 仅本地同步，不推送
pnpm sync:full       # 全量同步并推送
pnpm sync:full:local # 全量同步，仅本地
```

## 功能开发工作流（约定）

1. 从 `kelly` 切出 `develop`：`git checkout -b develop`。
2. 在 `develop` 上开发，**每小步一提交**（Conventional Commits，中文描述）。
3. 功能完成并通过 `pnpm check` 后，把全部改动合并为**一个功能级大提交**进 `kelly`：
   ```bash
   git checkout kelly
   git merge --squash develop
   git commit -m "feat(xxx): 完整功能描述"
   git push origin kelly   # 推送即上线
   ```
4. 继续下一个功能时，从更新后的 `kelly` 重新切出 `develop`（或把旧 `develop` 重置到 `kelly`）。

这样 `kelly` 的每个提交对应一个完整功能，便于排查与上游同步时 rebase。

## 同步注意事项

- 本地的 `AGENTS.md` 工作区手册**不入库**（untracked），同步前如有冲突先把它移走再操作。
- 已开启 `git rerere`（重复冲突自动复用解决方案）。
- 同步后重点回归：`pnpm install`（lock 变化）、`pnpm check`、构建与线上特征核对。
