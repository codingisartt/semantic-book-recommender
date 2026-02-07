# Semantic Book Recommendation System

This project is a content-based book recommendation system -built using modern NLP techniques- that analyzes book descriptions and metadata to generate context-aware recommendations enriched with emotional signals.
The system combines semantic similarity, emotion analysis, and interactive visualization to help users discover books beyond keyword-based search.

## What This Project Does

Processes and cleans a dataset of 6,000–7,000 books
Analyzes book descriptions for semantic meaning
Extracts emotional patterns from text
Builds a vector-based search index
Recommends books based on:
- Natural language queries
- Book categories
- Emotional tone
Provides an interactive web dashboard for exploration

## Technologies & Libraries Used
### Core
- Python
- Pandas, NumPy
### Data Visualization
- Matplotlib
- Seaborn
### NLP & Text Modeling
Transformers (pipeline)
Sentence-Transformers
LangChain
- TextLoader
- CharacterTextSplitter
- HuggingFaceEmbeddings
### Vector Search
- Chroma
### Utilities
- KaggleHub – dataset download (https://www.kaggle.com/datasets/dylanjcastillo/7k-books-with-metadata)
- tqdm – progress tracking
- python-dotenv – environment variable management
### Interface
- Gradio

## Project Workflow

### Data Collection & Exploration
Datasets are downloaded and managed using KaggleHub
Exploratory analysis and visualizations are created with:
- Pandas
- NumPy
- Matplotlib
- Seaborn

### Text Processing
Book descriptions are loaded using LangChain document loaders
Long texts are split into manageable chunks with CharacterTextSplitter
Environment variables (e.g. API tokens) are managed via python-dotenv

### Emotion & Text Classification
Emotional attributes such as joy, sadness, anger, fear, surprise are derived from descriptions
Models are applied using the Transformers pipeline
tqdm is used to track processing progress during large-scale inference

### Semantic Embeddings & Vector Search
Book description chunks are converted into dense vectors using:
- SentenceTransformers
- HuggingFaceEmbeddings
A vector database is created with Chroma to enable fast similarity search

### Recommendation Engine
User queries are matched semantically against the vector database
Results are filtered by category (optional)
Books are re-ranked based on emotional tone (optional)

### Interactive Dashboard
A web-based interface is built using Gradio

Users can:
- Enter free-text book descriptions
- Select categories and emotional tone
- View recommended books with covers and summaries

## Dataset

- Approximately 5K–6K books
- Includes:
- ISBN
- Title & authors
- Categories
- Descriptions
- Emotion scores
- Cover image URLs

Some CSV files may not render directly on GitHub due to size or formatting.
This does not affect local usage.

## How to Run the Project
<img width="605" height="371" alt="image" src="https://github.com/user-attachments/assets/5b2e774f-0e9a-4570-a7e5-9d24f1b76e9e" />

## Security Note
Sensitive credentials (e.g. Hugging Face tokens) are not included in the repository.
Use a .env file locally and keep it out of version control.

## Dashboard Interface
<img width="605" height="358" alt="image" src="https://github.com/user-attachments/assets/a829963f-1c17-425f-b994-f6826a8c882a" />
<img width="605" height="358" alt="image" src="https://github.com/user-attachments/assets/9b175a16-42f4-4304-aeb8-36291b05e6ff" />

