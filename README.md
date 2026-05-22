# DocMind

DocMind is a full-stack AI Document Analyzer. It allows users to upload a PDF document, which is parsed and embedded into a vector database (ChromaDB). Users can then interact with an AI (powered by Google Gemini API) to ask questions about the document. 

## Tech Stack
- **Frontend**: React, Vite, Tailwind CSS
- **Backend**: Python FastAPI
- **Vector DB**: ChromaDB
- **Embeddings**: sentence-transformers/all-MiniLM-L6-v2
- **LLM**: Google Gemini API
- **PDF Parser**: pypdf

## How to Run Locally using Docker

1. Clone this repository.
2. In the `backend` folder, copy `.env.example` to `.env` and add your Google Gemini API key:
   ```
   GEMINI_API_KEY=your_api_key_here
   ```
3. Run the following command from the root directory:
   ```bash
   docker-compose up --build
   ```
4. Access the frontend at `http://localhost:5173`.
5. Access the backend API docs at `http://localhost:8000/docs`.
