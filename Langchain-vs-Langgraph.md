LangChain : is used for linear workflows.
Cons:
1. It does not have constructs to make loops, conditions. It will have to be written via python code, that is why it works better only for linear workflows.



LangGraph : is used for complex workflows.


Install Langchain and ollama3.2:

brew install ollama
ollama --version
ollama list

Test if Ollama is Running
curl http://localhost:11434/api/tags

Quick Test in Python
python3 -c "from langchain_ollama import ChatOllama; llm = ChatOllama(model='llama3.2'); print('Ollama is working!')"


pip3 show langchain

pip3 install langchain langchain-ollama langchain-community

pip3 list
pip3 list | grep langchain

langchain                1.2.15
langchain-classic        1.0.3
langchain-community      0.4.1
langchain-core           1.2.29
langchain-ollama         1.1.0
langchain-text-splitters 1.1.1


### Langchain Example:

LangChain tools created with @tool decorator must be invoked using:

tool.invoke({"parameter_name": "value"})