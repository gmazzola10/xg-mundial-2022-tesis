# Modelo de Goles Esperados: Mundial 2022 y Selección Argentina

Código, diccionario de variables y predicciones del Trabajo Final de Maestría «Más allá de la distancia y el ángulo: información contextual y espacial en un modelo de Goles Esperados. Evaluación en el Mundial 2022 y aplicación a la Selección Argentina» (Gabriel Agustín Mazzola, Maestría en Explotación de Datos y Gestión del Conocimiento, Universidad Austral, 2026).

## Contenido
| Archivo | Descripción |
|---|---|
| `01_Tesis_Austral_XG_Carga_de_Datos_y_creación_de_parquet.ipynb` | Descarga de StatsBomb Open Data y construcción de variables. |
| `02_Diccionario_352_predictores_Mazzola.xlsx` | Definición, fuente, bloque y tratamiento de faltantes de los 352 predictores, y columnas excluidas. |
| `03_tesis_austral_cinco_variantes_optuna_CORREGIDA.ipynb` | Entrenamiento, optimización con Optuna y evaluación de los modelos. |
| `04_Predicciones_y_codigo_Mundial_2022_Mazzola.zip` | Predicciones por remate del Mundial 2022 (1.382 remates, ocho modelos, identificados por partido e índice de evento), scripts `reproducir_tablas.py` y `exportar_predicciones.py`, y archivos de validación. |

## Datos
StatsBomb Open Data, revisión 3bfbffe (30 de julio de 2025), descargada el 31 de agosto de 2025 con `mplsoccer.Sbopen`. Los datos de StatsBomb no se incluyen en este repositorio: el cuaderno 01 los descarga desde la fuente. Para reproducir el conjunto debe usarse esa revisión.

## Entorno
Python 3.13 · LightGBM 4.6.0 · Optuna 4.9.0 · shap 0.54.1 · scikit-learn 1.6.1 · mplsoccer 1.8.1

## Licencia
Código bajo licencia MIT. Los datos de eventos pertenecen a StatsBomb y se usan según sus condiciones de uso de Open Data.
