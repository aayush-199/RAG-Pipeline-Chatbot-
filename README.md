# RAG-Pipeline-Chatbot-
This project is an AI chatbot system that can read documents from Google Drive, store their knowledge in a smart searchable memory, and answer user questions based on those uploaded documents.
The main idea behind this project is to create a chatbot that does not only depend on normal AI knowledge, but can also understand custom files like FAQs, policies, notes, company documents, or any uploaded data.

When a new file is uploaded to Google Drive, the workflow automatically downloads the file, reads the content, breaks the text into smaller parts, converts the text into AI-readable vectors (embeddings), and stores them inside a Pinecone vector database.

After that, whenever a user sends a message to the chatbot, the AI searches the stored document knowledge, finds the most relevant information, and generates an answer based on the uploaded files.

This system is useful for:

- FAQ chatbots
- Company knowledge assistants
- Customer support bots
- Policy/document search systems
- AI automation projects
- Personal AI knowledge bases

The project is built completely inside n8n using AI automation workflows.

1. Google Drive Trigger
This module watches the Google Drive folder and automatically starts the workflow whenever a new document is uploaded.
2. Download File
This module downloads the uploaded file from Google Drive so the workflow can process and read it.
3. Default Data Loader
This module extracts and reads all the text content from the uploaded document.
4. Recursive Character Text Splitter
This module breaks large documents into smaller text chunks so the AI can process them more efficiently.
5. Embeddings Google Gemini
This module converts the text into embeddings (AI-readable vectors) so the system can understand and search meanings.
6. Pinecone Vector Store
This module stores all embeddings inside a vector database and acts as long-term searchable AI memory.
7. When Chat Message Received
This module starts the chatbot flow whenever a user sends a message or question.
8. Google Gemini Chat Model
This module works as the AI brain and generates human-like answers based on retrieved document data.
9. Pinecone Vector Store (Chat Side)
This module searches the stored document knowledge and retrieves the most relevant information for the chatbot.
10. AI Agent
This module manages the full conversation flow by connecting the user message, AI model, and document search system together.
