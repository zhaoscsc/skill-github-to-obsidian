# GitHub to Obsidian

将 GitHub 页面内容保存到 Obsidian 笔记库的 Skill。

## 使用场景

当你需要将 GitHub 上的项目文档、README、Wiki 等内容保存到你的 Obsidian 笔记库时使用。

## 触发方式

用户提供 GitHub 网址时，自动触发此 Skill。

示例：
- "把这个 GitHub 页面保存到 Obsidian: https://github.com/xxx/xxx"
- "保存这个项目到我的笔记库: https://github.com/..."
- "帮我整理这个 GitHub 项目的文档"

## 配置

- **Obsidian vault 路径**: `/Users/zhaoyue/Documents/mywl`
- **Claude Code skills 路径**: `~/.claude/skills/`

## 工作流程

### 第一步：读取和整理内容

1. 使用 webReader 工具读取 GitHub 页面内容
2. 提取关键信息：项目名称、描述、主要功能、安装步骤、使用方法等
3. 保存到用户的 Obsidian 笔记库 `/Users/zhaoyue/Documents/mywl/`
4. 文件名使用项目名称，如：`{项目名称}.md`

### 第二步：格式优化

按照以下 Obsidian Markdown 格式要求优化内容：

#### Frontmatter（属性）

在每个笔记开头添加 YAML frontmatter，包含源 URL：

```yaml
---
tags: []
aliases: []
url: https://github.com/xxx/xxx
创建时间: YYYY-MM-DD
修改时间: YYYY-MM-DD
---
```

> [!IMPORTANT] Frontmatter 要求
> - `tags` 字段必须保持为空数组 `tags: []`，不要添加任何内容
> - 添加 `创建时间` 和 `修改时间` 字段

#### 格式要求

1. **多级标题**：在适当位置设置多级标题（#、##、###）

2. **无分割线**：文段之间不要用 `---` 分割（frontmatter 除外）

3. **图片链接处理**：
   - 将 URL 编码的图片链接（如 %3A %2F）转换为标准格式
   - 移除冗余的链接格式 (url) 部分
   - 所有图片使用标准 markdown 语法：`![alt](url)`

4. **内部/外部链接**：
   - **内部链接**（引用 vault 中的其他笔记）：使用 Obsidian wiki link 语法 `[[文件名]]`
   - **外部链接**：使用标准 markdown 链接 `[文本](url)`

   ```markdown
   - [[Claude skill：x-to-obsidian 操作指南]]
   - [[AI Agent-browser 操作指南]]
   - [Obsidian 官方文档](https://help.obsidian.md)
   ```

5. **表格和 Callout**：
   - 在合适位置使用表格整理结构化数据
   - 使用 Obsidian Callout 样式突出重要信息

#### Callout 语法示例

```markdown
> [!INFO] 信息标题
> 信息内容

> [!TIP] 提示
> 提示内容

> [!WARNING] 警告
> 警告内容

> [!CAUTION] 注意
> 注意内容

> [!SUCCESS] 成功
> 成功内容

> [!EXAMPLE] 示例
> 示例内容
```

#### Callout 类型

- `[!INFO]` - 信息
- `[!TIP]` - 提示
- `[!WARNING]` - 警告
- `[!CAUTION]` - 注意
- `[!NOTE]` - 笔记
- `[!EXAMPLE]` - 示例
- `[!QUOTE]` - 引用
- `[!SUCCESS]` - 成功

### 第三步：保存 X/Twitter 帖子（特殊处理）

当用户要求保存 X.com 或 Twitter 帖子时：

1. 使用 agent-browser 打开帖子
2. 提取页面内容（使用 `snapshot` 获取文本）
3. **重要**：使用 `eval` 提取实际的图片 URL

```javascript
// 获取所有 pbs.twimg.com 图片
Array.from(document.querySelectorAll('img[src*="pbs.twimg.com"]'))
  .map(img => img.src)
  .join('\n')
```

4. 图片链接格式必须是 `pbs.twimg.com`：
   ```markdown
   ![描述](https://pbs.twimg.com/media/G-XXXX?format=jpg&name=medium)
   ```
   - ❌ 错误：`https://x.com/xxx/article/xxx/media/xxx`
   - ✅ 正确：`https://pbs.twimg.com/media/G-XXXX?format=jpg&name=medium`

5. 如果需要截图，使用 `agent-browser screenshot` 保存到 vault

## 注意事项

- 保持原文内容不变，仅优化格式
- GitHub 页面可能包含大量导航元素，需过滤掉，只保留核心内容
- X/Twitter 的图片必须使用 `pbs.twimg.com` 域名，不能使用 `x.com` 的 article/media 路径
- Frontmatter 中的 `tags` 字段必须保持为空数组 `tags: []`
