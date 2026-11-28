# Descripción del archivo de salida

## 1. Información general

El archivo `salida.csv` corresponde al resultado definitivo del proceso ETL desarrollado en Azure Data Factory para el proyecto Ames de Ingeniería de Datos I.

Contiene información consolidada de propiedades inmobiliarias, obtenida mediante la integración de fuentes CSV, PostgreSQL y MongoDB Atlas.

## 2. Características del archivo

| Característica | Resultado |
|---|---|
| Nombre | salida.csv |
| Formato | CSV |
| Separador | Coma |
| Número de registros | 2.930 |
| Número de columnas | 81 |
| Identificador único | PID |
| Convención de encabezados | camelCase |
| PID duplicados | 0 |
| PID faltantes | 0 |

## 3. Tratamiento de los datos

- Una fila por propiedad inmobiliaria.
- Encabezados estandarizados según el contrato de datos.
- Valores faltantes numéricos representados mediante 0.
- Valores faltantes categóricos representados mediante NA.
- Variables de calidad representadas mediante los códigos Ex, Gd, TA, Fa y Po.
- Integración y transformación de datos mediante PID.
- Eliminación de espacios sobrantes.

## 4. Resultados de la validación

El archivo fue evaluado mediante el notebook de autovalidación proporcionado para el proyecto.

| Indicador | Resultado |
|---|---:|
| Criterios evaluados | 7 |
| Criterios aprobados | 7 |
| Pruebas realizadas | 28 |
| Pruebas aprobadas | 28 |
| Errores | 0 |
| Advertencias | 0 |
| Cumplimiento de las pruebas | 100 % |

## 5. Archivos relacionados

- [Archivo de salida definitivo](salida.csv)
- [Notebook de validación](../notebooks/validar_salida_ames.ipynb)
- [Documentación del pipeline](../pipelines/pipelines.md)
- [Reporte del proyecto](../report.md)
