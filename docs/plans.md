

---

## 1. 核心架构设计

为了保证 `npx` 运行时的轻量化和本地数据的持久性，建议采用以下结构：

### 技术栈推荐

* **运行时**: Node.js (使用 `Commander.js` 处理 CLI 参数)
* **本地数据库**: `better-sqlite3` (性能极佳，支持原生存储)
* **向量检索**: `sqlite-vss` 扩展（直接在 SQLite 中进行向量搜索，无需额外起向量数据库）
* **嵌入服务**: OpenAI API 或本地的 Ollama (推荐提供配置项让用户选择)
* **文件处理**: `gray-matter` (解析/解析 YAML frontmatter)

### 模块划分

* **Storage Layer**: 管理 `memories` 下的 `.md` 文件读写。
* **Sync Engine**: 核心逻辑。对比文件 `hash`，决定哪些文件需要重新计算 Embedding。
* **Vector Engine**: 负责与 Embedding API 通信，并将结果存入 SQLite。
* **Search Engine**: 执行余弦相似度计算，返回匹配的文档路径。

---

## 2. 主要涉及

1. **输入**: 用户运行 `npx my-mem add "今天学会了 Rust"`。
2. **落地**: 自动生成 `2026-02-01.md`，填充 YAML 模板。
3. **触发同步**: 扫描目录，对新文件计算 `SHA-256`。
4. **Embedding**: 调用接口获取向量数据 。
5. **持久化**: 将 `filename`, `hash`, `vector` 存入 SQLite。

### 核心设计


* **Hybrid Search**: 采用**向量搜索与关键词搜索相结合**的混合检索策略：// 向量搜索（语义相似度）+ 关键词搜索（BM25）加权融合，(vectorWeight（默认 0.7）+ textWeight（默认 0.3）)
  * 关键词搜索使用 sqlite 的 fts5 扩展实现;
* **Chunking**: 对文档进行分块处理，每个块作为独立的搜索单位; 根据配置的 Overlap 进行重叠处理，确保上下文连贯性； 默认 Chunk Size 为 400 个 token，Overlap 为 80 个 token; char len 按照 token len * 4 计算;
* **CLI + SDK**: 提供命令行接口（`npx my-mem add "今天学会了 Rust"`）和 SDK（Node.js 模块），方便测试以及集成到其他项目;

### 文件结构

ROOT: `~/.AppData/MyMem/`
├── config.json              # 基础配置 (笔记路径、模型名、Provider、API Key、Chunk Size、Overlap 等)
├── skill.md                 # 给 AI 阅读的技能文档，包含使用说明、示例、常见问题等
├── vectors.db              # SQLite 数据库 (存储 Hash, 向量, 索引)
├── memories/                # 你的日记/记忆主战场
    ├── 2026-02-01.md        # 自动生成的标准文档
    └── ...
├── docs/                    # 其他文档
    ├── plans.md             # 项目执行计划
    └── ...


---

## 3. 分阶段执行计划

### 第一阶段：CLI 基础与文件管理 (MVP)

* [ ] 使用 `conf` 库初始化配置，确定 `~/AppData/MyMemories/` 路径。
* [ ] 实现 `add` 命令：自动创建日期命名的 `.md`。
* [ ] 实现 YAML 模板注入，确保每个文件都有 `tags`, `title`, `desc`。

### 第二阶段：向量化同步逻辑

* [ ] 集成 SQLite，创建表结构：`files (path, hash, last_updated)` 和 `embeddings (file_id, vector)`。
* [ ] 编写增量同步算法：
* 遍历 `.md` 文件。
* 如果 `hash` 不一致，调用 Embedding API。
* 更新 SQLite 记录。



### 第三阶段：检索功能

* [ ] 实现 `search` 命令：
* 将查询词转换为向量。
* 在 SQLite 中进行相似度检索。
* 返回得分最高的前 5 篇文档摘要。



---

## 4. 关键代码片段预览 (SQLite-VSS)

在 SQLite 中处理向量，你可以利用类似的 SQL 结构：

```sql
-- 创建虚拟向量表
CREATE VIRTUAL TABLE vss_memories USING vss0(
  memory_embedding(1536) -- 假设使用 OpenAI 的 1536 维向量
);

-- 执行搜索
SELECT 
    rowid, 
    distance 
FROM vss_memories 
WHERE vss_search(memory_embedding, ?) 
ORDER BY distance LIMIT 5;

```
