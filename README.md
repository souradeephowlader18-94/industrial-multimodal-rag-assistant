# 🏭 Industrial Multimodal RAG Assistant

An AI-powered Retrieval-Augmented Generation (RAG) system designed to drastically reduce machine downtime by acting as a smart assistant for manufacturing technicians. This system ingests massive, unstructured technical manuals (PDFs), extracts both the text and the embedded CAD/schematic diagrams, and uses a Multimodal Large Language Model (Gemini 2.5 Flash) to answer highly specific maintenance questions in real-time.

## 🚧 The Engineering Problem

In modern Industry 4.0 environments, technicians waste countless hours digging through 500+ page PDF manuals and Piping and Instrumentation Diagrams (P&IDs) to find specific torque specs, safety interlocks, or troubleshooting procedures. Traditional keyword search (`Ctrl+F`) fails when terminology doesn't perfectly match, and standard LLMs hallucinate when they don't have access to the manufacturer's specific documentation.

## 🛠️ The AI Solution

This project solves this by building a localized, multimodal semantic search engine:

1. **Unstructured Data Parsing:** Uses PyMuPDF to rip technical PDFs apart, isolating text chunks and automatically cropping/saving embedded schematics.
2. **Vector Embeddings:** Converts the technical text into mathematical coordinates using HuggingFace's `all-MiniLM-L6-v2` embedding model.
3. **AI Database (ChromaDB):** Stores the vectors in a localized ChromaDB instance for blazing-fast semantic retrieval.
4. **Multimodal Synthesis:** Retrieves the exact relevant paragraphs (and associated diagrams) and feeds them to the Google Gemini API to generate a human-readable, highly accurate technical response.

## 💻 Tech Stack

* **Language:** Python
* **Document Parsing:** PyMuPDF (`fitz`), Pillow (PIL)
* **Vector Database:** ChromaDB
* **Embeddings:** Sentence-Transformers (HuggingFace)
* **LLM / VLM:** Google Generative AI (Gemini Flash)

## 🚀 Features

* **Semantic Search:** Understands the *meaning* of a technician's question, not just the keywords.
* **Image Extraction:** Automatically pulls wiring diagrams, mechanical drawings, and charts from the PDF.
* **Multimodal Vision:** Capable of "looking" at the extracted schematics and explaining the components based on the manual's text.
* **Interactive Chat Loop:** Includes a real-time, terminal-based chat interface.
