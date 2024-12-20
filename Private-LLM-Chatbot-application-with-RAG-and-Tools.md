# Private LLM Chatbot application with RAG and Tools

The purpose of this document is to share what I learned while developing a chatbot program.

## Environment

- SpringBoot 3.3.5 `https://spring.io/projects/spring-boot`
- LangChain4j 0.36.2 `https://docs.langchain4j.dev/`
- Ollama 0.5.1 `https://ollama.com`

## LLM(Large Language Model)
- nomic-embed-text `https://ollama.com/library/nomic-embed-text`
- hf.co/LGAI-EXAONE/EXAONE-3.5-7.8B-Instruct-GGUF `https://huggingface.co/LGAI-EXAONE/EXAONE-3.5-7.8B-Instruct-GGUF`
- llama3.2 `https://ollama.com/library/llama3.2`

 
## RAG(Retrieval-Augmented Generation)
The RAG process is divided into 2 distinct phases: indexing and retrieval

1. Indexing(Preprocess) https://docs.langchain4j.dev/tutorials/rag#indexing

   - Nomic-embed-text model is used to embedding the document data, which is split into paragraphs or lines.
   - The embedding data is stored in embedding vector stores such as In-memory or Redis. `https://docs.langchain4j.dev/tutorials/embedding-stores`   
   - Embedding model and Language Chat Model don't need to be the same model.

2. Retrieval https://docs.langchain4j.dev/tutorials/rag#retrieval
   - The user query should be confirmed to relate to the appropriate RAG document. It is too hard to develop.
   - Query routing is one of the most important parts of the RAG process.


## Tools (Function Calling) 
- https://docs.langchain4j.dev/tutorials/tools
- All models are not supported by Tools. LGAI-EXAONE 3.5 is not supported Tools.

## Under development
- Streaming Response case is not fully implemented yet. It is under development. (12/18/2024)
  - In streaming mode in Ollama, It is not support yet in Langchain4j.
  - https://github.com/langchain4j/langchain4j/pull/2210 Ollama: support tools in streaming mode. 1.0.0-alpha1


Thank you for reading this document.