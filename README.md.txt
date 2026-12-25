# RAG AI Chatbot Using Python

## Project Overview

The RAG (Retrieval-Augmented Generation) AI Chatbot is a Python-based application that retrieves relevant information from a predefined knowledge base and generates context-aware answers using Google's Gemini AI model.

It combines semantic search and Generative AI to provide simple and relevant responses to user questions through an interactive chatbot interface.

## Features

- Knowledge Base: Stores predefined information about Python, Machine Learning, Deep Learning and AI concepts.
- Text Chunking: Splits the knowledge base into smaller text chunks for efficient retrieval.
- Text Embeddings: Converts text chunks into numerical vectors using Sentence Transformers.
- Vector Search: Uses FAISS to find relevant information based on semantic similarity.
- AI Answer Generation: Uses Google's Gemini API to generate answers based on retrieved context.
- Interactive Chatbot: Provides a conversational interface using Gradio.
- Context-Based Responses: Instructs the language model to answer using the retrieved knowledge.

## Technologies Used

- Python – Core programming language.
- Google Colab – Development and execution environment.
- Sentence Transformers – Generates text embeddings.
- FAISS – Performs vector similarity search.
- Google Gemini API – Generates natural language responses.
- Gradio – Creates the interactive chatbot interface.
- NumPy – Handles numerical arrays and embedding data.

## Concepts Used

- Generative AI
- Retrieval-Augmented Generation (RAG)
- Natural Language Processing (NLP)
- Text Chunking
- Text Embeddings
- Semantic Search
- Vector Databases
- Prompt Engineering
- API Integration

## How It Works

1. Knowledge Base Creation: Defines a collection of information related to Python and Artificial Intelligence.
2. Text Chunking: Splits the knowledge base into individual text chunks.
3. Embedding Generation: Converts text chunks into numerical embeddings using the `all-MiniLM-L6-v2` model.
4. Vector Storage: Stores the embeddings in a FAISS index.
5. User Query: Accepts questions through the chatbot interface.
6. Semantic Search: Converts the user's question into an embedding and searches FAISS for relevant information.
7. Context Retrieval: Retrieves the most relevant text chunks from the knowledge base.
8. Answer Generation: Sends the retrieved context and user question to the Gemini API.
9. Chatbot Response: Displays the generated answer through the Gradio interface.

## Installation

Install the required libraries:

bash
pip install sentence-transformers gradio google-genai faiss-cpu numpy


## API Configuration

This project uses the Google Gemini API.

Configure your API key securely using Google Colab Secrets.

1. Open Google Colab.
2. Click the Secrets (key icon) section.
3. Add a secret named `RAG_API_KEY`.
4. Enter your Gemini API key.
5. Enable notebook access to the secret.

The application accesses the key using:

python
from google.colab import userdata
from google import genai

client = genai.Client(
    api_key=userdata.get("RAG_API_KEY")
)


Never upload your actual API key to GitHub.

## How to Run the Project

1. Download or open the project notebook in Google Colab.
2. Install the required dependencies.
3. Run the notebook cells in sequence.
4. Configure the Gemini API key using Colab Secrets.
5. Execute the chatbot launch cell.
6. Open the Gradio interface using the generated link.
7. Ask questions related to the predefined knowledge base.

## Example Questions

- What is Python?
- What is the difference between lists and tuples?
- What is Machine Learning?
- What is Deep Learning?
- What does RAG stand for?

## Future Enhancements

- Support PDF and document uploads.
- Allow users to create custom knowledge bases.
- Improve document chunking and retrieval techniques.
- Add conversation memory.
- Support multiple document formats.
- Improve the chatbot interface and response accuracy.

## Author

Developed as a Generative AI project to explore Retrieval-Augmented Generation, semantic search, vector databases and LLM integration using Python.