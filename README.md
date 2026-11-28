# Proyecto Ames – Ingeniería de Datos I

## 1. Información del proyecto

- **Universidad:** Universidad Icesi
- **Asignatura:** Ingeniería de Datos I
- **Proyecto:** Unidad 4 – Integración de datos Ames
- **Modalidad:** Individual
- **Estado:** ETL finalizado y validado; documentación en preparación.

| Integrante | Usuario de GitHub |
|---|---|
| Jose Elimey Caicedo Penagos | @CHEOELIMEY |

## 2. Objetivo general

Diseñar e implementar un proceso ETL mediante Azure Data Factory que permita extraer, transformar e integrar información de diferentes fuentes relacionadas con las propiedades inmobiliarias del conjunto de datos Ames, garantizando la consistencia, integridad y calidad de los datos.

### Objetivos específicos

- Integrar fuentes CSV, PostgreSQL y MongoDB mediante el identificador PID.
- Aplicar las transformaciones obligatorias establecidas en el proyecto.
- Gestionar los valores faltantes según el tipo de variable.
- Estandarizar los encabezados mediante la convención camelCase.
- Validar la estructura, calidad y consistencia de los datos obtenidos.

## 3. Fuentes y tecnologías utilizadas

| Componente | Uso en el proyecto |
|---|---|
| AmesProperty.csv | Fuente original de propiedades inmobiliarias |
| PostgreSQL en Neon | Extracción de información relacional |
| MongoDB Atlas | Extracción de las colecciones garage, pool, bsmt y misc |
| Azure Data Factory | Orquestación, integración y transformación de datos |
| Azure Blob Storage | Almacenamiento intermedio y final |
| Python y Pandas | Validación de los datos |
| Google Colab | Ejecución del notebook de validación |
| GitHub y GitHub Desktop | Control de versiones y documentación |

## 4. Implementación del ETL

El proceso se desarrolló en Azure Data Factory mediante la canalización `PL_ProyectoFinal_Ames` y el flujo de datos `DF_Integracion_Ames`.

Las principales etapas fueron:

1. Extracción de las fuentes de información.
2. Almacenamiento intermedio en Azure Blob Storage.
3. Integración de las fuentes mediante PID.
4. Agregación y transformación de variables.
5. Tratamiento de valores faltantes.
6. Estandarización de encabezados y variables de calidad.
7. Generación del archivo final salida.csv.
8. Validación de los resultados mediante Python.

## 5. Resultados obtenidos

El archivo final generado presenta los siguientes resultados:

| Indicador | Resultado |
|---|---:|
| Registros | 2.930 |
| Columnas | 81 |
| PID duplicados | 0 |
| PID faltantes frente a la fuente base | 0 |
| Criterios aprobados | 7 de 7 |
| Pruebas aprobadas | 28 de 28 |
| Errores de validación | 0 |
| Cumplimiento de las pruebas | 100 % |

### Resultados de la autovalidación

| Criterio | Estado |
|---|---|
| Dimensiones correctas | Aprobado |
| Ausencia de nulos | Aprobado |
| Nombres de columnas | Aprobado |
| Transformaciones obligatorias | Aprobado |
| Transformaciones opcionales | Aprobado |
| Variables de calidad | Aprobado |
| Extracción de MongoDB | Aprobado |

Los resultados corresponden a la ejecución del notebook de autovalidación suministrado para el proyecto y no representan la calificación definitiva de la asignatura.

## 6. Estructura del repositorio

| Ruta | Contenido |
|---|---|
| sources/ | Fuentes originales y scripts SQL |
| pipelines/ | Plantillas ARM y documentación del pipeline |
| notebooks/ | Notebook y guía de validación |
| out/ | Archivo CSV definitivo |
| docs/ | Documentación y evidencias |
| report.md | Reporte del proyecto |
| README.md | Presentación general del proyecto |

## 7. Entregables

- [Archivo final salida.csv](out/salida.csv)
- [Notebook de validación](notebooks/validar_salida_ames.ipynb)
- [Plantilla ARM del proyecto](pipelines/ARMTemplateForFactory.json)
- [Parámetros de la plantilla ARM](pipelines/ARMTemplateParametersForFactory.json)
- [Documentación del pipeline](pipelines/pipelines.md)
- [Descripción de la salida](out/out.md)
- [Reporte del proyecto](report.md)

## 8. Seguridad y reproducibilidad

Las plantillas ARM se encuentran libres de contraseñas y cadenas de conexión reales. Para realizar un nuevo despliegue, es necesario configurar las conexiones correspondientes a cada entorno.

Las fuentes originales se conservan dentro del repositorio.

## 9. Licencia

Consulte el archivo [LICENSE](LICENSE).
