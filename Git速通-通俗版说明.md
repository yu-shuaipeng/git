# Git 一小时速通 · 通俗版说明

> 基于《一小时速通 Git》和后续问答整理。面向零基础，建议边看边在电脑上敲。环境：Windows + Git Bash。

**阅读路线**

| 阶段 | 看哪几节 | 说明 |
|---|---|---|
| 建立概念 | 一 ~ 三 | 知道 Git 在存什么、怎么存 |
| 跟着敲一遍 | 四 ~ 五 | status → add → commit → 分支 → 合并 |
| 出错时查 | 六、七、十 | 回退、远程报错、避坑清单 |
| 按需查阅 | 八 ~ 九 | 大文件、GitHub 学生认证 2FA |

---

## 一、Git 到底解决什么问题

想象你写文档，改到第 5 版发现改坏了，想回到第 3 版。要是每个版本都手动存成 `文档_最终版`、`文档_真最终版`，很快就乱套。

Git 就是自动替你干这件事的工具：记录文件夹每一次的「存档点」，让你随时回看、对比、回退，多人协作时还不互相覆盖。它不是网盘，而是一个能回退、能分叉的版本存档系统。

一句话：**Git 是你项目文件夹的游戏存档系统。**

---

## 二、装好并建第一个仓库

### 2.1 三种入口

装完 Git 后，Windows 上你会看到三个入口：

| 工具 | 是什么 | 建议 |
|---|---|---|
| Git Bash | 带 Git 的类 Linux 命令行，还能跑 `ls`、`pwd`、`grep` 等命令 | 推荐，网上教程大多照它写 |
| Git CMD | Windows 原生命令行 | 习惯 CMD 的人用 |
| Git GUI | 图形界面，按钮操作 | 不想记命令时用 |

### 2.2 `git init`：把普通文件夹变成仓库

```bash
git init
```

执行后文件夹里多出一个隐藏的 `.git` 目录，里面存着 Git 的「数据库」：`objects`（所有文件内容和提交数据）、`refs`（分支和标签引用）、`HEAD`（当前分支）等。

**新手四个常见问题**

| 问题 | 答案 |
|---|---|
| 为什么看不到 `.git`？ | Windows 默认隐藏以点开头的文件夹，正常。不用改系统设置，`git status` 或 `git rev-parse --git-dir` 能正常返回就说明仓库在。也别手改 `.git` 里的东西。 |
| 显示 `Reinitialized existing Git repository` 是报错吗？ | 不是。目录里已有 `.git`，你又执行了一次 `git init`。历史、分支、远程配置通常还在。查一下 `git status`、`git log --oneline -5`、`git remote -v`、`git config user.name` 确认。 |
| 为什么必须先 init 才能 add/commit？ | `add` 写 `.git` 里的暂存区，`commit` 写 `.git/objects`，都依附 `.git`。目录及上级没有 `.git` 时报 `fatal: not a git repository (or any of the parent directories): .git`。 |
| 本地提交要连远程仓库吗？ | 不用。`git commit` 只写本地，不联网。`remote add`、`push`、`pull`、`fetch`、`clone` 才需要远程和网络。 |

### 2.3 告诉 Git 你是谁（只配一次）

每次 commit，Git 都会把作者信息记进历史。所以第一次用先配好：

```bash
git config --global user.name "你的名字"
git config --global user.email "你的邮箱"
```

邮箱建议用 GitHub 的 noreply 隐私邮箱（GitHub 右上角头像 → Settings → Emails，打开 Keep my email addresses private 后可见），避免真实邮箱暴露。

- `--global` 表示这台电脑所有仓库默认用这套身份。
- 想给某个项目单独换身份：进项目目录，执行**不带** `--global` 的同名命令即可，仓库级配置优先于全局。

---

## 三、核心模型：一次提交存了什么

```text
   工作区                    暂存区                        仓库（.git）
 正在改的文件  --git add-->  本次待提交的改动  --git commit-->  提交链 A <- B <- C
                                                                       ^
                                                                       |
                                                              HEAD -> main
```

### 3.1 三个区域

| 区域 | 类比 | 说明 |
|---|---|---|
| 工作区 | 桌面上正在改的文件 | 你实际动手改的地方 |
| 暂存区 | 购物车 / 下一次提交的草稿箱 | 挑好、准备提交的改动 |
| 仓库 | 存档库 | 已经正式存下的历史版本 |

一次提交的标准流程：改文件（工作区）→ `git add`（放进暂存区）→ `git commit`（存入仓库）。

### 3.2 为什么要有暂存区

暂存区（staging area，也叫 index）解决的是「**这次到底想提交哪些改动**」：

1. **精确选择提交内容。** 工作区可能同时有修 bug、加功能、顺手格式化几类改动，可以拆开分次提交，一次只交一件事。
2. **部分行提交。** `git add -p 文件` 会逐块问你要不要暂存，同一个文件里不同逻辑可以分开交。
3. **提交前预览。** `git diff --staged` 只看这次要交的改动，确认无误再 commit。
4. **支撑其他机制。** 解决合并冲突后用 `git add` 标记「已解决」；`git stash` 同时保存暂存区和工作区；`git reset` 在工作区、暂存区、历史之间移动改动。
5. **历史更清晰。** 提交拆成逻辑单元，可读、可回滚、可审查。

日常直接 `git add .` 也可以，暂存区在背后照样存在。用不用得精细由你决定。

### 3.3 commit 是完整快照，不是「只存改了的文件」

每个 commit 是一个对象，包含：

- **tree**：本次提交时项目目录的完整快照，记录每个文件、子目录的对应关系。
- **parent**：父提交，指向上一个 commit，把历史串成链。
- **作者、提交者、时间、提交说明**。
- **唯一哈希值**（commit ID）。

文件内容以 blob 对象存在 `.git/objects` 里。内容没变时 Git 会复用旧 blob，不重复存，所以「每次都存完整快照」但磁盘占用并不大。

历史就是这样串起来的：

```text
A <- B <- C <- D
```

**容易误解的一点：** 你只 `git add 修改的文件`，为什么恢复时未改的文件还在？因为暂存区记录的是「相对当前 HEAD 的待提交改动」，不是项目文件清单。commit 时 Git 用暂存区状态生成完整 tree，未改文件仍在索引里，继续指向旧 blob。所以恢复某个 commit，恢复的是那个时刻整个项目的完整状态。

### 3.4 分支是指针，main 和 HEAD 也是

- 本地分支是 `.git/refs/heads/` 下的一个小文件，存着某个 commit 的哈希。
- 远程追踪分支（如 `origin/main`）在 `.git/refs/remotes/origin/` 下，也指向 commit。
- `HEAD` 是特殊指针，指向当前所在分支，或直接指向某个 commit。

关系：`HEAD -> main -> C`。提交时当前分支指针自动前移：`main` 原来指向 `C`，commit 出 `D` 后 `main` 就移到 `D`，其他分支不动。

分支解决的问题：

- **并行开发**：主线继续走稳定版本，新功能另开一条线试。
- **隔离风险**：实验性改动不污染主线。
- **协作**：每人先在自己的分支提交，最后合并。
- **命名存档线**：`main`、`dev`、`feature-x`、`hotfix` 让历史可理解。
- **切换上下文**：`git switch` 把工作区换到某个分支指向的快照。

类比：**commit 是书页内容，分支是夹在书里的书签，tag 是贴死在某一页的标签。** 删除分支只是删指针，commit 还在对象库里；多个分支也可以指向同一个 commit。

### 3.5 detached HEAD

临时看旧版本：

```bash
git switch --detach <commitID>     # 或 git checkout <commitID>、git checkout HEAD~1
```

此时 `git status` 会显示 `HEAD detached at xxxxxxx`，并且不显示分支名。这不是分支消失了，而是 **HEAD 直接指向某个 commit，没站在任何分支上**。

想回到分支：`git branch` 看有哪些分支，再 `git switch main`（或 `git switch feature-x`）。

在旧版本上你有三种选择：

| 你想干嘛 | 怎么做 |
|---|---|
| 随便看看，改动不要了 | `git restore hello.txt` 然后 `git switch main` |
| 改动想保留但先不提交 | `git stash` → `git switch main` → `git stash pop` |
| 想从这个旧点开一条新线 | `git switch -c 新分支名`，然后继续 commit |

不要在 detached HEAD 上随便 commit；万一提交了，立刻 `git switch -c 新分支名` 把它保存下来，否则切走后没有分支指着，要用 `git reflog` 才能找回。

---

## 四、本地操作：从改文件到提交

### 4.1 看状态

```bash
git status
```

它会告诉你：哪些文件改了、哪些已暂存、当前在哪个分支。

### 4.2 暂存

```bash
git add hello.txt            # 暂存单个文件
git add .                    # 暂存所有改动
git add -p hello.txt         # 逐块决定暂存哪些片段
git rm --cached hello.txt    # 从暂存区移出但保留文件
```

### 4.3 提交与 `-m`

```bash
git commit -m "feat: add Hello World"
```

`-m` 是 **message** 的缩写，把提交说明直接写在命令行里。不加 `-m` 时 Git 会打开默认编辑器让你写多行说明，新手容易卡在编辑器里，所以常用 `-m`。也可以写多条 `-m`，第一条作标题、第二条作正文：

```bash
git commit -m "标题" -m "详细说明"
```

常用形式：

```bash
git commit -m "fix: 修复登录超时"   # 提交暂存区内容
git commit -a -m "update config"   # 跳过 add，提交已跟踪文件的改动（新文件仍需 add）
git commit --amend                  # 修订上一次提交的说明或内容
```

commit 执行时做了什么：读暂存区快照 → 生成 tree 对象 → 生成 commit 对象（含父提交、作者、时间、说明）→ 更新当前分支指针 → 暂存区相对新 commit 变干净。它只写本地仓库，不联网。

说明文字常用前缀：

| 前缀 | 含义 |
|---|---|
| `feat:` | 新功能 |
| `fix:` | 修 bug |
| `docs:` | 改文档 |
| `refactor:` | 重构代码 |
| `test:` | 测试相关 |
| `style:` | 格式、空格、缩进 |
| `chore:` | 杂项维护 |

### 4.4 看差异：`git diff`

| 命令 | 比较对象 | 用途 |
|---|---|---|
| `git diff` | 工作区 ↔ 暂存区 | 还没暂存的改动 |
| `git diff --staged` | 暂存区 ↔ 上次提交 | 这次准备提交的改动（`--cached` 等价） |
| `git diff HEAD` | 工作区+暂存区 ↔ 上次提交 | 全部未提交改动 |

状态对照：改了文件没 `add` 时，`git diff` 看得到、`--staged` 看不到；`add` 之后反过来。

其他用法：

```bash
git diff file.c              # 只看某个文件
git diff --stat              # 只看统计，不显示具体内容
git diff main feature        # 比较两个分支
git diff commitA commitB     # 比较两个提交
git diff --name-only         # 只列出有差异的文件名
```

`git diff` 输出里 `a/` 是改前、`b/` 是改后。

### 4.5 看历史：`git log`、`git show`

```bash
git log --oneline          # 一行一条历史
git show <commitID>        # 看某次提交具体改了啥
```

---

## 五、分支、合并与冲突

### 5.1 看分支与切换

```bash
git branch             # 本地分支，* 表示当前
git branch -a          # 本地 + 远程分支
git branch -vv         # 看每个本地分支绑定的上游（方括号里）
git switch main        # 切到 main
git switch feature-x   # 切到已有分支
```

### 5.2 新建与删除分支

```bash
git switch -c feature-x        # 新建并切到 feature-x（-c = create，基于当前 commit）
git branch feature-x           # 先建后切的老写法
git switch -c hotfix main      # 基于 main 新建
git switch -c test abc1234     # 基于某个 commit 新建
git branch -d feature-x        # 删除已合并分支（-D 强制删除）
```

- `dev` 不是 Git 关键字，只是大家给「日常开发集成分支」起的习惯名。常见约定：`main` 放稳定版本、`dev` 放日常开发、`feature-x` 做具体功能、`hotfix` 紧急修补。没有 `dev` 时 `git switch dev` 会报错，先 `git branch -a` 看实际有哪些，或 `git switch -c dev` 新建。
- 切换前先 `git status`。有未提交改动时 Git 可能拒绝切换或把改动带过去，必要时先 `git stash` 或 commit。
- 新分支只是多一个指针，不会复制仓库，开销很小。

### 5.3 合并

```bash
git merge dev
```

把 `dev` 合并进当前分支。合并原理（重点）：Git 拿「当前分支最新提交 + 被合并分支最新提交 + 两者共同祖先」做三方合并，不是把提交两两配对。

### 5.4 冲突

两个分支改了同一行时，Git 不知道留谁，就报冲突。打开冲突文件手动决定保留什么，然后：

```bash
git add 冲突文件
git commit -m "merge dev into main"
```

### 5.5 合并后悔了

```bash
git revert -m 1 <merge的commitID>   # 已推远程：新增反向提交
git reset --hard <旧commitID>       # 只在本地：直接回退
```

---

## 六、回退与撤销

### 6.1 一张表选对命令

| 你现在的状态 | 想要的结果 | 命令 |
|---|---|---|
| 只改了，没 add | 丢弃改动 | `git restore 文件名` |
| 已 add，没 commit | 取消暂存，改动留在工作区 | `git restore --staged 文件名` |
| 已 commit，没 push | 撤销提交，改动留在暂存区 | `git reset --soft HEAD~1` |
| 已 commit，没 push | 撤销提交，改动留在工作区 | `git reset HEAD~1`（默认 `--mixed`） |
| 已 commit，没 push | 彻底回退，丢弃改动 | `git reset --hard HEAD~1` |
| 已 commit，已 push | 安全撤销 | `git revert <commitID>` |
| 只想看上一版 | 临时查看 | `git checkout HEAD~1` |

### 6.2 通用规则

- `HEAD~1` 是「当前 commit 的父提交」（上一个），`HEAD~2` 是上两个。
- `git reset` 改写历史，适合本地未推送；`git revert` 不删历史，新增一个反向提交，已推送时用。
- 已推送后若确实要回退强推，用 `git push --force-with-lease` 而不是 `--force`，且多人协作时慎用。
- `git reset --hard` 会丢弃未提交的改动，执行前先 `git status` 确认。
- 后悔删错了提交，用 `git reflog` 找回。

### 6.3 根提交没有 HEAD~1

如果当前 commit 是仓库的**第一个提交（根提交）**，它没有父提交，执行 `git reset --hard HEAD~1` 会报 `unknown revision ... HEAD~1`。

想把唯一的初始提交撤销、回到还没提交的状态且保留文件：

```bash
git update-ref -d HEAD
```

执行后文件仍在，并处于待提交的暂存状态，可以直接重新 commit。

---

## 七、和 GitHub 远程协作

### 7.1 把本地仓库推上 GitHub

**第 1 步：GitHub 新建空仓库**

三个选项（README、.gitignore、license）都**不要勾**，否则两边各有一套历史，首次同步很麻烦。

**第 2 步：本地关联远程**

```bash
git remote add origin <仓库地址>
git remote -v          # 检查关联成功
```

**第 3 步：首次推送并建立跟踪**

```bash
git push -u origin main
```

`-u` 是 `--set-upstream` 的简写，把本地 `main` 和远程 `origin/main` 绑定；之后再推送直接 `git push` 即可。

**第 4 步：推送新分支（首次）也要带 `-u`**

```bash
git push -u origin feature-x
```

不带会报：

```text
fatal: The current branch feature-x has no upstream branch.
```

原因是本地分支没绑定远程分支，Git 不知道推去哪。执行一次 `-u` 绑定后就正常了。

**第 5 步：远程已经有同名分支，本地能直接 `git push` 吗？**

先看绑定关系：`git branch -vv` 输出里有 `[origin/feature-x]` 就是已绑定，直接 `git push`。没绑定：`git push -u origin feature-x`；或让本地直接跟踪远程分支：`git switch -c feature-x origin/feature-x`（或先 `git fetch origin` 再 `git switch feature-x`）。

### 7.2 推送常见报错

- **`remote origin already exists`**：远程名 `origin` 已存在，不能重复 add。看地址并改：
  ```bash
  git remote -v
  git remote set-url origin <新地址>
  ```
  想彻底重来：`git remote remove origin` 再重新 add。
- **`rejected` / `non-fast-forward`**：远程有你本地没有的提交（别人推过，或你在网页上改过），Git 拒绝覆盖。先拉后推：
  ```bash
  git pull --rebase origin feature-x
  git push
  ```
  有冲突就手动解决，再 `git add`、`git commit`、`git push`。`--force` 只在个人仓库且确认丢弃远程改动时用。

### 7.3 连不上 GitHub（443）

报错 `Failed to connect to github.com:443 after 21099 ms` 是网络连不上 GitHub 的 443 端口，不是命令写错。先判断网络（`ping github.com`、`curl -I https://github.com` 是否超时），再试这些方案：

- **改用 SSH**：`git remote set-url origin git@github.com:<用户名>/<仓库>.git`，前提是已把 SSH 公钥加到 GitHub。
- **配置代理**：
  ```bash
  git config --global --get http.proxy        # 先看有没有配置
  git config --global http.proxy http://127.0.0.1:端口
  git config --global https.proxy http://127.0.0.1:端口
  ```
  取消代理：`git config --global --unset http.proxy`、`--unset https.proxy`。
- **强制 HTTP/1.1**：`git config --global http.version HTTP/1.1`。
- **换网络**：手机热点或 GitHub 加速工具。

### 7.4 clone、fetch、pull 的区别

- `git clone <url>`：把远程仓库完整复制到本地，包含所有 commit 历史、分支（`remotes/origin/*` 远程追踪分支）、tag、`.git` 对象库，并检出默认分支。clone 对本地是完整记录，对远程是**只读操作**，不会新增 commit 或分支，只有 `push` 才会写远程。
- `git fetch`：只下载远程更新，更新 `origin/*` 远程追踪分支；不动本地分支、暂存区、工作区。
- `git pull`：等于 fetch + 把远程更新合并进当前本地分支。

| 命令 | 做什么 | 是否改工作区 |
|---|---|---|
| `git fetch` | 只下载远程更新，更新 `origin/*` | 不改 |
| `git pull` | `git fetch` + 合并（merge 或 rebase） | 会改 |

fetch 之后看远程多了什么：

```bash
git status
git log HEAD..origin/main --oneline
git diff main origin/main
```

想合进来：`git merge origin/main` 或直接 `git pull`。

几个名字的含义：

| 名字 | 在哪 | 含义 |
|---|---|---|
| `main` | 本地 | 你实际开发的分支 |
| `origin/main` | 本地记录的远程状态 | 你本地记住的 GitHub main 走到哪了 |
| `origin/HEAD -> origin/main` | 本地 | 远程默认分支是 main |

### 7.5 Fork 与 PR

- **Fork**：别人的仓库你没写权限，先复制一份到自己的 GitHub 账号下，随便改。
- **PR（Pull Request，拉取请求/合并请求）**：改好后请求原作者把你的改动合并进去。

一句话：Fork 是「复制到自己这改」，PR 是「改好了你看看要不要」。

GitHub 创建 PR 的页面：`base: main` ← `compare: feature-x`，意思是请求把 `feature-x` 合进 `main`；显示 `Able to merge` 说明没有冲突。流程：点 **Create pull request** → **Merge pull request** → **Confirm merge**；合并后本地切回 main 拉取：

```bash
git switch main
git pull
```

PR 的作用是代码审查、记录合并原因、接自动检查（CI）、防止污染主线、可追溯可讨论。PR 不是必须的，自己一个人做也可以本地 `git switch main` → `git merge feature-x` → `git push`。

PR 的三种合并方式：

| 方式 | 分支上的多个 commit | 历史样子 | 什么时候用 |
|---|---|---|---|
| Merge commit | 全部保留 | 多一个新合并节点 | 想留完整开发过程 |
| Squash and merge | 压成一个 | 一条干净直线 | commit 很碎、希望历史整洁 |
| Rebase and merge | 保留但重排 | 线性、无合并节点 | 想留每个提交又不要合并节点 |

### 7.6 报错速查表

| 报错/现象 | 原因 | 解决 |
|---|---|---|
| `Reinitialized existing Git repository` | 目录已有 `.git`，又执行了 `git init` | 不是错误，查 `git status` / `git log` 确认即可 |
| `fatal: not a git repository` | 当前目录及上级没有 `.git` | 先 `git init` 或进入仓库目录 |
| `The current branch xxx has no upstream branch` | 本地分支没绑定远程 | `git push -u origin xxx` |
| `Failed to connect to github.com:443` | 网络/代理问题 | 配代理、改 SSH、换网络 |
| `non-fast-forward` / `rejected` | 远程有本地没有的提交 | `git pull --rebase` 后 `git push`，慎用 `--force` |
| `remote origin already exists` | 已有同名远程 | `git remote set-url origin <地址>` 或 remove 后重加 |
| `unknown revision ... HEAD~1` | 当前是根提交，没有父提交 | `git update-ref -d HEAD` 或先切到分支 |
| `HEAD detached at xxxxxxx` | 直接切到了某个 commit | `git switch main` 回到分支 |
| 看不到 `.git` | Windows 默认隐藏以点开头的文件 | 不改设置，`git status` / `git rev-parse --git-dir` 确认 |

---

## 八、大文件：Git LFS

普通 Git 不适合大二进制文件（模型、视频、压缩包）。每个版本都完整存一份，仓库越来越胖，clone/pull 越来越慢。

Git LFS（Large File Storage）的做法：仓库里只存一个很小的「指针」，真正的大文件交给 LFS 单独存放。

选型建议：

- 大文件只需提供下载、不需版本管理：不进 Git 最省事。
- 大文件要和代码版本一一对应：用 Git LFS。

---

## 九、附录：GitHub 学生认证卡在 2FA

申请 GitHub Student Developer Pack 时，如果学校要求必须开启双重身份验证，而账号没开，申请页面会报错拦住。

解决就是去开启 2FA（用验证器 App，不是短信）：

1. GitHub 右上角头像 → **Settings** → 左侧 **Password and authentication**。
2. 在 Two-factor authentication 区域点 **Enable two-factor authentication**。
3. 用手机验证器 App（Microsoft Authenticator、Google Authenticator 等）扫二维码；扫不出来就点 **setup key** 手动填密钥。
4. 把 App 里每 30 秒刷新的 6 位数字填回网页，点 **Continue**。
5. 保存 **recovery codes**（恢复码），手机丢了靠它登录，别只存在手机里。
6. 开启后回到申请页刷新；还报没开的话，退出重登、清该站点 Cookie，或开无痕窗口重新登录。

提交申请时注意：尽量用摄像头拍摄学生证或在读证明，不要直接传图片文件；填写地址尽量与学校信息一致。

---

## 十、避坑清单与一页速记

### 10.1 十条避坑

1. 每次 commit 前先 `git status` 看一眼。
2. `git add` 只是放进暂存区，不是保存；`git commit` 才是存档。
3. `git commit` 只提交到本地，`git push` 才上传远程。
4. 已推送到远程的历史，回退用 `revert`，不要 `reset --hard` 后强推。
5. `--amend`、`rebase -i`、`reset --hard` 只用在没推送的、自己的提交上。
6. 在 detached HEAD 上做了 commit，先建分支保住。
7. `git pull` 拉的是「当前分支对应的远程分支」，想更新 main 先切到 main 再 pull。
8. 新分支第一次推送要 `git push -u origin 分支名`，否则报 no upstream branch。
9. GitHub 新建空仓库时，本地已有项目就别勾 README。
10. 根提交无法 `reset HEAD~1`，用 `git update-ref -d HEAD`。

### 10.2 一页速记

```bash
# 初始化与配置
git init
git status                    # 确认仓库与状态
git config --global user.name "名字"
git config --global user.email "邮箱"

# 日常四步
git status
git add .
git commit -m "feat: xxx"
git push

# 看差异与历史
git diff                      # 没 add 的改动
git diff --staged             # 已暂存待提交的改动
git log --oneline --graph --all --decorate
git show <id>

# 分支
git switch -c dev             # 新建并切换
git switch main
git branch -a                 # 本地+远程分支
git branch -vv                # 看上游绑定
git merge dev

# 回退
git checkout HEAD~1           # 临时看上一版（detached）
git reset --soft HEAD~1       # 撤销提交，改动留在暂存区
git reset HEAD~1              # 撤销提交，改动留在工作区
git reset --hard HEAD~1       # 彻底回退（危险）
git revert <id>               # 安全撤销已推送的提交

# 远程
git remote add origin <url>
git remote -v
git push -u origin main
git push -u origin feature-x  # 新分支首次推送
git clone <url>
git fetch                     # 只下载更新
git pull                      # fetch + 合并

# 排错
git remote set-url origin <url>
git pull --rebase origin <branch>
git update-ref -d HEAD        # 撤销唯一的初始提交但保留文件
```
