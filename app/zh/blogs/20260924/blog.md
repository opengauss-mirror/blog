---
title: '从元素级分区到智能分块：基于 Unstructured 与 openGauss DataVec 的 RAG 数据准备实践'
date: '2026-09-24'
category: 'blog'
tags: ['Unstructured', 'DataVec', 'RAG']
archives: '2026-09'
author: 'openGauss'
summary: '基于 Unstructured 与 openGauss DataVec，实践从元素级分区到智能分块的 RAG 数据准备流程。'
img: '/zh/blogs/20260924/01.webp'
times: '19:19'
---

随着向量数据库与大模型技术的成熟，RAG已成为AI落地的热门路径，openGauss DataVec原生向量引擎支持在关系型数据库上直接完成向量存储与检索。

![alt text](01.webp)

本专栏旨在系统梳理基于openGauss DataVec的RAG全链路开发实践，按照“全景体验→理解原理→优化质量→应用部署→进阶扩展”的逻辑推进，涵盖从数据准备、向量化、检索优化、评估调优，到服务部署、图谱扩展和NPU全本地化部署的完整技术栈。

上一篇我们引入了 Docling，通过布局分析与层级感知分块解决了复杂文档的结构保真问题。本篇继续深入“优化质量”阶段，聚焦另一个主流文档处理工具——Unstructured。与 Docling 侧重布局还原不同，Unstructured 的核心优势在于元素级分区与灵活的模块化分块策略，能够识别标题、段落、列表、代码块等文档元素，并按照标题层级将连续元素组合为语义完整的 chunk。

## 为何选择 openGauss + Unstructured

假设你在一家数据库厂商负责开发者文档的智能问答系统。用户经常提问：“openGauss 支持哪些向量操作符？”“我想在 openGauss 里做相似内容搜索，该从哪下手？”

这些问题的答案，散落在官方文档的各个角落——有的在操作符列表里，有的在代码示例中，有的在 [!NOTE] 注释里。文档结构大致是这样的：

![alt text](02.jpg)

如果用传统方式按固定字数切割，会面临三个典型问题：

× 代码示例被拦腰截断：一个完整的 SQL 示例被切到两个 chunk 里，大模型看到的是一段无法执行的残缺代码。

× 操作符描述与示例分离：<=> 的描述在一个 chunk 里，对应的示例却在另一个 chunk 里，检索时只能召回一半信息。

× 注释丢失上下文：[!NOTE] 注释被单独切出来，但读者不知道它针对的是哪个操作符。

问题出在哪里？

文档中的标题、列表、代码块、注释是不同类型的内容元素，它们之间的组合关系承载着语义。简单的字数切割会破坏这种关系。

Unstructured 正是为解决这一问题而设计的——它的核心思路是先识别元素类型，再按语义关系组合。

## Unstructured：面向 LLM 数据工作流的开源工具包

Unstructured 是一个专注于 LLM 数据预处理的开源工具包，旨在简化多种数据格式的摄取与转换，包括 PDF、HTML、Word、Markdown 等。

![alt text](03.jpg)

核心能力包括：

多格式支持：**PDF、HTML、Word、Markdown、图片等；

元素级分区：**自动检测文档中的标题、段落、列表、代码块、表格等元素类型；

模块化分块：**支持按标题、按字符、按语义等多种分块策略；

元数据提取：**为每个元素保留文件名、类型、语言、坐标等元信息；

生态兼容：**可与 LangChain、LlamaIndex 等框架无缝集成；

与 Docling 侧重布局分析与表格识别不同，Unstructured 更强调元素的细粒度识别与灵活的分块组合，适合需要按元素类型精细化处理文档的场景。

## 基于 openGauss 官方文档的 RAG 构建

以下通过 openGauss DataVec 官方文档（HTML 格式）的完整处理流程，演示 Unstructured 在 RAG 数据准备中的具体应用。

▐ 环境配置

（1）Docker环境

本文以容器方式启动openGauss实例，请确保已安装Docker。

Docker安装链接：**https://docs.docker.com/manuals/

若本地已安装 openGauss 或不需要以容器方式启动可跳过该步骤。

（2）uv环境**（Python包管理器，比传统pip+venv更快）

参考文档：**https://docs.astral.sh/uv/getting-started/installation/

```
# 使用脚本一键安装$ curl -LsSf https://astral.sh/uv/install.sh | sh# （可选）为 uv 命令启用 shell 自动补全$ echo 'eval "$(uv generate-shell-completion bash)"' >> ~/.bashrc# 刷新环境变量$ source ~/.bashrc# 验证是否安装成功$ uv --version
```

▐ 模型准备

LLM 和 Embeddings 模型

本文使用千问模型，通过大模型服务平台百炼控制台获取对应的 API Key 。

模型详细信息如下。

![alt text](04.webp)

▐ 启动 openGauss 实例

本文以容器方式启动 openGauss 实例。

```
# 启动容器$ docker run -d \    --name opengauss \    --privileged=true \    --restart=always \    -p 5432:5432 \    -e GS_PASSWORD=openGauss@123 \    -v ./opengauss:/var/lib/opengauss/data \    opengauss/opengauss:7.0.0-RC1# 确认容器正常运行$ docker psCONTAINER ID   IMAGE                           COMMAND                  CREATED       STATUS       PORTS                                         NAMES0b27fd4856a6   opengauss/opengauss:7.0.0-RC1   "entrypoint.sh gauss…"   4 hours ago   Up 4 hours   0.0.0.0:5432->5432/tcp, [::]:5432->5432/tcp   opengauss
```

说明：**openGauss 容器默认已存在 gaussdb 用户和 postgres 库，启动时使用环境变量GS_PASSWORD 指定用户密码。

▐ 配置项目环境

之后的操作均在该项目环境中进行。

```
# 创建并进入项目目录$ mkdir unstructured_rag && cd unstructured_rag# 创建虚拟环境$ uv venv# 安装依赖包$ uv pip install unstructured[md] openai psycopg2-binary tqdm
```

▐ 使用 Unstructured 处理文件

Unstructured 能够在unstructured数据中使用分块功能，通过partition 功能检测元数据和文档元素，并将元素后处理成更有用的“块”，以用于检索增强生成 (RAG) 等用例。有关支持的输入和输出格式的完整列表，请参阅官方文档（

https://docs.unstructured.io/open-source/introduction/supported-file-types）

本文以 Markdown 文件（https://gitcode.com/opengauss/openGauss-server/blob/master/src/gausskernel/storage/access/datavec/docs/zh/vector_functions_and_operators.md）作为源文件进行操作演示。

先将文档进行分区处理

```
from unstructured.partition.md import partition_mdfile = "./vector_functions_and_operators.md"elements = partition_md(filename=file)for index, element in enumerate(elements, start=1):    print(f"\n===== element {index} =====")    print(element)
```

预期输出结果如下。

```
===== element 1 =====向量函数和操作符===== element 2 =====Vector===== element 3 =====Vector 操作符......===== element 436 =====[!NOTE]说明 向量数据类型会和其他类型使用同样的函数名、操作符，为确保执行向量操作无误，建议对至少一个入参进行显式类型转换，如 SELECT l2_distance('[0,0]'::vector, '[3,4]');。
```

▐ 将文件分块处理

再将分区的结果进行分块处理，即将分区产生的连续的元素组合起来。

```
from unstructured.chunking.title import chunk_by_titlechunks = chunk_by_title(elements)for index, chunk in enumerate(chunks, start=1):    print(f"\n===== chunk {index} =====")    print(chunk.text)    print("*" * 20)    print(chunk.metadata.__dict__)
```

预期输出结果如下。

```
===== chunk 1 =====向量函数和操作符VectorVector 操作符********************{'file_directory': '.', 'filename': 'vector_functions_and_operators.md', 'filetype': 'text/markdown', 'languages': ['eng'], 'last_modified': '2026-04-23T11:52:23', 'orig_elements': [<unstructured.documents.elements.Title object at 0x7f6fcbbad990>, <unstructured.documents.elements.Title object at 0x7f6fcbbe2bd0>, <unstructured.documents.elements.Title object at 0x7f6fcbbe2a90>]}......===== chunk 38 =====TEXT/VARCHAR 转 Halfvec示例：openGauss=# SELECT '[1,2,3,4,5]'::halfvec;   halfvec    ------------- [1,2,3,4,5](1 row)Vector 转 Halfvec示例：openGauss=# SELECT '[1,2,3,4,5]'::vector::halfvec;   halfvec    ------------- [1,2,3,4,5](1 row)Halfvec 转 Vector示例：openGauss=# SELECT '[1,2,3,4,5]'::halfvec::vector(5);    vector      ------------- [1,2,3,4,5](1 row)[!NOTE]说明 向量数据类型会和其他类型使用同样的函数名、操作符，为确保执行向量操作无误，建议对至少一个入参进行显式类型转换，如 SELECT l2_distance('[0,0]'::vector, '[3,4]');。********************{'file_directory': '.', 'filename': 'vector_functions_and_operators.md', 'filetype': 'text/markdown', 'languages': ['eng'], 'last_modified': '2026-04-23T11:52:23', 'orig_elements': [<unstructured.documents.elements.Title object at 0x7f4f0f918210>, <unstructured.documents.elements.ListItem object at 0x7f4f0f91b4d0>, <unstructured.documents.elements.CodeSnippet object at 0x7f4f0f918c10>, <unstructured.documents.elements.Title object at 0x7f4f0fc6dc10>, <unstructured.documents.elements.ListItem object at 0x7f4f0fc6f150>, <unstructured.documents.elements.CodeSnippet object at 0x7f4f0fc6e850>, <unstructured.documents.elements.Title object at 0x7f4f0fc6e790>, <unstructured.documents.elements.ListItem object at 0x7f4f0fea9e50>, <unstructured.documents.elements.CodeSnippet object at 0x7f4f0fde8690>, <unstructured.documents.elements.Text object at 0x7f4f0fc82c90>]}
```

从以上结果可以看到每个分块的数据由 text（核心内容） 和 metadata（上下文背景） 两部分组成，最终需要的数据为 text 部分，因此需要进一步处理。

```
texts: list[Any] = []for chunk in chunks:    text = (chunk.text or "").strip()    if text:        texts.append(text)for index, text in enumerate(texts, start=1):    print(f"\n===== text {index} =====")    print(text)
```

预期输出结果如下。

```
===== text 1 =====向量函数和操作符VectorVector 操作符===== text 2 =====操作符 描述 + 元素级加法 - 元素级减法 * 元素级乘法 \= 等于 \<> 不等于 || 向量拼接 <-> 欧几里得距离 (L2) <#> 负内积 <=> 余弦距离 <+> 曼哈顿距离 (L1)......===== text 38 =====TEXT/VARCHAR 转 Halfvec示例：openGauss=# SELECT '[1,2,3,4,5]'::halfvec;   halfvec    ------------- [1,2,3,4,5](1 row)Vector 转 Halfvec示例：openGauss=# SELECT '[1,2,3,4,5]'::vector::halfvec;   halfvec    ------------- [1,2,3,4,5](1 row)Halfvec 转 Vector示例：openGauss=# SELECT '[1,2,3,4,5]'::halfvec::vector(5);    vector      ------------- [1,2,3,4,5](1 row)[!NOTE]说明 向量数据类型会和其他类型使用同样的函数名、操作符，为确保执行向量操作无误，建议对至少一个入参进行显式类型转换，如 SELECT l2_distance('[0,0]'::vector, '[3,4]');。
```

## 生成向量数据

▐ 初始化 Embeddings

使用 DASHSCOPE_API_KEY 环境变量指定 api_key。

```
import osfrom typing import List, Anyfrom openai import OpenAIclient = OpenAI(    api_key=os.getenv(        "DASHSCOPE_API_KEY"    ),    base_url="https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/compatible-mode/v1",)
```

定义使用 OpenAI 客户端生成文本嵌入的函数。

```
def batch_embedder(texts: List[str]) -> List[List[float]]:    vectors: List[List[float]] = []    max_batch_size = 10    for i in range(0, len(texts), max_batch_size):        batch = texts[i : i + max_batch_size]        response = client.embeddings.create(            input=batch,            model="text-embedding-v4",        )        vectors.extend(item.embedding for item in response.data)    return vectors
```

生成一个测试嵌入，并打印其维度及第一个元素。

```
vector = batch_embedder(["Is it okay?"])print(len(vector[0]))print(vector[0])
```

预期输出结果如下。

```
1024[-0.03726935014128685, -0.024831822142004967, 0.02821863442659378, 0.04081469401717186, 0.03643345832824707, -0.016703471541404724, -0.002462645061314106, 0.0009011984220705926, -0.055457256734371185, 0.14181376993656158, 0.03251340240240097, -0.033118702471256256, ......]
```

▐ 生成向量数据

将获取的 text 向量化处理，构造包含 ID、文本、向量数据的行式数据结构。

```
import uuidvectors = batch_embedder(texts)dim = len(vectors[0])rows: list[Any] = []for text, vector in zip(texts, vectors):    rows.append(        (            str(uuid.uuid4()),            text,            vector,        )    )print(dim, rows[0])
```

预期输出结果如下。

```
1024 ('cb32f8df-0486-4ad4-8fe7-23a6a275b14a', '向量函数和操作符\n\nVector\n\nVector 操作符', [0.019089097157120705, -0.002286019502207637, ......])
```

## 将向量数据载入 openGauss

▐ 连接 openGauss 数据库

```
import psycopg2conn = psycopg2.connect(    dbname = os.getenv("OG_DBNAME", "postgres"),    user = os.getenv("OG_USER", "gaussdb"),    password = os.getenv("OG_PASSWORD", "openGauss@123"),    host = os.getenv("OG_HOST", "localhost"),    port = int(os.getenv("OG_PORT", "5432")))cursor = conn.cursor()print(conn)print(cursor)
```

预期输出结果如下。

```
<connection object at 0x7fbc14e6fc40; dsn: 'user=gaussdb password=xxx dbname=postgres host=localhost port=5432', closed: 0><cursor object at 0x7fbc14a58130; closed: 0>
```

▐ 创建向量表

创建表之前先删除表，防止多次执行脚本时数据被重复写入。

```
from psycopg2 import sqltable_name = "unstructured_test"cursor.execute(    sql.SQL(        """        DROP TABLE IF EXISTS public.{table_name};        """    ).format(table_name=sql.Identifier(table_name)))
```

创建表，表结构对应在**<生成向量数据>**中构造出的行数据：

id`：每条 chunk 的唯一标识

content`：chunk 的原始文本内容

embedding`：`content`对应的向量表示

created_at`：插入时的时间戳

```
cursor.execute(    sql.SQL(        """        CREATE TABLE IF NOT EXISTS public.{table_name} (            id TEXT PRIMARY KEY,            content TEXT NOT NULL,            embedding vector({dim}) NOT NULL,            created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP        );        """    ).format(table_name=sql.Identifier(table_name), dim=sql.Literal(dim)),)conn.commit()
```

查询表是否创建成功且表结构是否正确。

```
cursor.execute(    sql.SQL(        """        SELECT column_name, data_type        FROM information_schema.columns        WHERE table_schema='public' AND table_name={table_name}        ORDER BY ordinal_position;    	"""    ).format(table_name=sql.Literal(table_name)),)print(cursor.fetchall())
```

预期输出结果如下。

```
[('id', 'text'), ('content', 'text'), ('embedding', 'vector'), ('created_at', 'timestamp without time zone')]
```

▐ 创建载入向量数据

将向量数据写入到表中。

```
cursor.executemany(    sql.SQL(        """        INSERT INTO public.{table_name} (id, content, embedding)        VALUES (%s, %s, %s)        """    )    .format(table_name=sql.Identifier(table_name))    .as_string(cursor),    rows,)conn.commit()
```

查询是否成功写入。

```
cursor.execute(    sql.SQL(        """        SELECT id, content FROM public.{table_name}        LIMIT 3;        """    )    .format(table_name=sql.Identifier(table_name))    .as_string(cursor), )print(cursor.fetchall())
```

预期输出结果如下。

```
[('04b052fc-104d-413b-b19d-cc67b599d1e4', '向量函数和操作符\n\nVector\n\nVector 操作符'), ('801866f9-02c9-4948-945a-dcc6a67211b9', '操作符 描述 + 元素级加法 - 元素级减法 * 元素级乘法 \\= 等于 \\<> 不等于 || 向量拼接 <-> 欧几里得距离 (L2) <#> 负内积 <=> 余弦距离 <+> 曼哈顿距离 (L1)'), ('f6268a01-1847-4088-bc17-3e19ed8b40fb', "描述：元素级加法。\n\n示例：\n\n``` openGauss=> select '[1,2,3]'::vector + '[4,5,6]'; ?column?\n\n[5,7,9] (1 row) ```\n\n描述：元素级减法。\n\n示例：\n\n``` openGauss=> select '[1,2,3]'::vector - '[4,5,6]'; ?column?\n\n[-3,-3,-3] (1 row) ```\n\n描述：元素级乘法。\n\n示例：\n\n``` openGauss=> select '[1,2,3]'::vector * '[4,5,6]'; ?column?\n\n[4,10,18] (1 row) ```\n\n\\=\n\n描述：等于。\n\n示例：\n\n``` openGauss=# select '[1,2,3]'::vector = '[4,5,6]'; ?column?\n\nf (1 row) ```\n\n\\<>\n\n描述：不等于。\n\n示例：\n\n``` openGauss=# select '[1,2,3]'::vector <> '[4,5,6]'; ?column?")]
```

## 构建 RAG 管道

![alt text](05.jpg)

▐ 将问题向量化处理

指定查询问题，并将问题向量化处理。

```
question = "openGauss支持哪些向量操作符？"question_vec = batch_embedder([question])[0]print(question_vec)
```

预期输出结果如下。

```
[-0.005004278849810362, 0.02674989216029644, -0.05009854584932327, 0.038640279322862625, 0.017689218744635582, -0.04733852669596672, ......]
```

▐ 执行向量检索

进行向量检索，取前 5 条最接近的结果。

```
topk: int = 5cursor.execute(    sql.SQL(        """        SELECT content FROM public.{table_name}        ORDER BY embedding <-> %s::vector        LIMIT %s::int;        """    ).format(table_name=sql.Identifier(table_name)),    (question_vec, topk),)contexts = [row[0] for row in cursor.fetchall()]print(contexts)
```

预期输出结果如下。

```
["描述：元素级加法。\n\n示例：\n\n``` openGauss=> select '[1,2,3]'::vector + '[4,5,6]'; ?column?\n\n[5,7,9] (1 row) ```\n\n描述：元素级减法。\n\n示例：\n\n``` openGauss=> select '[1,2,3]'::vector - '[4,5,6]'; ?column?\n\n[-3,-3,-3] (1 row) ```\n\n描述：元素级乘法。\n\n示例：\n\n``` openGauss=> select '[1,2,3]'::vector * '[4,5,6]'; ?column?\n\n[4,10,18] (1 row) ```\n\n\\=\n\n描述：等于。\n\n示例：\n\n``` openGauss=# select '[1,2,3]'::vector = '[4,5,6]'; ?column?\n\nf (1 row) ```\n\n\\<>\n\n描述：不等于。\n\n示例：\n\n``` openGauss=# select '[1,2,3]'::vector <> '[4,5,6]'; ?column?", "``` openGauss=# SELECT '[0,0]'::vector <+> '[3,4]'; ?column?\n\n    7\n\n(1 row) ```\n\nVector 函数", "``` openGauss=# SELECT subvector('[1,2,3,4,5]'::vector, 1, 3); subvector\n\n[1,2,3] (1 row) ```\n\nvector_dims\n\n描述：向量的维度数。\n\n返回类型：int\n\n示例：\n\n``` openGauss=# SELECT vector_dims('[1,2,3]'::vector); vector_dims\n\n       3\n\n(1 row) ```\n\nvector_norm\n\n描述：欧几里得范数。\n\n返回类型：float8\n\n示例：\n\n``` openGauss=# SELECT vector_norm('[3,4]'); vector_norm\n\n       5\n\n(1 row) ```\n\nVector 聚合函数", "t (1 row) ```\n\n||\n\n描述：向量拼接。\n\n示例：\n\n``` openGauss=> select '[1,2,3]'::vector || '[4,5,6]'; ?column?\n\n[1,2,3,4,5,6] (1 row) ```\n\n<->\n\n描述：欧几里得距离 (L2)。\n\n示例：\n\n``` openGauss=# SELECT '[0,0]'::vector <-> '[3,4]'; ?column?\n\n    5\n\n(1 row) ```\n\n<#>\n\n描述：负内积。\n\n示例：\n\n``` openGauss=# SELECT '[1,2]'::vector <#> '[3,4]'; ?column?\n\n  -11\n\n(1 row) ```\n\n<=>\n\n描述：余弦距离。\n\n示例：\n\n``` openGauss=# SELECT '[1,2]'::vector <=> '[2,4]'; ?column?\n\n    0\n\n(1 row) ```\n\n<+>\n\n描述：曼哈顿距离。\n\n示例：", "返回类型：float8\n\n示例：\n\n``` openGauss=# SELECT l1_distance('[0,0]'::vector, '[3,4]'); l1_distance\n\n       7\n\n(1 row) ```\n\nl2_distance\n\n描述：欧几里得距离 (L2)。\n\n返回类型：float8\n\n示例：\n\n``` openGauss=# SELECT l2_distance('[0,0]'::vector, '[3,4]'); l2_distance\n\n       5\n\n(1 row) ```\n\nl2_normalize\n\n描述：归一化（使用L2距离）。\n\n返回类型：vector\n\n示例：\n\n``` openGauss=# SELECT l2_normalize('[3,4]'::vector); l2_normalize\n\n[0.6,0.8] (1 row) ```\n\nsubvector\n\n描述：截取子向量。\n\n返回类型：vector\n\n示例："]
```

将检索到的文本转换为带编号的字符串，作为给大模型的参考资料。

```
context_text: str = ""    for i, c in enumerate(contexts, start=1):        context_text += f"[{i}] {c}\n\n"print(context_text)
```

预期输出结果如下。

```
[1] 描述：元素级加法。示例：``` openGauss=> select '[1,2,3]'::vector + '[4,5,6]'; ?column?[5,7,9] (1 row) ```描述：元素级减法。示例：``` openGauss=> select '[1,2,3]'::vector - '[4,5,6]'; ?column?[-3,-3,-3] (1 row) ```描述：元素级乘法。示例：``` openGauss=> select '[1,2,3]'::vector * '[4,5,6]'; ?column?[4,10,18] (1 row) ```\=描述：等于。示例：``` openGauss=# select '[1,2,3]'::vector = '[4,5,6]'; ?column?f (1 row) ```\<>描述：不等于。示例：``` openGauss=# select '[1,2,3]'::vector <> '[4,5,6]'; ?column?[2] ``` openGauss=# SELECT '[0,0]'::vector <+> '[3,4]'; ?column?    7(1 row) ```Vector 函数[3] ``` openGauss=# SELECT subvector('[1,2,3,4,5]'::vector, 1, 3); subvector[1,2,3] (1 row) ```vector_dims描述：向量的维度数。返回类型：int示例：``` openGauss=# SELECT vector_dims('[1,2,3]'::vector); vector_dims       3(1 row) ```vector_norm描述：欧几里得范数。返回类型：float8示例：``` openGauss=# SELECT vector_norm('[3,4]'); vector_norm       5(1 row) ```Vector 聚合函数[4] t (1 row) ```||描述：向量拼接。示例：``` openGauss=> select '[1,2,3]'::vector || '[4,5,6]'; ?column?[1,2,3,4,5,6] (1 row) ```<->描述：欧几里得距离 (L2)。示例：``` openGauss=# SELECT '[0,0]'::vector <-> '[3,4]'; ?column?    5(1 row) ```<#>描述：负内积。示例：``` openGauss=# SELECT '[1,2]'::vector <#> '[3,4]'; ?column?  -11(1 row) ```<=>描述：余弦距离。示例：``` openGauss=# SELECT '[1,2]'::vector <=> '[2,4]'; ?column?    0(1 row) ```<+>描述：曼哈顿距离。示例：[5] 返回类型：float8示例：``` openGauss=# SELECT l1_distance('[0,0]'::vector, '[3,4]'); l1_distance       7(1 row) ```l2_distance描述：欧几里得距离 (L2)。返回类型：float8示例：``` openGauss=# SELECT l2_distance('[0,0]'::vector, '[3,4]'); l2_distance       5(1 row) ```l2_normalize描述：归一化（使用L2距离）。返回类型：vector示例：``` openGauss=# SELECT l2_normalize('[3,4]'::vector); l2_normalize[0.6,0.8] (1 row) ```subvector描述：截取子向量。返回类型：vector示例：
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
====================思考过程====================Thinking Process:1.  **Analyze the Request:**    *   Role: Intelligent Q&A Assistant.    *   Task: Answer the user's question based *only* on the provided Context (References).    *   Rules:        1.  Only use provided context, no fabrication.        2.  If the answer isn't in the context, state "根据提供的资料，无法回答该问题" (Based on the provided materials, unable to answer this question).        3.  Keep the answer concise and accurate.    *   Input Context: A list of snippets describing vector operations, operators, and functions in openGauss.    *   User Question: "openGauss 支持哪些向量操作符？" (Which vector operators does openGauss support?)......====================完整回复====================根据提供的资料，openGauss 支持的向量操作符及其描述如下：- `+`：元素级加法- `-`：元素级减法- `*`：元素级乘法- `=`：等于- `<>`：不等于- `||`：向量拼接- `<->`：欧几里得距离 (L2)- `<#>`：负内积- `<=>`：余弦距离- `<+>`：曼哈顿距离
```

## 结 语

本文以 openGauss DataVec 官方文档为数据源，完整演示了 Unstructured 在 RAG 数据准备中的应用，覆盖从元素级分区、按标题智能分块、向量化到 openGauss 入库的端到端流程。

√ Unstructured 的核心使用：partition_md 元素级分区、chunk_by_title 按标题智能分块

√ 元素类型识别与元数据保留：Title、ListItem、CodeSnippet 等元素的精确识别，以及 orig_elements 溯源信息

√ 端到端数据准备链路：从原始 Markdown 文档 → 元素分区 → 智能分块 → 向量化 → openGauss 入库的完整流程

参考资料

[1] Unstructured 官网文档：（https://docs.unstructured.io/welcome）

[2] Milvus 官网文档：

（https://milvus.io/docs/zh/rag_with_milvus_and_unstructured.md）

下一篇预告：

数据质量环节到此完成——Docling 解决了复杂布局与表格的解析问题，Unstructured 补足了元素级分区与灵活分块的场景。但解析质量究竟提升了多少？检索召回是否真的更准？仅靠人工判断远远不够。

接下来我们将进入 “基线评估” 阶段，引入 Ragas 框架，对 RAG 系统进行量化评估，建立可对比的效果基线，为后续优化提供数据支撑。
