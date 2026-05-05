# Academic Transfer Planner Documentation

## 1. Overview
This project is a web-based application designed to help students visualize how their completed coursework transfers between different academic programs within the university. The system provides a clear interface for tracking progress and understanding course equivalencies.

## 2. Technical Implementation
The application is built as a single-file solution using:
- **HTML5**: For semantic structure.
- **CSS3**: For a responsive, modern user interface.
- **JavaScript (ES6)**: For data rendering and transfer logic.

## 3. Equivalency Algorithm
The core logic for determining course matches follows a **dictionary-based lookup strategy**:

* **Validation Stage**: The script scans the user's course list and isolates only those marked as `passed: "Yes"`. This ensures that failed or in-progress courses are not considered for credit transfer.
* **Mapping Stage**: Each passed course name is passed through an `equivalencyDatabase` (a key-value object). 
* **Result Generation**:
    * If a direct match exists in the database, the target program's equivalent course name is returned.
    * If no match is found (meaning the course is specific to the old program or has no direct equivalent), the system outputs **"N/A"**.
* **Dynamic Rendering**: The results are then dynamically injected into the DOM to create the results table without a page reload.

## 4. Improvement Plan (AI-Powered Syllabus Comparison)
The current manual mapping system is limited by the need for hard-coded data. To scale this system across an entire university, we propose an **Automated Syllabus Comparison** algorithm.

### The AI Comparison Algorithm
To automate the creation of equivalency tables, the following AI-driven steps would be implemented:

1.  **PDF Ingestion**: The system would use OCR (Optical Character Recognition) and text extraction to read official syllabus PDFs from both the source and target programs.
2.  **Semantic Vectorization**: Using a Natural Language Processing (NLP) model, the algorithm converts the "Course Objectives" and "Weekly Topics" sections into high-dimensional vector embeddings.
3.  **Cosine Similarity Calculation**: The AI compares the vector of a completed course against all courses in the target program. If the content similarity score exceeds a threshold (e.g., 85%), a match is proposed.
4.  **Keyword Weighting**: The algorithm would assign higher weights to technical keywords (e.g., "Data Structures", "Integrals", "Circuit Analysis") to ensure that core engineering competencies are matched accurately even if course titles differ.
5.  **Automated Report Generation**: The AI would generate a report for academic advisors, highlighting matches and providing a "confidence score" for each suggested equivalency.