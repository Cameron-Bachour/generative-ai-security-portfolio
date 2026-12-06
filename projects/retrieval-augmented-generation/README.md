# Retrieval-Augmented Generation (RAG)

[Back to portfolio](../../README.md)

## Objective

Build a question-answering application that uses information from uploaded documents. The coursework covered both document ingestion and retrieval at question time.

## Architecture and contribution

I built the Chainlit upload and chat workflow, integrated document loading and text splitting, and connected Google embeddings, Chroma, and Gemini through LangChain. I also updated the embedding authentication configuration to use an environment-provided Google API key.

```mermaid
flowchart LR
    A["Document upload"] --> B["Load and split text"]
    B --> C["Google embeddings"]
    C --> D["Persistent Chroma store"]
    E["User question"] --> F["Similarity retrieval"]
    D --> F
    E --> G["Prompt with question and context"]
    F --> G
    G --> H["Gemini answer"]
```

## Methodology and results

The implemented pipeline parses supported files, splits document text into overlapping chunks, and stores searchable content with source metadata. At query time, it retrieves relevant chunks and passes the formatted context and the question to Gemini. The interface reports the number of documents and chunks added.

For a synthetic walkthrough, imagine uploading a fictional office guide that says the equipment desk closes at 4 p.m. The query is when the desk closes. A useful evaluation would check whether retrieval surfaced the relevant passage and whether the answer matched it. No retrieval accuracy benchmark was available for this write-up.

## Security considerations and lessons

Uploaded documents and retrieved passages are untrusted input. Persisted vector stores may keep extracted text and metadata alongside embeddings. Cloud API use also matters for data handling because text is sent for embedding and retrieved content can be sent to the model. Environment-based credential configuration keeps key values outside the application source.

## Proposed improvements

For a shared deployment, isolate users' document collections, enforce file type and size limits, and define retention and deletion behavior. Evaluate answers against synthetic reference passages, including cases where the answer is absent or the document contains a conflicting instruction. Treat those tests as separate from the implemented ingestion and retrieval workflow.
