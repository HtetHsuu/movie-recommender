# 영화 추천 비교 웹서비스

비정형데이터 분석과제 — 가상 한국영화 500편에 대해 TF-IDF, Word2Vec, Sentence-BERT 추천 결과(Top 5)를 비교하는 정적 웹사이트.

- `index.html`: 웹페이지 (500편 × 3모델 추천 결과가 JSON으로 포함되어 있어 서버 없이 동작)
- 추천 결과는 `영화데이터셋_데이터분석_통합스크립트.py`로 계산

## Vercel 배포
1. 이 폴더를 GitHub 저장소로 올린다.
2. vercel.com → Add New → Project → 저장소 Import
3. Framework Preset: **Other**, Build Command·Output Directory는 비워 둔 채 Deploy
