# Análisis de películas (TMDB) con pandas y API con FastAPI

Proyecto final de la materia Lenguajes (2025), hecho en equipo por **Fiorella Testa** y **Milagros Rocha**.

Analizamos el dataset [TMDB 5000 Movies](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata) para responder cuatro preguntas sobre el cine, y construimos una API que expone los resultados en JSON y en un dashboard web.

## Qué hace

1. **Limpieza y preparación de datos** con pandas: lectura e inspección del dataset, tratamiento de valores faltantes y armado de las columnas necesarias para el análisis.
2. **Cuatro ejes de análisis**, cada uno con su gráfico y su archivo CSV de resultados:

   | Eje | Pregunta | Gráfico |
   |---|---|---|
   | Presupuesto y rating | ¿Las películas más caras tienen mejor puntaje? | `grafico_presupuesto_vs_rating.png` |
   | Duración por década | ¿Cómo cambió la duración de las películas con el tiempo? | `grafico_duracion_por_decada.png` |
   | ROI por género | ¿Qué géneros rinden más en relación con lo que cuestan? | `grafico_roi_por_genero.png` |
   | Directores y rating | ¿Qué directores tienen los mejores puntajes? | `grafico_directores_rating.png` |

3. **API con FastAPI** que lee esos resultados y los ofrece de tres formas: un dashboard en el navegador, endpoints JSON y descarga de los CSV.

![ROI por género](grafico_roi_por_genero.png)

## Tecnologías

Python 3.10+ · pandas · NumPy · Matplotlib · Seaborn · FastAPI · Uvicorn · Jupyter

## Cómo ejecutarlo

```bash
git clone https://github.com/milagros-rocha/entrega-final-lenguaje.git
cd entrega-final-lenguaje
pip install -r requirements.txt
```

**1. Correr el análisis.** Abrir `analisis.ipynb` en VS Code o Jupyter y ejecutar todas las celdas (*Run All*). Esto genera los gráficos y los CSV en la carpeta del proyecto. Hay que hacerlo antes de levantar la API, porque la API usa esos archivos.

**2. Levantar la API.**

```bash
python app.py
```

Después abrir <http://127.0.0.1:8000> (se abre solo en la mayoría de los casos). Ahí se ve el dashboard con una vista previa de los datos, los gráficos y los enlaces de descarga.

## Endpoints

| Método | Ruta | Qué devuelve |
|---|---|---|
| GET | `/` | Dashboard |
| GET | `/api/presupuesto_rating` | Resultados en JSON |
| GET | `/api/duracion_decadas` | Resultados en JSON |
| GET | `/api/roi_genero` | Resultados en JSON |
| GET | `/api/directores_rating` | Resultados en JSON |
| GET | `/descargar/presupuesto_rating` | CSV |
| GET | `/descargar/duracion_decadas` | CSV |
| GET | `/descargar/roi_genero` | CSV |
| GET | `/descargar/directores_rating` | CSV |

## Estructura

```
analisis.ipynb      Notebook con la limpieza y los cuatro ejes de análisis
analisis.py         El análisis como script de Python
app.py              API y dashboard (FastAPI)
datos/              Dataset original (TMDB 5000)
result_*.csv        Resultados de cada eje
grafico_*.png       Gráficos de cada eje
informe/            Informe académico final (PDF)
```

## Notas

- El informe completo está en `informe/informe_academico_final.pdf`.
- Todo el proyecto corre de manera local.
