# Tarea 1 – Aprendizaje Supervisado: predicción de renuncia de empleados

**Base de Conocimiento · ESPOCH · Ing. Isaac Torres** — José Domingo Muñoz Álvarez (7543)

## Contenido
| Archivo | Descripción |
|---|---|
| `Tarea1_Aprendizaje_Supervisado_Munoz.ipynb` | Notebook completo y comentado: generación del dataset, EDA, 3 modelos, métricas, ROC, matrices de confusión, importancia, CV 5-fold y GridSearchCV |
| `dataset_renuncias.csv` | Dataset sintético coherente (500 empleados, 10 variables + `cargo` auxiliar + `renuncia`) |
| `graficos/` | Las 6 figuras que genera el notebook |
| `requirements.txt` | Dependencias |

## Cómo ejecutar
```bash
pip install -r requirements.txt
jupyter notebook Tarea1_Aprendizaje_Supervisado_Munoz.ipynb   # Kernel > Restart & Run All
```
También funciona en Google Colab (Archivo → Subir notebook → Entorno de ejecución → Ejecutar todas).
Todo es reproducible (`SEED = 42`, `random_state=42`).

## Resultados principales (test, n = 100)
| Modelo | Accuracy | Precision | Recall | F1 | AUC |
|---|---|---|---|---|---|
| Regresión Logística | 0.800 | 0.692 | 0.360 | 0.474 | 0.830 |
| Random Forest | 0.790 | 0.643 | 0.360 | 0.462 | 0.764 |
| Gradient Boosting | 0.770 | 0.562 | 0.360 | 0.439 | 0.765 |
| **Reg. Logística optimizada** (C=10, class_weight='balanced') | 0.790 | 0.567 | **0.680** | **0.618** | 0.823 |
