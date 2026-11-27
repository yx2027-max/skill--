# make-knowledge-cards

## 1. 项目解决什么问题

读完一篇文章后，哪些内容值得记住，又该怎样自测？这个 Codex 技能把文章整理成一组可单独复习的知识卡片，省去手工划重点、合并重复段落和编写复习题的工作。

## 2. 主要功能

- 接受两种输入：直接粘贴的正文，或可读取的本地 Markdown、TXT 文件。
- 按文章要回答的问题筛选重点，合并同义表述。通常生成 5～8 张卡片，每张只讲一个知识点。原文只支持 1～4 张时按实际数量输出；没有可提炼的知识点时会请你补充正文。
- 每张卡包含标题、核心知识、简明解释，以及一个原文中的例子。原文缺少合适例子时，改用一道能从卡片内容回答的自测题。结论保留原文的适用条件和不确定性。
- 在 Codex 对话中直接返回 Markdown。当前版本不支持网页抓取、PDF 解析、Anki 导出或图形界面。

## 3. 安装方法

如果只在本项目中使用，可直接按下一节的路径调用。若想在其他项目中通过 `$make-knowledge-cards` 调用，请把整个 [make-knowledge-cards 技能目录](skills/make-knowledge-cards/) 复制到个人 Codex 技能目录，然后重启 Codex。

在 Windows 上，从本项目根目录打开 PowerShell，执行：

```powershell
$codexDir = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $HOME '.codex' }
$skillsDir = Join-Path $codexDir 'skills'
New-Item -ItemType Directory -Force -Path $skillsDir | Out-Null
Copy-Item -LiteralPath './skills/make-knowledge-cards' -Destination $skillsDir -Recurse
```

## 4. 使用方法

**读取本地文件**　在 Codex 中打开本项目，把下面的示例路径换成自己的 Markdown 或 TXT 文件路径：

```text
请按 skills/make-knowledge-cards/SKILL.md，把 ./notes/reading.md 做成知识卡片。
```

**粘贴正文**　安装技能后，在 Codex 对话中输入 `请用 $make-knowledge-cards 把下面的文章做成知识卡片。`，另起一行粘贴全文并发送。在本项目中也可以用上面的技能路径代替技能名。

## 5. 输入输出示例

**输入**

> 请用 $make-knowledge-cards 把下面这段文字做成知识卡片。
>
> 这份目录按作者姓氏排列。同一位作者的书放在一起；找书时，先看作者姓氏所在的位置。

**输出**（这段文字只支持一个独立知识点）

### 1. 按作者姓氏查目录

- **核心知识**　这份目录按作者姓氏排列。
- **简明解释**　同一位作者的书集中在一起，查找时可以先定位作者的姓氏。
- **自测问题**　在这份目录中查找一本书，先看什么？
