# 中文去 AI 味写作

`edit-natural-zh` 可用于写中文团队报告、公告和工作消息，也可以拿来改已有的稿子。长稿读着抓不到重点时，先理清读者要判断什么，再按每节要回答的问题重排材料。已经定下来的观点和结构照原稿处理，重点看一句话说得准不准、同事读起来顺不顺。

## 安装

从本仓库的 `main` 分支下载当前版本，将 `SKILL.md`、`agents/`、`references/` 和 `THIRD-PARTY-NOTICES.txt` 一起放入个人技能目录 `~/.codex/skills/edit-natural-zh/`。安装后该目录下应能直接看到 `SKILL.md`。已有同名技能时先备份，再更新；重新启动 Codex 或开启新会话后使用。

也可以把下面的提示词发给另一台电脑上的 Codex，让它完成安装：

> 请从 https://github.com/jasoncaiyb-afk/edit-natural-zh 的 main 分支安装最新版 edit-natural-zh 到本机 Codex 个人技能目录 ~/.codex/skills/edit-natural-zh/。先检查是否已有同名技能，有则备份；完整安装 SKILL.md、agents、references 和第三方许可文件，并检查引用文件是否齐全。完成后告诉我安装路径、版本和是否需要重启 Codex。

## 使用示例

> 用 $edit-natural-zh 改这份调研报告。结构已经定了。把读着像直译的句子改顺，核对调查问的是谁、统计的是什么，再给我完整改稿。

> 用 $edit-natural-zh 把这些工作记录整理成一份给同事看的简报。先写这周真正有变化的事，再交代依据。还要查、但不影响当前判断的问题留在工作记录里。

[完整写作指引](SKILL.md) · [口气审校提示词与样例](references/personal-voice.md) · [通用改写示例](references/report-examples.md) · [第三方来源与许可](THIRD-PARTY-NOTICES.txt)

