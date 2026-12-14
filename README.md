# Aprendizaje Profundo - Matias Cardacce

**Alumno:** Matias Cardacce  
**Materia:** Inteligencia Artificial / Aprendizaje Profundo  
**Diplomatura en IA - UTN 2026**

Este repositorio reúne las entregas y prácticas de la materia, en cuadernos de Google Colab.

---

## 📁 Contenido del Repositorio

| Clase | Archivo |
|---|---|
| 1 | [`Clase_1_TP1_Matias_Cardacce.ipynb`](Clase_1_TP1_Matias_Cardacce.ipynb) |
| 3 | [`Clase_3_clasificacion_corrosion_yolov8_Matias_Cardacce.ipynb`](Clase_3_clasificacion_corrosion_yolov8_Matias_Cardacce.ipynb) |
| 3 | [`Clase_3_notebook_clase3_mnist_canvas_2_Matias_Cardacce.ipynb`](Clase_3_notebook_clase3_mnist_canvas_2_Matias_Cardacce.ipynb) |
| 3 | [`Clase_3_Tutorial_de_Clasificacion_YOLOv5_Matias_Cardacce.ipynb`](Clase_3_Tutorial_de_Clasificacion_YOLOv5_Matias_Cardacce.ipynb) |
| 3 | [`Clase_3_Práctica_Básica_con_Modelos_de_Lenguaje_Grande_(LLMs).ipynb`](Clase_3_Pr%C3%A1ctica_B%C3%A1sica_con_Modelos_de_Lenguaje_Grande_%28LLMs%29.ipynb) |
| 4 | [`Clase_4_transfer_learning_Matias_Cardacce.ipynb`](Clase_4_transfer_learning_Matias_Cardacce.ipynb) |
| 5 | [`Clase_5__notebook_generacion_imagenes__Matias_Cardacce.ipynb`](Clase_5__notebook_generacion_imagenes__Matias_Cardacce.ipynb) |

---

### Clase 1 — Trabajo Práctico N° 1

**Fecha:** 20/10/2026

- `Clase_1_TP1_Matias_Cardacce.ipynb`: Cuaderno de Google Colab con ejercicios de presupuesto personal, condicionales `if/else`, cálculo de aumentos con bucles `for` y resolución del desafío práctico.

#### 💡 Conceptos Aprendidos en esta Práctica

1. **Variables:** Guardar datos en nombres representativos (`ingreso_mensual`, `comida`).
2. **Operaciones:** Uso de operaciones matemáticas automáticas (`+`, `-`, `*`, `/`).
3. **Condicionales (`if`/`else`):** Lógica para la toma de decisiones según los valores ingresados.
4. **Bucles (`for`):** Automatización de repeticiones y proyecciones numéricas.

---

### Clase 3

- `Clase_3_clasificacion_corrosion_yolov8_Matias_Cardacce.ipynb`: **TP de la Clase 3.** Clasificación de imágenes con YOLOv8 aplicada a un caso de inspección: detección de corrosión en superficies metálicas. Usa un dataset público de Hugging Face (752 imágenes, clases `rust` / `no rust`) e incluye partición train/val/test, entrenamiento, validación, evaluación sobre test, inferencia sobre una imagen nueva y conclusiones.
- `Clase_3_notebook_clase3_mnist_canvas_2_Matias_Cardacce.ipynb`: Red neuronal con Keras entrenada sobre MNIST (70.000 imágenes de dígitos escritos a mano): preprocesamiento, entrenamiento, curvas de aprendizaje, predicciones sobre el set de test y un canvas interactivo para dibujar un número y ver qué predice la red.
- `Clase_3_Tutorial_de_Clasificacion_YOLOv5_Matias_Cardacce.ipynb`: Tutorial de clasificación de imágenes con YOLOv5 (Ultralytics): predicción con modelos preentrenados, validación sobre ImageNet, entrenamiento sobre Imagenette y visualización de resultados.
- `Clase_3_Práctica_Básica_con_Modelos_de_Lenguaje_Grande_(LLMs).ipynb`: Práctica básica con modelos de lenguaje usando `pipeline` de Hugging Face Transformers: generación de texto con GPT-2 y análisis de sentimiento en español con `robertuito-sentiment-analysis`.

---

### Clase 4

- `Clase_4_transfer_learning_Matias_Cardacce.ipynb`: Transfer learning con MobileNetV2 (preentrenado en ImageNet) sobre un dataset propio de fotos: data augmentation, entrenamiento con la base congelada (fase 1), fine-tuning de las últimas 20 capas (fase 2), predicción sobre una foto nueva, comparación contra la misma arquitectura entrenada desde cero y mapas de calor Grad-CAM para ver en qué zona de la imagen se fija la red.

---

### Clase 5

- `Clase_5__notebook_generacion_imagenes__Matias_Cardacce.ipynb`: **TP de la Clase 5.** Generación de imágenes con Stable Diffusion (librería `diffusers` de Hugging Face): primera imagen a partir de un prompt, visualización paso a paso de cómo el ruido se convierte en imagen, experimentos con *guidance scale* y comparación entre un prompt simple y uno detallado.
