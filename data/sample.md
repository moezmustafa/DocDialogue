# Retrieval-Augmented Generation (RAG): a short primer

This sample document ships with DocDialogue so you can try it right away.
Run `python ingest.py`, start the chat, and ask something like
"What are the steps in a RAG pipeline?" or "Why does chunk overlap matter?"

## What is RAG?

Retrieval-augmented generation combines a search step with a language model.
Instead of relying only on what the model learned during training, the app first
finds the most relevant passages in your own documents and passes them to the
model as context. The model then answers using those passages.

## The pipeline

1. **Load:** read PDFs, Markdown and text files from a folder.
2. **Split:** break each document into small overlapping chunks, for example
   500 characters with a 40-character overlap.
3. **Embed:** turn every chunk into a vector with an embedding model, so that
   chunks with similar meaning end up close together.
4. **Store:** save the vectors in a vector database such as ChromaDB.
5. **Retrieve:** embed the user's question and find the nearest chunks.
6. **Generate:** give the question and the retrieved chunks to the language
   model and ask it to answer from that context.

## Why chunk overlap matters

If a sentence is cut in half at a chunk boundary, neither chunk holds the full
idea. A small overlap repeats the end of one chunk at the start of the next, so
ideas that cross a boundary can still be retrieved together.

## Why run it locally?

Running both the embedding model and the language model on your own machine
means your documents never leave it, there are no API costs, and the app keeps
working offline.
