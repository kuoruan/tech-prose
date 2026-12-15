**简体中文** | [English](README.en.md)

# Tech Prose

审阅、润色和起草技术文字的 agent skill。覆盖文档、代码注释与 docstring、界面与 CLI 文案、提交信息与 PR 描述、变更与发布说明及 AI 指令文件，中英文均可处理。

合规与安全要求优先：交付时不披露敏感信息，未经明确授权不改动源文件中的敏感值。

在此前提下，默认只改措辞，不动事实：数字、版本、限额、标识符、路径，以及 `必须`/`建议`/`允许` 这类规范强度逐字保留。结构调整只提建议，实际调整需明确要求。

## 安装

需要 Node.js 22.20 或更高版本。

```bash
npx skills add kuoruan/tech-prose           # 交互选择安装到哪些 agent
npx skills add kuoruan/tech-prose -g        # 全局安装，所有项目可用
npx skills add kuoruan/tech-prose --skill tech-prose -a claude-code
```

安装路径遵循 `skills` CLI 的约定：Claude Code 写入 `.claude/skills/`，Codex、Cursor、Pi 等写入 `.agents/skills/`；加 `-g` 则写入用户目录。其他 agent 的支持情况见 [skills CLI 的 agent 列表](https://github.com/vercel-labs/skills/blob/main/docs/agents.md)。

不安装也可以试用：

```bash
npx skills use kuoruan/tech-prose@tech-prose
```

## 怎么用

装好后直接提要求，交付形式由请求决定。

**审阅**：只读检查并列出问题，不修改或创建文件，也不执行文档中的命令。输出用 `路径:行号` 定位，包含问题、依据和建议。

```text
看看这份部署文档有没有问题，先别改。
```

**润色**：默认返回改写稿，不改文件；只有明确要求直接修改目标文件时，才写回目标文件并核对。无需改动或未能写入时，如实说明。

```text
润色一下这段安装说明，数字和版本别动。
```

**起草**：没有原文、要求写新正文时，返回正文和未解决的缺口，不自动写入文件。

```text
按现有代码给这个接口写一段 API 参考。
```

`SKILL.md` 的 `description` 将适用范围限定为用户明确要求审阅、润色、精简或起草技术文字；普通编码、调试和重构不在其内。是否自动触发取决于所用的 agent。

## 更新

```bash
npx skills check    # 查看是否有新版本
npx skills update   # 更新已安装的技能
```

## 解决什么问题

| 问题 | 这个技能的做法 |
| --- | --- |
| AI 腔：铺垫开场、“不是 X 而是 Y”、机械三项排比、空泛评价、夸大重要性 | 删掉不含信息的部分，或换成具体的事实与条件 |
| 改措辞时把语义关系改坏：条件范围、否定范围、因果、指代 | 改写前先确认这几项还在原处 |
| 事实漂移：数字、版本、`MUST`/`SHOULD` 强度、不确定性被悄悄改成确定 | 逐字保留；可选脚本标出需要人工复核的项 |
| 越界：把“太长”“精简”“易读”当成搬动章节的授权 | 只改措辞，结构问题列成建议 |

## 改写示例

下面是人工构造的示意文本，不是模型运行记录。缺陷集中在两句框架句和一处套壳表达，承载技术事实的句子没有改动。

原文：

> 接下来我们来看缓存失效策略。下面介绍相关配置。为了提升可靠性，我们建议对现有的失效策略进行优化：当 fallback 未配置时，缓存未命中会导致请求失败；只有在配置了 fallback 的情况下，服务才会降级。重试次数不能超过 3 次。

改写：

> 为了提升可靠性，我们建议优化现有的失效策略：当 fallback 未配置时，缓存未命中会导致请求失败；只有在配置了 fallback 的情况下，服务才会降级。重试次数不能超过 3 次。

删掉两句只介绍行文流程的框架句；`进行优化` 改为 `优化`，删掉套壳后原意不变。其余内容原样保留：目的、两个条件、“只有…才”的关系，以及 `不能超过 3 次` 的强度。

仓库内的可选检查脚本 `skills/tech-prose/scripts/check_rewrite.py` 对这对文本报 `RESULT: PASS`。`PASS` 只表示未触发检查项；例如交换两个操作的超时值可能仍会通过，需人工核对每个数值对应的对象。运行时使用 `--summary` 可隐藏匹配值和错误详情，省略该参数可能回显原文；涉及敏感信息时避免使用会回显原文的工具，必要时只检查脱敏副本并人工核对其余部分。

## 不做什么

- 不重构代码，不改公共 API 契约；精简注释不等于重构。
- 不擅自换语言。中英混排的文档，优化英文段落不等于把它译成中文。
- 不凭空补细节：异常类型、并发保证和边界行为须有用户材料、已核实的源码或文档作为依据，否则列为缺口。
- 不删限制、前提、例外和回滚说明。
- 重排章节、拆分或合并文档要你明确要求。

## 结构

```
skills/tech-prose/
├── SKILL.md                    入口：动作判定、保护边界、按需加载、自检
├── references/
│   ├── carriers/               载体规则：文档 / 注释 / 界面文案 / CLI 输出 / AI 指令 / 提交信息 / 变更与发布说明
│   ├── languages/              语言规则：中文 / 英文
│   └── tasks/structure.md      结构审查、起草与获准调整
└── scripts/check_rewrite.py    事实、规范强度、不确定性等 7 类需复核项的检查脚本
```

仓库根另有 `scripts/validate.py`、`tests/`、`evals/`、`.claude-plugin/` 与 `.github/workflows/`。

载体规则侧重写什么，语言规则侧重怎么写。`SKILL.md` 只放跨载体的判据，各载体文件只写差异。

## 开发

```bash
python3 scripts/validate.py                    # 校验 frontmatter、引用路径、绝对路径泄漏、脚本可编译
python3 skills/tech-prose/scripts/check_rewrite.py --summary original.md revised.md  # 可选：对比原文与改写稿
python3 -m unittest discover -s tests -v       # 两个检查脚本的回归测试
```

技能行为与触发的手动评测见 [evals/README.md](evals/README.md)。运行结果与案例分开记录；检查器测试通过不等于模型行为已验证，手动评测不进入 CI。

改版本号时，`SKILL.md` 的 `metadata.version` 与 `.claude-plugin/marketplace.json` 要一起改。

改动规则前先读 `skills/tech-prose/SKILL.md` 的“适用范围与修改权限”和“规则优先级与信息保护”，并保持 `references/` 内的路径相对 `SKILL.md`。CI 在每次 push 和 PR 上运行 `scripts/validate.py` 与 `tests/` 中的回归测试。

## License

MIT
