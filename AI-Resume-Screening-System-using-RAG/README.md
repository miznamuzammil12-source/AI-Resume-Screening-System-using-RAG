# AI Resume Screening System using RAG

An AI-powered resume screening system that compares candidate resumes with a job description and ranks candidates using text embeddings, FAISS vector search, similarity scoring, and skill matching.

## Project Overview

This project helps recruiters quickly shortlist candidates by comparing multiple resumes against a job description. The system extracts candidate skills, creates semantic embeddings, stores resume vectors in FAISS, calculates match scores, and provides hiring recommendations.

## Features

- Sample resume dataset included
- Job description comparison
- Resume text preprocessing
- Skill extraction and matching
- HuggingFace embedding generation
- FAISS vector database search
- Candidate ranking by similarity score
- Match percentage calculation
- Hiring recommendation labels
- Results displayed in a clean table
- No paid API key required

## Technologies Used

- Python
- Google Colab / Jupyter Notebook
- Pandas
- NumPy
- LangChain
- FAISS
- HuggingFace Embeddings
- Sentence Transformers
- Scikit-learn

## AI Concepts Used

- Natural Language Processing
- Text Embeddings
- Semantic Similarity
- Vector Search
- Retrieval-Augmented Generation concept
- Resume Ranking
- Skill Matching

## Project Workflow

```text
Candidate Resumes
        ↓
Text Preprocessing
        ↓
Skill Extraction
        ↓
Embedding Generation
        ↓
FAISS Vector Database
        ↓
Job Description Query
        ↓
Similarity Search
        ↓
Candidate Ranking
        ↓
Hiring Recommendation
```

## How to Run

1. Open `AI_Resume_Screening_System_using_RAG.ipynb` in Google Colab.
2. Run the installation cell.
3. Restart runtime if Colab asks.
4. Run all cells from top to bottom.
5. Edit the job description if needed.
6. View ranked candidates and match scores.

## Files Included

```text
AI_Resume_Screening_System_using_RAG.ipynb
README.md
requirements.txt
sample_resumes/
```

## Example Output

```text
Rank  Candidate         Match Score   Recommendation
1     Ayesha Khan       91.42%        Strong Fit
2     Nimal Perera      78.33%        Good Fit
3     Sara Fernando     62.15%        Moderate Fit
```

## Future Improvements

- Add PDF resume upload
- Add Streamlit web interface
- Add recruiter dashboard
- Add MongoDB candidate storage
- Add detailed AI explanation for each ranking
- Add email shortlisting automation
- Deploy as a web application

## Author

Mizna Muzammil
