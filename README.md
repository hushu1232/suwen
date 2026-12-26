# 溯文 SuWen · 企业级智能知识库与 Agentic RAG 系统

**让每一个回答，都有据可溯。**

溯文面向团队文档问答。成员可以从回答中的引用回到原文，查看检索轨迹，核对多个条款能否共同支撑一个结论。系统只检索当前用户有权访问的内容。

例如，回答“超过 7 天才发现质量问题，还能换货吗？运费谁付？”需要同时找到换货期限的例外规定和运费承担条款。[配套评测框架](https://github.com/hushu1232/suwen-rag-eval)用这类问题逐条核对证据，比较混合检索与多步检索的覆盖率和耗时。

| 环节 | 实现 |
| --- | --- |
| 文档与权限 | NestJS、TypeORM、PostgreSQL 和 MongoDB 管理文档、知识空间、团队与访问权限 |
| 检索与生成 | LangGraph 编排查询规划、BM25 与 pgvector 召回、RRF 融合、重排及相关性审查 |
| 问答与溯源 | React、TypeScript 和 Vite 构建工作台，SSE 返回检索步骤、引用和流式回答 |
| 效果评估 | 记录逐题评估结果，可选用 LangSmith 跟踪节点执行和模型调用 |

## 目录

    backend/src/auth/          登录、JWT、角色与权限守卫
    backend/src/user/          六表 RBAC、成员管理
    backend/src/team/          团队实体与查询服务
    backend/src/knowledge/     文档元数据、Mongo 正文、知识空间与授权片段
    backend/src/ai/            模型、嵌入、重排和外部索引适配
    backend/src/rag/           LangGraph 检索策略与证据约束
    backend/src/conversation/  会话、消息与 SSE 对话
    backend/src/evaluation/    数据集、持久化评估进度、独立 Judge、可选 LangSmith 实验
    backend/src/system/        初始化、设置、审计
    frontend/src/             登录、对话、文档、检索、评估、权限与设置界面

## 快速启动

准备 Node.js 22.20 或更高版本、Docker Compose，或可用的 PostgreSQL（含 pgvector）和 MongoDB 实例。

    git clone https://github.com/hushu1232/suwen.git
    cd suwen
    npm ci
    cp backend/.env.example backend/.env

在 `backend/.env` 中设置独立的数据库密码和随机 `JWT_SECRET`。同步修改 `MONGODB_URI`，其中的用户名和密码需要 URL 编码。使用 Compose 时，从项目根目录运行以下命令。

    docker compose --env-file backend/.env -f backend/docker-compose.yml up -d postgres mongodb
    npm run dev

打开 [知识工作台](http://127.0.0.1:5173)，API 地址为 `http://127.0.0.1:3100/api`。首次启动时，默认开发配置会创建空知识空间和管理员 `admin`。未指定管理员密码时，初始密码保存在 `backend/data/bootstrap-admin.txt`。Windows 也可以在配置好数据库后双击「启动开发环境.cmd」。

未配置模型密钥时，可以先上传文档，使用 BM25 检索和本地原文摘录。语义检索需要配置嵌入服务并建立索引。

### 生产构建预览

    npm run build
    npm start

打开 http://127.0.0.1:3100。Nest 使用自身静态资源能力提供 frontend/dist，源码仍保持前后端分离，所有浏览器请求通过 /api。

## 数据与权限

- PostgreSQL 保存用户、角色、团队、文档元数据、分段索引、向量、会话和评估。
- MongoDB 的 document_content 保存正文，其 ObjectId 对应 kh_document.content_id，documentId 对应 BIGINT 字符串 ID。
- 保留 ROLE_ADMIN / ROLE_REVIEWER / ROLE_USER、document:list 等权限码及登录返回 userInfo。
- 检索前按角色和团队过滤片段，外部索引命中须再次匹配本地授权 ID。撤销文档权限后，相关历史对话的整轮内容和引用隐藏。
- 文档更新同步替换正文、重建片段并清除旧向量；PostgreSQL 与 MongoDB 写入通过版本检查与失败补偿协调。

仓库不包含企业文档、数据库、账号或真实评测记录。可先用[合成示例](https://github.com/hushu1232/suwen-rag-eval/blob/main/examples/report.synthetic.md)了解评测报告的结构。

## 使用

1. 上传 TXT、MD、CSV、DOCX 或有文本层的 PDF；可直接创建文档，选择知识空间及访问角色。
2. 在设置页建立语义索引；这会将当前授权片段发送给配置的嵌入服务，并将向量写入 `kh_rag_chunk.embedding_vector`（pgvector）。编辑文档后需重新建立向量。
3. 对话页提供流式回答、句内引用、原文和检索轨迹。检索实验室支持混合、语义、路由、多步和联网策略。
4. 评估页导入问答集，执行本地词项诊断或事实依据、帮助性、检索相关性三个独立 LLM Judge。
5. 成员管理使用原角色编码和实际权限矩阵；管理员可修改个人追加权限和文档访问范围。

联网由管理员开关控制，启用后联网问题会发送给搜索服务。配置 LANGSMITH_TRACING=true、LANGSMITH_API_KEY 和 LANGSMITH_PROJECT 后，tracing 记录图节点、模型请求和 token 用量。评估页的 LangSmith 开关控制数据集实验上传，实验会记录问题、回答、参考答案、引用内容和分数。

默认检索后端为 local，使用随文档写入维护的 BM25 内存倒排与 pgvector 余弦查询，再用按通道去重的 RRF 融合。联网来源经质量审查后作为第三路参与融合。模型不可用时降级为关键词检索与原文摘录。

## 验证与边界

    npm test
    npm run test:e2e
    npm run build

集成测试从 backend/.env 读取数据库连接，在有建库权限的本机 PostgreSQL 和 MongoDB 上创建唯一临时数据库，结束后只清理该临时库。模型被替换为本地摘录模式，不产生模型费用。真实模型验证需运行中的 API、本机凭据及单样例数据集：

    npm run probe:model -w backend

本地诊断是词项覆盖率，不能代表事实正确率。当前版本面向单机整合验证，评估队列和对话互斥位于单进程内；多实例部署需共享任务队列、分布式锁与节点 ID。生产部署应关闭 DB_SYNCHRONIZE，审查数据库迁移，并配置 TLS、应用数据库账号、备份和容量监控。关闭 `DB_SYNCHRONIZE` 的数据库升级时，先启用 `vector` 扩展，并对 `kh_rag_chunk` 添加 `embedding_vector vector`、`embedding_model text` 两列，以及对 `kh_evaluation_run` 添加 `langsmith_url text` 列。应用启动时会迁移旧 JSONB 向量。尚未完成公网部署或并发压测。

进一步阅读 [模块与接口](docs/integration.md)、[集成验证记录](docs/validation.md) 和 [RAG 性能、执行计划与回归测试](docs/rag-refactor-validation.md)。
