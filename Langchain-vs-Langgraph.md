LangChain : is used for linear workflows.
Cons:
1. It does not have constructs to make loops, conditions. It will have to be written via python code, that is why it works better only for linear workflows.


LangGraph : is used for complex workflows.


Install Langchain and ollama3.2:
```
brew install ollama
ollama --version
ollama list
```
Test if Ollama is Running

```curl http://localhost:11434/api/tags```

Quick Test in Python

```python3 -c "from langchain_ollama import ChatOllama; llm = ChatOllama(model='llama3.2'); print('Ollama is working!')"```


```pip3 show langchain

pip3 install langchain langchain-ollama langchain-community

pip3 list
pip3 list | grep langchain

langchain                1.2.15
langchain-classic        1.0.3
langchain-community      0.4.1
langchain-core           1.2.29
langchain-ollama         1.1.0
langchain-text-splitters 1.1.1
```

### Langchain Example:

LangChain tools created with @tool decorator must be invoked using:

```tool.invoke({"parameter_name": "value"})```


### Code:
```
from langchain_core.tools.base import BaseTool


from langchain_ollama import ChatOllama
from langchain_core.tools import tool
from langchain.agents import create_agent

# Define calculator tool using decorator
@tool
def calculator(expression: str) -> str:
    """Calculate mathematical expressions. Input should be a math expression like '25 * 4'"""
    try:
        result = eval(expression)
        return str(result)
    except Exception as e:
        return f"Error: {str(e)}"

# Define search tool (example)
@tool
def search(query: str) -> str:
    """Search for information. Input should be a search query."""
    return f"Search results for: {query} (This is a mock search tool)"

# Create tools list
tools: list[BaseTool] = [calculator, search]

# Initialize LLM
llm = ChatOllama(model="llama3.2", temperature=0)

# Create agent using new API
agent = create_agent(
    model=llm,
    tools=tools,
    system_prompt="You are a helpful assistant. Use the available tools when needed to answer questions accurately.",
    debug=True  # Enable verbose logging
)

# Run
if __name__ == "__main__":
    print("🤖 LangChain Agent with Ollama (llama3.2)")
    print("="*60)
    
    try:
        # Test 1: Math calculation
        print("\n📝 Test 1: Math Calculation")
        print("-" * 60)
        inputs = {
            "messages": [
                {"role": "user", "content": "What is 25 * 4?"}
            ]
        }
        
        # Stream the response (verbose output)
        for chunk in agent.stream(inputs, stream_mode="updates"):
            if "model" in chunk:
                messages = chunk["model"]["messages"]
                for msg in messages:
                    if hasattr(msg, 'content') and msg.content:
                        print(f"💬 Agent: {msg.content}")
            elif "tools" in chunk:
                messages = chunk["tools"]["messages"]
                for msg in messages:
                    print(f"🔧 Tool Result: {msg.content}")
        
        # Test 2: Simple question (no tool needed)
        print("\n" + "="*60)
        print("\n📝 Test 2: Simple Question (No Tool)")
        print("-" * 60)
        inputs2 = {
            "messages": [
                {"role": "user", "content": "What is the capital of France?"}
            ]
        }
        
        for chunk in agent.stream(inputs2, stream_mode="updates"):
            if "model" in chunk:
                messages = chunk["model"]["messages"]
                for msg in messages:
                    if hasattr(msg, 'content') and msg.content:
                        print(f"💬 Agent: {msg.content}")
        
        print("\n" + "="*60)
        print("✅ Agent execution completed successfully!")
        print("\n💡 This is a ReAct agent that:")
        print("   - Reasons about which tool to use")
        print("   - Takes actions (calls tools)")
        print("   - Observes results")
        print("   - Provides final answers")
        
    except Exception as e:
        print(f"\n❌ Error occurred: {e}")
        print("\n⚠️  Troubleshooting:")
        print("   1. Make sure Ollama is running: ollama serve")
        print("   2. Check if llama3.2 is installed: ollama list")
        print("   3. Install if needed: ollama pull llama3.2")

```