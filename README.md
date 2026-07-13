# Obsidian 自媒体工作台装修师

把 Obsidian 从一个“越记越乱的笔记仓库”，装修成真正能跑起来的自媒体内容生产工作台。

灵感丢进收件箱，素材进入素材库，选题一路推进到创作、发布和复盘。打开首页，你能立刻知道内容在哪里、下一步该做什么，而不是对着一排文件夹发呆。

这不是一套只能看的 Obsidian 模板。

它是一份可以交给 Codex、Claude Code 等本地 Agent 执行的 Skill：自动识别你的 Vault，先备份配置，再根据现有内容完成目录映射、首页装修、模板安装、配置合并和结果校验。

> 作者：司徒K · 公众号「司徒K」· [www.situking.com](https://www.situking.com)

## 它解决什么问题

很多人用 Obsidian 做内容，最后都会遇到几个熟悉的问题：

- 灵感、素材和半成品混在一起，记得越多，越难找到；
- 有文件夹，却没有一条清晰的内容生产流程；
- 首页只是链接目录，不像工作台，也看不出下一步该做什么；
- 下载了很多模板和插件，真正写作时还是不知道从哪里开始；
- 想让 AI 帮忙整理，又担心它覆盖旧笔记、乱改配置。

这个 Skill 做的事情很直接：把你的 Vault 组织成一条完整的内容流水线。

```text
灵感 → 素材 → 选题 → 创作 → 发布 → 复盘 → 沉淀
```

不是为了把 Obsidian 装修得花里胡哨，而是让它真的能承接每天的内容工作。

## 装修完成后，你会得到什么

- 一个全宽、可点击、适配不同屏幕宽度的可视化首页；
- 一套覆盖灵感、素材、选题、创作、发布和复盘的目录结构；
- 文章、素材、选题三类常用模板；
- 面向 Codex 等 Agent 的 `AGENTS.md` 协作规则；
- 自动配置好的模板目录、附件目录和新笔记入口；
- 修改前的 `.obsidian` 配置备份；
- 安装后的 JSON、内部链接、CSS 和关键文件校验。

默认工作区结构如下：

```text
00-首页/
01-收件箱/
02-素材库/
03-内容生产/
04-已发布/
05-运营复盘/
06-知识库/
07-项目/
模板/
附件/
```

如果你的 Vault 已经有成熟分类，Skill 会优先映射和合并，不会为了套模板再造一套重复目录。

## 这套工作台有什么不同

### 1. 不是空壳模板，而是一条内容流水线

内容状态被明确为：

```text
idea → research → drafting → editing → ready → published → reviewed
```

一条内容从冒出念头，到最终发布、复盘和沉淀，都有明确的位置和下一步动作。

### 2. 首页是真的工作台，不是一张截图

首页使用 HTML 卡片和 CSS snippet 构建，导航和内部链接可以直接点击。桌面端四列展开，窄屏自动切换成两列或单列，不会出现卡片被压成细长竖条的情况。

### 3. 先保护旧内容，再动手装修

Skill 会先盘点已有笔记和 Obsidian 配置，并创建带时间戳的配置备份。它不会删除笔记，不会覆盖已发布内容，也不会把你的现有 Vault 当成空白模板重装。

### 4. 能个性化，但不替你编故事

工作台可以替换成你的名字、内容定位、博客、发布平台和视觉偏好。如果缺少真实资料，它会标注待完善，不会虚构履历、数据或个人介绍。

### 5. 默认克制使用插件

基础工作台优先依靠 Obsidian 核心能力完成。Dataview 等第三方插件只有在你允许后才会安装；没有插件支撑时，也不会拿假数字冒充动态统计。

## 安装方式

### 方式一：安装 `.skill` 文件

下载仓库根目录中的：

[situk-obsidian-creator-workbench.skill](https://github.com/situker/situk-obsidian-creator-workbench/raw/main/situk-obsidian-creator-workbench.skill)

将它安装到支持 Skill 的 Agent 中，重新启动 Agent，然后告诉它：

```text
帮我把这个 Obsidian Vault 装修成自媒体工作台。
```

### 方式二：复制源码文件夹

克隆或下载本仓库，把整个 `situk-obsidian-creator-workbench` 文件夹复制到 Agent 的 skills 目录。

例如：

```text
~/.codex/skills/
~/.claude/skills/
```

重新启动 Agent 后，使用同样的指令即可。

### 没有 Skill 环境怎么办

打开 [`references/standalone-prompt.md`](references/standalone-prompt.md)，复制其中的完整 Prompt，交给能够操作本地文件的 Codex、Claude Code、Cursor 或同类 Agent。

独立 Prompt 保留了核心工作流，但资产复用和自动校验能力会弱一些。

## 推荐用法

最省事的说法只有一句：

```text
帮我把这个 Obsidian Vault 装修成自媒体工作台。
```

如果你希望结果更贴近自己，可以同时提供：

```text
Vault 路径：D:\\你的Vault
显示名称：你的名字
身份定位：一句话介绍自己
博客或主页：https://example.com
发布平台：公众号、小红书、微博、X、博客
视觉偏好：深蓝夜色 / 暖金 / 极光 / 参考截图
```

如果没有提供完整资料，Agent 会先从上下文和本机环境中判断；只有缺失信息会实质影响结果时，才会向你确认。

## 安全边界

这个 Skill 默认遵守几条底线：

- 不删除用户笔记；
- 不清空或粗暴覆盖已有目录；
- 不覆盖已发布内容；
- 修改 Obsidian 配置前先备份；
- 合并配置时尽量保留原有键值；
- 不把隐私、登录状态或本地敏感信息写进首页；
- 不伪造统计数据、个人资料或按钮功能；
- 安装第三方插件前先取得同意。

说到底，好看的工作台可以重做，积累多年的内容不行。

## 仓库结构

```text
situk-obsidian-creator-workbench/
├─ SKILL.md                         # Skill 主流程与执行规范
├─ README.md                        # 项目说明
├─ situk-obsidian-creator-workbench.skill
├─ assets/
│  └─ vault/                        # 首页、模板和 Obsidian 配置资产
├─ references/
│  └─ standalone-prompt.md          # 无 Skill 环境使用的通用 Prompt
└─ evals/
   └─ evals.json                    # Skill 测试用例
```

## 使用提醒

- 建议先关闭正在编辑该 Vault 的其他程序，减少配置冲突；
- 安装完成后，在 Obsidian 中按 `Ctrl+R` 刷新；
- 切换到阅读视图，查看完整首页效果；
- 如果同时发现多个 Vault，请确认 Agent 选择的是正确目录；
- 首次使用后，建议检查首页里的个人资料、平台链接和内容定位。

## 灵感与致谢

这套 Obsidian 自媒体工作台的最初灵感，来自小红书博主 **Big喷菇** 分享的自媒体工作台方案。她把选题、草稿、作品和数据装进同一个 Obsidian 仓库的思路，让我看见了一个很具体、也很值得复刻的内容生产场景。

也特别感谢 **小鹅** 把这条信息分享给我，让我有机会沿着这个思路继续拆解、实现并整理成一套可复用的 Skill。小鹅的公众号是 **「鹅的碎碎念」**。

在这里认真向两位说一声谢谢。

## 反馈与改进

如果你在不同主题、屏幕尺寸或已有大型 Vault 中遇到布局和兼容问题，欢迎提交 [Issue](https://github.com/situker/situk-obsidian-creator-workbench/issues)。

如果这个工作台对你有用，也欢迎点一个 Star。

## 作者与署名

- 作者：司徒K
- 公众号：司徒K
- 主页：[www.situking.com](https://www.situking.com)

转载、修改或二次分发时，请保留作者署名及本仓库链接。
