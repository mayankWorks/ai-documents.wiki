## RAG (Retrieval augmentation generation)

Problem : LLMs are not trained on private data. Eg a book like Harry potter or your financial document.
So We need to find a way to effectively question answer over this document.

LLMs are not very effective with huge prompts.

Retrieval - retrieve info in chunks
augmentation - means we will take only relevant chunks
generation - means simply send to the LLM

How it does that, Langchain also provides a vector store and have vendor provided embedding model.
Examples:
1. embedding model : OpenAIEmbeddings
2. vector store db : PineconeVectorStore


## LangGraph

LangGraph ReAct agent with function calling - learnt to build this agent. Videos 92-97 are important.


## Reflection Agent

Generation prompt, Reflection prompt.


## MCP servers

MCP Inspector : to inspect the MCP server and test it.

llmtxts usage : Helps LLMs (like ChatGPT, Claude) understand and summarize a website's key content efficiently, rather than parsing complex HTML.


## Deep Agents

One example is Research Agents also available in GPT and claudecode.



