# RAGFlow × Open WebUI Pipelines

把 [RAGFlow](https://github.com/infiniflow/ragflow) 的聊天助手（Chat Assistant）和智能体（Agent）接入 [Open WebUI](https://github.com/open-webui/open-webui) 的自定义 [Pipelines](https://github.com/open-webui/pipelines) 插件，另附一份 RAGFlow HTTP API 的 Python 客户端封装。

接好之后，在 Open WebUI 的模型列表里选中对应的 Pipeline 就能提问：检索和生成由 RAGFlow 完成，回答流式返回，末尾附上引用文档的链接。

> [!IMPORTANT]
> 上游的 Pipelines 项目已归档并停止维护，官方建议改用 Open WebUI 内置的 [Pipe Functions](https://docs.openwebui.com/features/extensibility/plugin/functions/pipe)。本仓库的脚本按 Pipelines 的接口编写，适合复现已有环境；新部署建议先评估迁移，脚本中调用 RAGFlow 的部分可以沿用。

[脚本说明](#脚本说明) · [接入步骤](#接入步骤) · [配置参数](#配置参数) · [已知问题](#已知问题) · [客户端封装](#客户端封装-ragflow_client)

## 脚本说明

| 文件 | 对接对象 | RAGFlow 接口 | 适用场景 |
|---|---|---|---|
| `rag_flow_webapi_pipeline_cs.py` | Agent | `/api/v1/agents/{AGENT_ID}/sessions`<br>`/api/v1/agents/{AGENT_ID}/completions` | 在 RAGFlow 里编排了智能体流程 |
| `chatapi_pipeline.py` | Chat Assistant | `/api/v1/chats/{CHAT_ID}/sessions`<br>`/api/v1/chats/{CHAT_ID}/completions` | 直接对知识库聊天助手提问 |
| `chatapi_pipeline_nofile.py` | Chat Assistant | 同上 | `chatapi_pipeline.py` 的变体，[目前不能直接运行](#已知问题) |
| `ragflow_client/` | — | 数据集、文档、分块、检索、聊天助手、智能体 | 在自己的 Python 程序里调用 RAGFlow，与上面三个脚本相互独立 |

几点说明：

- 三个 Pipeline 都只向 RAGFlow 发送用户的文本问题，**都不处理随对话上传的文件**。文件名里的 `nofile` 不代表另外两个支持上传，知识库文档需要先在 RAGFlow 中上传并解析。
- 三个 Pipeline 都是单文件脚本，只依赖 `requests` 和 `pydantic`，没有引用 `ragflow_client`，部署时不需要带上这个目录。
- `examples/` 是 Pipelines 的示例与脚手架代码，与 RAGFlow 无关，仅供编写新插件时参考。其中 `python_code_pipeline.py` 会直接执行用户输入的 Python 代码，不要部署到对外服务。

### 工作流程

```text
Open WebUI 发起对话
  └─ inlet()  按 Open WebUI 的 chat_id 查找会话；没有则在 RAGFlow 新建 session 并缓存
      └─ pipe()   携带 session_id 请求 completions（stream=true）
          ├─ 逐段返回回答的新增部分
          └─ 收到引用信息后，在末尾附上 references 文档链接
```

## 接入步骤

### 1. 准备环境

需要先有：

- 可访问的 RAGFlow 服务，并已创建聊天助手或智能体；
- Open WebUI；
- 运行中的 Pipelines 服务（默认端口 `9099`），部署方式见其[仓库说明](https://github.com/open-webui/pipelines)。

在 Open WebUI 管理后台的连接设置中，新增一个 OpenAI API 连接：地址填 Pipelines 服务的 URL（如 `http://localhost:9099`），密钥填启动 Pipelines 时设置的 API Key。Open WebUI 运行在 Docker 中时，把 `localhost` 换成 `host.docker.internal`。

`requests` 和 `pydantic` 已包含在 Pipelines 自身的依赖里，无需另外安装。

### 2. 安装 Pipeline

对接智能体选 `rag_flow_webapi_pipeline_cs.py`，对接聊天助手选 `chatapi_pipeline.py`。安装方式二选一：

- 在 Open WebUI 管理后台的 Pipelines 页面上传该 `.py` 文件；
- 把文件放进 Pipelines 服务的 `pipelines/` 目录，然后重启服务。

只放需要的那一个文件即可。

### 3. 填写参数

在管理后台的 Pipelines 页面选中刚安装的 Pipeline，按下一节填写参数并保存，然后回到对话界面选择它开始提问。脚本没有设置显示名称，列表里显示的是不带 `.py` 的文件名。

## 配置参数

参数定义在各脚本的 `Valves` 类中，类型都是 `str`。

| 参数 | 用于 | 说明 | 填写示例 |
|---|---|---|---|
| `API_KEY` | 全部 | RAGFlow 的 API Key，在 RAGFlow 右上角头像 → API 页面获取 | `ragflow-xxxxxxxx` |
| `AGENT_ID` | `rag_flow_webapi_pipeline_cs.py` | 智能体 ID | `<your-agent-id>` |
| `CHAT_ID` | `chatapi_pipeline.py`、`chatapi_pipeline_nofile.py` | 聊天助手 ID，不是 Open WebUI 的对话 ID | `<your-chat-id>` |
| `HOST` | 全部 | RAGFlow 地址，必须以 `http://` 或 `https://` 开头，末尾不带 `/` 和端口 | `http://192.0.2.10` |
| `PORT` | 全部 | RAGFlow 的 HTTP 端口 | `8000` |

脚本拼接请求地址的方式是 `{HOST}:{PORT}/api/v1/...`，所以端口只写在 `PORT` 里。

`HOST` 和 `PORT` 的默认值：

| 参数 | `rag_flow_webapi_pipeline_cs.py` | `chatapi_pipeline.py` | `chatapi_pipeline_nofile.py` |
|---|---|---|---|
| `HOST` | `http://host.docker.internal` | `http://host.docker.internal` | `http://localhost` |
| `PORT` | `8000` | `8000` | `8000` |

上传后必须在 Open WebUI 的 Valves 面板中将 `API_KEY`、`HOST`、`PORT` 及 `AGENT_ID` / `CHAT_ID` 替换为你自己的 RAGFlow 实例配置。

`HOST` 是从 Pipelines 服务所在的环境去访问 RAGFlow 的地址：Pipelines 跑在容器里时，`localhost` 指向容器自身，访问宿主机应使用 `http://host.docker.internal`。引用文档的链接也由 `HOST` 和 `PORT` 拼成，如果希望用户能在浏览器中点开，需要填写用户侧同样能访问的地址。

也可以用 ID 和 Key 先单独验证 RAGFlow 接口是否可用：

```bash
curl -X POST "http://<ragflow-host>:<port>/api/v1/chats/<your-chat-id>/sessions" \
  -H "Authorization: Bearer <your-api-key>" \
  -H "Content-Type: application/json" \
  -d '{"name": "test"}'
```

返回的 JSON 中包含 `data.id` 即为正常。验证智能体时，把路径换成 `/api/v1/agents/<your-agent-id>/sessions`，请求体换成 `{}`。

## 已知问题

- **`chatapi_pipeline_nofile.py` 不能直接运行**：`pipe()` 引用了未定义的变量 `chat_id`，会抛出 `NameError`；`inlet()` 创建会话时用的也是 Open WebUI 的对话 ID，而不是配置的 `CHAT_ID`。请使用 `chatapi_pipeline.py`。
- **`chatapi_pipeline.py` 在流结束时会报错**：RAGFlow 流式响应的最后一帧是 `"data": true`，脚本对它调用 `.get()` 会触发 `AttributeError`。此时回答正文已经输出完毕。
- **不支持带必填参数的智能体**：`rag_flow_webapi_pipeline_cs.py` 创建会话时发送空请求体，如果智能体的 Begin 组件设置了必填参数，需要自行修改脚本中的 `session_data`。
- **不适合多用户并发**：当前会话 ID 保存在 Pipeline 实例的共享属性 `session_id` 上，多个对话同时进行时可能串用会话。
- **会话映射只在内存中**：Pipelines 服务重启后，已有对话会在 RAGFlow 新建会话，之前的上下文不再延续。
- **`debug` 不能关闭**：创建会话的逻辑写在 `if self.debug` 分支内，设为 `False` 后不会创建会话。调试日志会打印用户信息，`chatapi_pipeline.py` 还会打印完整请求体，注意日志的访问权限。

## 客户端封装 `ragflow_client`

对 RAGFlow HTTP API 的同步封装，只依赖 `requests`：

| 分类 | 方法 |
|---|---|
| 数据集 | `create_dataset`、`update_dataset`、`list_datasets`、`delete_datasets` |
| 文档 | `upload_documents`、`update_document`、`download_document`、`list_documents`、`delete_documents`、`parse_documents`、`stop_parsing_documents` |
| 分块与检索 | `add_chunk`、`list_chunks`、`update_chunk`、`delete_chunks`、`retrieve_chunks` |
| 聊天助手 | `create_chat`、`update_chat`、`list_chats`、`delete_chats` |
| 助手会话 | `create_session`、`update_session`、`list_sessions`、`delete_sessions`、`converse_with_chat` |
| 智能体 | `list_agents`、`create_agent_session`、`list_agent_sessions`、`converse_with_agent` |

在仓库根目录下使用：

```python
from ragflow_client import RAGflowClient, RAGflowAPIError

client = RAGflowClient(base_url="http://localhost:8000", api_key="<your-api-key>")

try:
    print(client.list_datasets(page=1, page_size=10))
except RAGflowAPIError as e:
    print(f"请求失败：{e}")
```

HTTP 状态码异常时抛出 `RAGflowAPIError`，其余情况返回解析后的 JSON（`download_document` 除外，它直接写入文件并返回 `None`）。

`converse_with_chat` 和 `converse_with_agent` 的 `stream` 默认为 `True`，但方法内部按普通 JSON 解析响应，不支持流式读取，调用时请显式传入 `stream=False`。

## 目录结构

```text
summer_proj_backend/
├── rag_flow_webapi_pipeline_cs.py   # Pipeline：对接 RAGFlow Agent
├── chatapi_pipeline.py              # Pipeline：对接 RAGFlow Chat Assistant
├── chatapi_pipeline_nofile.py       # 上一脚本的变体，不能直接运行
├── ragflow_client/                  # RAGFlow HTTP API 客户端
│   ├── api.py
│   └── exceptions.py
└── examples/                        # Pipelines 示例与脚手架
```
