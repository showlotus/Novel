# Novel

基于 Claude Code 的中文长篇小说创作工作区。

## 当前作品

| 作品 | 进度 | 简介 |
|------|------|------|
| [我的葬礼](./我的葬礼.md) | 连载中 | 程序员陆辰死在异地的出租屋里，然后看到了自己的葬礼。 |

## 项目结构

```
Novel/
├── README.md               # 项目说明
├── *.md                    # 各小说正文（每部一个文件）
├── .claude/                # Claude Code 配置
│   ├── settings.json
│   └── skills/
│       └── chinese-novelist/   # 小说创作辅助技能
└── skills-lock.json        # 技能版本锁定
```

## 创作工具

使用 [Claude Code](https://claude.ai/code) + **chinese-novelist** 技能辅助创作，支持：

- 多种题材（悬疑/言情/奇幻/科幻/历史等）
- 10-50 章长篇创作
- 每章 3000-5000 字，章节结尾设置悬念钩子
- 深度润色，确保文字自然流畅
- 分阶段流程：设定 QA → 大纲规划 → 逐章写作 → 质量校验

## 阅读方式

用支持 Markdown 预览的编辑器（VS Code、Typora、Obsidian 等）打开对应 `.md` 文件即可获得最佳阅读体验。

## 许可

个人创作，保留所有权利。
