# 年终总结工作流

把周报、月报和项目材料整理成全年工作清单，逐题补回遗漏，用 STAR 写出初稿，再从直属领导的角度审一遍。

## 安装为 Codex Skill

在终端中运行以下命令。需要 Git 和 Node.js 22.20 或更新版本。

```bash
npx --yes skills add https://github.com/itslezhi/year-end-review --skill year-end-review --agent codex --global --yes
```

## 在 Codex 里使用

在 Codex 中打开你的工作项目，然后发送：

```text
$year-end-review
```

也可以直接说「帮我写今年的年终总结」或「帮我准备年度述职」，让 Codex 根据任务匹配已安装的 Skill。

Skill 会从当前工作区和附件开始找资料，在可写的工作区内创建 `年终总结资料-YYYY`，把副本、来源索引和全年工作清单放到一起。然后逐题补充有必要的信息，接着写稿、审阅并保存报告。你可以随时补传资料，或告诉它去其他位置接着找。

### 使用公司模板

把模板作为附件加到同一条消息，也可以稍后补传。告诉 Codex「请按我上传的公司模板写」。Skill 会沿用模板的栏目、顺序和填写要求，把 STAR 案例写进对应栏目。

## 给普通 AI 聊天的提示词

把 [总提示词](skills/year-end-review/references/workflow.md) 和工作资料发给 AI，可以从第一步开始。想单用某一步，可以复制 [四条独立提示词](PROMPTS.md) 里的对应内容。
