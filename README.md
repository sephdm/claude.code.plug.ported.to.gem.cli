# CCP2GCE - Claude Code Plugin to Gemini CLI Extension Converter

将 Claude Code Plugin (CCP) 自动转换为 Gemini CLI Extension (GCE) 的工具。

## 功能特性

- ✅ **自动化转换**：一键将 Claude Code Plugin 转换为 Gemini CLI Extension
- ✅ **完整映射**：支持配置文件、命令、Skills、Agents 等组件的转换
- ✅ **智能处理**：自动处理不兼容的功能，提供替代方案
- ✅ **变量替换**：自动替换路径变量（`${CLAUDE_PLUGIN_ROOT}` → `${extensionPath}`）
- ✅ **格式转换**：Markdown 命令文件自动转换为 TOML 格式
- ✅ **MCP 支持**：保留并迁移 MCP 服务器配置

## 系统要求

### Node.js
- Node.js 14.0.0 或更高版本

## 安装步骤

### 步骤 1：安装插件

如果使用本地市场：

```bash
# 在你的 marketplace.json 中添加：
{
  "name": "my-marketplace",
  "owner": {"name": "Your Name"},
  "plugins": [
    {
      "name": "plugin2extension",
      "source": "./path/to/PluginConverter"
    }
  ]
}

# 然后安装：
claude plugin install plugin2extension@my-marketplace
```

或者直接复制到插件目录：

```bash
cp -r . ~/.claude/plugins/plugin2extension
```

### 步骤 2：信任工作目录

为了让插件正常工作，需要将当前工作目录设为"可信"的。启动 Claude Code 时会弹出信任提示，选择"信任"即可。

### 步骤 3：重启 Claude Code

重启 Claude Code 后插件即可使用。

## 使用方法

### 通过命令转换

```bash
/plugin2extension:convert <plugin-path>
```

示例：
```bash
/plugin2extension:convert /path/to/my-claude-plugin
```

### 转换规则

#### 目录命名
- **输入**：CCP 的目录路径（如：`/path/to/my-plugin`）
- **输出**：GCE 目录名为 CCP 目录名加 `_GEMINI` 后缀（如：`/path/to/my-plugin_GEMINI`）

#### 文件映射

| CCP 文件 | GCE 文件 | 说明 |
|---------|---------|------|
| `.claude-plugin/plugin.json` | `gemini-extension.json` | 配置文件转换 |
| `.mcp.json` | 合并到 `gemini-extension.json` | MCP 配置 |
| `commands/**/*.md` | `commands/**/*.toml` | 命令文件格式转换 |
| `skills/*/SKILL.md` | `commands/*.toml` | Skills 转为命令 |
| `agents/*.md` | `commands/*.toml` | Agents 转为命令 |
| `README.md` + description | `GEMINI.md` | 上下文文件 |
| `mcp/**/*` | `mcp/**/*` | MCP 服务器文件 |
| `hooks/**/*` | ⚠️ 不支持 | Hooks 无法转换 |

#### 变量替换

| CCP 变量 | GCE 变量 |
|---------|---------|
| `${CLAUDE_PLUGIN_ROOT}` | `${extensionPath}` |

## 转换流程

1. **分析 CCP 结构**：读取配置文件，扫描目录结构
2. **创建 GCE 目录**：创建以 `_GEMINI` 为后缀的目标目录
3. **转换配置文件**：生成 `gemini-extension.json` 和 `GEMINI.md`
4. **转换命令文件**：将 Markdown 命令转换为 TOML 格式
5. **处理 Skills/Agents**：转换为自定义命令
6. **复制 MCP 资源**：迁移 MCP 服务器相关文件
7. **生成转换报告**：输出转换统计和注意事项

## 转换示例

转换完成后，会输出如下报告：

```
✅ 转换完成

📁 源 Plugin：/path/to/my-plugin
📁 目标 Extension：/path/to/my-plugin_GEMINI

📊 转换统计：
- 配置文件：已转换
- 命令数量：3
- MCP 服务器：1
- Skills 转换：2
- Agents：已转换为命令
- Hooks：不支持（已忽略）

⚠️ 注意事项：
- Hooks 功能在 GCE 中不支持，已被忽略

📝 下一步：
1. 检查 /path/to/my-plugin_GEMINI/GEMINI.md 确认上下文信息
2. 使用 `gemini extensions link /path/to/my-plugin_GEMINI` 安装扩展
3. 运行 `gemini` 并测试命令功能
```

## 不支持的功能

由于 Gemini CLI Extension 的架构限制，以下 CCP 功能无法直接转换：

- **Hooks**：事件钩子机制在 GCE 中不存在
- **部分元信息**：如 `model` 字段等

这些功能会在转换报告中说明，并在 `GEMINI.md` 中记录。

## 技术细节

### 配置文件转换

从 `.claude-plugin/plugin.json` 和 `.mcp.json`（如果存在）生成 `gemini-extension.json`：

```json
{
  "name": "<CCP 的 name>",
  "version": "<CCP 的 version>",
  "contextFileName": "GEMINI.md",
  "mcpServers": {
    // 从 .mcp.json 复制并替换变量
  },
  "settings": [],
  "excludeTools": []
}
```

### 命令文件转换

Markdown 格式：
```markdown
---
description: 命令描述
---

命令提示词内容
```

转换为 TOML 格式：
```toml
description = "命令描述"
prompt = """
命令提示词内容
"""
```

## 许可证

[MIT](./LICENSE)

---

## Marketplace

本项目已上架至[自建 Marketplace](https://github.com/lostabaddon/CCMarketplace)，其中还会不断更新和上架更多 Plugin，敬请期待！

---

## 版本信息

**版本**：1.0.0
**最后更新**：2025-11-02
**作者**：LostAbaddon
**功能完整性**：稳定版本，核心转换功能已实现

**主要功能**：
- ✅ 配置文件转换
- ✅ 命令文件格式转换（MD → TOML）
- ✅ Skills 和 Agents 转换为命令
- ✅ MCP 服务器配置迁移
- ✅ 变量替换
- ✅ 自动生成上下文文件

**版本历史**：
- v1.0.0 (2025-11-02): 初始版本，实现 CCP 到 GCE 的完整转换流程
