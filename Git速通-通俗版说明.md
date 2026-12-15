# Git 一小时速通 · 通俗版说明

## 一、Git 到底解决什么问题

想象你写文档，改到第 5 版发现改坏了，想回到第 3 版。要是每个版本都手动存成 `文档_最终版`、`文档_真最终版`，很快就乱套。

Git 就是自动替你干这件事的工具：记录文件夹每一次的「存档点」，让你随时回看、对比、回退，多人协作时还不互相覆盖。

一句话：**Git 是你项目文件夹的游戏存档系统。**

---

## 二、安装与第一次配置

### 2.1 三种操作方式

装完 Git 后，Windows 上你会看到三个入口：

| 工具       | 是什么                                          | 建议           |
| -------- | -------------------------------------------- | ------------ |
| Git Bash | 带 Git 的类 Linux 命令行，还能跑 `ls`、`pwd`、`grep` 等命令 | 推荐，网上教程大多照它写 |
| Git CMD  | Windows 原生命令行                                | 习惯 CMD 的人用   |
| Git GUI  | 图形界面，按钮操作                                    | 不想记命令时用      |

### 2.2 告诉 Git 你是谁（只配一次）

每次 commit，Git 都会把作者信息记进历史。所以第一次用先配好：

```bash
git config --global user.name "你的名字"
git config --global user.email "你的邮箱"
```

邮箱建议用 GitHub 的 noreply 隐私邮箱（GitHub 右上角头像 → Settings → Emails，打开 Keep my email addresses private 后可见），避免真实邮箱暴露。

- `--global` 表示这台电脑所有仓库默认用这套身份。
- 想给某个项目单独换身份：进项目目录，执行**不带** `--global` 的同名命令即可，仓库级配置优先于全局。

---

## 三、核心模型：三个区域

理解 Git，先记住三块地方加一次提交：

| 区域  | 类比        | 说明          |
| --- | --------- | ----------- |
| 工作区 | 桌面上正在改的文件 | 你实际动手改的地方   |
| 暂存区 | 购物车       | 挑好、准备提交的改动  |
| 仓库  | 存档库       | 已经正式存下的历史版本 |

一次提交的标准流程：改文件（工作区）→ `git add`（放进暂存区）→ `git commit`（存入仓库）。

---

## 四、本地操作全流程（跟着敲一遍）

### 4.1 把普通文件夹变成 Git 仓库

```bash
git init
```

文件夹里多出一个隐藏的 `.git` 目录，所有历史、分支、配置都存在这。默认分支叫 `main`。

### 4.2 看状态

```bash
git status
```

它会告诉你：哪些文件改了、哪些已暂存、当前在哪个分支。

### 4.3 暂存

```bash
git add hello.txt   # 暂存单个文件
git add .           # 暂存所有改动
```

后悔了、不想让它参加这次提交，但文件还想留着：

```bash
git rm --cached hello.txt
```

### 4.4 提交

```bash
git commit -m "feat: add Hello World"
```

暂存区内容被打包成一个 commit，生成一个 commit ID（一串字母数字）。说明文字常用前缀：

| 前缀          | 含义       |
| ----------- | -------- |
| `feat:`     | 新功能      |
| `fix:`      | 修 bug    |
| `docs:`     | 改文档      |
| `refactor:` | 重构代码     |
| `test:`     | 测试相关     |
| `style:`    | 格式、空格、缩进 |
| `chore:`    | 杂项维护     |

### 4.5 看历史与对比

```bash
git log --oneline          # 一行一条历史
git diff                   # 看当前改了什么（还没暂存的）
git diff <旧ID> <新ID>     # 对比两个版本
git show <commitID>        # 看某次提交具体改了啥
```

`git diff` 输出里 `a/` 是改前、`b/` 是改后。

---

## 五、main 和 HEAD 是什么

它们都是「指针」，但指向的东西不同：

- **main**：主分支这条线，指向主分支最新的一次 commit。
- **HEAD**：你现在站的位置，通常指向当前所在的分支。

记法：`main` 是「这条主线走到哪了」，`HEAD` 是「我现在在哪」。

### 临时看旧版本

```bash
git switch --detach <commitID>
```

HEAD 临时挪到某个旧提交，文件内容变成那个版本；此时 `main` 没后退，历史也没删。

在旧版本上你有三种选择：

| 你想干嘛        | 怎么做                                               |
| ----------- | ------------------------------------------------- |
| 随便看看，改动不要了  | `git restore hello.txt` 然后 `git switch main`      |
| 改动想保留但先不提交  | `git stash` → `git switch main` → `git stash pop` |
| 想从这个旧点开一条新线 | `git switch -c 新分支名`，然后继续 commit                  |

注意：如果已经在 detached 状态 commit 了，尽快 `git switch -c 分支名` 把这个提交保存下来，否则容易丢失。

---

## 六、撤销操作总表

先看自己陷在哪一步，再挑命令：

| 当前状态             | 想做什么     | 用什么                        |
| ---------------- | -------- | -------------------------- |
| 只改了、没 add        | 丢弃改动     | `git restore 文件名`          |
| 已经 add、没 commit  | 先取消暂存再决定 | `git restore --staged 文件名` |
| 已经 commit、没 push | 回退提交     | `git reset --hard HEAD~1`  |
| 已经 commit、已 push | 新增反向提交   | `git revert <commitID>`    |

- `git reset --hard HEAD~1`：把分支退回上一个提交，丢弃改动。危险，只用在还没推送、属于自己的历史。
- `git revert <commitID>`：不删历史，而是新加一个「撤回」提交去抵消它。安全，可以推远程。
- 后悔删错了提交，用 `git reflog` 能找回。

---

## 七、分支与合并

### 7.1 分支

分支是平行开发线，一个分支上改不影响另一个。

```bash
git branch            # 看有哪些分支
git switch -c dev     # 新建 dev 并切过去
git switch main       # 切回 main
git branch -d dev     # 删除已合并分支
```

### 7.2 合并

```bash
git merge dev
```

把 `dev` 合并进当前分支。合并原理（重点）：Git 拿「当前分支最新提交 + 被合并分支最新提交 + 两者共同祖先」做三方合并，不是把提交两两配对。

### 7.3 冲突

两个分支改了同一行时，Git 不知道留谁，就报冲突。打开冲突文件手动决定保留什么，然后：

```bash
git add 冲突文件
git commit -m "merge dev into main"
```

### 7.4 合并后悔了

```bash
git revert -m 1 <merge的commitID>   # 已推远程：新增反向提交
git reset --hard <旧commitID>       # 只在本地：直接回退
```

---

## 八、和 GitHub 远程协作

### 8.1 把本地仓库推上 GitHub

1. 本地已有 commit 时，GitHub 新建一个空仓库，**三个选项（README、.gitignore、license）都不要勾**，否则两边各有一套历史，首次同步很麻烦。
2. 关联远程仓库：

```bash
git remote add origin <仓库地址>
git remote -v          # 检查关联成功
```

3. 首次推送并建立跟踪：

```bash
git push -u origin main
```

`-u` 建立本地 `main` 与远程 `origin/main` 的跟踪关系，之后直接 `git push` 即可。

### 8.2 推不上去：连不上 GitHub

报错 `Failed to connect to github.com:443` 通常是网络要走代理。检查：

```bash
git config --global --get http.proxy
git config --global --get https.proxy
```

配置代理：

```bash
git config --global http.proxy http://127.0.0.1:端口
git config --global https.proxy http://127.0.0.1:端口
```

取消代理：

```bash
git config --global --unset http.proxy
git config --global --unset https.proxy
```

### 8.3 Clone / fetch / pull 的区别

- `git clone <url>`：把远程仓库整个复制到本地，含历史。
- `git fetch`：只查远程有没有新提交，更新本地的 `origin/main` 记录，不动你的工作区。
- `git pull`：等于 fetch + 把远程更新合并进当前本地分支。

几个名字的含义：

| 名字                           | 在哪        | 含义                      |
| ---------------------------- | --------- | ----------------------- |
| `main`                       | 本地        | 你实际开发的分支                |
| `origin/main`                | 本地记录的远程状态 | 你本地记住的 GitHub main 走到哪了 |
| `origin/HEAD -> origin/main` | 本地        | 远程默认分支是 main            |

### 8.4 Fork 和 PR

- **Fork**：别人的仓库你没写权限，先复制一份到自己的 GitHub 账号下，随便改。
- **PR（Pull Request）**：改好后，请求原作者把你的改动合并进去。

一句话：Fork 是「复制到自己这改」，PR 是「改好了你看看要不要」。

### 8.5 PR 的三种合并方式

| 方式               | 分支上的多个 commit | 历史样子     | 什么时候用            |
| ---------------- | ------------- | -------- | ---------------- |
| Merge commit     | 全部保留          | 多一个新合并节点 | 想留完整开发过程         |
| Squash and merge | 压成一个          | 一条干净直线   | commit 很碎、希望历史整洁 |
| Rebase and merge | 保留但重排         | 线性、无合并节点 | 想留每个提交又不要合并节点    |

---

## 九、大文件：Git LFS

普通 Git 不适合大二进制文件（模型、视频、压缩包）。每个版本都完整存一份，仓库越来越胖，clone/pull 越来越慢。

Git LFS（Large File Storage）的做法：仓库里只存一个很小的「指针」，真正的大文件交给 LFS 单独存放。

选型建议：

- 大文件只需提供下载、不需版本管理：不进 Git 最省事。
- 大文件要和代码版本一一对应：用 Git LFS。

---

## 十、初学者避坑清单

1. 每次 commit 前先 `git status` 看一眼。
2. `git add` 只是放进暂存区，不是保存；`git commit` 才是存档。
3. 已推送到远程的历史，回退用 `revert`，不要 `reset --hard` 后强推。
4. `--amend`、`rebase -i`、`reset --hard` 只用在没推送的、自己的提交上。
5. 在 detached HEAD 上做了 commit，先建分支保住。
6. `git pull` 拉的是「当前分支对应的远程分支」，想更新 main 先切到 main 再 pull。
7. GitHub 新建空仓库时，本地已有项目就别勾 README。

---

## 一页速记

```bash
# 初始化与配置
git init
git config --global user.name "名字"
git config --global user.email "邮箱"

# 日常四步
git status
git add .
git commit -m "feat: xxx"
git push

# 看历史
git log --oneline --graph --all --decorate
git diff
git show <id>

# 分支
git switch -c dev
git switch main
git merge dev

# 撤销
git restore <file>              # 丢改动
git restore --staged <file>     # 取消暂存
git reset --hard HEAD~1         # 本地回退
git revert <id>                 # 安全回滚

# 远程
git remote add origin <url>
git push -u origin main
git clone <url>
git fetch
git pull
```
