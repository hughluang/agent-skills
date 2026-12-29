# agent-skills

六个 [Agent Skills](https://agentskills.io/specification)。

| Skill | 结果 |
| --- | --- |
| `owned-outcome` | 已定稿的意图变成主会话亲自验收、并留下记录的集成结果。主会话规划、把关、记录；子代理调研、实现、审查。 |
| `review-substance` | 变更里每个留下的单元都持有真实决策或变换；空心实现直接在代码里收拢。 |
| `grill-on-prototype` | 未决决策画在一页 HTML 上（实现骨架和逻辑关系），每轮更新这页图，用户确认后再写 spec。 |
| `verify-then-structure` | 先独立核实每条主张，再列出真正要解决的问题；方案收口的是不变量，而不是把当前表象压回去。 |
| `biztest` | 在隔离环境中按实际业务角色办完一件事，直到结果被使用，找出测试脚本容易替用户做好、跳过或假定成功的步骤。 |
| `web-research` | 把网上调研做成带出处、可核对的研究报告。 |

`owned-outcome` 的审查步骤使用 `review-substance`，两个一起装。`grill-on-prototype` 单独装，另外需要 research 和 grilling 两个技能。`verify-then-structure`、`biztest` 和 `web-research` 各自单独装。

## 安装

```bash
npx skills add hughluang/agent-skills --skill owned-outcome --skill review-substance
npx skills add hughluang/agent-skills --skill grill-on-prototype
npx skills add hughluang/agent-skills --skill verify-then-structure
npx skills add hughluang/agent-skills --skill biztest
npx skills add hughluang/agent-skills --skill web-research
```

```bash
gh skill install hughluang/agent-skills owned-outcome
gh skill install hughluang/agent-skills review-substance
gh skill install hughluang/agent-skills grill-on-prototype
gh skill install hughluang/agent-skills verify-then-structure
gh skill install hughluang/agent-skills biztest
gh skill install hughluang/agent-skills web-research
```

`owned-outcome` 需要能派子代理、向用户提问、使用 git 的宿主，并且只在被点名时启用。`grill-on-prototype` 需要能派子代理、打开浏览器的宿主，并且只在被点名时启用。`verify-then-structure` 只在被点名时启用。`biztest` 需要能在隔离环境中操作运行中的产品，并且只在被点名时启用。`web-research` 只在被点名时启用。

## 许可证

MIT
