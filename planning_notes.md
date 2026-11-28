# Planning Notes: LangChain RAG API

Complete each section before submitting. Replace every TODO with your own notes.

## 1. System Goal

- User or role: Internal reliability engineers who need incident guidance during an outage.
- Business problem: Engineers ask what to do during incidents such as checkout errors, rollbacks, status page updates, API key exposure, rate limits, and export delays. A general model may give generic advice that does not match company procedure.
- Approved knowledge source: Approved reliability runbook chunks stored in Chroma and retrieved by similarity search.
- Endpoint route: POST /api/ask

## 2. Manual RAG Workflow Map

Name the manual RAG steps this LangChain version is organizing.

- Receive question: The Flask route reads JSON and validate_question_payload checks the question.
- Retrieve context: retrieve_context calls similarity_search_with_score on the Chroma vector store.
- Build prompt: build_rag_prompt fills a ChatPromptTemplate with the retrieved context and the question.
- Call model: The chain sends that prompt to ChatOllama.
- Parse or format output: StrOutputParser turns the model message into a string, and the response formatter shapes the API payload.
- Return sources: format_sources returns source metadata and distance without the full document text.
- Verify quality: has_usable_context checks that retrieval found real text, empty model output is rejected, and debug metadata shows what was retrieved.

## 3. LangChain Component Mapping

Map the manual workflow to LangChain-supported pieces.

- Prompt string maps to: ChatPromptTemplate
- Chroma search logic maps to: Chroma.similarity_search_with_score
- Direct model call maps to: ChatOllama
- Function-to-function workflow maps to: the runnable sequence prompt | llm | StrOutputParser
- Manual output cleanup maps to: StrOutputParser
- Manual testing maps to: pytest with fake vector stores and fake chains

## 4. Response Contract

List the fields a successful response should include.

- answer: the grounded reply, with surrounding whitespace removed
- sources: metadata for each retrieved chunk, including source_id, title, category, section, chunk_id, and distance
- langchain: debug metadata such as the chain expression, component names, retrieved chunk ids, top_k, context length, fallback flag, and score type

## 5. Fallback Behavior

Explain what the system should do when no approved context is available.

If retrieval returns no documents, or every document has blank text, the service must not call the model. It returns the safe fallback answer, an empty sources list, and LangChain debug metadata with fallback set to true. That keeps the API from inventing incident steps when the approved runbooks do not cover the question.

## 6. Verification Plan

List at least four checks you should run before trusting the refactor.

- Run pytest and confirm validation rejects missing, blank, short, long, and non-string questions.
- Confirm a question with retrieved runbook text invokes the chain with context and question, then returns answer, sources, and langchain debug data.
- Confirm a question with no usable context returns the fallback answer and does not call the chain.
- Confirm an empty model answer and an unexpected retrieval error become LangChainServiceError, and the Flask route returns HTTP 502 for that error and HTTP 400 for invalid input.

## 7. Reflection

Explain what LangChain simplified and what may be harder to inspect.

LangChain makes the prompt, model, and output parser one readable sequence, so the route can stay thin and the service can own the workflow. Retrieval, fallback, and source formatting still need careful checks because a chain can look correct while answering from the wrong context. The langchain debug block makes that easier to inspect by showing which chunks were retrieved and whether the response was a fallback.
