# 方寸台 Skills

把班级群里改了两次的作业理成一张清单，给孩子做跟读卡，或查清这个月家里多花的 520 元去了哪里。五个开源 Agent Skills 可以单独安装，直接处理你贴出的材料。接上方寸台 MCP 1.9.0 后，还能和手机共用今日学习、记账本和记事本。

[English](README.en.md) · [桌面助手安装教程](https://www.fangcuntai.com/posts/desktop-assistant-mcp/) · [MCP on npm](https://www.npmjs.com/package/@fangcuntai/fangcuntai-mcp)

## 试一条班级群消息

装好「今日学习」后，复制这段话就能试，无需方寸台账号。

> 用 $fangcuntai-study 整理下面的通知，只给我清单。12 月 8 日老师说：数学练习册第 14 页，今晚家长签字。更正一下，是第 15 页。8 日到 10 日把 Unit 3 一共读三遍，10 日交一段录音。

| 日期 | 作业 | 要交什么 |
|---|---|---|
| 12 月 8 日 | 数学练习册第 15 页 | 当晚家长签字 |
| 12 月 8–10 日 | Unit 3，三天合计读三遍 | 10 日交一段录音 |

接上 MCP 后可以接着说「这是 2026 年的通知，查一下小禾的合集，已经有的跳过。给英语那条附上 `英语/Unit3.mp3`，保存前给我看。」

## 挑一个场景

| Skill | 可以直接这样问 |
|---|---|
| [今日学习](skills/fangcuntai-study/SKILL.md) | 这周有几项作业？同一项跨三天只算一次，列出要带的材料。 |
| [课文跟读](skills/fangcuntai-reading/SKILL.md) | 把 Unit 3 的音频做成逐句跟读卡。先查已有转写和译文，缺的先告诉我。 |
| [开销复盘](skills/fangcuntai-spending/SKILL.md) | 上月餐饮 1200、交通 300。本月餐饮 980、交通 360、眼镜 680。怎么吃得省了，反而多花了？ |
| [记账与对账](skills/fangcuntai-bookkeeping/SKILL.md) | 这份微信账单和银行卡流水有重叠。按订单号查重，拿不准的单列。 |
| [家庭记事](skills/fangcuntai-notes/SKILL.md) | 把《装修约定》按房间分节，高亮交付日期，勾选已付定金的待办。先看修改预览。 |

## 安装

以下命令跟随 GitHub 的 `main` 分支。第一行列出技能，第二行将五个技能安装到当前用户的 Codex。

```bash
npx skills add curtis-go/fangcuntai-skills --list
npx skills add curtis-go/fangcuntai-skills --skill '*' --agent codex -g
```

Claude Code 用户可以只安装两个学习技能。

```bash
npx skills add curtis-go/fangcuntai-skills --skill fangcuntai-study fangcuntai-reading --agent claude-code -g
```

也可以把 `skills/` 下想用的完整子目录复制到客户端的技能目录，例如 `~/.agents/skills/`（Codex）或 `~/.claude/skills/`（Claude Code）。新开会话，按客户端的调用方式选择技能，或直接描述任务。

## 版本与更新

五个技能共用一个版本号，可以单独安装。每个正式版都有 [GitHub Release](https://github.com/curtis-go/fangcuntai-skills/releases)，[更新日志](CHANGELOG.md) 列出改动和连接手机所需的最低 MCP 版本。直接处理粘贴的材料无需 MCP。

| Skills 版本 | 连接手机所需的最低 MCP 版本 |
|---|---|
| `v1.0.0` | `1.9.0` |

要固定版本，在仓库名后加上标签。升级或回退时，换成目标标签再运行一次。把 `'*'` 换成 `fangcuntai-study` 就只安装今日学习。

```bash
npx skills add curtis-go/fangcuntai-skills@v1.0.0 --skill '*' --agent codex -g
```

如果按上面的 `main` 分支命令安装，可以检查并更新当前用户已安装的方寸台技能。手动复制的技能请重新复制完整目录。

```bash
npx skills check -g --source curtis-go/fangcuntai-skills
npx skills update -g --source curtis-go/fangcuntai-skills
```

## 连接手机上的方寸台

1. 准备 Node.js 18+ 和支持本地 MCP 的客户端。在方寸台 App 打开 **我的 → AI 配置 → 连接桌面助手**，选择家庭、勾选所需权限，生成令牌。旧令牌需要增加权限时请重新生成。
2. 在客户端本机配置中添加服务。使用 `mcpServers` 的客户端可合并下方条目，把占位符换成自己的令牌。Codex 用户可在 `~/.codex/config.toml` 的 `[mcp_servers.fangcuntai]` 中填写相同的 `command` 和 `args`，环境变量放在 `[mcp_servers.fangcuntai.env]`。令牌只填在本机配置里，别贴进聊天或提交到代码库。
3. 重启客户端，先问「列出当前家庭的学习合集，只查询」。已经接过旧版的用户可以在工具列表里查找 `list_study_collections`。

```json
{
  "mcpServers": {
    "fangcuntai": {
      "command": "npx",
      "args": ["-y", "@fangcuntai/fangcuntai-mcp@1.9.0"],
      "env": {
        "FANGCUNTAI_API": "https://api-service.fangcuntai.com",
        "FANGCUNTAI_TOKEN": "hm_at_REPLACE_ME"
      }
    }
  }
}
```

| 用途 | 生成令牌时勾选 |
|---|---|
| 查合集、任务、月历、已有识别结果 | 查询今日学习 |
| 新建任务或合集、上传学习附件 | 管理今日学习。查重、修改已有内容、识别和翻译再勾查询今日学习 |
| 查账、对账、分析 | 查明细勾查询账单，查汇总勾查看统计 |
| 记账、写记事、关联两者 | 按需勾记一笔 / 删除、写记事。关联时两项都要勾 |

**学习附件**　上传图片、音频、视频或 PDF 时，在 `env` 中添加 `"FANGCUNTAI_STUDY_DIR": "/Users/me/学习材料"`，改为专用目录的绝对路径。对话中只给目录内的相对路径，每个文件最大 50 MB。纯文字任务无需配置目录。合集和附件对有学习权限的家庭成员可见。

**操作确认**　助手直接展示改动，保存前只问你一次。图片识别、音频转写和参考翻译分别需要你确认。你可以随时在 App 中撤销桌面助手令牌。

## 参与改进

欢迎提交脱敏的使用场景、预期结果和实际差异。新增技能放在 `skills/<name>/SKILL.md`，让用户只安装这一个也能用。这个目录里的技能和示例采用 [MIT 许可](LICENSE)。
