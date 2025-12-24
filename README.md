# AI Engineering NLP Project: Resume–Vacancy Matching

Проект сопоставляет резюме и вакансии:
- TF-IDF + cosine similarity (baseline)
- TF-IDF + Logistic Regression (supervised)
- Embeddings + cosine similarity

## Данные
`data/pairs.csv` — пары (resume_text, vacancy_text) и label.

## Запуск через Docker
```bash
docker compose up --build