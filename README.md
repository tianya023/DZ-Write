# DZ-Write

把一个题目、一段生活素材或一篇草稿写成中文散文、人物小品、叙事短文或文化随笔。比如，同样写父亲修伞，你可以让它写一篇虚构的人物小品，也可以只把你亲历的三件事理顺，保留家里人说话的味道。

**在 Codex 中用 `$DZ-Write` 调用。**

## 第一次使用

**1. 安装到 Codex。** 在装有 Git 的 macOS 或 Linux 终端运行以下命令。示例使用默认的 Codex 用户技能目录；若自行配置过 `CODEX_HOME`，请使用该目录下的 `skills` 文件夹。

```sh
mkdir -p ~/.codex/skills
git clone https://github.com/tianya023/DZ-Write.git ~/.codex/skills/DZ-Write
```

Windows 用户可在 PowerShell 中运行：

```powershell
$skillsDir = Join-Path $HOME '.codex/skills'
New-Item -ItemType Directory -Force $skillsDir | Out-Null
git clone https://github.com/tianya023/DZ-Write.git (Join-Path $skillsDir 'DZ-Write')
```

也可以点击仓库上方的 **Code → Download ZIP**。解压后把含有 `SKILL.md` 的那一层文件夹改名为 `DZ-Write`，放入 Codex 用户技能目录，连同里面的 `agents` 和 `references` 一起保留。

**2. 新开一个 Codex 对话，试写第一篇。** 可以整句复制：

> 用 $DZ-Write 写一篇约 600 字的中文散文，题目自拟。写一位每天收摊前都给最后一把葱称重的摊主。允许虚构，用第一人称，语气轻松，只给标题和正文。

**3. 在同一对话里改第二稿。** 指出你想动的段落和想保留的细节，比只说“更生动一点”更容易得到合意的稿子。

> 保留称葱的动作和摊主的原话。把前两段并成一段，删掉末尾解释人物性格的句子，停在收秤的那一刻。

## 按你手里的材料选择写法

| 你手里有什么 | 可以怎样开口 |
| --- | --- |
| 只有题目 | “写给普通读者，约 500 字，可以虚构，结尾留在一个动作上。” |
| 一段亲历 | “只用以下事实，以我的口吻写；记不清的对话改用转述。” |
| 一篇初稿 | “只润色第三段，保留称谓、原话和事情的顺序。先给改稿，再说明两处取舍。” |
| 半篇文章 | “从最后一句接下去，沿用我的视角和语速，再写两段，只给续文。” |
| 一个想讨论的现象 | “先给两种切入角度，各配一个可观察的细节。我选定后再写正文。” |

[查看四组「提示词 → 示范稿 → 修改思路」](docs/examples.md) · [阅读选篇观察与写作手法](references/craft.md)

## 安装后常见问题

- **已安装旧版。** 用 Git 安装的用户可在原安装目录运行 `git pull --ff-only`，并在目标目录尚不存在时将文件夹更名为 `DZ-Write`。新开对话后使用 `$DZ-Write`。
- **导入工具提示名称必须小写。** 本项目保留 `DZ-Write` 的精确大小写。本机 Codex 已验证可发现该名称，严格要求全小写的校验器会提示命名错误。
- **输入名称时找不到技能。** 检查实际入口是否为 `~/.codex/skills/DZ-Write/SKILL.md`，尤其留意 ZIP 解压时多套了一层目录。使用调用名 `$DZ-Write`，然后新开对话。
- **安装时提示目标目录已存在。** 如果之前通过 Git 克隆安装，可用 `git -C ~/.codex/skills/DZ-Write remote -v` 核对来源，确认是本仓库后运行 `git -C ~/.codex/skills/DZ-Write pull --ff-only` 更新。手动安装的副本如有个人修改，请先备份再更新。
- **需要上传《读者》PDF 吗？** 日常写作只需题目、素材或草稿。仓库已经包含提炼出的写作手法，原始刊物无需随技能安装。
- **想了解它如何处理纪实素材？** 技能会保留已提供的事实和叙述立场。可以明确指定哪些句子要原样留下、哪些细节记不清。完整规则见[技能说明](SKILL.md)。
