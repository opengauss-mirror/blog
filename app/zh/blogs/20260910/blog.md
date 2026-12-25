---
title: '面向企业级 RAG 的文档解析与分块：Docling 与 openGauss DataVec 集成实践'
date: '2026-09-10'
category: 'blog'
tags: ['Docling', 'DataVec', 'RAG']
archives: '2026-09'
author: 'openGauss'
summary: '使用 Docling 进行文档智能处理与分块，结合 openGauss DataVec 构建面向企业级 RAG 的完整链路。'
img: '/zh/blogs/20260910/01.png'
times: '10:46'
---

随着向量数据库与大模型技术的成熟，RAG已成为AI落地的热门路径，openGauss DataVec原生向量引擎支持在关系型数据库上直接完成向量存储与检索。

![alt text](01.png)

本专栏旨在系统梳理基于openGauss DataVec的RAG全链路开发实践，按照“全景体验→理解原理→优化质量→应用部署→进阶扩展”的逻辑推进，涵盖从数据准备、向量化、检索优化、评估调优，到服务部署、图谱扩展和NPU全本地化部署的完整技术栈。

前两篇已帮助读者建立RAG 的运作机制原理认知。但真实业务场景中，知识库通常由 PDF、Word、Excel 等多格式非结构化文档构成，文档解析与分块策略直接决定了检索召回的质量上限，进而影响最终的生成效果。本文聚焦**Docling——由IBM研究院开源的文档智能处理框架**，系统讲解如何通过专业文档解析与层级感知分块，为RAG构建高质量的数据入口。

## 为何选择 openGauss + Docling

假设你在一家金融机构负责搭建合规文档的智能问答系统。手上有数千份 PDF 格式的监管文件、年报和内部制度文档，这些文档包含大量复杂表格、多级标题层级、页眉页脚、图文混排等元素。

你按照网上常见的教程，用 PyMuPDF 把 PDF 转成纯文本，然后按固定字数切分 chunk，存入向量数据库，接上大模型。**结果呢？

× 用户问“2025 年 Q3 不良贷款率是多少”，系统召回的是一段散落在页面底部的页脚文字，完全没提到数据。

× 用户问“资本充足率的监管要求”，系统召回的是表格的碎片化文本，行列关系完全丢失，大模型根本无法理解。

× 更糟的是，文档的章节层级被打散了，同一个主题下的内容被切分到不同的 chunk 中，召回的上下文支离破碎。

![alt text](02.jpg)

问题出在哪里？

不是向量数据库不行，不是大模型不行——是文档解析这个“第一公里”没走好。

Docling 正是为解决这个问题而生的工具。

## Docling：文档智能处理框架

Docling 是由 IBM 研究院主导开发的开源文档智能处理框架，采用统一的文档表示模型，集成 DocLayNet 布局分析与 TableFormer 表格识别等算法，实现了对 PDF、Office 及图像等多模态文档在转换过程中的语义保真与布局还原。

核心能力包括：

多格式支持：**PDF、DOCX、PPTX、HTML、图片、Markdown；

高级 PDF 理解：**页面布局、阅读顺序、表格结构、代码、公式、图像分类；

OCR 支持：**扫描版 PDF 和图片的文字识别；

层级结构保留：**输出带标题路径的结构化数据，为智能分块奠定基础；

生态集成：**与 LangChain、LlamaIndex 等主流框架无缝集成；

Docling 已被 Thoughtworks 技术雷达收录，被评价为解决“文档处理最后一公里”问题的关键工具。相关 benchmark 显示，采用 Docling 进行层级分块和图像描述的方案，RAG 准确率达到 94.1%（±1.6%），显著优于传统方案通常的 70%-80% 水平。

## 基于 openGauss 官方文档的 RAG 构建

以下通过 openGauss DataVec 官方文档（HTML 格式）的完整处理流程，演示 Docling 在 RAG 数据准备中的具体应用。

▐ 环境配置

（1）Docker环境

本文以容器方式启动openGauss实例，请确保已安装Docker。

Docker安装链接：**https://docs.docker.com/manuals/

（2）uv环境**（Python包管理器，比传统pip+venv更快）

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
# 启动容器$ docker run -d \    --name opengauss \    --privileged=true \    --restart=always \    -p 5432:5432 \    -e GS_PASSWORD=openGauss@123 \    -v ./opengauss:/var/lib/opengauss/data \    opengauss/opengauss:7.0.0-RC1# 确认容器正常运行$ docker psCONTAINER ID   IMAGE                           COMMAND                  CREATED       STATUS       PORTS                                         NAMES0b27fd4856a6   opengauss/opengauss:7.0.0-RC1   "entrypoint.sh gauss…"   4 hours ago   Up 4 hours   0.0.0.0:5432->5432/tcp, [::]:5432->5432/tcp   opengauss
```

说明：**openGauss 容器默认已存在 gaussdb 用户和 postgres 库，启动时使用环境变量GS_PASSWORD 指定用户密码。

▐ 配置项目环境

```
# 创建并进入项目目录$ mkdir docling_rag && cd docling_rag# 创建虚拟环境$ uv venv# 安装依赖包$ uv pip install docling openai psycopg2-binary tqdm
```

之后的操作均在该项目环境中进行。

▐ 使用 Docling 处理文件

Docling 的核心优势在于能将复杂的 PDF、Word、PPT 等文档高质量地转换为统一、表达丰富的 DoclingDocument 表示格式，并支持多种导出格式和选项。有关支持的输入和输出格式的完整列表，请参阅官方文档（https://docling-project.github.io/docling/usage/supported_formats/）。

将**HTML**文件转换为 DoclingDocument 格式

```
from docling.document_converter import DocumentConverterconverter = DocumentConverter()source = "https://docs.opengauss.org/zh/docs/latest/datavec/datavec_overview.html"doc = converter.convert(source).documentprint(doc)
```

预期输出结果如下。

```
schema_name='DoclingDocument' version='1.10.0' name='datavec_overview' origin=DocumentOrigin(mimetype='text/html', binary_hash=7477499220466221947, filename='datavec_overview.html', uri=None) furniture=GroupItem(self_ref='#/furniture', parent=None, children=[], content_layer=<ContentLayer.FURNITURE: 'furniture'>, meta=None, name='_root_', label=<GroupLabel.UNSPECIFIED: 'unspecified'>) body=GroupItem(self_ref='#/body', parent=None, children=[RefItem(cref='#/texts/0'), RefItem(cref='#/texts/1'), RefItem(cref='#/texts/2'), RefItem(cref='#/texts/3'), RefItem(cref='#/texts/4'), RefItem(cref='#/texts/5'), RefItem(cref='#/texts/6'), RefItem(cref='#/texts/7')], ......
```

▐ 将文件分块处理

本直接将整个文档存入向量数据库效果不佳。我们需要将其切分成更小的、有语义的片段（chunks）。

从 DoclingDocument 出发，原则上存在两种可能的分块方法：

将 DoclingDocument 导出为 Markdown（或类似格式），然后作为后处理步骤执行用户定义的分块操作，例如使用 LangChain

使用原生 Docling 分块器，即直接在 DoclingDocument 上操作

本文使用原生的 Docling 分块器 Hierarchical Chunker。

```
from docling_core.transforms.chunker import HierarchicalChunkerchunker = HierarchicalChunker()chunks = chunker.chunk(doc)for index, chunk in enumerate(chunks, start=1):    print(f"\n===== chunk {index} =====")    print(chunk)
```

预期输出结果如下。

```
===== chunk 1 =====text='本特性自openGauss 6.0.3版本开始引入。' meta=DocMeta(schema_name='docling_core.transforms.chunker.DocMeta', version='1.0.0', doc_items=[TextItem(self_ref='#/texts/9', parent=RefItem(cref='#/texts/8'), children=[], content_layer=<ContentLayer.BODY: 'body'>, meta=None, label=<DocItemLabel.TEXT: 'text'>, prov=[], source=[], comments=[], orig='本特性自openGauss 6.0.3版本开始引入。', text='本特性自openGauss 6.0.3版本开始引入。', formatting=None, hyperlink=None)], headings=['DataVec向量数据库 ', '可获得性 '], captions=None, origin=DocumentOrigin(mimetype='text/html', binary_hash=7477499220466221947, filename='datavec_overview.html', uri=None))......===== chunk 28 =====text='版权所有 ©  openGauss 2026 保留一切权利' meta=DocMeta(schema_name='docling_core.transforms.chunker.DocMeta', version='1.0.0', doc_items=[TextItem(self_ref='#/texts/87', parent=RefItem(cref='#/texts/68'), children=[], content_layer=<ContentLayer.BODY: 'body'>, meta=None, label=<DocItemLabel.TEXT: 'text'>, prov=[], source=[], comments=[], orig='版权所有 ©  openGauss 2026 保留一切权利', text='版权所有 ©  openGauss 2026 保留一切权利', formatting=None, hyperlink=None)], headings=['DataVec向量数据库 ', '使用场景 '], captions=None, origin=DocumentOrigin(mimetype='text/html', binary_hash=7477499220466221947, filename='datavec_overview.html', uri=None))
```

从以上结果可以看到每个分块的数据由 text（核心内容） 和 meta（上下文背景） 两部分组成，最终需要的数据为 text 部分，因此需要进一步处理。

```
texts: list[Any] = []for chunk in chunks:    text = (chunk.text or "").strip()    if text:        texts.append(text)for index, text in enumerate(texts, start=1):    print(f"\n===== text {index} =====")    print(text)
```

预期输出结果如下。

```
===== text 1 =====本特性自openGauss 6.0.3版本开始引入。===== text 2 =====openGauss DataVec 向量数据库是一个基于openGauss的向量引擎， 提供向量数据类型的存储、检索。在处理大规模高维向量数据时，能够提供快速、准确的检索结果。适用于智能知识检索、 检索增强生成 RAG(Retrieval-Augmented Generation) 等各种复杂应用场景的智能应用。......===== text 28 =====版权所有 ©  openGauss 2026 保留一切权利
```

## 生成向量数据

▐ 初始化 Embeddings

使用 DASHSCOPE_API_KEY 环境变量指定 api_key。

```
import osfrom typing import List, Anyfrom openai import OpenAIclient = OpenAI(    api_key=os.getenv(        "DASHSCOPE_API_KEY"    ),    base_url="https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/compatible-mode/v1",)
```

定义使用 OpenAI 客户端生成文本嵌入的函数。

```
def batch_embedder(texts: List[str]) -> List[List[float]]:    vectors: List[List[float]] = []    max_batch_size: int = 10    for i in range(0, len(texts), max_batch_size):        batch = texts[i: i + max_batch_size]        response = client.embeddings.create(            input=batch,            model="text-embedding-v4",        )        vectors.extend(item.embedding for item in response.data)    return vectors
```

生成一个测试嵌入，并打印其维度及第一个元素。

```
vector = batch_embedder(["Is it okay?"])print(len(vector[0]))print(vector[0])
```

预期输出结果如下。

```
1024[-0.03726935014128685, -0.024831822142004967, 0.02821863442659378, 0.04081469401717186, 0.03643345832824707, -0.016703471541404724, ......]
```

▐ 生成向量数据

将获取的 text 向量化处理，构造包含 ID、文本、向量数据、元数据 JSON 的行式数据结构。

```
import uuidimport jsonvectors = batch_embedder(texts)dim = len(vectors[0])rows: list[Any] = []for i, (text, vector) in enumerate(zip(texts, vectors)):    rows.append(        (            str(uuid.uuid4()),            text,            vector,            json.dumps({"source": source, "chunk_index": i}, ensure_ascii=False),        )    )print(dim, rows[0])
```

预期输出结果如下。

```
1024 ('b8f54eda-e100-425c-9a55-38404a278f9c', '本特性自openGauss 6.0.3版本开始引入。', [-0.011304672807455063, 0.013176502659916878, -0.006658260710537434, 0.004182139411568642, -0.012962790206074715, -0.045071303844451904, ......], '{"source": "https://docs.opengauss.org/zh/docs/latest/datavec/datavec_overview.html", "chunk_index": 0}')
```

## 将向量数据载入 openGauss

▐ 连接 openGauss 数据库

```
import psycopg2conn = psycopg2.connect(    dbname = os.getenv("OG_DBNAME", "postgres"),    user = os.getenv("OG_USER", "gaussdb"),    password = os.getenv("OG_PASSWORD", "openGauss@123"),    host = os.getenv("OG_HOST", "localhost"),    port = int(os.getenv("OG_PORT", "5432")))cursor = conn.cursor()print(conn)print(cursor)
```

预期输出结果如下。

```
<connection object at 0x7f0dfd733100; dsn: 'user=gaussdb password=xxx dbname=postgres host=localhost port=5432', closed: 0><cursor object at 0x7f0dfd3cb100; closed: 0>
```

▐ 创建向量表

创建表之前先删除表，防止多次执行脚本时数据被重复写入。

```
from psycopg2 import sqltable_name = "docling_test"cursor.execute(    sql.SQL(        """        DROP TABLE IF EXISTS public.{table_name};        """    ).format(table_name=sql.Identifier(table_name)))
```

创建表，表结构对应在**<生成向量数据>**中构造出的行数据：

id`：每条 chunk 的唯一标识

content`：chunk 的原始文本内容

embedding`：`content`对应的向量表示

metadata`：结构化元信息

created_at`：插入时的时间戳

```
cursor.execute(    sql.SQL(        """        CREATE TABLE IF NOT EXISTS public.{table_name} (            id TEXT PRIMARY KEY,            content TEXT NOT NULL,            embedding vector({dim}) NOT NULL,            metadata JSONB,            created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP        );        """    ).format(table_name=sql.Identifier(table_name), dim=sql.Literal(dim)),)conn.commit()
```

查询表是否创建成功且表结构是否正确。

```
cursor.execute(    sql.SQL(        """        SELECT column_name, data_type        FROM information_schema.columns        WHERE table_schema='public' AND table_name={table_name}        ORDER BY ordinal_position;    	"""    ).format(table_name=sql.Literal(table_name)),)print(cursor.fetchall())
```

预期输出结果如下。

```
[('id', 'text'), ('content', 'text'), ('embedding', 'vector'), ('metadata', 'jsonb'), ('created_at', 'timestamp without time zone')]
```

▐ 创建载入向量数据

将向量数据写入到表中。

```
cursor.executemany(    sql.SQL(        """        INSERT INTO public.{table_name} (id, content, embedding, metadata)        VALUES (%s, %s, %s, %s::jsonb)        """    )    .format(table_name=sql.Identifier(table_name))    .as_string(cursor),    rows,)conn.commit()
```

查询是否成功写入。

```
cursor.execute(    sql.SQL(        """        SELECT id, content FROM public.{table_name}        LIMIT 3;        """    )    .format(table_name=sql.Identifier(table_name))    .as_string(cursor), )print(cursor.fetchall())
```

预期输出结果如下。

```
[('7c7c67b0-87ac-4a65-9cc0-5fbd825d1406', '本特性自openGauss 6.0.3版本开始引入。'), ('34f55878-c234-4ccd-a0fb-dacf216f9c72', 'openGauss DataVec 向量数据库是一个基于openGauss的向量引擎， 提供向量数据类型的存储、检索。在处理大规模高维向量数据时，能够提供快速、准确的检索结果。适用于智能知识检索、 检索增强生成 RAG(Retrieval-Augmented Generation) 等各种复杂应用场景的智能应用。'), ('a3dccf20-ace5-41be-b45d-b90fff626c52', 'DataVec目前支持的向量功能有：精确和近似的最近邻搜索、L2距离&余弦距离&内积、向量索引、向量操作函数和操作符。作为openGauss的内核特性，DataVec使用熟悉的SQL语法操作向量，简化了用户使用向量数据库的过程。')]
```

## 构建 RAG 管道

▐ 将问题向量化处理

指定查询问题，并将问题向量化处理。

```
question = "openGauss支持哪些向量数据类型"question_vec = batch_embedder([question])[0]print(question_vec)
```

预期输出结果如下。

```
[-0.0018750301096588373, 0.05385503172874451, -0.05283939093351364, 0.020286783576011658, 0.02252640388906002, -0.017109649255871773, ......]
```

▐ 执行向量检索

进行向量检索，取前 5 条最接近的结果。

```
topk: int = 5cursor.execute(    sql.SQL(        """        SELECT content FROM public.{table_name}        ORDER BY embedding <-> %s::vector        LIMIT %s::int;        """    )    .format(table_name=sql.Identifier(table_name)),    (question_vec, topk),)contexts = [row[0] for row in cursor.fetchall()]print(contexts)
```

预期输出结果如下。

```
['DataVec目前支持的向量功能有：精确和近似的最近邻搜索、L2距离&余弦距离&内积、向量索引、向量操作函数和操作符。作为openGauss的内核特性，DataVec使用熟悉的SQL语法操作向量，简化了用户使用向量数据库的过程。', 'openGauss DataVec 向量数据库是一个基于openGauss的向量引擎， 提供向量数据类型的存储、检索。在处理大规模高维向量数据时，能够提供快速、准确的检索结果。适用于智能知识检索、 检索增强生成 RAG(Retrieval-Augmented Generation) 等各种复杂应用场景的智能应用。', '- [vector](vector_data_type.html#vector) - float向量，最高支持16000维\n- [bitvec](vector_data_type.html#bit) - bit向量，最高支持83,886,080维\n- [sparsevec](vector_data_type.html#sparsevec) - sparse向量，最高支持1,000,000,000维，最高支持16000非零元素数\n- [halfvec](vector_data_type.html#halfvec) - halfvec向量，最高支持16000维', '支持向量类型与普通类型转换、距离计算、向量计算等，具体可参考 [向量函数和操作符](vector_functions_and_operators.html)', 'openGauss DataVec 提供Python、Java、Node.js、Go等多语言生态对接，让你能够通过API调用，快速使能向量数据库能力。同时， DataVec拥抱开源第三方组件，在RAG场景下做到快速兼容，多样选择。 更详细的指导，参考 [向量数据库工具编排使用](dify.html)']
```

将检索到的文本转换为带编号的字符串，作为给大模型的参考资料。

```
context_text: str = ""for i, c in enumerate(contexts, start=1):    context_text += f"[{i}] {c}\n\n"print(context_text)
```

预期输出结果如下。

```
[1] DataVec目前支持的向量功能有：精确和近似的最近邻搜索、L2距离&余弦距离&内积、向量索引、向量操作函数和操作符。作为openGauss的内核特性，DataVec使用熟悉的SQL语法操作向量，简化了用户使用向量数据库的过程。[2] openGauss DataVec 向量数据库是一个基于openGauss的向量引擎， 提供向量数据类型的存储、检索。在处理大规模高维向量数据时，能够提供快速、准确的检索结果。适用于智能知识检索、 检索增强生成 RAG(Retrieval-Augmented Generation) 等各种复杂应用场景的智能应用。[3] - [vector](vector_data_type.html#vector) - float向量，最高支持16000维- [bitvec](vector_data_type.html#bit) - bit向量，最高支持83,886,080维- [sparsevec](vector_data_type.html#sparsevec) - sparse向量，最高支持1,000,000,000维，最高支持16000非零元素数- [halfvec](vector_data_type.html#halfvec) - halfvec向量，最高支持16000维[4] 支持向量类型与普通类型转换、距离计算、向量计算等，具体可参考 [向量函数和操作符](vector_functions_and_operators.html)[5] openGauss DataVec 提供Python、Java、Node.js、Go等多语言生态对接，让你能够通过API调用，快速使能向量数据库能力。同时， DataVec拥抱开源第三方组件，在RAG场景下做到快速兼容，多样选择。 更详细的指导，参考 [向量数据库工具编排使用](dify.html)
```

▐ 构建 RAG 管道

构建上下文，为 LLM 定义系统和用户提示。

```
from openai.types.chat import ChatCompletionMessageParamSYSTEM_PROMPT = """你是一个智能问答助手。你的任务是根据提供的参考资料（Context）回答用户问题。请遵循以下规则：1. 仅根据参考资料回答，不要编造信息。2. 如果资料中没有答案，请直接说“根据提供的资料，无法回答该问题”。3. 回答要简洁、准确。"""USER_PROMPT_TEMPLATE = """请根据以下参考资料回答问题。<参考资料>{contexts_text}</参考资料><问题>{question}</问题>请开始回答："""messages: List[ChatCompletionMessageParam] = [    {"role": "system", "content": SYSTEM_PROMPT},    {        "role": "user",        "content": USER_PROMPT_TEMPLATE.format(            contexts_text=context_text, question=question        ),    },]
```

调用大模型得到最终回答。

```
completion = client.chat.completions.create(    model="qwen3.5-plus",    messages=messages,    extra_body={"enable_thinking": True},    stream=True,)is_answering = Falseprint("\n" + "=" * 20 + "思考过程" + "=" * 20)for chunk in completion:    delta = chunk.choices[0].delta    if hasattr(delta, "reasoning_content") and delta.reasoning_content is not None:        if not is_answering:            print(delta.reasoning_content, end="", flush=True)    if hasattr(delta, "content") and delta.content:        if not is_answering:            print("\n" + "=" * 20 + "完整回复" + "=" * 20)            is_answering = True        print(delta.content, end="", flush=True)
```

预期输出结果如下。

```
====================思考过程====================Thinking Process:1.  **Analyze the Request:**    *   Role: Intelligent Q&A Assistant.    *   Task: Answer the user's question based *only* on the provided context (References).    *   Rules:        1.  Use only provided information (no hallucination).        2.  If the answer isn't in the context, state "根据提供的资料，无法回答该问题".        3.  Keep the answer concise and accurate.    *   Input Context: 5 references about openGauss DataVec.    *   User Question: "openGauss 支持哪些向量数据类型" (Which vector data types does openGauss support?)2.  **Scan the Context for Keywords:**......====================完整回复====================根据参考资料，openGauss 支持的向量数据类型包括：1. vector（float 向量）2. bitvec（bit 向量）3. sparsevec（sparse 向量）4. halfvec（halfvec 向量）
```

## 结 语

从企业级文档解析的实际需求出发，引入 Docling 专业解析工具，本文完成了从 HTML 等多格式文档到结构化分块、再到 openGauss DataVec 向量入库的端到端实践。

√ Docling 的核心使用：多格式文档解析、DocLayNet 布局分析、TableFormer 表格识别与层级结构保留

√ HierarchicalChunker 智能分块：基于文档层级结构的感知分块方法，每个 chunk 携带完整标题路径

√ 端到端数据准备链路：从原始复杂文档 → 结构化分块 → 向量化 → openGauss 入库的完整流程

√ 效果验证方法：通过对比实验量化文档解析质量对检索召回和回答准确性的影响

参考资料

[1] Docling 官网文档：（https://docling-project.github.io/docling/）

[2] Milvus 官网文档：

（https://milvus.io/docs/zh/build_RAG_with_milvus_and_docling.md）

![alt text](04.jpg)

下一篇预告：

我们将继续深入数据质量环节——使用 Unstructured 处理更为复杂的文档格式（如邮件、HTML 片段、扫描件等），探索其在文档清洗、分块和元数据提取方面的能力，并与 Docling 进行横向对比。
