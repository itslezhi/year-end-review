# 年终总结工作流

把周报、月报和项目材料整理成全年工作清单，逐题补回遗漏，用 STAR 写出初稿，再从直属领导的角度审一遍。

## 下载通用 Skill

[下载 year-end-review.zip](https://raw.githubusercontent.com/itslezhi/year-end-review/main/year-end-review.zip)

ZIP 内包含 `SKILL.md` 和 `references/workflow.md`，适合用支持 Agent Skills 的客户端导入。

| 客户端 | 安装方法 |
| --- | --- |
| 腾讯 WorkBuddy | 在「专家·技能·连接器 → 技能 → 添加技能 → 上传技能」选择 ZIP，完成检测后点「继续安装」。 |
| 豆包工作 | 在豆包客户端打开「插件·技能·伙伴 → 技能 → + 添加 → 上传技能」。将 ZIP 解压到 `year-end-review` 文件夹，上传整个文件夹。[官方说明](https://www.doubao.com/work/docs/zh-cn/articles/081010973544-skills) |
| Gemini | 在已开放 Skills 的 Gemini 客户端打开 Skills 页面，选择「Create → Upload」，上传 ZIP。[官方说明](https://support.google.com/gemini/answer/18977944) |
| DeepSeek Harness | 将 ZIP 解压到工作项目下的 `.dsh/skills/year-end-review/`，让 `SKILL.md` 位于该目录内。[官方说明](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/subsystems/skills.zh.md#本地发现优先级) |

安装后，在支持技能选择的客户端选中 `year-end-review`，也可以直接说「帮我写今年的年终总结」。WorkBuddy 可以在任务输入框里用 `/` 找到已安装的 Skill。

## 终端安装

在终端中运行以下命令。需要 Git 和 Node.js 22.20 或更新版本。

```bash
npx --yes skills add https://github.com/itslezhi/year-end-review --skill year-end-review --agent codex --global --yes
```

Gemini CLI 用户把 `--agent codex` 换成 `--agent gemini-cli`，Qwen Code 用户换成 `--agent qwen-code`。也可以用 `--agent codex gemini-cli qwen-code` 一次安装到三个客户端。[Gemini CLI 文档](https://github.com/google-gemini/gemini-cli/blob/main/docs/cli/skills.md) · [Qwen Code 文档](https://qwenlm.github.io/qwen-code-docs/zh/users/features/skills/)

## 使用工作流

打开工作项目后，Codex 可以直接发送：

```text
$year-end-review
```

也可以直接说「帮我写今年的年终总结」或「帮我准备年度述职」，让 Codex 根据任务匹配已安装的 Skill。

有本机文件访问能力时，Skill 会全盘搜索当前可访问的本机磁盘和本地挂载卷，同时查看附件。它会在可写的工作区内创建 `年终总结资料-YYYY`，集中存放工作资料副本、来源索引和全年工作清单，并说明实际查过的范围。然后逐题补充有必要的信息，接着写稿、审阅并保存报告。你也可以指定只搜索某些位置。

### 使用公司模板

把模板作为附件加到同一条消息，也可以稍后补传。告诉助手「请按我上传的公司模板写」。Skill 会沿用模板的栏目、顺序和填写要求，把 STAR 案例写进对应栏目。

## 给普通 AI 聊天的提示词

使用 DeepSeek 网页聊天或其他没有技能导入入口的聊天客户端时，将 [总提示词](skills/year-end-review/references/workflow.md) 和工作资料一起发给 AI。本机搜索的范围由客户端的文件能力和系统权限决定。普通聊天使用你上传或粘贴的资料。想单用某一步，可以复制 [四条独立提示词](PROMPTS.md)。
