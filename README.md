# LupusAI: AI-Powered GitHub Repository Assistant


### Sequence Diagram
![LupusAI Sequence Diagram](https://img.plantuml.biz/plantuml/png/TLR1RkCs4BthAwOkiB2H9jWjq6vXDDjLRCTnwyIEvKqR8411IsER6udqafGTxwczzjYz5GNw0_sgVa4_eIDIKYWdzKdWp3pEl7apz5jjc39vbi8ut-Gw746qrmOp25MyvWPZaoiCFZDhp10sAUCYqFTSR9XY6Pp9XobB4YvMyEgbTpubI1xp3HEcid_fsoFyaAE8yHArPYiCKxuI4ACmg8B0S9DYdSqnXAFZgToXmWI6t5pa2vZXHcfkfDf3g3Md2eG90XRJ2VHnYwdSe0Ac8S5ji90Fq3fNai15qeBFntorDcTfZW7GR_EOARIkyC6SlDUj8ZJd0Va3HGSE8foEgkYXGXHFmyrishEnRCEVMiFSh9sLFWwm8rHR7gEkBhZ5D9MxfnYk_ZinbYn1PT5I-_d_hZPjybjniyuNXpNL9VMaOkapA9XnmLtQXuJqcM4Bfl6H5RQt24bfWDPKQhDI65sFxyGHR5PRB7fauH8lbzDJ-FUlFtw1tcmGpWSmdKs-7_Jcy096L_t1Jp0RJ2VHQ3wPtSBfQH1GK-7u3JMe2ps5p90ibNnFoB2Z6YkDl9kDWvmNZjIDBiJMS-eSsxbAlm0Zxr5q0Z9RB-fA5svGyUKUSasKbePaqOM8RUjRWihWcE_2I2Ju0AhMPE0CXOiZlGldQE8ri3I59KzH1-uSZZsKIEOgHeXbWgKJuSWD31X55WUMsaTeHaL5UPOnnJ-wCEl0U1FLUkoVYHsYG5MGXza2tOYsNt_zpN72Ct1jwZm7U6DD1tYM8Zekqpy2xQwbBmTLjBhchKcAmcBkAJ3BkD7GDbJpLnsV8Tk_dhL3IiDEg0bVBXi4kN2NSDdF1Zy4PuFyaYokJv3VyB8QUsbTZrT6AS1IK5G5I_Rmpv-VhEOA4DnsQKybN1Lc8saez7eXcKfAkV_-DuJH3t3zRX3DHvChQC_2OUTGtw6-xqBhGkuWaUWs1-oakl-kvMlxEaTjk1GrmymI9hQe37meZKKEPJFy-glOHna4ll3FESsevXbFcNBDRSSaSu7L8JVxJY0awKWLEu2O6uoBsJqvEO79h3-OmTdjdIZv6zHI-_RqJPtPpoujscgZoz6yU4WIh_5pQl6hbqHmYjjY9PMpuLLQAva9JS-4sm9niUyVJ3CrGstA24flfD3Ou25qiKUkI8LBUc_eWTADRXy2-BtkSqsluxwHH96hZ-MtrguKv-ptKjEnowNT2Pu8ylf5s4o8l1ChEoUgJx_1pMZm8_J3wE9i4ixwXuAwuRZpfEXTl4BZPaotoqKtIXePk74jvxJHeZBErKnFjkisFo2l8gX2yCcBrYJnSjhMDEB55Yqh-XKkmwjmMByAqRCbbIdhWuhAyTHDBeTex8P_ZFAhgKQwM3NF5b17DIQr-BVaFH9U7ioPghU7DscDv99M4wcRTDhMM7qdeUaqRYylABlzbZOH_MVx3m00)

This diagram shows the complete flow from repository indexing to AI-powered Q&A using RAG (Retrieval-Augmented Generation).

<img width="1913" height="951" alt="Screenshot from 2025-10-01 17-34-18" src="https://github.com/user-attachments/assets/f316ec7a-aaa6-4f92-b2f2-448c78c0aac3" />


### Ask questions about any codebase — get AI-powered answers with code references.  

---

## ✨ Overview
LupusAI is a Next.js-powered AI assistant that transforms how developers understand and onboard to codebases. By indexing GitHub repositories and leveraging RAG (Retrieval-Augmented Generation), it enables intelligent Q&A, automatic commit summarization, and semantic code search.

The platform enables:

- AI-powered Q&A on any GitHub repository with contextual code references.
- Automatic commit summarization using git diffs and LLM analysis.
- Semantic code search powered by vector embeddings.
- Real-time streaming responses for instant feedback.
- Project management with meeting notes and question history.
- Type-safe API with tRPC and end-to-end TypeScript.

---

## 🎯 Key Features

### 🤖 Intelligent Code Q&A
- Ask natural language questions about your codebase.
- AI searches through indexed files using vector similarity.
- Real-time streaming responses with markdown formatting.
- Context-aware answers grounded in actual source code.


<img width="1913" height="951" alt="Screenshot from 2025-10-01 17-56-32" src="https://github.com/user-attachments/assets/209132bd-5ecb-4d4a-9f49-d0f81103a7a9" />

### 📝 Automatic Commit Summaries
- Fetches recent commits from any branch.
- Generates human-readable summaries of git diffs.
- Explains what changed and why using AI analysis.
- Displays commit history with author info and timestamps.

  <img width="1913" height="951" alt="Screenshot from 2025-10-01 17-54-16" src="https://github.com/user-attachments/assets/884670cb-32a5-46ae-9c54-7db38060f3fc" />


### 🔍 Vector-Powered Code Search
- Indexes entire repositories with embeddings.
- Semantic search finds relevant files beyond keyword matching.
- PostgreSQL + pgvector for scalable similarity search.
- AI-generated summaries for each code file.

<img width="1913" height="951" alt="Screenshot from 2025-10-01 18-40-55" src="https://github.com/user-attachments/assets/59207e33-4ad4-4ba3-bf6f-6d90f3efa188" />


### 💾 Project & Meeting Management
- Link multiple GitHub repositories per project.
- Upload and manage meeting recordings.
- Save Q&A sessions for future reference.
- Archive projects with soft-delete functionality.

<img width="1913" height="951" alt="Screenshot from 2025-10-01 17-57-19" src="https://github.com/user-attachments/assets/c30e2646-38fd-4bae-8384-1b909b697887" />


### 🔐 Authentication & Security
- Secure login with Clerk authentication.
- GitHub token support for private repositories.
- User-specific project isolation.
- Protected API routes with tRPC middleware.

<img width="1913" height="951" alt="Screenshot from 2025-10-01 17-33-08" src="https://github.com/user-attachments/assets/dfbc6931-5193-4a1f-ac5f-93e6e92c6054" />



---

## 🏗️ Architecture
```mermaid
graph TB
    USER[Developer] --> FRONTEND[Next.js Frontend]
    FRONTEND --> TRPC[tRPC API Layer]
    TRPC --> INDEXER[GitHub Indexer]
    TRPC --> QA[AI Q&A System]
    TRPC --> COMMITS[Commit Analyzer]
    
    INDEXER --> GITHUB[GitHub API]
    GITHUB --> LOADER[LangChain Loader]
    LOADER --> SUMMARIZER[AI Code Summarizer]
    SUMMARIZER --> EMBEDDER[Gemini Embeddings]
    EMBEDDER --> DB[(PostgreSQL + pgvector)]
    
    QA --> QUERY[Vector Search]
    QUERY --> DB
    QA --> LLM[Gemini LLM]
    LLM --> STREAM[RSC Streaming]
    STREAM --> FRONTEND
    
    COMMITS --> GITHUB
    COMMITS --> DIFFSUMMARIZER[AI Diff Summarizer]
    DIFFSUMMARIZER --> DB
```

## 🚀 Technology Stack

### Frontend
- Next.js 13 (App Router) - Server & client components
- React 18 - UI library with hooks
- TailwindCSS - Utility-first styling
- Shadcn/ui - Accessible component library
- React Hook Form - Form state management
- MDEditor - Markdown rendering

### Backend & API
- tRPC - Type-safe API layer
- Prisma - Type-safe database ORM
- PostgreSQL - Primary database
- pgvector - Vector similarity extension
- Zod - Runtime schema validation

### AI & ML
- Google Gemini - LLM for summaries and Q&A
- Gemini Embeddings - Text-to-vector conversion
- LangChain - Document loading and processing
- RAG Pipeline - Retrieval-augmented generation

### Authentication & External APIs
- Clerk - User authentication
- Octokit - GitHub API client
- GitHub API - Repository and commit data

### Development Tools
- TypeScript - End-to-end type safety
- ESLint - Code linting
- Prettier - Code formatting

---

## ⚡ Quick Start

### Prerequisites
- Node.js 18+ and npm/yarn
- PostgreSQL database with pgvector extension
- GitHub account (for repository access)
- Google Gemini API key
- Clerk account (for authentication)

### Installation
```bash
# 1. Clone the repository
git clone https://github.com/yourusername/lupusai.git
cd lupusai

# 2. Install dependencies
npm install
# or
yarn install

# 3. Set up environment variables
# Copy .env.example to .env and fill in your credentials:
# DATABASE_URL, GEMINI_API_KEY, GITHUB_TOKEN, CLERK_SECRET_KEY, CLERK_PUBLISHABLE_KEY

# 4. Set up the database
npx prisma db push
npx prisma generate

# 5. Start the development server
npm run dev
# or
yarn dev

# 6. Open the app
# Visit http://localhost:3000
```

## 📖 Usage

### Create a Project
- Navigate to the "Create" page
- Enter your GitHub repository URL
- Optionally provide a GitHub token for private repos
- Click "Create Project"

### Ask Questions
- Go to the "Q&A" page
- Type your question in natural language
- Watch the AI stream back an answer with code references
- Save important Q&A sessions for later

### View Commits
- Access the "Dashboard" to see recent commits
- Read AI-generated summaries of what changed
- Click commit links to view full diffs on GitHub

### Manage Meetings
- Upload meeting recordings to projects
- Track discussions and decisions
- Link meetings to specific codebases

---

## 🔧 How It Works

### Repository Indexing
- User provides GitHub URL
- System fetches default branch and all files
- Each file is summarized using Gemini LLM
- Summaries are converted to embeddings (vectors)
- Embeddings stored in PostgreSQL with pgvector

### AI Q&A Flow
- User asks a question
- Question converted to embedding
- Vector similarity search finds relevant code files
- Top matches used as context for LLM
- Gemini generates answer grounded in actual code
- Response streamed to frontend in real-time

### Commit Summarization
- System polls GitHub for recent commits
- Fetches git diff for each commit
- AI analyzes diff and generates summary
- Summaries stored with commit metadata

---

## 🛣️ Future Features
- 🔮 Multi-language support – Index and analyze repositories in any programming language
- 🌐 Team collaboration – Share projects and Q&A with team members
- 📊 Code analytics dashboard – Visualize codebase metrics and complexity
- 🔄 Auto-sync repositories – Automatic updates when code changes
- 💬 Conversational AI – Multi-turn dialogues about code architecture
- 📱 Mobile app – Access your AI assistant on the go
- 🎨 Custom AI agents – Fine-tune responses for specific frameworks or patterns

---

## 🤝 Contributing
Contributions are welcome!  

```bash
# Fork the repository
# Create your feature branch
git checkout -b feature/AmazingFeature

# Commit your changes
git commit -m 'Add some AmazingFeature'

# Push to the branch
git push origin feature/AmazingFeature

# Open a Pull Request


