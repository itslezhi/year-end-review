# 年终总结工作流

把周报、月报和项目材料整理成全年工作清单，逐题补回遗漏，用 STAR 写出初稿，再从直属领导的角度审一遍。

## 直接发给 AI

复制 [总提示词](skills/year-end-review/references/workflow.md) 发给 AI，就能从第一步开始。想单独用某一步，可以复制 [四条独立提示词](PROMPTS.md) 里的对应内容。

有本地文件读取能力的 AI 可以读你指定的工作资料文件夹。普通聊天可以上传文件或粘贴材料。

## 安装为 Codex Skill

在终端中运行以下命令。需要 Git 和 Node.js 22.20 或更新版本。

```bash
npx --yes skills add https://github.com/itslezhi/year-end-review --skill year-end-review --agent codex --global --yes
```

在 Codex 聊天里输入 `$year-end-review`，再告诉它年份和资料路径。例如，`$year-end-review 帮我整理今年的工作。资料在 ~/Documents/工作资料，访谈时一次问我一个问题。` 如果列表还没刷新，重新打开 Codex 后再试。
