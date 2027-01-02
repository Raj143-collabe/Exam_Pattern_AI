# ExamPattern AI — Digital Question Paper Pattern Analysis System

![Version](https://img.shields.io/badge/version-v2.6-blue)
![License](https://img.shields.io/badge/license-MIT-emerald)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?logo=tailwind-css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black)

**ExamPattern AI** is an interactive web-based analytics dashboard and client-side NLP heuristic parser designed to analyze historical and current university examination question papers. It quantifies syllabus weightage, maps Bloom's Taxonomy cognitive levels, visualizes year-over-year topic trends, and identifies repeated or paraphrased questions through semantic similarity clustering.

---

## ✨ Key Features

- **📊 Dynamic KPI & Cohort Filtering:** Switch across multiple courses (`CS301: Data Structures & Algorithms`, `CS304: Web Technologies`, `MA201: Discrete Mathematics`) and examination windows (`2022–2026`, `2024–2026`, `2026 Latest`) to dynamically update all analytics.
- **📈 Interactive SVG Data Visualizations:**
  - **Syllabus Unit Marks Weightage:** Toggle between **Share %** and **Raw Marks** with hover tooltips and click-to-filter integration.
  - **Bloom's Taxonomy Cognitive Mix:** Mark-weighted donut breakdown (`Remember` through `Evaluate/Create`) aligned with NBA / ABET rigor standards.
  - **Year-over-Year Topic Heatmap Matrix:** Color-coded matrix highlighting marks distribution per syllabus unit across academic cycles.
- **🧠 Live "Analyze New Paper" NLP Parser:** Paste raw exam questions (with marks in `[10M]` or `(5 Marks)` format) or load sample exam text to automatically:
  1. Extract question numbers, prompts, and mark allocations.
  2. Map each question to its corresponding syllabus unit via keyword weighting.
  3. Classify cognitive rigor against **Bloom's Taxonomy** levels.
  4. Compute token-based cosine/Jaccard semantic similarity against historical question banks.
  5. Append parsed papers live into the dashboard metrics.
- **🔍 Question Pattern Explorer & Deduplication Drawer:** Filter questions by keyword, syllabus unit, Bloom level, question format (`MCQ`, `Short Answer`, `Long/Derivation`), or high-similarity repeats, and click any row to inspect its historical deduplication cluster.
- **🌓 Light & Dark Mode Support:** Includes a top-left theme toggle button with persistent `localStorage` state across all charts, tables, modals, and drawers.

---

## 🏗️ Project Structure

```text
Exam_Pattern_AI/
├── index.html      # Complete single-file application (UI, Tailwind styling, SVG charts & NLP parser)
└── README.md       # Project documentation

