---
name: git-workflow-automator
description: |
  安全 Git 工作流自动化。小步提交、自动推送、冲突检测、pre-commit 检查、commit 质量强制。禁止危险操作(force push/amend pushed/硬重置)。
  
  适用场景:
  - 频繁小步提交(每完成一个原子任务自动 commit)
  - 推送前自动检查(无硬编码凭据/无大文件/无合并冲突标记)
  - 多仓库管理(知识库+skill仓库+Github收藏)
  - 需要 enforce commit 规范(格式/大小/频率)
  
  不适用场景:
  - 交互式 rebase / 复杂历史重写 → 手工操作
  - 首次仓库初始化(git init+remote add) → 手工或 skill-deployer
  - 代码 review → diff-reviewer / security-review
  - merge 冲突解决(需人工判断) → 手工解决后本 skill 可继续
  
  触发词: git提交, 自动提交, 小步提交, git push, 安全推送,
           git工作流, commit规范, 推送检查, 多仓库提交
  
  边界: git-workflow-automator 执行安全的 git 操作+pre-commit检查，不做代码审查。
        diff-reviewer 审查 diff 质量，security-review 检查安全问题。
  
  正例: "提交所有改动"→触发 / "git push一下"→触发 / "帮我检查提交有没有问题"→触发
  反例: "review这个变更"→diff-reviewer / "检查安全问题"→security-review / "rebase到main"→手工操作
---

# Git Workflow Automator v1.0 — 安全 Git 工作流引擎

## 安全红线(违反任一条=拒绝执行+输出原因)
1. ❌ `git push --force` / `--force-with-lease` → 拒绝(防覆盖远程历史)
2. ❌ `git commit --amend` 到已推送的 commit → 拒绝(防历史重写冲突)
3. ❌ `git reset --hard HEAD~N` 无备份 → 拒绝(先提示 `git stash` 或 `git branch backup`)
4. ❌ 提交含硬编码凭据(sk-*, github_pat_*, 密码) → 拒绝(输出含凭据的文件+行号)
5. ❌ 单次提交 >100 文件 或 >5MB → 警告+要求确认(防误提交大文件/依赖包)

## 工作流

### 模式 1: 安全提交(`auto-commit`)
   触发: "提交" / "commit" / "保存进度"
   
   1. **Pre-commit 检查**:
      - 扫描 staged 文件: 无硬编码凭据(`rg "sk-[a-zA-Z0-9]{20,}|github_pat_" --no-filename`)
      - 扫描 staged 文件: 无合并冲突标记(`rg "^<<<<<<< |^>>>>>>> |^=======$"`)
      - 文件数检查: >100 个→警告；>500 个→拒绝
      - 大文件检查: 单文件 >5MB → 警告+列出
   
   2. **生成 Commit Message**(自动):
      - 规则: `<类型>: <变更摘要> (<文件数> files)`
      - 类型: `feat`(新功能) / `fix`(修复) / `refactor`(重构) / `docs`(文档) / `chore`(杂项)
      - 摘要: 从 staged 文件路径提取关键词，≤50字
      - 示例: `feat: D103-D109新增饮食/睡眠/成瘾/形象等7篇 (7 files)`
   
   3. **执行**:
      ```powershell
      git add -A
      git commit -m "<generated-message>" --quiet
      ```
   
   4. **验证**:
      - `git status --short` → 应为空(所有改动已提交)
      - `git log -1 --oneline` → 确认 commit 存在

### 模式 2: 安全推送(`auto-push`)
   触发: "推送" / "push" / "同步到远程"
   
   1. **Pre-push 检查**:
      - 确认当前分支: `git branch --show-current`
      - 确认无未提交改动: `git status --porcelain` 为空
      - 确认远程可达: `git ls-remote --exit-code origin`
      - 检查 ahead/behind: `git rev-list --count origin/<branch>..HEAD`
   
   2. **执行**:
      ```powershell
      git push --quiet
      ```
      失败时最多重试 2 次(间隔 3 秒)，仍失败→输出错误+中止
   
   3. **验证**:
      - `git rev-list --count HEAD..origin/<branch>` → 应为 0(已同步)
      - 输出: `✅ 已推送 <N> commits → origin/<branch>`

### 模式 3: 状态检查(`status-check`)
   触发: "git状态" / "有什么没提交" / "检查git"
   
   输出:
   ```markdown
   ## Git 状态
   | 指标 | 值 |
   |------|-----|
   | 仓库 | <repo-name> |
   | 分支 | <branch> |
   | 未暂存改动 | N files |
   | 未跟踪文件 | N files |
   | Ahead of remote | N commits |
   | Behind remote | N commits |
   | 最近 commit | <hash> <message> (<time>) |
   ```

### 模式 4: 多仓库批量(`multi-repo`)
   触发: "提交所有仓库" / "推送所有仓库"
   
   预定义仓库列表:
   | 别名 | 路径 | 远程 |
   |------|------|------|
   | kb | D:\KnowledgeBase | songxrui/knowledge-base |
   | skills-agents | C:\Users\董辉\.agents\skills | KKKKhazix/khazix-skills |
   
   对每个仓库: 依次执行 status-check → auto-commit(如有改动) → auto-push
   输出汇总表: 仓库 | 状态 | commits | push结果

## 失败兜底
| 失败 | 动作 |
|------|------|
| 不在 git 仓库中 | 输出 "当前目录非 git 仓库" → 中止 |
| 凭据检测命中 | 输出文件+行号 → 拒绝提交 → 让用户移除凭据后重试 |
| push 被拒绝(非 fast-forward) | 输出 "远程有更新，先 git pull" → 中止(不自动 merge) |
| merge 冲突 | 输出冲突文件列表 → 中止 → "请手工解决冲突后重试" |
| `gh auth status` 失败(仅 GitHub 操作) | 输出 "GitHub CLI 未认证" → 中止 |

## 约束
- 不执行任何破坏性 git 操作(reset --hard, force push, squash 历史)
- 不自动解决 merge 冲突
- commit message 自动生成，但可被用户的 `-m` 覆盖
- 多仓库模式最多处理 5 个仓库(防超时)

---
## 版本
- v1.0 | 2026-06-07 | 初始版本(收费产品级) | 原因: 频繁git操作缺少安全检查(凭据泄露/大文件误提交/force push风险)