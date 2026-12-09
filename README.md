# 年终总结工作流

把周报、月报和项目材料整理成全年工作清单，逐题补回遗漏，用 STAR 写出初稿，再从直属领导的角度审一遍。

## 直接发给 AI

复制 [总提示词](skills/year-end-review/references/workflow.md) 发给 AI，就能从第一步开始。想单独用某一步，可以复制 [四条独立提示词](PROMPTS.md) 里的对应内容。

有本地文件读写能力的 AI 可以从多个位置归集资料，自动新建年度文件夹。普通聊天可以上传文件或粘贴材料，由 AI 输出工作清单。

## 安装为 Codex Skill

在终端中运行以下命令。需要 Git 和 Node.js 22.20 或更新版本。

```bash
npx --yes skills add https://github.com/itslezhi/year-end-review --skill year-end-review --agent codex --global --yes
```

安装好后，在 Codex 聊天里发：

```text
$year-end-review 帮我写今年的年终总结。先把散落的工作资料找出来，归集到一个新文件夹，再带我完成总结。
```

Skill 会查看你上传的材料、当前工作区和可访问的位置，创建 `年终总结资料-YYYY`，把副本、来源索引和全年工作清单放到一起。如果你知道资料分散在哪儿，可以直接说「周报在桌面，项目材料在文稿里」，也可以边整理边补传。

### 使用公司模板

把模板作为附件加到同一条消息，也可以稍后补传。告诉 Codex「请按我上传的公司模板写」。Skill 会沿用模板的栏目、顺序和填写要求，把 STAR 案例写进对应栏目。
