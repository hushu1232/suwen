# 溯文 SuWen · NestJS 后端

AuthModule、UserModule 与 TeamModule 负责登录、角色权限和团队管理。接口用字符串传递 BIGINT ID。

KnowledgeModule、RagModule、ConversationModule、EvaluationModule 和 SystemModule 分别管理知识空间、检索、对话、评估与系统配置。MongoDB 存储文档正文，PostgreSQL 保存权限、元数据和向量。

在项目根目录执行 npm install、npm run dev。完整环境配置、启动方式、数据与验证说明见根 README.md。

init-scripts/postgresql/init.sql 保留原表设计作为参考，不由当前 Compose 自动执行。当前开发数据库由 TypeORM 实体和 SeedService 初始化，避免导入原固定测试账号和旧权限种子。
