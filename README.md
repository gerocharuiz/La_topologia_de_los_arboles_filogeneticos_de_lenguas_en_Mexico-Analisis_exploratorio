# La topología de los árboles filogenéticos de lenguas en México

Proyecto final del evento Topological data analysis in Biology que tuvo lugar del 29 de Junio al 03 de Julio del 2026 en la casa matemática Oaxaqueña https://nselem.github.io/2026-06-28-cmo/#tba

La evolución del lenguaje se puede realizar mediante árboles filogenéticos, se pueden ir agrupando las lenguas de acuerdo a su ancestro, de manera similar a la evolución bacteriana. Cuando la herramienta del Análisis Topológico de Datos dectecta homología no trivial en los datos de evolución bacteriana hay evidencia fuerte de tarsnferencia horizontal de genes. Es por eso que suena interesante aplicarlo a los árboles filogenéticos de la lengua

Este trabajo fue más exploratorio, guiado por la curiosidad y por primeras impresiones de métricas en la lengua que salen en internet a la una de la mañana. No existe alguna justificación más allá de eso más que los artículos de los que tengo la métrica y la forma de medir el lenguaje en la base de datos.

## Instalación

Clonar el repositorio:

```bash
git clone https://github.com/gerocharuiz/La_topologia_de_los_arboles_filogeneticos_de_lenguas_en_Mexico-Analisis_exploratorio.git
```

## Dependencias

- Python 3.12
- numpy
- pandas
- gudhi
- python-Levenshtein
- scipy
- matplotlib
- seaborn
- scipy
- networkx
- plotly

## Base de datos

Este proyecto utiliza la base de datos ASJP.

Para descargarla:

```bash
git clone https://github.com/lexibank/asjp.git data/asjp
```
Es necesario tenerla en la carptea donde están los códigos de python

## Uso

El programa lengua_TDA _familias.ipynb toma sólo una lengua de cada familia en Norteamerica (esto se filtra con coordenas), cálcula su matriz de distancias,
crea las filtraciones de Rips, calcula su persitencia, obtiene su código de barras y diagramas de persistencia y gráfica la filtraicón en el valor empricio donde se muestran el nacimiento de los grupos de homología de dimensión 2.

El programa lengua_TDA.ipynb realiza lo mismo pero para todas las lenguas en Norteamerica.

El programa lengua_dendo.ipynb crea el árbol filogenetico de todas las lenguas en Norteamerica.