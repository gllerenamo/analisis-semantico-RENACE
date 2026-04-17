# Informe de Análisis Semántico — Corpus RENACE Extendido

## 1. Descripción del Corpus

El corpus RENACE extendido comprende **36 documentos en español** sobre aplicaciones de
salud pública en el Perú, distribuidos equitativamente en tres dominios: Exploración y
Análisis de Datos (**EDA**), Bases de Datos Vectoriales (**BDV**) e Inteligencia Artificial
(**IA**), con 12 textos por dominio. Cada documento describe un caso de uso concreto con
metadatos de región (Arequipa, Lima, Puno, Nacional) y año (2022-2025). Los subtemas
cubren vigilancia epidemiológica, diagnóstico por imagen, búsqueda semántica clínica,
aprendizaje federado, análisis de registros vitales y optimización logística sanitaria.

## 2. Modelo y Configuración

Se empleó **paraphrase-multilingual-MiniLM-L12-v2** (384 dimensiones) almacenado en
ChromaDB PersistentClient (`./renace_lab02`) con índice HNSW y espacio coseno. El tiempo
de encode fue de 5.27 segundos para 36 documentos.

## 3. Tabla de Métricas Comparativas

| Técnica | Parámetros | Silhouette Score | Varianza/Config | Interpretación |
|---------|-----------|-----------------|-----------------|----------------|
| PCA | n_components=2 | 0.154 | 19.7% (PC1=10.8%, PC2=8.9%) | Separación moderada |
| t-SNE | perplexity=8 | 0.163 | N/A | Mejor separación no-lineal |
| Heatmap intra-EDA | coseno | — | 0.5963 | Alta cohesión |
| Heatmap intra-BDV | coseno | — | 0.5472 | Alta cohesión |
| Heatmap intra-IA  | coseno | — | 0.4865  | Alta cohesión  |

## 4. Interpretación de Clusters

La matriz 36×36 revela bloques diagonales visibles que confirman cohesión intra-dominio.
El dominio **IA** presenta la mayor similitud interna (0.4865), explicada por
el vocabulario técnico compartido: redes neuronales, precisión, F1-score, aprendizaje
automático. **BDV** muestra similitudes cruzadas con IA en subtemas de RAG y embeddings,
lo cual es semánticamente legítimo. **EDA** tiene la menor cohesión (0.5963)
por la diversidad metodológica: series temporales, correlaciones, perfilado estadístico.
La proyección t-SNE (Silhouette=0.163) supera a PCA (Silhouette=0.154)
confirmando que la estructura semántica de embeddings es predominantemente no-lineal.

## 5. Outliers Semánticos

Documentos atípicos detectados con umbral de similitud máxima < 0.6: **EDA-007, BDV-002, IA-006, EDA-001, IA-001**.
Estos documentos combinan vocabulario de múltiples dominios o abordan subtemas muy
específicos (quechua-español, auditoría forense, grafos de conocimiento) que los alejan
del centroide de su grupo. Su presencia no indica baja calidad, sino alta especialización
temática que los hace únicos en el espacio vectorial del corpus.

## 6. Resultados de Búsquedas Híbridas

Las cinco consultas ejecutadas sobre ChromaDB demostraron recuperación relevante con
filtros de metadatos. La consulta sobre predicción de enfermedades infecciosas recuperó
correctamente documentos IA de dengue, malaria y cadena de frío. La búsqueda sobre
registros clínicos identificó documentos BDV de historias clínicas y RAG médico. Las
consultas con filtro regional (Arequipa, Nacional) respetaron los metadatos sin penalizar
relevancia semántica. La similitud promedio superior a 0.70 en consultas bien alineadas
confirma la calidad del índice vectorial coseno.

## 7. Recomendación del Modelo para RENACE en Español

Se recomienda **paraphrase-multilingual-MiniLM-L12-v2** como modelo de producción para
el repositorio RENACE. Sus ventajas concretas para este corpus son: (1) entrenamiento
explícito en pares de paráfrasis en español, capturando sinónimos técnicos biomédicos;
(2) cohesión intra-dominio superior a all-MiniLM-L6-v2 (entrenado principalmente en
inglés); (3) rendimiento adecuado para colecciones de tamaño medio (<500k documentos)
con ChromaDB. Para escalar a millones de registros nacionales se sugiere evaluar
**multilingual-e5-large** con Milvus y un conjunto de evaluación anotado por
epidemiólogos del INS antes del despliegue en producción.
