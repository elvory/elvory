# 凯凯 · Kaikai (elvory)

宁夏大学软件工程本科生，主要用 Python 和 FastAPI 做大模型应用，关注结构化输出、RAG 检索和可复现评估。

*Software Engineering undergraduate · LLM applications & retrieval evaluation*

## 代表项目

### [AI Programming Tutor](https://github.com/elvory/ai-programming-tutor) · AI 编程辅导工作台

主导开发本地编程工作台，内置 **32 道算法题**，支持 Python、Java、C、C++ 的模板和编辑。后端用 JSON Schema 校验 DeepSeek 返回的结构化诊断，一次请求生成三条提示，界面按需逐级展开。切换题目或语言后，旧响应不会写入当前练习记录。

[查看工作台截图](https://github.com/elvory/ai-programming-tutor/blob/2985e69e420611d4812b3b0391057fb01fdab034/outputs/day2-live-ai.png) · [查看测试与验收](https://github.com/elvory/ai-programming-tutor#测试与验收)

### [RAG with Evaluation](https://github.com/elvory/rag-with-evaluation) · FastAPI 中文文档检索评估

用 BGE 和 ChromaDB 构建本地检索，对比三种切片长度，并在独立留出集上验证。一个失败案例：正确的请求体文档进了 Top 4，但回答所需的嵌套列表类型声明没被检索到。评估区分**文档命中**和**证据命中**，无需 DeepSeek API Key 即可运行。

[查看实验报告与逐题结果](https://github.com/elvory/rag-with-evaluation/blob/main/outputs/FINAL_PROJECT_REPORT.md#留出集逐题摘要) · [复现检索基线](https://github.com/elvory/rag-with-evaluation#跑检索基线)

![AI Programming Tutor 工作台：左侧是题目，中间是 Monaco 编辑器，右侧展示真实 DeepSeek 请求返回的三级提示](https://raw.githubusercontent.com/elvory/ai-programming-tutor/2985e69e420611d4812b3b0391057fb01fdab034/outputs/day2-live-ai.png)

## 学习记录

[AI-Study-2026](https://github.com/elvory/AI-Study-2026) · Python、数据结构与算法、PyTorch、Attention 和 RAG 的代码练习。
