# 2. Introducción y objetivos

## 2.1. Introducción

El conjunto de datos Ames contiene información sobre propiedades inmobiliarias distribuida en diferentes fuentes de almacenamiento: archivos CSV, bases de datos relacionales PostgreSQL y colecciones documentales MongoDB.

La diversidad de estructuras, tipos de datos, cardinalidades y valores faltantes representa un desafío para la integración y consolidación de la información.

Para resolver este problema, se implementó un proceso ETL en Azure Data Factory, utilizando el identificador PID como llave de integración y Azure Blob Storage como almacenamiento intermedio y final.

La solución permite obtener un archivo consolidado denominado `salida.csv`, con una única fila por propiedad y los 81 campos requeridos en el proyecto.

## 2.2. Objetivo general

Diseñar, implementar y validar un proceso ETL en Azure Data Factory que integre las fuentes CSV, PostgreSQL y MongoDB del proyecto Ames, generando un archivo consolidado de 81 columnas, con una única fila por propiedad y el cumplimiento de las reglas de transformación y calidad establecidas.

## 2.3. Objetivos específicos

- Caracterizar las fuentes de datos mediante el análisis de dimensiones, llaves, cardinalidades y valores faltantes.
- Extraer y almacenar la información mediante Azure Data Factory y Azure Blob Storage.
- Integrar las fuentes utilizando PID como llave común.
- Evitar la pérdida o duplicación de propiedades durante las uniones.
- Implementar las transformaciones obligatorias del proyecto.
- Gestionar los valores faltantes según la naturaleza de cada variable.
- Estandarizar los nombres de las columnas mediante la convención camelCase.
- Verificar la integridad y calidad del archivo final mediante Python y Pandas.

## 2.4. Alcance del proyecto

El proyecto comprende la extracción, transformación, integración y validación de las fuentes originales hasta la generación del archivo `salida.csv`.

No incluye la construcción de modelos predictivos ni el análisis estadístico del mercado inmobiliario.

---

[Volver al índice](../../report.md)
