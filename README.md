# Product Teardown Practice

一个 [Cursor](https://cursor.com) Agent Skill，用于通过拆解真实产品来训练产品设计能力。

## 它是什么

一套结构化的产品拆解练习流程。你选一个真实产品的功能，先自己设计，再让 AI 审查你的盲区，最后对照真实产品提炼通用模式。

每次练习约 30 分钟，六个阶段：

```
选题 → 自主设计 → AI 审查 → 追问深挖 → 对照真实产品 → 提炼模式
```

## 为什么有效

产品设计的穷举能力不是天赋，而是模式积累。通过反复拆解，你会积累一个「模式库」——下次设计新功能时，这些模式会变成直觉。

核心方法来自「状态-动作穷举」和「七问清单」：

| # | 问题 | 能抓住什么 |
|---|------|-----------|
| 1 | 空了呢？ | 空状态设计、引导流程 |
| 2 | 多了呢？ | 初始设置之后的添加/创建入口 |
| 3 | 错了呢？ | 错误状态、重试流程 |
| 4 | 反悔了呢？ | 删除确认、撤销、编辑 |
| 5 | 又来了呢？ | 幂等性、冲突处理 |
| 6 | 别人呢？ | 可见性、访问控制 |
| 7 | 很久以后呢？ | 过期、失效、版本迁移 |

## 安装

```bash
# 个人级（所有项目可用）
mkdir -p ~/.cursor/skills/product-teardown-practice
cp SKILL.md ~/.cursor/skills/product-teardown-practice/

# 或项目级
mkdir -p .cursor/skills/product-teardown-practice
cp SKILL.md .cursor/skills/product-teardown-practice/
```

## 使用

在 Cursor 中说：

- "拆产品"
- "我想练一下产品设计"
- "拆个功能"

AI 会引导你完成完整的六阶段练习。

## 配套 Skill

建议搭配 [product-completeness-skill](https://github.com/luoziyan100/product-completeness-skill) 使用——拆产品练习训练穷举能力，完备性审查用在真实工作中。

## License

MIT
