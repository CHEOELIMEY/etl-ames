# 3. Fuentes de datos y exploración

## 3.1. Caracterización de las fuentes

El proyecto integra tres tipos de fuentes: archivos CSV, bases de datos relacionales PostgreSQL y colecciones documentales MongoDB.

La caracterización se realizó mediante Python y Pandas en Google Colab, utilizando los archivos originales del repositorio. Se analizaron dimensiones, unicidad de PID, cardinalidades, cobertura y valores faltantes.

## 3.2. Archivo AmesProperty.csv

Este archivo constituye la fuente principal y define el universo de propiedades que debe conservarse durante el proceso ETL.

| Indicador | Valor observado |
|---|---:|
| Registros | 2930 |
| Columnas | 19 |
| Tipo de PID | int64 |
| PID únicos | 2930 |
| PID duplicados | 0 |
| PID nulos | 0 |

El archivo aporta información sobre ubicación, características del terreno, estructura de la vivienda, calidad general y fechas de construcción y remodelación.

### Valores faltantes identificados

| Variable | Faltantes |
|---|---:|
| Lot Frontage | 490 |
| Alley | 2732 |
| Year Remod/Add | 1569 |

La ausencia de duplicados y valores nulos en PID permitió seleccionar este archivo como fuente base de la integración.

## 3.3. PostgreSQL en Neon

Las fuentes relacionales proporcionan información complementaria sobre las características físicas, distribución interna y transacciones de las propiedades.

### Inventario de tablas

| Tabla | Registros observados | Propósito |
|---|---:|---|
| amesdbtemp | 2930 | Características complementarias de las viviendas |
| floordetail | 4182 | Distribución de habitaciones y baños por piso |
| saleproperty | 2930 | Fecha, tipo, condición y precio de venta |
| mssubclass | 16 | Catálogo de clasificación de viviendas |
| mszoning | 8 | Catálogo de zonificación |
| typequality | 5 | Catálogo de códigos de calidad |

Los conteos anteriores fueron obtenidos mediante el análisis de los scripts SQL originales del repositorio, no mediante consultas directas a Neon.

### Análisis de PID y cardinalidad

| Tabla | PID únicos | PID repetidos adicionales | PID nulos | Cardinalidad respecto a la base |
|---|---:|---:|---:|---|
| amesdbtemp | 2930 | 0 | 0 | 1:1 |
| floordetail | 2930 | 1252 | 0 | 1:N |
| saleproperty | 2930 | 0 | 0 | 1:1 |

Las tres tablas principales presentan cobertura completa respecto a los PID de AmesProperty.csv, sin identificadores externos al universo de propiedades.

### Hallazgo relevante: FloorDetail

La tabla FloorDetail contiene 4182 registros correspondientes a 2930 propiedades.

Se identificaron 1252 registros adicionales asociados a propiedades con dos registros de piso. El máximo observado fue de dos registros por PID.

Esta cardinalidad hizo necesario agregar previamente la información por PID mediante funciones de suma, evitando que la integración multiplicara los registros de la fuente principal.

Los catálogos permiten interpretar los códigos de clasificación, zonificación y calidad. Sus conteos fueron caracterizados como parte de la exploración de los archivos originales.

## 3.4. MongoDB Atlas

MongoDB proporciona información complementaria sobre características que no están presentes en todas las propiedades.

Los siguientes resultados fueron obtenidos mediante la exploración de los archivos JSON originales.

| Colección | Documentos | PID únicos | PID duplicados | PID nulos | Propiedades sin documento |
|---|---:|---:|---:|---:|---:|
| bsmt | 2851 | 2851 | 0 | 0 | 79 |
| garage | 2773 | 2773 | 0 | 0 | 157 |
| misc | 106 | 106 | 0 | 0 | 2824 |
| pool | 13 | 13 | 0 | 0 | 2917 |

Ninguna de las cuatro colecciones presentó PID externos al universo definido por AmesProperty.csv.

### Colección bsmt

Contiene información relacionada con los sótanos, incluyendo calidad, condición, exposición, áreas terminadas y no terminadas, y cantidad de baños.

Se identificaron valores faltantes en diferentes variables, destacándose:

- Bsmt Exposure: 4.
- BsmtFin Type 2: 2.
- Bsmt Qual: 1.
- Bsmt Cond: 1.

También se identificaron faltantes individuales en variables numéricas y otras características del sótano.

### Colección garage

Contiene información sobre tipo de garaje, año de construcción, acabado, capacidad, área, calidad y condición.

Se identificaron los siguientes faltantes:

- Garage Yr Blt: 2.
- Garage Finish: 2.
- Garage Cars: 1.
- Garage Area: 1.
- Garage Qual: 1.
- Garage Cond: 1.

### Colección misc

Contiene características adicionales de las propiedades y su valoración económica.

Se observaron 106 documentos y ningún faltante en los campos analizados.

### Colección pool

Contiene información sobre el área y la calidad de las piscinas.

Se observaron 13 documentos y ningún faltante en los campos analizados.

### Normalización de PID

Durante la exploración se identificó que los archivos JSON representan PID mediante objetos estructurados, a diferencia del formato entero observado en el CSV.

Para realizar las comprobaciones de unicidad y cobertura fue necesario extraer el valor interno y convertirlo a formato numérico.

Esta diferencia evidencia la importancia de estandarizar los tipos de datos antes de realizar las uniones.

## 3.5. Síntesis de la exploración

| Fuente | Cardinalidad respecto a PID | Decisión de integración |
|---|---|---|
| AmesProperty | 1:1 | Utilizar como fuente base |
| AmesDBTemp | 1:1 | Integrar mediante PID |
| SaleProperty | 1:1 | Integrar mediante PID |
| FloorDetail | 1:N | Agregar antes de unir |
| Garage | 1:0..1 | Conservar propiedades sin garaje |
| Pool | 1:0..1 | Conservar propiedades sin piscina |
| Bsmt | 1:0..1 | Conservar propiedades sin sótano |
| Misc | 1:0..1 | Conservar propiedades sin características adicionales |

Los resultados justificaron el uso de uniones LEFT JOIN para conservar el universo original de propiedades.

También permitieron establecer reglas diferenciadas para el tratamiento de datos ausentes: NA para variables cualitativas y 0 para variables numéricas, cuando corresponde según las reglas del proyecto.

La ausencia de un documento completo no debe confundirse con un campo faltante dentro de un documento existente ni con un cero válido registrado originalmente.

## 3.6. Evidencias y limitaciones

La caracterización de las fuentes puede consultarse en las celdas adicionales del notebook de validación.

- [Fuentes originales](../../sources/)
- [Notebook de exploración y validación](../../notebooks/validar_salida_ames.ipynb)
- [Evidencia del flujo de integración](../evidencias/02_Flujo_Datos_Ames.png)

Los resultados documentados corresponden a mediciones realizadas el 28 de noviembre de 2026 sobre los archivos originales del repositorio.

No se realizaron nuevas consultas directas a PostgreSQL o MongoDB durante esta caracterización complementaria. Tampoco se verificaron exhaustivamente todas las llaves declaradas de los catálogos ni se distinguieron individualmente los campos JSON ausentes de los valores explícitamente nulos.

---

[Volver al índice](../../report.md)
