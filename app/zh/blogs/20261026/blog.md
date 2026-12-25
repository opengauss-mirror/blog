---
title: '从精细分块到量化评估：基于 Ragas 与 openGauss DataVec 的 RAG 效果验证'
date: '2026-10-26'
category: 'blog'
tags: ['Ragas', 'DataVec', 'RAG']
archives: '2026-10'
author: 'openGauss'
summary: '基于 Ragas 与 openGauss DataVec，从精细分块到量化评估，验证 RAG 效果。'
img: '/zh/blogs/20261026/01.png'
times: '15:27'
---

随着向量数据库与大模型技术的成熟，RAG已成为AI落地的热门路径，openGauss DataVec原生向量引擎支持在关系型数据库上直接完成向量存储与检索。

![alt text](01.png)

本专栏旨在系统梳理基于openGauss DataVec的RAG全链路开发实践，按照“全景体验→理解原理→优化质量→应用部署→进阶扩展”的逻辑推进，涵盖从数据准备、向量化、检索优化、评估调优，到服务部署、图谱扩展和NPU全本地化部署的完整技术栈。

前序篇章中，我们借助 Docling 与 Unstructured 完成了复杂文档的解析与精细化分块。但数据切分得当，并不代表 RAG 系统就能精准作答。若缺乏量化指标，我们既无法衡量系统的真实水平，也无法验证优化策略是否有效。

本篇将进入 RAG 开发的关键环节——基线评估。我们将引入专门**针对 RAG 的开源框架 Ragas，利用大模型作为“裁判”**，给基于 openGauss 的 RAG 管道做一次全面“体检”，为后续优化提供数据支撑。

## Ragas 的“体检报告”怎么看？

RAGAS（Retrieval-Augmented Generation Assessment）是专为 RAG 设计的自动化评估框架。它巧妙地利用大模型作为“裁判”，通过分析“问题-上下文-答案”的关系，从检索质量和生成质量两个维度打出分数。

我们重点关注它的四大核心指标：

![alt text](02.png)

排雷逻辑：***若上下文召回率偏低，说明检索系统未能找全回答所需的关键信息（知识遗漏）；若召回率达标但忠实度偏低，则说明检索到了正确资料，但大模型在生成时却脱离了上下文。

## 基于 openGauss 官方文档的 RAG 构建

接下来将向您展示如何使用 Ragas 评估基于 openGauss 的 RAG 管道。

▐ 环境配置

（1）Docker环境

本文以容器方式启动openGauss实例，请确保已安装Docker。

Docker安装链接：**https://docs.docker.com/manuals/

若本地已安装 openGauss 或不需要以容器方式启动可跳过该步骤。

（2）配置uv环境

参考文档：**https://docs.astral.sh/uv/getting-started/installation/

```
# 使用脚本一键安装$ curl -LsSf https://astral.sh/uv/install.sh | sh# （可选）为 uv 命令启用 shell 自动补全$ echo 'eval "$(uv generate-shell-completion bash)"' >> ~/.bashrc# 刷新环境变量$ source ~/.bashrc# 验证是否安装成功$ uv --version
```

▐ 模型准备

LLM 和 Embeddings 模型

本文使用千问模型，通过大模型服务平台百炼控制台获取对应的 API Key 。

模型详细信息如下。

![alt text](03.png)

▐ 启动 openGauss 实例

本文以容器方式启动 openGauss 实例。

```
# 启动容器$ docker run -d \    --name opengauss \    --privileged=true \    --restart=always \    -p 5432:5432 \    -e GS_PASSWORD=openGauss@123 \    -v ./opengauss:/var/lib/opengauss/data \    opengauss/opengauss:7.0.0-RC1# 确认容器正常运行$ docker psCONTAINER ID   IMAGE                           COMMAND                  CREATED         STATUS         PORTS                                         NAMESa10287f00892   opengauss/opengauss:7.0.0-RC1   "entrypoint.sh gauss…"   3 seconds ago   Up 3 seconds   0.0.0.0:5432->5432/tcp, [::]:5432->5432/tcp   opengauss
```

说明：**openGauss 容器默认已存在 gaussdb 用户和 postgres 库，启动时使用环境变量GS_PASSWORD 指定用户密码。

▐ 配置项目环境

之后的操作均在该项目环境中进行。

```
# 创建并进入项目目录$ mkdir ragas && cd ragas# 创建虚拟环境$ uv venv# 安装依赖包$ uv pip install openai pandas psycopg2-binary ragas tqdm
```

## 构建 RAG 管道

定义使用 openGauss 作为向量存储、OpenAI 作为 LLM 的 RAG 类：该类包含`load`方法（将文本数据加载到 openGauss ）、`retrieve`方法（检索与给定问题最相似的文本数据）和`answer`方法（使用检索到的知识回答给定问题）。

```
class OpenGaussClient:    """A simple openGauss client using psycopg2."""    def __init__(self, host=None, port=None, user=None, password=None, database=None):        self.host = host or os.getenv("OPENGAUSS_HOST", "localhost")        self.port = port or int(os.getenv("OPENGAUSS_PORT", 5432))        self.user = user or os.getenv("OPENGAUSS_USER", "gaussdb")        self.password = password or os.getenv("OPENGAUSS_PASSWORD", "openGauss@123")        self.database = database or os.getenv("OPENGAUSS_DB", "postgres")        self.conn = psycopg2.connect(            host=self.host,            port=self.port,            user=self.user,            password=self.password,            dbname=self.database        )        self.cursor = self.conn.cursor()    def drop_table(self, table_name: str):        """Drop table."""        self.cursor.execute(            sql.SQL(                """                DROP TABLE IF EXISTS public.{table_name};                """            ).format(table_name=sql.Identifier(table_name))        )        return self.cursor    def create_table(self, table_name: str, dim: int = 1024):        """Create table."""        self.cursor.execute(            sql.SQL(                """                CREATE TABLE IF NOT EXISTS public.{table_name}                (                    id TEXT PRIMARY KEY,                    content TEXT NOT NULL,                    embedding vector({dim}) NOT NULL,                    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP                    );                """            ).format(table_name=sql.Identifier(table_name), dim=sql.Literal(dim)),        )        self.conn.commit()        return self.cursor    def insert_into_table(self, table_name: str, rows: List[List[Any]]) -> None:        """Insert into the table."""        self.cursor.executemany(            sql.SQL(                """                INSERT INTO public.{table_name} (id, content, embedding)                VALUES (%s, %s, %s)                """            )            .format(table_name=sql.Identifier(table_name))            .as_string(self.cursor),            rows,        )        self.conn.commit()        return self.cursor    def query(self, table_name: str, question_vec: List[float], top_k: int = 3) -> List[Any]:        """Execute a query and return the results."""        self.cursor.execute(            sql.SQL(                """                SELECT content                FROM public.{table_name}                ORDER BY embedding <-> %s::vector                LIMIT %s:: int;                """            )            .format(table_name=sql.Identifier(table_name)),            (question_vec, top_k),        )        return [row[0] for row in self.cursor.fetchall()]    def close(self):        """Close the connection."""        self.cursor.close()        self.conn.close()def chunk_source(urls: List[str]) -> List[str]:    """Chunk text into chunks."""    all_chunks: List[str] = []    for url in tqdm(urls, desc="Chunking text"):        random_name = "".join(random.choices(string.ascii_letters + string.digits, k=8))        file_path = f"./{random_name}.md"        try:            urllib.request.urlretrieve(url, file_path)            with open(file_path, "r") as file:                file_text = file.read()            text_lines = file_text.split("# ")            text_lines = [line for line in text_lines if line.strip()]            all_chunks.extend(text_lines)        finally:            if os.path.exists(file_path):                os.remove(file_path)    return all_chunksclass RAG:    """RAG (Retrieval-Augmented Generation) class built upon OpenAI and openGauss."""    def __init__(self, openai_client: OpenAI = None, opengauss_client: OpenGaussClient = None):        self._prepare_openai(openai_client)        self._prepare_opengauss(opengauss_client)    def _embedder(self, text: str) -> List[float]:        """embed text into embedding vector."""        response = self.openai_client.embeddings.create(            input=text,            model=self.embedding_model        )        return response.data[0].embedding    def _prepare_openai(self, openai_client: OpenAI, llm_model: str = "qwen3.5-plus", embedding_model: str = "text-embedding-v4") -> None:        """Prepare OpenAI."""        self.openai_client = openai_client        self.llm_model = llm_model        self.embedding_model = embedding_model        self.SYSTEM_PROMPT = """你是一个智能问答助手。你的任务是根据提供的参考资料（Context）回答用户问题。请遵循以下规则：1. 仅根据参考资料回答，不要编造信息。2. 如果资料中没有答案，请直接说“根据提供的资料，无法回答该问题”。3. 回答要简洁、准确。"""        self.USER_PROMPT = """请根据以下参考资料回答问题。<参考资料>{contexts_text}</参考资料><问题>{question}</问题>请开始回答："""    def _prepare_opengauss(self, opengauss_client: OpenGaussClient, table_name: str = "ragas_test"):        """Prepare OpenGauss."""        self.opengauss_client = opengauss_client        self.table_name = table_name        self.opengauss_client.drop_table(self.table_name)        dim = len(self._embedder("get_dim"))        self.opengauss_client.create_table(self.table_name, dim)    def load(self, urls: List[str]):        """Load the urls."""        rows: list[Any] = []        texts = chunk_source(urls)        for text in tqdm(texts, desc="Loading data"):            rows.append(                (                    str(uuid.uuid4()),                    text,                    self._embedder(text)                )            )        self.opengauss_client.insert_into_table(table_name=self.table_name, rows=rows)    def retrieve(self, question: str, top_k: int=3):        """Retrieve the top k results."""        question_vec = self._embedder(question)        retrieve_texts = self.opengauss_client.query(self.table_name, question_vec, top_k)        return retrieve_texts    def answer(self, question: str, top_k: int = 3, return_retrieved_text: bool = False):        """Answer the question."""        retrieve_texts = self.retrieve(question, top_k)        retrieve_texts_str : str = ""        for i, c in enumerate(retrieve_texts, start=1):            retrieve_texts_str += f"[{i}] {c}\n\n"        completion = self.openai_client.chat.completions.create(            model=self.llm_model,            messages = [                {"role": "system", "content": self.SYSTEM_PROMPT},                {                    "role": "user",                    "content": self.USER_PROMPT.format(contexts_text=retrieve_texts_str, question=question),                }            ]        )        if return_retrieved_text:            return completion.choices[0].message.content, retrieve_texts        else:            return completion.choices[0].message.content
```

使用 OpenAI 和 openGauss 客户端初始化 RAG 类。

```
openai_client = OpenAI(    api_key=os.getenv(        "DASHSCOPE_API_KEY",        "sk-5e589e8d7788451fae664ec63be51685"    ),    base_url="https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/compatible-mode/v1",)opengauss_client = OpenGaussClient()rag = RAG(openai_client=openai_client, opengauss_client=opengauss_client
```

## 测试RAG 管道

本文以 Markdown 文件作为源文件进行操作演示。（https://atomgit.com/opengauss/openGauss-server/blob/master/src/gausskernel/storage/access/datavec/docs/zh/datavec_overview.md）将 Markdown 文件加载到 RAG 管道中。

```
urls = ["https://raw.atomgit.com/opengauss/docs/raw/master/docs/zh/datavec/datavec_overview.md"]rag.load(urls)
```

定义关于 openGauss 向量数据库概述的查询问题，然后使用`answer`方法获取答案和检索到的上下文文本。

```
question = "Datavec从openGauss的哪个版本开始引入？"response = rag.answer(question=question, top_k=3, return_retrieved_text=True)print(response)
```

预期输出结果如下。

```
('自 openGauss 6.0.3 版本开始引入。', ['生态对接\n\nopenGauss DataVec 提供Python、Java、Node.js、Go等多语言生态对接，让你能够通过API调用，快速使能向量数据库能力。同时， DataVec拥抱开源第三方组件，在RAG场景下做到快速兼容，多样选择。\n更详细的指导，参考[向量数据库工具编排使用](dify.md)\n\n#', '特性简介\n\nopenGauss DataVec 向量数据库是一个基于openGauss的向量引擎， 提供向量数据类型的存储、检索。在处理大规模高维向量数据时，能够提供快速、准确的检索结果。适用于智能知识检索、 检索增强生成 RAG(Retrieval-Augmented Generation) 等各种复杂应用场景的智能应用。\n\nDataVec目前支持的向量功能有：精确和近似的最近邻搜索、L2距离&余弦距离&内积、向量索引、向量操作函数和操作符。作为openGauss的内核特性，DataVec使用熟悉的SQL语法操作向量，简化了用户使用向量数据库的过程。\n\n#', '可获得性\n本特性自openGauss 6.0.3版本开始引入。\n\n#'])
```

准备由问题及参考答案组成的评测集，并查看实际获得的结果。

```
user_input_list = [    "Datavec从openGauss的哪个版本开始引入？",    "DataVec目前支持的向量功能有哪些？",    "openGauss DataVec支持的向量数据类型有哪些？"]reference_list = [    "从openGauss 6.0.3版本开始引入。",    "精确和近似的最近邻搜索、L2距离&余弦距离&内积、向量索引、向量操作函数和操作符。",    "vector、bitvec、sparsevec、halfvec四种向量数据类型。"]retrieved_contexts_list: List[List[str]] = []response_list: List[str] = []for user_input in tqdm(user_input_list, desc="Answering questions"):    response, retrieved_context = rag.answer(question=user_input, top_k=3, return_retrieved_text=True)    retrieved_contexts_list.append(retrieved_context)    response_list.append(response)df = pd.DataFrame(    {        "user_input": user_input_list,        "retrieved_contexts": retrieved_contexts_list,        "response": response_list,        "reference": reference_list,    })pd.set_option("display.max_columns", None)pd.set_option("display.max_colwidth", 200)pd.set_option("display.width", 2000)print(df)
```

预期输出结果如下。

![alt text](04.png)

## 使用 Ragas 进行评估

```
import asynciofrom openai import AsyncOpenAIfrom pydantic import BaseModelfrom ragas import experimentfrom ragas.dataset import Datasetfrom ragas.metrics.collections import AnswerRelevancy, Faithfulness, ContextRecall, ContextPrecisionfrom ragas.llms import llm_factoryfrom ragas.embeddings.base import embedding_factoryclass EvalResult(BaseModel):    user_input: str    answer_relevancy: float    faithfulness: float    context_recall: float    context_precision: floatevaluator_client = AsyncOpenAI(    api_key=os.getenv(        "DASHSCOPE_API_KEY",        "sk-5e589e8d7788451fae664ec63be51685"    ),    base_url="https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/compatible-mode/v1",)evaluator_llm = llm_factory(    model="qwen3.6-plus",    client=evaluator_client,)evaluator_embeddings = embedding_factory(    provider="openai",    model="text-embedding-v4",    client=evaluator_client,)answer_relevancy = AnswerRelevancy(llm=evaluator_llm, embeddings=evaluator_embeddings)faithfulness = Faithfulness(llm=evaluator_llm)context_recall = ContextRecall(llm=evaluator_llm)context_precision = ContextPrecision(llm=evaluator_llm)@experiment(EvalResult)async def run_evaluation(row):    ar, f, cr, cp = await asyncio.gather(        answer_relevancy.ascore(            user_input=row["user_input"],            response=row["response"]        ),        faithfulness.ascore(            user_input=row["user_input"],            response=row["response"],            retrieved_contexts=row["retrieved_contexts"]        ),        context_recall.ascore(            user_input=row["user_input"],            retrieved_contexts=row["retrieved_contexts"],            reference=row["reference"]        ),        context_precision.ascore(            user_input=row["user_input"],            reference=row["reference"],            retrieved_contexts=row["retrieved_contexts"]        ),    )    return EvalResult(        user_input=row["user_input"],        answer_relevancy=ar.value,        faithfulness=f.value,        context_recall=cr.value,        context_precision=cp.value,    )dataset = Dataset.from_pandas(df, name="rag_eval", backend="inmemory")results = asyncio.run(run_evaluation.arun(dataset=dataset))df_results = results.to_pandas()print(df_results[["answer_relevancy", "faithfulness", "context_recall", "context_precision"]].mean())
```

预期输出结果如下。

```
Running experiment: 100%|██████████████████████| 3/3 [01:47<00:00, 35.98s/it]answer_relevancy     0.950449faithfulness         1.000000context_recall       1.000000context_precision    0.388889dtype: float64
```

说明：**context_precision 低是因为本文只简单使用`#`（Markdown 标题）来分块，导致切出来的文本块过大或者包含大量无关信息。

## 结 语

本文以 openGauss DataVec 官方文档为数据源，完整演示了如何利用 Ragas 框架，从检索质量和生成质量两个维度对 RAG 管道进行量化评估。

通过这次“体检”，我们确立了基础 RAG 的基线：生成端表现稳定，但受限于简单的切块方式，检索端的上下文精确率（0.38）成为了明显的短板。

参考资料

[1] Ragas 官网：（https://docs.ragas.io/en/stable/）

[2] Milvus 官网文档：

（https://milvus.io/docs/zh/integrate_with_ragas.md）

下一篇预告：

既然我们知道“检索结果里杂质太多”导致精确率下滑，那么除了在源头优化文档分块（如我们前面讲的 Unstructured），在检索末端加一道“滤网”也是极佳的选择。

![alt text](05.jpg)

下篇我们将引入 Jina AI 的 Reranker（重排器）。在 openGauss 向量粗排召回之后，用 Reranker 做一次精细排序，把最相关的资料挪到前面。
