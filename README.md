This is a simple full-stack AI chatbot built with FastAPI and React.

## Tech Stack

- FastAPI
- React + Tailwind CSS
- Groq API (LLaMA 3.1 8B)

## Features

- Context-aware conversations using conversation IDs
- Real-time responses
- Simple chat UI

## How it works

- Frontend sends user input to backend
- Backend stores conversation history
- Full history is sent to the model
- Model response is returned and displayed

## Run locally

### Backend

cd backend  
uvicorn app:app --reload  

### Frontend

cd frontend/chatbotui  
npm install  
npm run dev  

## Environment Variables

Create a `.env` file in the backend folder:

GROQ_API_KEY=your_api_key_here
