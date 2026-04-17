# Analizador Semántico RENACE — Lab 02

Sistema de análisis semántico completo sobre un corpus extendido de 36 documentos
en salud pública peruana, combinando embeddings multilingües, ChromaDB y visualizaciones.

## Estructura del repositorio

```
renace_proyecto/
├── renace_lab02.ipynb          # Notebook principal (ejecutar en orden)
├── README.md                   # Este archivo
├── renace_lab02/               # Colección ChromaDB persistida en disco
│   └── ...                     # (se genera al ejecutar el notebook)
├── heatmap_36x36.png           # Matriz de similitud coseno 36×36
├── pca_36docs.png              # Proyección PCA 2D de los 36 documentos
├── tsne_36docs.png             # Proyección t-SNE 2D (perplexity=8)
└── outliers_semanticos.png     # Visualización de documentos atípicos
```

## Requisitos

```bash
pip install chromadb sentence-transformers scikit-learn seaborn matplotlib pandas numpy
```

> **Nota:** La primera ejecución descarga el modelo `paraphrase-multilingual-MiniLM-L12-v2`
> (~470 MB). Las siguientes ejecuciones cargan la colección desde disco sin duplicar documentos.

## Corpus

36 textos en español sobre aplicaciones de salud pública en Perú, distribuidos en:

| Dominio | Descripción | Textos |
|---------|-------------|--------|
| **EDA** | Exploración y Análisis de Datos epidemiológicos | 12 |
| **BDV** | Bases de Datos Vectoriales aplicadas a salud | 12 |
| **IA**  | Inteligencia Artificial en sistemas de salud | 12 |

Metadatos por documento: `dominio`, `subtema`, `region` (Arequipa/Lima/Puno/Nacional), `anio` (2022-2025).

## Ejecución

Abrir `renace_lab02.ipynb` en Google Colab o Jupyter y ejecutar las celdas en orden.
El notebook genera automáticamente los 4 PNG y el informe Markdown al final.

## Resultados esperados

- **Heatmap 36×36:** bloques diagonales visibles por dominio, mayor cohesión en IA y BDV.
- **PCA:** separación parcial de dominios; varianza 2D típicamente menor al 40% dado el
  carácter no-lineal de embeddings de lenguaje.
- **t-SNE:** clusters más definidos; perplexity=8 es óptimo para N=36.
- **Outliers:** documentos de subtemas muy especializados (quechua, forense, etc.) con
  similitud máxima inferior al umbral configurado.
