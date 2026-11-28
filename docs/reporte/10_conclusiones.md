# 10. Conclusiones y lecciones aprendidas

## 10.1. Conclusiones

El proyecto permitió implementar un proceso ETL mediante Azure Data Factory para integrar información distribuida en archivos CSV, bases de datos relacionales y colecciones documentales.

La solución generó un archivo consolidado de 2930 propiedades y 81 columnas, conservando la totalidad de los identificadores originales sin duplicaciones.

La selección de AmesProperty.csv como fuente principal y la utilización de uniones LEFT JOIN fueron decisiones determinantes para conservar el universo de propiedades, especialmente ante la baja cobertura de algunas colecciones de MongoDB.

La agregación previa de FloorDetail permitió resolver la relación de uno a muchos y evitar la multiplicación de registros durante la integración.

El tratamiento diferenciado de los datos ausentes permitió obtener una salida consistente con las reglas establecidas en el proyecto.

Finalmente, la aprobación de las 28 pruebas del notebook respalda el cumplimiento de los criterios evaluados mediante la autovalidación.

## 10.2. Lecciones aprendidas

### Importancia de las cardinalidades

Antes de integrar diferentes fuentes, es fundamental comprender las relaciones existentes entre sus registros.

La presencia de 4182 registros en FloorDetail para 2930 propiedades evidenció la necesidad de realizar una agregación previa.

### Diferencias entre fuentes relacionales y documentales

Las colecciones de MongoDB presentan características que no están disponibles para todas las propiedades.

Esta situación permitió comprender la diferencia entre la ausencia de un documento, un campo faltante y un valor numérico igual a cero.

### Ejecución exitosa no significa calidad garantizada

Durante el desarrollo se identificaron inconsistencias que no impedían la ejecución del pipeline, pero sí afectaban las reglas de calidad del archivo final.

Esto permitió comprender que el monitoreo técnico debe complementarse con pruebas independientes sobre los datos generados.

### Importancia de la estandarización

Las diferencias en los nombres de las columnas, los códigos de calidad y los espacios adicionales en variables categóricas afectaron las primeras validaciones.

La estandarización del esquema y la limpieza de los datos fueron necesarias para obtener una salida consistente.

### Desarrollo iterativo

El proceso de construir, ejecutar, validar y corregir permitió mejorar progresivamente la solución hasta alcanzar las 28 pruebas aprobadas.

### Documentación y control de versiones

La utilización de GitHub permitió organizar los artefactos y conservar evidencia de las modificaciones realizadas.

Al desarrollar el proyecto de manera individual, fue necesario gestionar conjuntamente las actividades de implementación, validación y documentación.

## 10.3. Propuestas de mejora

Para una futura versión del proyecto se propone:

- Automatizar las pruebas de calidad después de cada ejecución.
- Incorporar controles de cardinalidad después de cada unión.
- Registrar indicadores de calidad para cada fuente.
- Implementar mecanismos de trazabilidad de los valores sustituidos.
- Parametrizar las rutas y conexiones para facilitar nuevos despliegues.
- Utilizar servicios seguros para la administración de credenciales.
- Verificar el despliegue de las plantillas ARM en un entorno independiente.

## 10.4. Reflexión final

El principal aprendizaje del proyecto fue comprender que un proceso ETL no consiste únicamente en trasladar información entre sistemas.

Una solución de ingeniería de datos requiere comprender las fuentes, definir reglas de integración, gestionar inconsistencias y comprobar que el resultado conserva la integridad y el significado de los datos.

---

[Volver al índice](../../report.md)
