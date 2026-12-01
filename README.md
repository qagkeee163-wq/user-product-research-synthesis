# 用户到产品调研 · 积分（Claude Skill）

把逐条罗列的微分（房型、车型等载体 × 用户画像 × 需求）按分类层级合并提炼，输出用户画像、需求分析、场景需求、综合分析的汇总表，看清“哪类用户、在什么场景、需要什么产品”。

输入来自配套的微分 skill：[user-product-research-breakdown](https://github.com/qagkeee163-wq/user-product-research-breakdown)。

## 流程

```
0 读材料、定口径 → 1 映射与合并 → 2 每类写四块（画像 / 需求 / 场景 / 综合分析）+ 横向对比 → 3 数据核实 → 4 输出汇总表
```

**核心原则**
- 以用户最新的分类为准；可以提出建议，但确认后才用。
- 写共性、不重复细节；类别之间不重叠，每个类别完整写出。
- 保有量和收入用权威来源核实，合计约 100%，与原值不符时说明并给出修正建议。
- 性能用相对说法，价格落到入门 / 中档 / 中高档 / 高档。

## 文件

| 文件 | 内容 |
|---|---|
| [SKILL.md](SKILL.md) | 通用步骤和写法 |
| [references/home.md](references/home.md) | 家用：按覆盖面积和区域信号分级、主表列、数据核实要点（已实践） |
| [references/vehicle.md](references/vehicle.md) | 车载：按覆盖规模和信号档分级、车队单列（建议做法，首次使用时先确认层级） |

## 安装

- **Claude Code**：把整个仓库文件夹复制到 `~/.claude/skills/`（个人）或项目的 `.claude/skills/`，文件夹名保持 `user-product-research-synthesis`。
- **Claude.ai**：把仓库文件夹打包成 zip，在设置里的 Skills 页面上传。

## 使用示例

- “用积分方法，把住宅微分表按覆盖面积和区域信号合并。”
- “用积分方法，把车载微分表按覆盖规模和信号档合并。”
