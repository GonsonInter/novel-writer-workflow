# Novel Writer Workflow

一套用于小说写作的 Claude Code / Agent Skills，按"两大阶段 · 五个子 skill"组织，覆盖从构思到定稿的完整流程。

实战验证过：用这套流程完成了一部约 13 万字的长篇小说定稿。

## 安装

```bash
# Claude Code
/plugin marketplace add GonsonInter/novel-writer-workflow
/plugin install novel-writer-workflow

# 或者直接 clone 放到 ~/.claude/skills/
git clone https://github.com/GonsonInter/novel-writer-workflow.git
cp -r novel-writer-workflow/skills/* ~/.claude/skills/
```

## 六个 Skill 的关系

```
novel-writer-workflow-guide      [Phase 路由器]
├── Phase 1 · 构思
│   └── novel-ideation          [主题 / 人物 / 世界观 / 读者 / 核心冲突]
│
└── Phase 2 · 执行
    ├── novel-framework         [大纲 / 钩子矩阵 / 人物卡 / 世界观 / 任务分解]
    ├── novel-chapter-sop       [场景级 8 步 SOP + 两轮独立 agent review]
    ├── novel-consistency-guards [硬约束脚本 + 跨章四表 + 钩子/正文核对]
    └── novel-finalization      [多轮 review + P0/P1/P2 分级 + 最小改动 + git 分批]
```

**路由**：`novel-writer-workflow-guide` 是主入口，它不写内容，只根据你当前所处阶段激活对应的子 skill。

**横向关系**：
- `novel-chapter-sop` 写每个场景时会主动引用 `novel-consistency-guards` 做机械扫描
- `novel-finalization` 收口时再调一次 `novel-consistency-guards` 做全书扫描
- `novel-ideation` 的 constitution 是所有后续 skill 的硬红线来源

## 核心方法论

### 两大阶段

1. **构思阶段**：和你讨论主题、人物、世界观，产出 `宪法.md` + `specify` + `clarify`
2. **执行阶段**：搭框架 → 写单章 → 跨章一致性扫描 → 收口定稿

### 七步对应

| 七步命令 | 对应 skill | 阶段 |
|---|---|---|
| /constitution | novel-ideation | Phase 1 |
| /specify | novel-ideation | Phase 1 |
| /clarify | novel-ideation | Phase 1 |
| /plan | novel-framework | Phase 2 |
| /tasks | novel-framework | Phase 2 |
| /write | novel-chapter-sop + novel-consistency-guards | Phase 2 |
| /analyze | novel-finalization + novel-consistency-guards | Phase 2 |

### 关键设计

**1. 单位是场景（Scene），不是章（Chapter）**

一章可能含 2-4 个场景。按场景走 SOP 能更早 catch 问题。

**2. 每个场景至少 2 轮独立 agent review，改到 0 P0 + 0 P1**

- 第一轮并行派两个 agent（逻辑审 + 风格审）
- 第二轮用**全新实例** agent 做终审
- 如果本地有外部 review 工具（codex 等），第二轮优先用外部（独立视角最强）

**3. 硬约束 + 脚本化机械扫描**

把"姓氏锁 / 引号类型 / 破折号上限 / markdown bold 禁用 / meta 引用禁用"变成可扫描的脚本，每次写完立刻跑。

**4. 跨章一致性四表**

长篇最容易翻车的地方是跨章前后不一致。四张表维护：
- 道具链表（每件关键物件的状态变化）
- 时间锚表（每章时间戳 + 跨度）
- 术语表（同一概念全书统一叫法）
- 关键数字表（年龄/年份/比分/金额）

**5. P0 / P1 / P2 分级**

- P0（硬错误）：必改
- P1（明显影响阅读）：必改
- P2（风格 / 逻辑可改进）：择优改，改完必须重跑一轮 review

**6. 破折号 ≤ 7 是可测量的风格指标**

正文每章破折号 ≤ 7 个，脚本检查即可，不依赖"读起来顺不顺"这种主观判断。

## 不同规模项目

| 规模 | 推荐流程 |
|---|---|
| 短篇（1-3 万） | 只用 novel-ideation + novel-chapter-sop |
| 中篇（3-10 万） | 五个 skill 全用，framework 轻量化 |
| 长篇（10-30 万） | 五个 skill 全用，重点 consistency-guards + finalization |
| 超长连载（50 万+） | 循环流程：framework → 写 5-10 章 → 阶段性 finalization → 回 framework 调整 |

## 使用

进入项目目录后，直接说：

- "我想写一本 X 题材的小说" → 触发 `novel-ideation`
- "大方向定了，现在搭大纲" → 触发 `novel-framework`
- "开始写 Ch 1" → 触发 `novel-chapter-sop` + `novel-consistency-guards`
- "全书校一遍" / "准备定稿" → 触发 `novel-finalization`

主 skill `novel-writer-workflow-guide` 会听意图判阶段、激活对应子 skill、在阶段切换时做 checkpoint 确认前一阶段交付物齐全。

## License

MIT

## 贡献

欢迎 PR：
- 新增硬约束脚本检测项
- 补充其他题材（科幻/古风/悬疑）的范例
- 报告 skill 流程中的漏洞
