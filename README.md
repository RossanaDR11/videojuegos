# Proyecto: Análisis de ventas de videojuegos

Visualización resumen
---------------------
La siguiente figura muestra las ventas globales agregadas por género (Top 10). Generé la imagen automáticamente desde `vgsales.csv` y la guardé en la carpeta `images`.

![Ventas por género](images/top_genres.png)
podrias hacerme un read # Proyecto: Análisis de ventas de videojuegos

Resumen
-------
Este repositorio contiene un análisis exploratorio y procesamiento de datos sobre ventas de videojuegos, utilizando el archivo de datos `vgsales.csv` y una serie de notebooks Jupyter que guían el flujo de trabajo desde la carga de datos hasta visualizaciones avanzadas.

Contenido del repositorio
-------------------------
- `vgsales.csv`: conjunto de datos principal con registros de ventas de videojuegos.
- `01_introduccion_y_carga_datos (4).ipynb`: introducción y código para cargar y verificar los datos.
- `02_exploracion_inicial_eda (2).ipynb`: análisis exploratorio inicial (estadísticas descriptivas, valores faltantes, distribuciones).
- `03_limpieza_y_preparacion (2).ipynb`: pasos de limpieza, tratamiento de nulos y transformaciones.
- `04_analisis_estadistico (1).ipynb`: análisis estadístico más profundo y tests (si aplica).
- `05_visualizaciones_avanzadas (1).ipynb`: visualizaciones avanzadas y conclusiones.

Descripción breve
------------------
El objetivo es explorar mercados, plataformas y tendencias temporales en las ventas de videojuegos. Los notebooks están organizados para ser ejecutados en orden, cada uno construyendo sobre el anterior.

Requisitos
----------
Se recomienda usar un entorno con Python 3.8+ y los siguientes paquetes (puede instalarse con pip):

```
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
plotly
```

Uso rápido
----------
1. Abrir un terminal/Anaconda Prompt en la carpeta del proyecto.
2. (Opcional) Crear y activar un entorno virtual.
3. Instalar dependencias: `pip install -r requirements.txt` (si crea el archivo) o instalar paquetes listados arriba.
4. Ejecutar Jupyter Notebook / JupyterLab:

```bash
jupyter lab
# o
jupyter notebook
```

5. Abrir y ejecutar los notebooks en el orden:

- `01_introduccion_y_carga_datos (4).ipynb`
- `02_exploracion_inicial_eda (2).ipynb`
- `03_limpieza_y_preparacion (2).ipynb`
- `04_analisis_estadistico (1).ipynb`
- `05_visualizaciones_avanzadas (1).ipynb`

Consejos
-------
- Revisar las celdas de instalación/import antes de ejecutar para ajustarlas a tu entorno.
- Si los notebooks contienen rutas relativas, asegúrate de ejecutar desde la raíz `videojuegos/`.
- Para reproducibilidad, considera añadir un `requirements.txt` con las versiones exactas usadas.

Próximos pasos sugeridos
-----------------------
- Añadir un `requirements.txt` y/o `environment.yml` para reproducir el entorno.
- Incluir resultados clave (imágenes) en este README si quieres compartir conclusiones rápidas.

Contacto
-------
Si quieres que adapte el README (inglés, formato largo, badges, o añadir `requirements.txt`), dime y lo añado.

