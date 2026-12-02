# Sales Knowledge Studio · 销售知识工作台

将销售对话整理成可追溯的知识库。销售人员可以查询历史案例、核对建议的原始语境；运营人员可以审核样本、组织场景考核，并导出多轮对话训练数据。

## 从对话到答案

1. 导入微信 SQLite 消息，按源库和消息标识去重。以会话为单位，结合时间间隔和消息数划分上下文。
2. 分别检索结构化话术条目与历史聊天块，按各自的相似度阈值筛选。两类来源分别保留业务总结与实际对话语境。
3. FastAPI 通过 SSE 先返回来源，再发送增量回答。有消息标识的来源支持跳回聊天记录；没有命中时返回空检索提示。
4. 按主题取材生成情境题、参考回答和答题反馈。人工审核后的对话可导出为多种训练数据格式。

## 技术与代码入口

| 模块 | 实现 |
| --- | --- |
| [知识构建](backend/app/services/knowledge.py) | Python、SQLAlchemy；支持按会话或审核样本构建知识块 |
| [检索与生成](backend/app/services/rag.py) | PostgreSQL / pgvector、相似度筛选、来源组织与流式生成 |
| [问答界面](frontend/src/components/AIChat.tsx) | React、TypeScript，解析流式事件并显示引用 |
| [场景考核](backend/app/services/quiz.py) | 按类别选取知识素材、生成题目与评估回答 |

## 本地启动

准备 Docker 和 Docker Compose，在项目根目录执行以下命令。先将配置示例复制到本机，再填写所使用的模型服务凭据。

```powershell
Copy-Item backend/env.example backend/.env
docker compose up --build -d
```

浏览器访问 `http://localhost`，API 文档位于 `http://localhost:8000/docs`。部署创建空数据库。问答需要先导入有权使用的脱敏对话、构建知识库，并配置相应模型。数据库初始化脚本仅启用所需扩展。

## 许可

MIT License.

