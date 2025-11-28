# Prototipo RAG — Prueba Técnica AI Engineer

Este proyecto implementa un prototipo RAG (Retrieval-Augmented Generation) diseñado para evaluar habilidades en construcción de pipelines de IA, ingeniería de recuperación, diseño modular y razonamiento técnico detrás de decisiones arquitectónicas.

El notebook está completamente comentado, cada paso está justificado y todas las decisiones técnicas fueron tomadas siguiendo mejores prácticas de la industria en sistemas RAG.

---

## 1. Crear entorno virtual

Se recomienda ejecutar el proyecto en un entorno virtual para asegurar un espacio de trabajo limpio y aislado.

### Linux / macOS

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### Windows

```bash
python -m venv .venv
.venv\Scripts\activate
```

---

## 2. Instalar dependencias

Con el entorno virtual activo, instalar los requerimientos:

```bash
pip install -r requirements.txt
```

Las librerías incluidas permiten:

- Embeddings locales (HuggingFace)
- Vector store (ChromaDB)
- Ejecución del pipeline
- Manejo de archivos y cálculo numérico

---

## 3. Ejecutar el notebook

1. Abrir el archivo:

```
PrototipoRAG.ipynb
```

2. Ejecutar las celdas en orden, desde la parte superior hasta el final.

El notebook incluye:

- Explicaciones paso a paso
- Código comentado
- Justificaciones técnicas de cada parámetro
- Mecanismos de prueba con simulación y con API real
- Visualización de retrieval, prompt final y generación

---

## 4. Descripción de los archivos en el repositorio

| Archivo | Descripción |
|---------|-------------|
| PrototipoRAG.ipynb | Notebook principal con toda la lógica del RAG. Implementa chunking, embeddings, vector store, retrieval y generación. Contiene código comentado. |
| requirements.txt | Dependencias mínimas para reproducir el ambiente. |
| doc1_finanzas.txt | Documento corto de conocimiento (inclusión financiera). |
| doc2_operaciones.txt | Documento corto de conocimiento (operaciones). |
| doc3_bienestar.txt | Documento corto de conocimiento (bienestar personal). |

Estos documentos componen la base de conocimiento del RAG.

---

## 5. Diagrama de arquitectura del RAG

```
                ┌────────────────────────┐
                │    Documentos .txt     │
                │  (Base de Conocimiento)│
                └─────────────┬──────────┘
                              │
                              ▼
                    ┌──────────────────┐
                    │     Chunking      │
                    │ (tamaño + overlap)│
                    └─────────┬────────┘
                              │
                              ▼
                ┌────────────────────────┐
                │     Embeddings HF       │
                │ (sentence-transformers) │
                └─────────────┬──────────┘
                              │
                              ▼
                    ┌──────────────────┐
                    │   Vector Store    │
                    │     ChromaDB      │
                    └─────────┬────────┘
                              │
                              ▼
                ┌────────────────────────┐
                │       Retrieval         │
                │  (similaridad + top_k)  │
                └─────────────┬──────────┘
                              │
                              ▼
                    ┌──────────────────┐
                    │  Prompt Builder   │
                    │  (contexto RAG)   │
                    └─────────┬────────┘
                              │
                              ▼
                ┌────────────────────────┐
                │     Generación LLM      │
                │ (OpenAI o HuggingFace)  │
                └────────────────────────┘
```

---

## 6. Decisiones técnicas y justificación

Cada decisión fue tomada con el propósito de construir un RAG:

- Interpretado
- Reproducible
- Escalable
- Determinista
- Fácil de evaluar en un contexto de prueba técnica

### Chunk Size = 80 tokens / Overlap = 20
Optimizado para documentos cortos (2–3 párrafos). Permite granularidad sin perder coherencia contextual.

### HuggingFace embeddings (modo sin API)
Permiten reproducibilidad en ambientes sin claves.
Modelos como `all-mpnet-base-v2` son líderes en semantic similarity.

### ChromaDB como vector store
Ligero, rápido, soporta persistencia opcional y es estándar en prototipos RAG.

### Retrieval con top_k = 2
Adecuado para bases pequeñas, evitando añadir ruido.

### Temperature = 0.0
Reduce alucinaciones y mejora la precisión en respuestas basadas en contexto.

### Código completamente comentado
Cada clase, función y bloque contiene explicaciones para el evaluador.

### Notebook argumentado
Incluye el razonamiento sobre cada parámetro del pipeline, validación de retrieval y estructura del prompt final.

---

## 7. Función del proyecto

El objetivo del prototipo es demostrar:

- Construcción de un pipeline RAG desde cero
- Modularidad y separación clara de responsabilidades
- Pensamiento crítico sobre parámetros
- Buenas prácticas en ingeniería de IA
- Capacidad de depurar, justificar y optimizar diseño

---

## 8. Autor

Desarrollado por: Alvaro Andrés Mejía Rincón  
Correo: analycts.mmy1924@gmail.com
