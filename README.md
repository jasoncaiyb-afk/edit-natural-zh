# 中文去 AI 味写作

`edit-natural-zh` 可用于写中文团队报告、公告和工作消息，也可以拿来改已有的稿子。`write-zh-team-report` 用于起草或改写给同事、项目负责人和管理层看的业务报告，配合中文写作 Skill 使用。已经定下来的观点和结构照原稿处理，重点看一句话说得准不准、同事读起来顺不顺。

## 安装

从本仓库的 `main` 分支下载当前版本，分别安装到个人技能目录：

- 将仓库根目录的 `SKILL.md`、`agents/`、`references/` 和 `THIRD-PARTY-NOTICES.txt` 放入 `~/.codex/skills/edit-natural-zh/`。
- 将仓库的 `write-zh-team-report/` 整个目录放入 `~/.codex/skills/write-zh-team-report/`。

安装完成后，两个目录各自的顶层都有 `SKILL.md`。两个技能目录必须并列，团队报告 Skill 才能找到中文写作 Skill。已有同名技能时先备份，再更新；重新启动 Codex 或开启新会话后使用。

也可以把下面的提示词发给另一台电脑上的 Codex，让它完成安装：

> 请从 https://github.com/jasoncaiyb-afk/edit-natural-zh 的 main 分支安装最新版的中文写作和团队报告两个 Skill。先检查本机 Codex 个人技能目录中的同名技能，有则备份。将仓库根目录的 SKILL.md、agents、references 和 THIRD-PARTY-NOTICES.txt 安装到 ~/.codex/skills/edit-natural-zh/；将仓库内的 write-zh-team-report 目录安装到 ~/.codex/skills/write-zh-team-report/。检查两个 SKILL.md 都在各自目录顶层，并验证团队报告 Skill 能引用相邻的中文写作 Skill。完成后告诉我安装路径、版本和是否需要重启 Codex。

## 使用示例

> 用 $edit-natural-zh 改这份调研报告。结构已经定了。把读着像直译的句子改顺，核对调查问的是谁、统计的是什么，再给我完整改稿。

> 用 $edit-natural-zh 把这些工作记录整理成一份给同事看的简报。先写这周真正有变化的事，再交代依据。还要查、但不影响当前判断的问题留在工作记录里。

[完整写作指引](SKILL.md) · [团队报告 Skill](write-zh-team-report/SKILL.md) · [口气审校提示词与样例](references/personal-voice.md) · [通用改写示例](references/report-examples.md) · [第三方来源与许可](THIRD-PARTY-NOTICES.txt)

