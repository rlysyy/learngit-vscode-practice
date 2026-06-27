# Git 与 VS Code 可视化操作学习手册

> 适合：已经学过一点 Git，但很久没用；希望主要通过 VS Code 图形界面操作，同时记住对应命令。

## 学习目标

1. 看懂 VS Code Source Control 面板里的文件状态。
2. 会用 VS Code 完成暂存、提交、撤销、查看差异、分支、合并、同步。
3. 知道每个可视化操作背后的 Git 命令。
4. 能用 GitLens、Git Graph、GitHub Pull Requests 辅助日常开发。

## 推荐 VS Code 插件

### 1. GitLens

用途：

- 查看某一行代码是谁、什么时候改的。
- 查看文件历史、提交历史、分支历史。
- 辅助理解项目演变。

适合场景：

- 想知道一行代码为什么存在。
- 想查看某个文件过去的修改记录。
- 想快速定位某次提交的影响。

### 2. Git Graph

用途：

- 用图形方式查看提交历史。
- 直观看到分支、合并、提交关系。
- 可以从图上执行 checkout、merge、create branch 等操作。

适合场景：

- 学习分支时非常有帮助。
- 项目历史比较复杂时，比纯命令行 `git log` 更直观。

### 3. GitHub Pull Requests

用途：

- 在 VS Code 中查看和管理 GitHub Pull Request。
- 处理 Issue、代码评审、PR 评论。

适合场景：

- 后续学习 GitHub 协作开发。
- 想体验真实团队工作流。

## VS Code 中常见 Git 状态

| VS Code 标记 | 英文含义 | 中文意思 | 常见原因 |
| --- | --- | --- | --- |
| `U` | Untracked | 未跟踪 | 新建文件，还没有加入 Git |
| `M` | Modified | 已修改 | 文件内容被改动 |
| `D` | Deleted | 已删除 | 文件在上次提交中存在，现在被删除 |
| `A` | Added | 已添加 | 新文件已经暂存，准备提交 |
| `R` | Renamed | 已重命名 | 文件名变化 |
| `C` | Conflict | 冲突 | 合并或拉取时同一处代码被不同人修改 |

## 核心概念

### 工作区

你正在编辑的文件区域。

查看命令：

```powershell
git status
```

### 暂存区

准备进入下一次提交的变更集合。

对应操作：

- VS Code：点击文件旁边的 `+`
- 命令：

```powershell
git add 文件名
```

### 本地仓库

已经提交保存的历史记录。

对应操作：

- VS Code：输入提交信息后点击 `Commit`
- 命令：

```powershell
git commit -m "提交说明"
```

### 远程仓库

GitHub、Gitee、GitLab 等平台上的仓库。

常见命令：

```powershell
git remote -v
git push
git pull
git fetch
```

## 常用操作对照表

| 目标 | VS Code 可视化操作 | 对应命令 |
| --- | --- | --- |
| 查看当前状态 | Source Control 面板 | `git status` |
| 查看文件差异 | 点击变更文件 | `git diff 文件名` |
| 暂存单个文件 | 点击文件右侧 `+` | `git add 文件名` |
| 暂存全部文件 | 点击 Changes 旁边 `+` | `git add .` |
| 取消暂存 | 点击 Staged Changes 中文件旁边 `-` | `git restore --staged 文件名` |
| 提交 | 输入 Message，点击 Commit | `git commit -m "说明"` |
| 撤销未暂存修改 | 文件右键 Discard Changes | `git restore 文件名` |
| 恢复被删除文件 | 删除文件右键 Discard Changes | `git restore 文件名` |
| 查看提交历史 | Git Graph 或 GitLens | `git log --oneline --graph --all` |
| 新建分支 | 左下角分支名，Create new branch | `git switch -c 分支名` |
| 切换分支 | 左下角分支名，选择目标分支 | `git switch 分支名` |
| 合并分支 | Source Control 更多菜单 -> Branch -> Merge Branch... | `git merge 分支名` |
| 删除已合并分支 | 命令面板搜索 `Git: Delete Branch` | `git branch -d 分支名` |
| 解决合并冲突 | Merge Editor 中编辑结果 -> Complete Merge -> Source Control 点击继续 | `git add 文件名` + `git commit` |
| 临时保存修改 | Source Control 更多菜单 -> 存储 -> 储藏 | `git stash push -m "说明"` |
| 恢复但保留储藏 | Source Control 更多菜单 -> 存储 -> 应用最新储藏 | `git stash apply` |
| 恢复并删除储藏 | Source Control 更多菜单 -> 存储 -> 弹出最新储藏 | `git stash pop` |
| 查看储藏列表 | Source Control 更多菜单 -> 存储 -> 查看储藏条目 | `git stash list` |
| 创建标签 | Source Control 更多菜单 -> 标记/Tags -> Create Tag | `git tag -a 标签名 -m "说明"` |
| 查看标签 | Source Control 更多菜单 -> 标记/Tags 或命令面板 | `git tag --list -n` |
| 删除本地标签 | Source Control 更多菜单 -> 标记/Tags -> Delete Tag | `git tag -d 标签名` |
| 拉取远程更新 | Source Control 菜单 Pull | `git pull` |
| 推送到远程 | Source Control 菜单 Push | `git push` |
| 克隆仓库 | Command Palette: Git Clone | `git clone 仓库地址` |
| 修改最近一次提交信息 | Source Control 更多菜单中的 Amend / 命令面板中的 Amend | `git commit --amend -m "新的提交说明"` |

## 第 1 课：恢复被删除的文件

当前你在 VS Code 里看到：

```text
LICENSE.txt   D
readme.txt    D
```

含义：

- `D` 表示 Deleted。
- 这两个文件在上一次提交中存在。
- 现在工作区里被删除了。
- 删除操作还没有提交。

### 用 VS Code 恢复

1. 打开左侧 Source Control 面板。
2. 鼠标移动到 `LICENSE.txt`。
3. 点击右侧的撤销图标，或右键选择 `Discard Changes`。
4. 对 `readme.txt` 做同样操作。

### 对应命令

```powershell
git restore LICENSE.txt
git restore readme.txt
```

一次恢复两个文件：

```powershell
git restore LICENSE.txt readme.txt
```

恢复后检查：

```powershell
git status
```

如果干净，会看到类似：

```text
nothing to commit, working tree clean
```

## 第 2 课：新建文件并提交

### 用 VS Code 操作

1. 新建文件，例如 `notes.md`。
2. 写入几行内容。
3. 打开 Source Control 面板。
4. 看到 `notes.md` 标记为 `U`。
5. 点击 `+` 暂存。
6. 输入提交信息，例如 `add notes`。
7. 点击 `Commit`。

### 对应命令

```powershell
git status
git add notes.md
git commit -m "add notes"
```

## 第 3 课：修改文件并提交

### 用 VS Code 操作

1. 修改一个已有文件。
2. Source Control 中看到 `M`。
3. 点击文件查看修改差异。
4. 点击 `+` 暂存。
5. 输入提交信息。
6. 点击 `Commit`。

### 对应命令

```powershell
git diff 文件名
git add 文件名
git commit -m "update 文件名"
```

## 第 4 课：撤销修改

### 情况 A：修改了文件，但还没有暂存

VS Code：

- 右键文件
- 选择 `Discard Changes`

命令：

```powershell
git restore 文件名
```

### 情况 B：已经暂存，但还没提交

VS Code：

- 在 Staged Changes 中点击文件旁边的 `-`

命令：

```powershell
git restore --staged 文件名
```

如果还想继续丢弃工作区修改：

```powershell
git restore 文件名
```

## 第 4.5 课：修正最近一次提交信息

如果刚提交完才发现提交信息写错了，可以修正最近一次提交。

当前示例：

```text
add gti vscode handbook
```

更正为：

```text
add git vscode handbook
```

### 用 VS Code 操作

1. 打开 Source Control 面板。
2. 点击更多菜单。
3. 找到 Commit 相关操作。
4. 选择 Amend 或 Amend Last Commit。
5. 输入新的提交信息。

不同 VS Code 版本菜单文字可能略有不同。如果找不到，可以打开命令面板搜索 `amend`。

### 对应命令

```powershell
git commit --amend -m "add git vscode handbook"
```

注意：

- 只建议修改还没有推送到远程仓库的最近一次提交。
- 如果已经推送给别人使用，改历史要更谨慎。

## 第 5 课：分支

本课练习分支：

```text
feature/git-practice
```

分支的作用：

- 在不影响主分支的情况下做实验。
- 把一个功能或一次学习任务放在独立空间里完成。
- 完成后再合并回主分支。

### 新建并切换分支

VS Code：

- 点击左下角分支名
- 选择 `Create new branch`
- 输入分支名，例如 `feature/notes`

命令：

```powershell
git switch -c feature/notes
```

### 查看分支

命令：

```powershell
git branch
```

### 切换分支

VS Code：

- 点击左下角分支名
- 选择目标分支

命令：

```powershell
git switch master
```

或：

```powershell
git switch main
```

### 删除已合并分支

删除分支前，不能停留在要删除的分支上。

例如要删除：

```text
feature/git-practice
```

先切回：

```text
master
```

#### 用 VS Code 操作

1. 点击左下角当前分支名。
2. 选择 `master`，确保当前分支已经切回主分支。
3. 按 `Ctrl + Shift + P` 打开命令面板。
4. 搜索 `Git: Delete Branch`。
5. 选择要删除的分支，例如 `feature/git-practice`。

#### 对应命令

```powershell
git switch master
git branch -d feature/git-practice
```

说明：

- `-d` 表示安全删除，只能删除已经合并过的分支。
- 如果分支还没有合并，Git 会阻止删除，避免误删工作。
- 不建议初学时使用 `git branch -D 分支名`，因为它会强制删除。

## 第 6 课：合并分支

假设你在 `feature/notes` 完成开发，要合并回 `master`。

VS Code：

1. 切换到 `master`。
2. 打开 Source Control 面板。
3. 点击右上角更多菜单。
4. 选择 `Branch`。
5. 选择 `Merge Branch...`。
6. 选择要合并的分支，例如 `feature/notes`。

命令：

```powershell
git switch master
git merge feature/notes
```

## 第 6.5 课：解决合并冲突

冲突的常见原因：

- 两个分支修改了同一个文件。
- 两个分支修改了同一行或相邻位置。
- Git 无法自动判断应该保留哪一边。

示例冲突：

```text
<<<<<<< HEAD
Git is a distributed version control system other.
=======
Git is a distributed version control system for branch practice.
>>>>>>> feature/conflict-demo
```

含义：

- `HEAD` / Current Change：当前分支，例如 `master`。
- Incoming Change：要合并进来的分支，例如 `feature/conflict-demo`。
- `=======`：两边内容的分隔线。

### 用 VS Code Merge Editor 操作

VS Code 的三栏合并编辑器通常包含：

- 左上：传入，也就是要合并进来的分支。
- 右上：当前，也就是当前所在分支。
- 下方：结果，也就是最终写入文件的内容。

解决步骤：

1. 在下方结果区域编辑最终内容。
2. 确认右上角显示剩余 `0` 个冲突。
3. 点击 `Complete Merge`。
4. 回到 Source Control 面板。
5. 如果文件已经在 `暂存的更改` 中，直接点击 `继续`。
6. 如果文件还在普通更改中，先点击 `+` 暂存，再提交。

示例最终结果：

```text
Git is a distributed version control system for branch practice and master changes.
Git is free software distributed under the GPL.
Git has a mutable index called stage.
```

### 对应命令

开始合并：

```powershell
git merge feature/conflict-demo
```

解决文件内容后：

```powershell
git add readme.txt
git commit
```

也可以指定提交信息：

```powershell
git commit -m "resolve readme merge conflict"
```

### 常见按钮含义

| 按钮 | 含义 |
| --- | --- |
| Accept Current Change | 接受当前分支内容 |
| Accept Incoming Change | 接受传入分支内容 |
| Accept Combination | 同时保留两边内容 |
| Complete Merge | 当前文件冲突解决完成 |
| 继续 | 继续完成合并提交 |

## 第 6.6 课：stash 临时保存修改

`stash` 适合保存“还不想提交，但又需要暂时收起来”的修改。

典型场景：

- 正在改文件，但突然需要切换分支。
- 当前修改还没完成，不适合提交。
- 想先拉取远程更新，又担心本地修改影响操作。

### 制造练习修改

在 `readme.txt` 末尾新增：

```text
This is a temporary stash practice line.
```

此时状态类似：

```text
 M readme.txt
```

### 储藏修改

VS Code：

1. 打开 Source Control 面板。
2. 点击右上角更多菜单。
3. 选择 `存储`。
4. 选择 `储藏`。
5. 如果要求输入说明，写清楚用途，例如 `stash readme temporary line`。

对应命令：

```powershell
git stash push -m "stash readme temporary line"
```

执行后：

- 工作区变干净。
- `readme.txt` 的临时行消失。
- 修改被保存到 stash 列表。

### 查看 stash 列表

VS Code：

1. Source Control 更多菜单。
2. 选择 `存储`。
3. 选择 `查看储藏条目`。

命令：

```powershell
git stash list
```

示例：

```text
stash@{0}: On master: stash readme temporary line
```

### 应用最新储藏

VS Code：

1. Source Control 更多菜单。
2. 选择 `存储`。
3. 选择 `应用最新储藏`。

命令：

```powershell
git stash apply
```

效果：

- 修改恢复到工作区。
- stash 记录仍然保留。

### 弹出最新储藏

VS Code：

1. Source Control 更多菜单。
2. 选择 `存储`。
3. 选择 `弹出最新储藏`。

命令：

```powershell
git stash pop
```

效果：

- 修改恢复到工作区。
- stash 记录被删除。

### apply 和 pop 的区别

```text
apply = 恢复修改，但保留 stash 记录
pop   = 恢复修改，并删除 stash 记录
```

### 丢弃恢复出来的修改

如果恢复后发现不需要这次修改：

VS Code：

- 右键文件
- 选择 `放弃更改`

命令：

```powershell
git restore readme.txt
```

## 第 6.7 课：tag 标签

`tag` 用来给某个提交打固定标记，常用于版本号或学习阶段记录。

常见例子：

```text
v1.0
v1-git-basics
before-refactor
```

### 创建标签

示例标签：

```text
v1-git-basics
```

VS Code：

1. 打开 Source Control 面板。
2. 点击右上角更多菜单。
3. 选择 `标记` 或 `Tags`。
4. 选择 `Create Tag`。
5. 输入标签名，例如 `v1-git-basics`。
6. 如果要求输入说明，可以写 `complete git basics practice`。

命令：

```powershell
git tag -a v1-git-basics -m "complete git basics practice"
```

轻量标签命令：

```powershell
git tag v1-git-basics
```

建议：

- 学习或正式版本发布时，用带说明的标签。
- 临时标记可以用轻量标签。

### 查看标签

VS Code：

1. Source Control 更多菜单。
2. 选择 `标记` 或 `Tags`。
3. 查看已有标签相关操作。

命令：

```powershell
git tag --list -n
```

查看提交历史中的标签：

```powershell
git log --oneline --decorate
```

示例：

```text
c3c78c8 (HEAD -> master, tag: v1-git-basics) document stash practice
```

### 删除本地标签

VS Code：

1. Source Control 更多菜单。
2. 选择 `标记` 或 `Tags`。
3. 选择 `Delete Tag`。
4. 选择要删除的标签。

命令：

```powershell
git tag -d v1-git-basics
```

### 推送标签到远程

普通 `git push` 不一定会推送标签。推送标签通常需要单独执行。

推送指定标签：

```powershell
git push origin v1-git-basics
```

推送所有标签：

```powershell
git push origin --tags
```

## 第 7 课：远程仓库

### 查看远程仓库

```powershell
git remote -v
```

### 添加远程仓库

```powershell
git remote add origin 仓库地址
```

### 第一次推送

```powershell
git push -u origin master
```

如果你的主分支叫 `main`：

```powershell
git push -u origin main
```

### 后续推送

VS Code：

- Source Control 菜单
- 选择 Push 或 Sync Changes

命令：

```powershell
git push
```

### 拉取远程更新

VS Code：

- Source Control 菜单
- 选择 Pull

命令：

```powershell
git pull
```

## 第 8 课：常用命令速查

```powershell
# 查看状态
git status

# 查看简短状态
git status --short --branch

# 查看差异
git diff

# 暂存文件
git add 文件名

# 暂存全部
git add .

# 提交
git commit -m "提交说明"

# 查看提交历史
git log --oneline --graph --all

# 恢复未暂存修改
git restore 文件名

# 取消暂存
git restore --staged 文件名

# 新建并切换分支
git switch -c 分支名

# 切换分支
git switch 分支名

# 合并分支
git merge 分支名

# 查看远程仓库
git remote -v

# 推送
git push

# 拉取
git pull

# 只获取远程信息，不自动合并
git fetch
```

## 1 天学习安排

### 上午：恢复手感

- 打开 VS Code Source Control。
- 认识 `U`、`M`、`D`。
- 练习恢复删除文件。
- 练习新建文件、暂存、提交。

### 下午：分支

- 新建分支。
- 修改文件并提交。
- 切回主分支。
- 合并分支。
- 用 Git Graph 查看历史。

### 晚上：远程仓库

- 创建 GitHub 仓库。
- 添加远程地址。
- Push 到 GitHub。
- 修改后再次 Push。
- 尝试 Pull / Fetch。

## 2 天学习安排

### 第 1 天

完成基础操作：

- 状态查看
- 暂存
- 提交
- 撤销
- 分支
- 合并
- 推送

### 第 2 天

完成真实协作场景：

- 模拟冲突并解决
- 学习 stash
- 学习 tag
- 使用 GitLens 查看行历史
- 使用 Git Graph 观察分支结构
- 使用 GitHub Pull Requests 体验 PR 工作流

## 提交信息建议

好的提交信息应该说明“做了什么”。

示例：

```text
add notes
update readme
fix typo in license
add git learning checklist
```

不太推荐：

```text
修改
update
111
test
```

## 学习建议

1. 每做一次 VS Code 操作，就看一次对应命令。
2. 每完成一个小目标，就提交一次。
3. 多用 Git Graph 看历史，不要只盯着文件列表。
4. 遇到不确定的操作，先运行 `git status`。
5. 不要害怕分支，分支就是 Git 最值得掌握的能力。
