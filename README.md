# MyMem

🌙 AI 增强的个人记忆管理系统

> ⚠️ **项目状态**: 计划阶段，尚未开始编码实现
> Plans: [docs/plans.md](docs/plans.md)

| 特性 | 说明 |
|------|------|
| 📝 一键记录 | CLI 命令快速创建带 frontmatter 的 md 文档 |
| 🧠 智能同步 | 基于文件 hash 增量计算 Embedding |
| 🔍 混合检索 | 向量搜索 + BM25 关键词，双管齐下 |
| 💾 本地存储 | SQLite-VSS 向量引擎，数据完全可控 |
| 🔌 灵活对接 | OpenAI / Ollama 自由切换 |

## 🚀 安装

```bash
# 全局安装
npm install -g my-mem

# 或直接 npx 运行
npx my-mem <command>
```

## ⚡ 初始化

首次运行会自动执行 `init` 脚本，完成以下初始化：

```bash
# 手动触发初始化（首次运行会自动执行）
npx my-mem init
```

**init 流程**：
1. 创建数据目录 `~/.AppData/MyMem/`
2. 生成默认 `config.json` 配置
3. 创建 SQLite 数据库和表结构
4. 创建 `memories/` 目录

**目录结构**：

```
~/.AppData/MyMem/
├── config.json      # 用户配置
├── vectors.db       # SQLite 向量数据库
├── skill.md       # 技能文档存储, 为其他 Agent 提供能力
├── references/       # 参考文档存储, skill 的补充
├── ...       # 其他核心文件
└── memories/        # 记忆文档存储
    └── 2026-02-01.md
```

## 📖 使用

```bash
# 添加记忆（自动生成带 YAML frontmatter 的 md）
npx my-mem add "今天学会了 Rust 的所有权系统"

# 搜索记忆（混合检索：向量 + 关键词）
npx my-mem search "Rust 学习"

# 手动触发增量同步（扫描并更新 embeddings）
npx my-mem sync

# 查看当前配置
npx my-mem config

# 初始化项目（首次运行自动执行）
npx my-mem init
```

## ⚙️ 配置

配置文件位于 `~/.AppData/MyMem/config.json`：

```json
{
  "provider": "openai",
  "model": "text-embedding-3-small",
  "chunkSize": 400,
  "overlap": 80,
  "vectorWeight": 0.7,
  "textWeight": 0.3
}
```

**配置项说明**：

| 字段 | 说明 | 默认值 |
|------|------|--------|
| `provider` | 嵌入模型提供商 | `ollama` |
| `model` | 模型名称 | `bge-m3` |
| `chunkSize` | 文档分块大小（token） | `400` |
| `overlap` | 分块重叠大小（token） | `80` |
| `vectorWeight` | 向量搜索权重 | `0.7` |
| `textWeight` | 关键词搜索权重 | `0.3` |

**Ollama 配置**（需提前启动 `ollama serve`）：

```json
{
  "provider": "ollama",
  "model": "nomic-embed-text",
  "chunkSize": 400,
  "overlap": 80
}
```
