# Recuperación de información, paso a paso

Del buscador más simple a la búsqueda semántica: cada carpeta agrega una pieza y la compara con la anterior.

| Laboratorio | Tema |
|---|---|
| [01](code/01basicsearch) | Búsqueda lineal y su costo a escala |
| [02](code/02invertindex) | Índice invertido |
| [03](code/03tfidf) | TF-IDF desde cero con NumPy y con matrices dispersas |
| [04](code/04bm25) | BM25 frente a TF-IDF |
| [05](code/05ev) | Sistema completo sobre Wikipedia |
| [08](code/08vectordb) | FAISS, Qdrant, Milvus, Weaviate, Chroma y pgvector con el mismo corpus |
| [09](code/09api) | Recuperación combinada con la API de Gemini |
| [10](code/10reranking) | Re-ranking con cross-encoder y learning to rank |
| [11](code/11webscrapping) | Web scraping y crawling |
| [12](code/12clip) | Texto e imágenes en el mismo espacio con CLIP |

## Dos resultados

**El re-ranking mejora a BM25** (laboratorio 10, 90 consultas de prueba):

| Modelo | nDCG@10 | MAP | Recall@10 |
|---|---|---|---|
| BM25 | 0,6507 | 0,6107 | 0,7704 |
| Cross-encoder | **0,7216** | **0,6942** | **0,7963** |
| Learning to rank (random forest) | 0,7179 | 0,6915 | 0,7907 |

**Seis motores vectoriales, el mismo top 5** (laboratorio 8, 79.104 vectores, una consulta de prueba). Cambian el tiempo de inserción y los filtros: Milvus tardó unos 15 segundos y pgvector, en un plan gratuito en la nube, unos 10 minutos.

---

Laboratorios de Recuperación de Información, Escuela Politécnica Nacional, 2026.
