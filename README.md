# RAG with Grok AI

A notebook that moves from plain LLM prompts to Retrieval-Augmented Generation (RAG) over your own PDFs, using xAI Grok and LangChain.

See [Use_Case_Document.pdf](Use_Case_Document.pdf) for actors and use cases.

## What is inside

1. **Direct prompts:** general questions, sentiment classification and translation.
2. **Research paper chatbot:** questions answered from a RAG research paper.
3. **AI tutor:** questions answered from a Power BI e-book.

## How the RAG part works

PDF → 1000-character chunks (200 overlap) → Hugging Face embeddings → FAISS index → LangChain `ConversationalRetrievalChain` → Grok answer

## Model notice

The notebook uses `grok-2-latest`, which a third-party model tracker lists as [no longer working since October 14, 2026](https://manifest.build/models/xai/). Before running, change `model=` in all three places to a model listed in your xAI console. Saved outputs come from the original model and may differ.

## Setup

```bash
pip install -r requirements.txt
export XAI_API_KEY="your-key"    # Windows PowerShell: $env:XAI_API_KEY="your-key"
jupyter notebook RAG_with_GrokAI.ipynb
```

Place your own copies of `RAGPaper.pdf` and `Power BI Ebook.pdf` beside the notebook. They are not included in this repository.

## Known limitations

- "Top references" answers come only from the retrieved chunks, so they are not a ranking of the paper's references.
- The AI tutor instruction is in the question-rephrasing prompt, which is skipped when chat history is empty. It does not shape the answers.
- Chat history is reset before each question.
- Answers are not evaluated for accuracy.

Never commit API keys.
