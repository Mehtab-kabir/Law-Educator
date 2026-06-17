# Law Educator — PakLegal AI RAG Assistant

A browser-based legal education assistant tailored for **Pakistani law**. It uses
Retrieval-Augmented Generation (RAG) with **in-browser vector search** and
**Google Gemini** to answer questions grounded in legal documents — and lets
users upload their own documents to expand the knowledge base.

## What this project does

- **Legal Q&A grounded in sources** — answers questions about Pakistani law using
  RAG, so responses are based on retrieved document chunks rather than the
  model's memory alone.
- **In-browser vector store** — documents are embedded with Gemini's embedding
  model and searched client-side; no external vector database is required.
- **Pre-seeded knowledge base** — ships with constitutional text (e.g. the
  Constitution of Pakistan) so it works out of the box.
- **Custom document upload** — users can add their own legal text for more
  relevant, personalized answers.
- **Chat interface with markdown rendering** and a document sidebar.

## Tech stack

| Component   | Technology                              |
|-------------|-----------------------------------------|
| Framework   | React 19 + Vite + TypeScript            |
| AI / LLM    | Google Gemini (`@google/genai`)         |
| Chat model  | `gemini-2.5-flash`                       |
| Embeddings  | `text-embedding-004`                     |
| Retrieval   | In-browser vector similarity search     |
| UI          | Lucide icons, custom components         |

## Project structure

```
Law-Educator/
├── App.tsx                     # Root component
├── index.tsx / index.html      # Entry point
├── constants.ts                # Models + pre-seeded legal documents
├── types.ts                    # Shared TypeScript types
├── components/
│   ├── ChatInterface.tsx       # Chat UI
│   ├── DocumentSidebar.tsx     # Knowledge-base / upload panel
│   └── MarkdownRenderer.tsx    # Renders model responses
└── services/
    ├── gemini.ts               # Gemini chat + embedding calls
    └── vectorStore.ts          # In-browser embedding + similarity search
```

## Getting started

### Prerequisites
- Node.js 18+
- A [Google Gemini API key](https://aistudio.google.com/apikey)

### Setup
1. Install dependencies:
   ```bash
   npm install
   ```
2. Create a `.env.local` file in the project root and set your key (this file is
   gitignored — never commit it):
   ```bash
   GEMINI_API_KEY=your-gemini-api-key
   ```
   Vite injects this at build time as `process.env.API_KEY` / `process.env.GEMINI_API_KEY`.
3. Run the dev server:
   ```bash
   npm run dev
   ```
   The app runs at [http://localhost:3000](http://localhost:3000).

### Build for production
```bash
npm run build
npm run preview
```

## How it works

1. On load, the pre-seeded legal documents (and any uploaded ones) are split into
   chunks and embedded with `text-embedding-004`, stored in an in-memory vector
   store.
2. A user question is embedded and compared (cosine similarity) against the stored
   chunks to retrieve the most relevant context.
3. The retrieved context plus the conversation history is sent to
   `gemini-2.5-flash`, which generates a grounded answer rendered as markdown.
