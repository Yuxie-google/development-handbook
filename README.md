# 开发手册 · Development Handbook

用一次对话，把「这个项目怎么改、怎么测、哪些地方要先问」写成团队共享的 `AGENTS.md`。

[project-init](skills/project-init/SKILL.md) 负责读项目、问问题和维护规范。生成的 `AGENTS.md` 留在业务仓库里，团队成员可直接使用，不必每个人都安装技能。

## 在 Codex 中开始

1. [下载 ZIP](https://github.com/Yuxie-google/development-handbook/archive/refs/heads/main.zip) 并解压，或执行 `git clone https://github.com/Yuxie-google/development-handbook.git`。
2. 把整个 `skills/project-init` 文件夹复制到下表中的一个位置。缺少父目录时先创建，同名技能已存在时先比较差异。
3. 在**目标项目**打开新会话，发送下面的指令。如果看不到技能，重启客户端后重试。

| 使用范围 | 安装后应能找到的文件 |
| --- | --- |
| 个人跨项目使用 | `~/.agents/skills/project-init/SKILL.md` |
| 团队在单个项目使用 | `<项目根目录>/.agents/skills/project-init/SKILL.md` |

`~` 指用户主目录，Windows 上通常是 `%USERPROFILE%`。只需复制技能目录，仓库根部的 [AGENTS.md](AGENTS.md) 用于维护本手册。若只想手工编写规范，可直接参考[通用模板](skills/project-init/assets/AGENTS.template.md)。

## 三种用法

**新项目**　`$project-init 帮我制定这个项目的开发规范，先问我代码里看不出来的问题。`

**已有项目**　`$project-init 我们拆分了前后端，只更新 AGENTS.md 里的目录和测试命令。`

**只读检查**　`$project-init 对照当前代码检查已有规范，列出过期条款，不要改文件。`

## 一次对话能解决什么？

> **助手**　我看到导入页面和校验脚本，但没找到重复记录的处理约定。同一批数据导入两次时，应该覆盖还是跳过？
>
> **开发者**　按订单号跳过，最后告诉用户跳过了多少条。
>
> **助手**　建议写入「修改导入逻辑时，用同一份含 3 个不同订单号的文件连续导入两次。空库首次新增 3 条，第二次新增 0 条、跳过 3 条，页面显示跳过数量」。这条可以写入吗？

确认后，助手将约定写入目标项目的 `AGENTS.md`。已有文件会先展示差异。以后只在规则变化时再调用技能，日常开发直接沿用已确认的规范。

## 可选技能

| 技能 | 用途 |
| --- | --- |
| [database-design](skills/database-design/SKILL.md) | 讨论数据库选型、表结构、索引和迁移策略 |
| [oil-ui](skills/oil-ui/SKILL.md) | 探索界面风格、设计页面和评审交互，见[原许可](skills/oil-ui/LICENSE) |

这些技能可以按同样方式单独安装。初始化项目无需安装它们，也无需运行附带脚本。分享规范前请移除凭据、内部地址和私人路径。
