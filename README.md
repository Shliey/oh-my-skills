# Oh My Skills

按任务选择技能。每项都能单独安装，也可以直接把完整 Markdown 交给聊天 Agent。

[快速上手](#快速上手) · [安装到 Codex](#安装到-codex) · [使用场景](#使用场景) · [验证与反馈](#验证与反馈)

| 技能 | 适合什么时候用 | 可得到的结果 |
| --- | --- | --- |
| [Evidence-driven Delivery](skills/evidence-driven-delivery/SKILL.md) | 实现改动、修订文档或核对已有成果 | 可用产物、实际核验结果和待确认事项 |
| [Paper Tutor](skills/paper-tutor/SKILL.md) | 读懂一篇论文，补前置知识 | 前作对照、逐句批注、机制追踪和自测 |
| [Literature Survey](skills/literature-survey/SKILL.md) | 梳理一个方向，选择基线 | 检索记录、技术谱系、可比性矩阵和待验证问题 |
| [Research Workflow](skills/research-workflow/SKILL.md) | 组织复现、实验或组会 | 实验契约、结果判定或汇报材料 |

技能各由一份 Markdown 构成，无额外运行时依赖。读取文件、运行测试和生成成品取决于当前 Agent 可用的工具。

## 快速上手

**直接在聊天中试用。** 打开上表中任意一份 `SKILL.md`，复制全文到同一个会话，再附上材料和任务。在其他 Agent 中可以直接使用下面示例的任务描述。

**已经装到 Codex。** 在对话里输入技能名和任务，按需附上仓库、文档或论文。

```text
$evidence-driven-delivery 根据我提供的会议笔记写一份可直接复制的通知，核对时间和负责人，把待补信息单独列出。
```

```text
$paper-tutor trace 根据我附上的论文，沿一条输入解释图 2 的每个数据箭头、各阶段的张量形状和证据缺口。
```

## 安装到 Codex

以下命令适用于 Windows PowerShell。先在想保存仓库的父目录运行：

```powershell
git clone https://github.com/Shliey/oh-my-skills.git
cd oh-my-skills
```

在仓库根目录运行下面的命令。默认安装全部技能。只需要一项时，把 `$selectedSkills` 改成对应的单项数组，例如 `@('paper-tutor')`。

```powershell
$selectedSkills = @('evidence-driven-delivery', 'paper-tutor', 'literature-survey', 'research-workflow')
$skillsRoot = if ($env:CODEX_HOME) {
    Join-Path $env:CODEX_HOME 'skills'
} else {
    Join-Path $HOME '.codex/skills'
}

foreach ($name in $selectedSkills) {
    $source = Join-Path '.\skills' $name
    $target = Join-Path $skillsRoot $name
    if (!(Test-Path -LiteralPath (Join-Path $source 'SKILL.md') -PathType Leaf)) {
        throw "找不到技能，请从 oh-my-skills 仓库根目录运行：$name"
    }
    if (Test-Path -LiteralPath $target) {
        throw "已安装同名技能，请先检查并备份：$target"
    }
}

New-Item -ItemType Directory -Path $skillsRoot -Force -ErrorAction Stop | Out-Null
foreach ($name in $selectedSkills) {
    Copy-Item -LiteralPath (Join-Path '.\skills' $name) `
        -Destination (Join-Path $skillsRoot $name) -Recurse -ErrorAction Stop
}
```

安装后打开一个新的 Codex 会话。更新已安装的同名技能时，先把旧目录备份到技能搜索目录之外，再运行安装。支持技能目录的其他 Agent 可以按其安装方式复制对应技能目录。

## 使用场景

### Evidence-driven Delivery

给出目标、可用材料和希望确认的结果。要完成改动时，可以说「修复这个函数，保持现有接口，并用已有用例验证」。只想让 Agent 找问题时，可以说「只评审这份改动，指出最重要的问题和依据」。想自己做时，可以要求「只给下一步提示和检查方法」。

交付时会说明产物、实际做过的检查和剩余缺口。纯聊天可以完成文本交付和依据核对。涉及测试、运行或远端发布时，实际结论取决于当前工具和权限。

### 从一篇论文到研究项目

原 `deep-paper-reading` 已拆为三个独立入口。升级前将旧目录移到技能搜索路径之外，旧调用名不再注册。只读一篇装 Paper Tutor 即可。

~~~text
$paper-tutor tutor 我第一次接触这个方向。先用同一个例子讲清以前的方法，再带我读图 2。
$literature-survey 比较附件中各路线的训练数据和评测条件，列出不能直接比较的结果。
$research-workflow 根据选定基线起草实验契约，先不运行。
$research-workflow report 用这份实验记录准备组会汇报，单独保存私人讲稿。
~~~

Paper Tutor 默认 `full`，文件环境交付离线双栏 HTML，聊天用 Markdown。用 `tutor` 互动学习，`history` 追溯前作，`prerequisite` 补课，`compare` 对照新旧方法。也支持 `overview`、`story`、`module`、`trace` 和 `evidence`。单篇汇报使用 Research Workflow 的 `presentation` 或 `report`。

三者可通过版本、证据位置和待核实项衔接。提供上一步的材料即可继续，生成读本不会自动启动训练。

## 验证与反馈

提交修改前运行 `git diff --check`。如果本机已有 `skill-creator` 的校验器，可以从仓库根目录检查全部技能的元数据。按本机实际安装路径调整校验器位置。

```powershell
$validator = Join-Path $HOME '.codex/skills/.system/skill-creator/scripts/quick_validate.py'
python -X utf8 -B $validator .\skills\evidence-driven-delivery
python -X utf8 -B $validator ./skills/paper-tutor
python -X utf8 -B $validator ./skills/literature-survey
python -X utf8 -B $validator ./skills/research-workflow
```

修改技能指令时，用一个代表性任务检查实际输出。反馈时附上所用技能、最小可共享示例、预期和实际结果。
