## Description
A web-based AI assistant where self-employed people in Portugal can chat to get clear answers about Social Security, taxes, and labor regulations.


## Problem
Navigating Social Security, taxes, and labor rules can be confusing and time-consuming. This project aims to make bureaucracy simpler by putting all the essential information in one place, explained clearly.


## Solution
The application is structured into three main components, working together to deliver clear and reliable answers:

### PDF Documents Ingestion
- **Official government PDFs** are uploaded and processed.
- Content is extracted and indexed using **Llama Index** through LlamaCloud, making it easy to retrieve accurate information.

### Backend (API Layer)
- Built with **FastAPI**, the backend handles requests from the frontend.
- It connects the indexed documents with the AI model, ensuring answers are grounded in reliable sources.

### Frontend (User Interface)
- Developed with **Streamlit**, providing a simple and interactive chat interface.
- Users can type their questions in Portuguese or English and get instant, AI-powered answers.

The following diagram illustrates how the different app components interact with each other:


![Diagram Architecture](https://github.com/user-attachments/assets/0dc33b0e-d60f-43fb-895b-b885766098e4)
