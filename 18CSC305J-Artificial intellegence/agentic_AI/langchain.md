# langchain

## Index

- [1. LangChain Complete Guide: Level 1-3](#langchain-complete-guide-level-1-3)
  - [1.1 🎯 Level 1: Fundamentals](#level-1-fundamentals)
    - [1.1.1 What is LangChain?](#111-what-is-langchain)
    - [1.1.2 Installation](#112-installation)
    - [1.1.3 Basic Setup](#113-basic-setup)
    - [1.1.4 Simple Chat](#114-simple-chat)
    - [1.1.5 Prompt Templates](#115-prompt-templates)
    - [1.1.6 Chat Prompt Templates](#116-chat-prompt-templates)
    - [1.1.7 Simple Chains (LCEL)](#117-simple-chains-lcel)
  - [1.2 🚀 Level 2: Intermediate](#level-2-intermediate)
    - [1.2.1 Output Parsers](#121-output-parsers)
    - [1.2.2 Memory](#122-memory)
    - [1.2.3 Document Loading & Processing](#123-document-loading-processing)
    - [1.2.4 Embeddings & Vector Stores](#124-embeddings-vector-stores)
    - [1.2.5 Retrieval QA](#125-retrieval-qa)
    - [1.2.6 Agents (Basic)](#126-agents-basic)
  - [1.3 🔥 Level 3: Advanced](#level-3-advanced)
    - [1.3.1 Custom Tools](#131-custom-tools)
    - [1.3.2 Custom Chains](#132-custom-chains)
    - [1.3.3 Conversational RAG](#133-conversational-rag)
    - [1.3.4 Multi-Query Retrieval](#134-multi-query-retrieval)
    - [1.3.5 Streaming Responses](#135-streaming-responses)
    - [1.3.6 Custom Retriever](#136-custom-retriever)
    - [1.3.7 Complex Agent with Multiple Tools](#137-complex-agent-with-multiple-tools)
    - [1.3.8 Self-Querying Retriever](#138-self-querying-retriever)
  - [1.4 📚 Key Concepts Summary](#key-concepts-summary)
    - [1.4.1 LCEL (LangChain Expression Language)](#141-lcel-langchain-expression-language)
    - [1.4.2 Callbacks](#142-callbacks)
    - [1.4.3 Caching](#143-caching)
  - [1.5 🎓 Best Practices](#best-practices)
  - [1.6 🔗 Common Patterns](#common-patterns)
- [2. PromptTemplate](#prompttemplate)
  - [2.1 Runnable (LCEL) vs LangGraph](#21-runnable-lcel-vs-langgraph)
- [3. Memory](#memory)
  - [3.1 sessions(message History)](#31-sessionsmessage-history)
  - [3.2 hub & agent executor](#32-hub-agent-executor)
  - [3.3 tools (all including yt tool, serach tool, math tools, embeeding tools, index...](#33-tools-all-including-yt-tool-serach-tool-math-tools-embeed)
  - [3.4 sql toolkit vs mcp](#34-sql-toolkit-vs-mcp)
  - [3.5 stuff document chain text summarization vs map reduce summarization technique...](#35-stuff-document-chain-text-summarization-vs-map-reduce-sum)
  - [3.6 huggingfaceXlangchain features](#36-huggingfacexlangchain-features)

---

<a id="langchain-complete-guide-level-1-3"></a>

# 1. LangChain Complete Guide: Level 1-3

<a id="level-1-fundamentals"></a>

## 1.1 🎯 Level 1: Fundamentals

<a id="111-what-is-langchain"></a>

### 1.1.1 What is LangChain?
Framework for building LLM-powered applications with composable components.

<a id="112-installation"></a>

### 1.1.2 Installation
```bash
pip install langchain langchain-openai langchain-community
pip install python-dotenv  # for API keys
```

<a id="113-basic-setup"></a>

### 1.1.3 Basic Setup
```python
import os
from langchain_openai import ChatOpenAI
from dotenv import load_dotenv

load_dotenv()
os.environ["OPENAI_API_KEY"] = "your-api-key"

# Initialize LLM
llm = ChatOpenAI(model="gpt-3.5-turbo", temperature=0.7)
```

<a id="114-simple-chat"></a>

### 1.1.4 Simple Chat
```python
from langchain.schema import HumanMessage, SystemMessage

messages = [
    SystemMessage(content="You are a helpful assistant"),
    HumanMessage(content="What is Python?")
]

response = llm.invoke(messages)
print(response.content)
```

<a id="115-prompt-templates"></a>

### 1.1.5 Prompt Templates
```python
from langchain.prompts import PromptTemplate

# Basic template
template = "Tell me a {adjective} joke about {topic}"
prompt = PromptTemplate(template=template, input_variables=["adjective", "topic"])

# Generate prompt
formatted = prompt.format(adjective="funny", topic="cats")
print(formatted)
```

<a id="116-chat-prompt-templates"></a>

### 1.1.6 Chat Prompt Templates
```python
from langchain.prompts import ChatPromptTemplate

chat_template = ChatPromptTemplate.from_messages([
    ("system", "You are a {role}"),
    ("human", "{user_input}")
])

messages = chat_template.format_messages(
    role="travel guide",
    user_input="Best places in Japan?"
)

response = llm.invoke(messages)
```

<a id="117-simple-chains-lcel"></a>

### 1.1.7 Simple Chains (LCEL)
```python
from langchain_core.output_parsers import StrOutputParser

# Chain: Prompt → LLM → Output Parser
chain = prompt | llm | StrOutputParser()

result = chain.invoke({"adjective": "silly", "topic": "programmers"})
print(result)
```

---

<a id="level-2-intermediate"></a>

## 1.2 🚀 Level 2: Intermediate

<a id="121-output-parsers"></a>

### 1.2.1 Output Parsers

**String Parser**
```python
from langchain_core.output_parsers import StrOutputParser

parser = StrOutputParser()
chain = prompt | llm | parser
```

**JSON Parser**
```python
from langchain_core.output_parsers import JsonOutputParser
from langchain_core.pydantic_v1 import BaseModel, Field

class Joke(BaseModel):
    setup: str = Field(description="The setup of the joke")
    punchline: str = Field(description="The punchline")

parser = JsonOutputParser(pydantic_object=Joke)

prompt = PromptTemplate(
    template="Tell a joke.\n{format_instructions}",
    input_variables=[],
    partial_variables={"format_instructions": parser.get_format_instructions()}
)

chain = prompt | llm | parser
result = chain.invoke({})
```

<a id="122-memory"></a>

### 1.2.2 Memory

**Conversation Buffer Memory**
```python
from langchain.memory import ConversationBufferMemory

memory = ConversationBufferMemory()
memory.save_context({"input": "Hi!"}, {"output": "Hello! How can I help?"})

print(memory.load_memory_variables({}))
```

**Conversation with Memory**
```python
from langchain.chains import ConversationChain

conversation = ConversationChain(
    llm=llm,
    memory=ConversationBufferMemory()
)

print(conversation.predict(input="Hi, I'm Alice"))
print(conversation.predict(input="What's my name?"))
```

**Window Memory (Last N messages)**
```python
from langchain.memory import ConversationBufferWindowMemory

memory = ConversationBufferWindowMemory(k=2)  # Keep last 2 interactions
```

<a id="123-document-loading-processing"></a>

### 1.2.3 Document Loading & Processing

**Load Documents**
```python
from langchain_community.document_loaders import TextLoader, PyPDFLoader

# Text file
loader = TextLoader("document.txt")
docs = loader.load()

# PDF
pdf_loader = PyPDFLoader("document.pdf")
pages = pdf_loader.load_and_split()
```

**Text Splitting**
```python
from langchain.text_splitter import RecursiveCharacterTextSplitter

text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,
    chunk_overlap=200,
    length_function=len
)

chunks = text_splitter.split_documents(docs)
```

<a id="124-embeddings-vector-stores"></a>

### 1.2.4 Embeddings & Vector Stores

**Create Embeddings**
```python
from langchain_openai import OpenAIEmbeddings
from langchain_community.vectorstores import FAISS

# Initialize embeddings
embeddings = OpenAIEmbeddings()

# Create vector store
vectorstore = FAISS.from_documents(chunks, embeddings)

# Save/Load
vectorstore.save_local("faiss_index")
vectorstore = FAISS.load_local("faiss_index", embeddings)
```

**Similarity Search**
```python
query = "What is the main topic?"
results = vectorstore.similarity_search(query, k=3)

for doc in results:
    print(doc.page_content)
```

<a id="125-retrieval-qa"></a>

### 1.2.5 Retrieval QA

**Basic RAG**
```python
from langchain.chains import RetrievalQA

qa_chain = RetrievalQA.from_chain_type(
    llm=llm,
    chain_type="stuff",
    retriever=vectorstore.as_retriever()
)

answer = qa_chain.invoke("What is the document about?")
print(answer['result'])
```

**With Custom Prompt**
```python
from langchain.prompts import PromptTemplate

template = """Use the following context to answer the question.
If you don't know, say "I don't know".

Context: {context}

Question: {question}

Answer:"""

PROMPT = PromptTemplate(template=template, input_variables=["context", "question"])

qa_chain = RetrievalQA.from_chain_type(
    llm=llm,
    chain_type="stuff",
    retriever=vectorstore.as_retriever(),
    chain_type_kwargs={"prompt": PROMPT}
)
```

<a id="126-agents-basic"></a>

### 1.2.6 Agents (Basic)

**Simple Agent**
```python
from langchain.agents import load_tools, initialize_agent, AgentType

# Load tools
tools = load_tools(["wikipedia", "llm-math"], llm=llm)

# Initialize agent
agent = initialize_agent(
    tools,
    llm,
    agent=AgentType.ZERO_SHOT_REACT_DESCRIPTION,
    verbose=True
)

# Run
result = agent.run("What is the population of Tokyo in 2023?")
```

---

<a id="level-3-advanced"></a>

## 1.3 🔥 Level 3: Advanced

<a id="131-custom-tools"></a>

### 1.3.1 Custom Tools

**Create Custom Tool**
```python
from langchain.tools import Tool
from langchain.agents import initialize_agent

def get_word_length(word: str) -> int:
    """Returns the length of a word."""
    return len(word)

tools = [
    Tool(
        name="Word Length",
        func=get_word_length,
        description="Useful for getting the length of a word"
    )
]

agent = initialize_agent(tools, llm, agent=AgentType.ZERO_SHOT_REACT_DESCRIPTION)
```

**Using @tool Decorator**
```python
from langchain.tools import tool

@tool
def search_api(query: str) -> str:
    """Search for information using an API."""
    # Your API logic here
    return f"Results for: {query}"

tools = [search_api]
```

<a id="132-custom-chains"></a>

### 1.3.2 Custom Chains

**Sequential Chain**
```python
from langchain.chains import SequentialChain, LLMChain

# Chain 1: Generate synopsis
synopsis_prompt = PromptTemplate(
    input_variables=["title"],
    template="Write a synopsis for a movie titled '{title}'"
)
synopsis_chain = LLMChain(llm=llm, prompt=synopsis_prompt, output_key="synopsis")

# Chain 2: Generate review
review_prompt = PromptTemplate(
    input_variables=["synopsis"],
    template="Write a review based on this synopsis:\n{synopsis}"
)
review_chain = LLMChain(llm=llm, prompt=review_prompt, output_key="review")

# Combine
overall_chain = SequentialChain(
    chains=[synopsis_chain, review_chain],
    input_variables=["title"],
    output_variables=["synopsis", "review"]
)

result = overall_chain({"title": "The AI Revolution"})
```

**Router Chain**
```python
from langchain.chains.router import MultiPromptChain
from langchain.chains.router.llm_router import LLMRouterChain, RouterOutputParser

# Define specialized prompts
physics_template = """You are a physics expert. Answer: {input}"""
math_template = """You are a math expert. Answer: {input}"""

prompt_infos = [
    {"name": "physics", "description": "Good for physics questions", "prompt_template": physics_template},
    {"name": "math", "description": "Good for math questions", "prompt_template": math_template}
]

# Create router
destination_chains = {}
for p_info in prompt_infos:
    prompt = PromptTemplate(template=p_info['prompt_template'], input_variables=["input"])
    chain = LLMChain(llm=llm, prompt=prompt)
    destination_chains[p_info["name"]] = chain

router_chain = MultiPromptChain(...)  # Simplified
```

<a id="133-conversational-rag"></a>

### 1.3.3 Conversational RAG

**With Chat History**
```python
from langchain.chains import ConversationalRetrievalChain

qa = ConversationalRetrievalChain.from_llm(
    llm=llm,
    retriever=vectorstore.as_retriever(),
    return_source_documents=True
)

chat_history = []

# First question
result = qa({"question": "What is LangChain?", "chat_history": chat_history})
chat_history.append((result['question'], result['answer']))

# Follow-up
result = qa({"question": "Can you elaborate?", "chat_history": chat_history})
```

<a id="134-multi-query-retrieval"></a>

### 1.3.4 Multi-Query Retrieval

```python
from langchain.retrievers.multi_query import MultiQueryRetriever

retriever = MultiQueryRetriever.from_llm(
    retriever=vectorstore.as_retriever(),
    llm=llm
)

# Generates multiple queries for better retrieval
docs = retriever.get_relevant_documents("What is machine learning?")
```

<a id="135-streaming-responses"></a>

### 1.3.5 Streaming Responses

```python
from langchain.callbacks.streaming_stdout import StreamingStdOutCallbackHandler

llm = ChatOpenAI(
    temperature=0.7,
    streaming=True,
    callbacks=[StreamingStdOutCallbackHandler()]
)

chain = prompt | llm | StrOutputParser()
for chunk in chain.stream({"topic": "AI"}):
    print(chunk, end="", flush=True)
```

<a id="136-custom-retriever"></a>

### 1.3.6 Custom Retriever

```python
from langchain.schema import BaseRetriever, Document

class CustomRetriever(BaseRetriever):
    documents: list[Document]
    
    def get_relevant_documents(self, query: str) -> list[Document]:
        # Custom retrieval logic
        return [doc for doc in self.documents if query.lower() in doc.page_content.lower()]
    
    async def aget_relevant_documents(self, query: str) -> list[Document]:
        return self.get_relevant_documents(query)

retriever = CustomRetriever(documents=chunks)
```

<a id="137-complex-agent-with-multiple-tools"></a>

### 1.3.7 Complex Agent with Multiple Tools

```python
from langchain.agents import AgentExecutor, create_openai_tools_agent
from langchain.tools import WikipediaQueryRun
from langchain_community.utilities import WikipediaAPIWrapper

# Setup tools
wikipedia = WikipediaQueryRun(api_wrapper=WikipediaAPIWrapper())

tools = [
    wikipedia,
    search_api,  # Your custom tool
]

# Create agent
prompt = ChatPromptTemplate.from_messages([
    ("system", "You are a helpful assistant"),
    ("human", "{input}"),
    ("placeholder", "{agent_scratchpad}")
])

agent = create_openai_tools_agent(llm, tools, prompt)
agent_executor = AgentExecutor(agent=agent, tools=tools, verbose=True)

result = agent_executor.invoke({"input": "Tell me about LangChain and search for latest news"})
```

<a id="138-self-querying-retriever"></a>

### 1.3.8 Self-Querying Retriever

```python
from langchain.retrievers.self_query.base import SelfQueryRetriever
from langchain.chains.query_constructor.base import AttributeInfo

metadata_field_info = [
    AttributeInfo(name="source", description="The source document", type="string"),
    AttributeInfo(name="page", description="The page number", type="integer"),
]

retriever = SelfQueryRetriever.from_llm(
    llm=llm,
    vectorstore=vectorstore,
    document_contents="Research papers on AI",
    metadata_field_info=metadata_field_info
)

docs = retriever.get_relevant_documents("Papers from 2023 about GPT")
```

---

<a id="key-concepts-summary"></a>

## 1.4 📚 Key Concepts Summary

<a id="141-lcel-langchain-expression-language"></a>

### 1.4.1 LCEL (LangChain Expression Language)
```python
# Chain components with |
chain = prompt | llm | parser

# Parallel execution with RunnableParallel
from langchain_core.runnables import RunnableParallel

chain = RunnableParallel(
    joke=joke_chain,
    poem=poem_chain
)
```

<a id="142-callbacks"></a>

### 1.4.2 Callbacks
```python
from langchain.callbacks import StdOutCallbackHandler

chain.invoke(input_data, config={"callbacks": [StdOutCallbackHandler()]})
```

<a id="143-caching"></a>

### 1.4.3 Caching
```python
from langchain.cache import InMemoryCache
import langchain

langchain.llm_cache = InMemoryCache()
```

---

<a id="best-practices"></a>

## 1.5 🎓 Best Practices

1. **Always handle errors** with try-except blocks
2. **Use environment variables** for API keys
3. **Chunk documents appropriately** (1000-2000 chars)
4. **Add metadata** to documents for better retrieval
5. **Use streaming** for better UX with long responses
6. **Monitor token usage** to control costs
7. **Test prompts** iteratively for best results
8. **Use appropriate memory** type for your use case

---

<a id="common-patterns"></a>

## 1.6 🔗 Common Patterns

**RAG Pipeline**
```
Load → Split → Embed → Store → Retrieve → Generate
```

**Agent Flow**
```
Input → Reasoning → Tool Selection → Tool Execution → Response
```

**Chain Types**
- `stuff`: Put all docs in prompt (simple, token-limited)
- `map_reduce`: Summarize each doc, then combine
- `refine`: Iteratively refine answer with each doc
- `map_rerank`: Score each doc's answer, return best

---

This guide covers essential LangChain concepts from basics to advanced patterns. Practice each level before moving to the next!

---

<a id="prompttemplate"></a>

# 2. **PromptTemplate**

* A core LangChain abstraction for structuring prompts.
* Lets you define a **template string** with placeholders (like `{product}`), then fill them dynamically at runtime.
* Useful because LLMs respond better to structured, consistent prompts instead of messy string concatenation.
* Example:

  ```python
  from langchain.prompts import PromptTemplate

  prompt = PromptTemplate(
      input_variables=["product"],
      template="Write a tagline for {product}."
  )
  print(prompt.format(product="smartwatch"))
  ```
* In real systems, PromptTemplate is critical for **standardizing prompts across pipelines**—for chatbots, knowledge assistants, or content generation tools.

---

<a id="21-runnable-lcel-vs-langgraph"></a>

## 2.1 **Runnable (LCEL) vs LangGraph**

1. **Runnable / LCEL (LangChain Expression Language)**

   * LCEL makes LangChain components composable, like building blocks in a pipeline.
   * Each step is a **Runnable** (prompt → model → parser).
   * Encourages functional chaining: data flows through transforms.
   * Example: `prompt | llm | parser`
   * Ideal when you want **linear flows**—like passing user query → LLM → JSON output.
   * Industry use: building **ETL-like LLM workflows** (parse documents, enrich, then output summaries).

2. **LangGraph**

   * Built on top of LCEL but for **graphs instead of chains**.
   * Lets you design **state machines / DAGs (directed acyclic graphs)** where control flow depends on conditions.
   * Can implement loops, branching, memory, retries.
   * Example: Customer support bot where path depends on sentiment: positive → FAQ answer; negative → escalate to human.
   * Industry use: **multi-agent orchestration** or complex **decision trees with LLMs**.

---

Simple metaphor:

* **LCEL** = a train track, straight line, predictable stops.
* **LangGraph** = a metro map, multiple routes, branches, loops, and junctions.
 

---
---

- Langserver
- Langsmith

---

<a id="memory"></a>

# 3. Memory:
<a id="31-sessionsmessage-history"></a>

## 3.1 sessions(message History):
<a id="32-hub-agent-executor"></a>

## 3.2 hub & agent executor:
<a id="33-tools-all-including-yt-tool-serach-tool-math-tools-embeed"></a>

## 3.3 tools (all including yt tool, serach tool, math tools, embeeding tools, indexing tools ):
<a id="34-sql-toolkit-vs-mcp"></a>

## 3.4 sql toolkit vs mcp :
<a id="35-stuff-document-chain-text-summarization-vs-map-reduce-sum"></a>

## 3.5 stuff document chain text summarization vs map reduce summarization technique with single prompt and multiple prompt template vs refine chain summarization:
<a id="36-huggingfacexlangchain-features"></a>

## 3.6 huggingfaceXlangchain features:
##
