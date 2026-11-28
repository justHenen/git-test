# git-test

Git 基础与实战练习仓库（远程地址：<https://github.com/justHenen/git-test.git>）。

---

## 本次练习成果（2026-11-28）

本次练习完整走通了 Git 本地开发、分支冲突解决到推送 GitHub 远程仓库的核心流程：

1. **初始化与基础提交**
   - 使用 `git init` 初始化仓库，完成首次文件添加与提交（`1c9ebd2 init: add README.md`）。
   - 使用 `git diff` 对比工作区与暂存区差异，理解 diff 输出格式（文件头、blob 哈希、权限位 `100644`、`@@` 行号块、上下文与 `+`/`-` 变更行）。
2. **分支开发与合并**
   - 创建并切换功能分支，新增 `feature.txt` 并合并回 `main`（`fa4d4e8 feat: add feature.txt`）。
3. **手动制造并解决合并冲突**
   - 从共同提交 `fa4d4e8` 切出分支 `feat/conflict`，修改 `README.md` 第 1 行并提交（`e5984ce`）。
   - 切回 `main` 分支修改 `README.md` 同一行并提交（`245712e`），形成分支分叉。
   - 执行 `git merge feat/conflict` 触发 `CONFLICT (content)`，手动编辑冲突标记（`<<<<<<<` / `=======` / `>>>>>>>`），再通过 `git add` + `git commit` 完成合并提交（`3a1830e`）。
4. **关联远程仓库与代理推送**
   - 通过 `git remote add origin` 绑定 GitHub 远程仓库。
   - 针对 `github.com` 配置本地代理（`http://127.0.0.1:7890`），解决 `Recv failure: Connection was reset`。
   - 完成浏览器 OAuth 认证并通过 `git push -u origin main` 成功推送且建立上游追踪关系。

---

## Git 常用命令速查

### 1. 基础配置与初始化

```bash
# 查看配置
git config --list

# 配置全局用户名、邮箱与默认分支
git config --global user.name "your-name"
git config --global user.email "your-email@example.com"
git config --global init.defaultBranch main

# 初始化本地仓库 / 克隆远程仓库
git init
git clone <repo-url>
```

### 2. 日常提交流程（工作区 → 暂存区 → 仓库）

```bash
git status                  # 查看当前工作区与暂存区状态
git status -sb              # 精简状态视图

git add <file>              # 将指定文件加入暂存区
git add .                   # 将所有变更加入暂存区

git commit -m "message"     # 提交暂存区内容
git commit --amend          # 修改上一次提交信息或补漏文件（未推送前使用）
```

### 3. 查看差异与提交历史

```bash
git diff                    # 对比：工作区 vs 暂存区
git diff --staged           # 对比：暂存区 vs 最新提交
git diff <commit1> <commit2># 对比两次提交之间的差异

git log --oneline           # 单行精简提交历史
git log --oneline --graph --all --decorate  # 图形化查看所有分支历史
git show <commit>           # 查看某次提交的详细内容与改动
```

### 4. 分支与合并

```bash
git branch                  # 查看本地分支
git branch -a               # 查看本地及远程所有分支
git switch -c <branch>      # 创建并切换到新分支
git switch <branch>         # 切换分支

git merge <branch>          # 将指定分支合并到当前分支
git merge --abort           # 合并冲突时放弃合并，恢复合并前状态

git branch -d <branch>      # 删除已合并的分支
git branch -D <branch>      # 强制删除未合并的分支
```

### 5. 撤销与“后悔药”

```bash
# 撤销工作区修改（未 add）
git restore <file>

# 取消暂存（已 add，撤回工作区，保留修改）
git restore --staged <file>

# 回退提交（谨慎对已推送的共享分支使用）
git reset --soft HEAD~1     # 撤回提交，改动留在暂存区
git reset --mixed HEAD~1    # 默认：撤回提交与暂存，改动留在工作区
git reset --hard HEAD~1     # 彻底丢弃提交与工作区改动（慎用）

# 安全撤销已推送的提交（生成一条反向新提交）
git revert <commit>

# 终极救命：查看所有 HEAD 移动记录，找回误删的提交
git reflog
```

### 6. 临时暂存（Stash）与变基（Rebase）

```bash
# 临时保存未完成的工作区改动
git stash push -m "wip: note"
git stash list              # 查看暂存列表
git stash pop               # 恢复最近一次暂存并从列表删除
git stash apply stash@{0}   # 恢复指定暂存但保留列表记录

# 变基（让提交历史保持线性，勿对公共分支强行 rebase）
git rebase main             # 将当前分支变基到 main 最新提交之上
git rebase --continue       # 解决冲突后继续
git rebase --abort          # 中止变基
```

### 7. 远程仓库与代理

```bash
git remote -v                           # 查看远程仓库地址
git remote add origin <repo-url>        # 添加远程仓库
git remote set-url origin <new-url>     # 修改远程仓库地址

git push -u origin main                 # 首次推送并绑定上游追踪分支
git push                                # 后续直接推送
git pull                                # 拉取远程更新并合并
git fetch --all --prune                 # 仅同步远程引用并清理已删除的远程分支

# 仅针对 GitHub 配置 / 取消本地代理
git config --global http.https://github.com.proxy http://127.0.0.1:7890
git config --global --unset http.https://github.com.proxy
```
