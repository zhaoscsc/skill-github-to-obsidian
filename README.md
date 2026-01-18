# GitHub to Obsidian

一个 Claude Code Skill，用于将 GitHub 页面内容保存到 Obsidian 笔记库。

## 功能特点

- 自动读取 GitHub 页面内容（项目 README、文档等）
- 提取关键信息并优化格式
- 支持 Obsidian Markdown 格式（YAML frontmatter、callouts、wiki links）
- 可保存 X/Twitter 帖子

## 使用场景

当你需要将 GitHub 上的项目文档、README、Wiki 等内容保存到你的 Obsidian 笔记库时使用。

## 使用示例

- "保存这个 GitHub 项目到 Obsidian: https://github.com/xxx/xxx"
- "把这个项目的 README 保存到我的笔记库"

## 安装方法

1. 确保你已安装 Claude Code
2. 将此文件夹复制到你的 Claude Code skills 目录：
   ```bash
   cp -r skill-github-to-obsidian ~/.claude/skills/github-to-obsidian
   ```

## 文件结构

```
github-to-obsidian/
├── SKILL.md          # Skill 主文件，包含完整的使用说明
└── README.md         # 本文件
```

## 配置

在 SKILL.md 中可以自定义：

- **Obsidian vault 路径**: 默认保存到 `/Users/你的用户名/Documents/mywl`
- **Claude Code skills 路径**: `~/.claude/skills/`

## 格式化特性

保存的笔记会自动优化为 Obsidian 友好格式：

- YAML frontmatter（包含 tags、aliases、url、创建/修改时间）
- 多级标题结构
- Obsidian callouts（提示、警告、信息等）
- Wiki links 和外部链接
- 表格整理结构化数据

## 相关资源

- [Obsidian 官方文档](https://help.obsidian.md)
- [Claude Code 文档](https://docs.claude.com)

## 许可证

MIT
