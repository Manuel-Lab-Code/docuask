# DocuAsk

DocuAsk is a Document Q&A app. Upload a .txt or PDF document, or paste text, then ask questions about it and get answers — or ask for a summary.

## What it does

- Upload a `.txt` or PDF document, or paste text directly into the app.
- Ask questions about the document and get answers.
- Summarise the document.
- Works with Hugging Face AI when a token is provided, and falls back to an offline mode when no token is available.

## How to try it

1. Open the live app: https://manuel-lab-code.github.io/docuask/
2. Click **Load Sample Document** to load the built-in sample document.
3. Type a question — for example, "What gas do plants release during photosynthesis?" — and ask it.
4. Try **Summarize** to get a summary of the document.

You can also upload your own `.txt` or PDF file, or paste your own text, instead of using the sample.

## Technologies

- Vanilla JavaScript, HTML and CSS — no build step, just open `index.html`.
- Hugging Face Inference API for AI answers and summaries:
  - Q&A: `deepset/roberta-base-squad2`
  - Summarisation: `facebook/bart-large-cnn`
- A user-entered free Hugging Face token (optional) for the AI features.
- Offline fallback: when no token is entered, or the API is unavailable, DocuAsk answers from the document text itself.

## Your token

Your Hugging Face token is entered in the app, in your browser. It is never stored in this repository, and no API key or token is included in any file here.

## Built for

Built for Build Your First AI App 2026.
