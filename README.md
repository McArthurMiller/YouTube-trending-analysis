# ¿Qué hace que un video llegue y se mantenga en tendencias en YouTube?

Análisis de 6,351 videos en tendencias en Estados Unidos con **Python (pandas)**, **SQL (DuckDB)** y **Tableau Public**.

[![Dashboard de YouTube Tendencias](images/dashboard.png)](https://public.tableau.com/app/profile/arturo.jim.nez.hern.ndez/viz/YouTubeTendenciasEE_UU_-ArturoJimnez/YouTubeTendencias?publish=yes)

👉 **[Ver el dashboard interactivo en Tableau Public](https://public.tableau.com/app/profile/arturo.jim.nez.hern.ndez/viz/YouTubeTendenciasEE_UU_-ArturoJimnez/YouTubeTendencias?publish=yes)**

## Hallazgos principales

- **Music es la categoría con más videos virales:** 107 de sus 801 videos superaron los 10 millones de vistas (13%), contra 41 de los 1,619 de Entertainment (2.5%).
- **Music y Film & Animation duran más en tendencias:** mediana de 7 días, contra 4 de News y Sports.
- **How-to y Music generan más interacción:** engagement mediano de 4.3% y 3.8%. News (1.5%), Sports (1.3%) y Autos (1.2%) generan la menor.
- **La mayoría publica entre 8 a.m. y 1 p.m. (hora de Nueva York).** Music es la excepción: tiene un pico a la medianoche, la hora de los lanzamientos musicales.
- **El tipo de contenido pesa más que el día de publicación** en el engagement.
- **Los canales de noticias y opinión reciben las reacciones más divididas:** entre 24% y 38% de dislikes, contra 3.5% del video típico.

## Datos

- **Fuente:** [Trending YouTube Video Statistics (Kaggle)](https://www.kaggle.com/datasets/datasnaek/youtube-new), archivo `USvideos.csv`.
- **Periodo:** noviembre de 2017 a junio de 2018.
- **Tamaño:** 40,949 filas, una por video por cada día en tendencias, que corresponden a **6,351 videos distintos**.

## Metodología

1. **Limpieza** (`limpieza.py`): conversión de fechas, hora y día de publicación, nombre de la categoría y días hasta llegar a tendencias.
2. **Una fila por video:** sin esto, los videos que duran más en tendencias se cuentan varias veces e inflan los resultados. Por ejemplo, sumar todas las filas da 96.7 mil millones de vistas, cuando el total real es 12.5 mil millones.
3. **Métricas:**
   - Engagement = (likes + comentarios) / vistas
   - Controversia = dislikes / (likes + dislikes)
4. **Mediana en lugar de promedio**, porque unos pocos videos con valores extremos jalan el promedio.
5. **Se excluyen** los videos con likes o comentarios desactivados en el cálculo de engagement, y las categorías con muy pocos videos (Shows: 4, Nonprofits: 13).
6. **Comprobación cruzada:** los resultados principales se calcularon en pandas, en SQL y en Tableau, y coinciden.

## Estructura del repositorio

| Archivo | Qué hace |
|---|---|
| `limpieza.py` | Limpia el CSV original y crea columnas nuevas |
| `resumen_videos.py` | Crea una tabla con una fila por video |
| `engagement.py` | Calcula el engagement por categoría |
| `controversia.py` | Calcula la controversia por video, día y canal |
| `sql_videos.py` | Consultas en SQL con DuckDB |
| `youtube_analysis.py` | Análisis exploratorio inicial |
| `images/` | Capturas del dashboard |

## Cómo reproducirlo

1. Clona el repositorio.
2. Descarga `USvideos.csv` de Kaggle y guárdalo en la carpeta `data/`.
3. Instala las librerías:
   ```bash
   pip install pandas duckdb
   ```
4. Ejecuta los scripts en este orden:
   ```bash
   python3 limpieza.py
   python3 resumen_videos.py
   python3 engagement.py
   python3 controversia.py
   python3 sql_videos.py
   ```

## Herramientas

Python 3.9 · pandas · DuckDB (SQL) · Tableau Public · Git y GitHub

## Próximos pasos

- Modelo para predecir cuántos días dura un video en tendencias.
- Pruebas estadísticas para comprobar si las diferencias entre categorías y días son significativas.
- Pipeline de datos en AWS (S3, Glue y Athena).

## Autor

**Arturo Jiménez Hernández** · [GitHub](https://github.com/McArthurMiller)