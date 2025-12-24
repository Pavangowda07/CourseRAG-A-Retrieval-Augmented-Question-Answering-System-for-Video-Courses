# 📚 RAG-based Video Course Question Answering System

This project is a **Retrieval-Augmented Generation (RAG) based LLM system** that allows users to ask questions about a **web development video course** and receive **grounded, human-like answers** with **exact video references and timestamps**.

The system processes video lectures, converts them into searchable knowledge using embeddings, and uses a **local LLM** to answer questions **only from the course content**, thereby reducing hallucinations.

---

## 🚀 Key Features

- 🎥 Video → Audio → Text processing  
- 🧩 Timestamp-aware semantic chunking  
- 🧠 Dense embeddings using **bge-m3**  
- 📦 Lightweight local vector store using **joblib**  
- 🔍 Semantic search using cosine similarity  
- 🤖 LLM-based answer generation using **LLaMA 3.2**  
- 📍 Answers include **video number and timestamps**  
- ❌ Rejects unrelated questions  

---

## 🧠 RAG Pipeline Overview

### High-Level Pipeline Diagram

![Project Pipeline](pipeline.png)

---


## 📁 Project File Structure

DATASCIENCE_RAGPROJECT/  
│
├── audios/  
│ ├── 1_Installing VS Code & How Websites Work.mp3  
│ ├── 2_Your First HTML Website.mp3  
│ ├── 3_Basic Structure of an HTML Website.mp3  
│ ├── 4_Heading, Paragraphs and Links.mp3  
│ └── 5_Image, Lists, and Tables in HTML.mp3  
│  
├── json_chunks/  
│ ├── 1_Installing VS Code & How Websites Work.mp3.json  
│ ├── 2_Your First HTML Website.mp3.json  
│ ├── 3_Basic Structure of an HTML Website.mp3.json  
│ ├── 4_Heading, Paragraphs and Links.mp3.json  
│ └── 5_Image, Lists, and Tables in HTML.mp3.json  
│  
├── videos/  
│ ├── 1_Installing VS Code & How Websites Work.mp4  
│ ├── 2_Your First HTML Website.mp4   
│ ├── 3_Basic Structure of an HTML Website.mp4  
│ ├── 4_Heading, Paragraphs and Links.mp4  
│ └── 5_Image, Lists, and Tables in HTML.mp4  
│  
├── mp3_to_json.py # Converts mp3 → text → chunks → JSON  
├── preprocessing_jsons.py # Creates embeddings & vector store  
├── process_incoming.py # RAG inference pipeline  
├── video_to_mp3.py # Converts mp4 → mp3  
│  
├── embeddings.joblib # Persistent vector database  
├── pipeline.png # RAG pipeline diagram   
├── prompt.txt # Generated prompt (debugging)  
├── response.txt # Final LLM response  
└── README.md # Project documentation  

---


# 📚 RAG-based Video Course Question Answering System

This project is a **Retrieval-Augmented Generation (RAG) based LLM system** that allows users to ask questions about a **web development video course** and receive **grounded, human-like answers** with **exact video references and timestamps**.

The system processes video lectures, converts them into searchable knowledge using embeddings, and uses a **local LLM** to answer questions **only from the course content**, thereby reducing hallucinations.


---

## ⚙️ How the System Works (Step-by-Step)

### 1️⃣ Video → Audio

python video_to_mp3.py

### 2️⃣ Audio → Text → Chunks
python mp3_to_json.py

### 3️⃣ JSON → Embeddings (Offline Indexing)
python preprocessing_jsons.py

### 4️⃣ Ask Questions (Online Inference)
python process_incoming.py



## 🔮 Future Improvements

- Web interface using Flask / React  
- FAISS or ChromaDB for large-scale data  
- Chunk overlap and re-ranking  
- Answer confidence scoring  
- Streaming responses  
- User feedback loop  

---

## 👨‍💻 Author

**Pavan Gowda**  
B.Tech Computer Science Engineering  
Data Science | Data Analyst & LLM Enthusiast.  


