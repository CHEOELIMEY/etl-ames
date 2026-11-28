# 6. Implementación en Azure Data Factory

## 6.1. Arquitectura de la solución

La solución ETL se implementó en Azure Data Factory como herramienta principal de orquestación e integración.

Se utilizó Azure Blob Storage para almacenar los archivos intermedios obtenidos de PostgreSQL y MongoDB, así como el archivo CSV consolidado.

Esta arquitectura permitió separar las etapas de extracción, transformación y almacenamiento final, facilitando la identificación y corrección de errores.

## 6.2. Servicios vinculados

| Servicio | Función |
|---|---|
| PostgreSQL en Neon | Conexión con las fuentes relacionales |
| MongoDB Atlas | Conexión con las colecciones documentales |
| Azure Blob Storage | Lectura y escritura de archivos CSV |

Por razones de seguridad, no se incluyen credenciales ni cadenas de conexión en el informe.

## 6.3. Canalización principal

Se implementó la canalización PL_ProyectoFinal_Ames, compuesta por siete actividades de copia de datos y una actividad de flujo de datos.

| Actividad | Función |
|---|---|
| PL_ProyectoFinal_Ames | Extracción de AmesDBTemp |
| CopiarGarage | Extracción de garage |
| CopiarSaleProperty | Extracción de SaleProperty |
| CopiarFloorDetail | Extracción de FloorDetail |
| CopiarPool | Extracción de pool |
| CopiarBsmt | Extracción de bsmt |
| CopiarMisc | Extracción de misc |
| IntegrarDatosAmes | Integración y transformación de las fuentes |

El archivo AmesProperty.csv fue incorporado previamente al almacenamiento Blob.

Las siete actividades de copia pueden ejecutarse en paralelo. La actividad IntegrarDatosAmes depende de la finalización correcta de todas ellas.

![Figura 3. Canalización principal](../evidencias/01_Pipeline_Ames.png)

**Figura 3.** Canalización implementada en Azure Data Factory. Captura del 28 de noviembre de 2026.

La figura evidencia las dependencias establecidas entre las actividades de extracción y el flujo de integración.

## 6.4. Flujo de datos

Se implementó el Data Flow DF_Integracion_Ames para consolidar las ocho fuentes de información.

Las principales operaciones realizadas fueron:

- Lectura de archivos CSV desde Azure Blob Storage.
- Agregación de FloorDetail mediante PID.
- Integración de fuentes mediante LEFT JOIN.
- Cálculo de variables derivadas.
- Tratamiento de valores faltantes.
- Selección y estandarización de columnas.
- Corrección de inconsistencias de calidad.
- Escritura del archivo consolidado.

Las transformaciones AgruparFloorDetail, ColumnasFinales y CorreccionFinal fueron importantes para garantizar la granularidad, estructura y calidad de la salida.

![Figura 4. Flujo de datos](../evidencias/02_Flujo_Datos_Ames.png)

**Figura 4.** Flujo de datos DF_Integracion_Ames. Captura del 28 de noviembre de 2026.

## 6.5. Configuración de la salida

El destino final se configuró mediante un dataset de Azure Blob Storage denominado DS_SalidaFinal_CSV.

| Parámetro | Configuración |
|---|---|
| Formato | CSV |
| Nombre del archivo | salida.csv |
| Contenedor | etl |
| Directorio | proyecto_ames/salida/ |
| Registros finales | 2930 |
| Columnas finales | 81 |
| Convención de encabezados | camelCase |

El archivo generado fue descargado e incorporado al repositorio para su validación y entrega.

## 6.6. Ejecución y monitoreo

La ejecución del pipeline fue supervisada mediante la herramienta Monitor de Azure Data Factory.

| Indicador | Resultado observado |
|---|---|
| Fecha de ejecución registrada | 27 de noviembre de 2026 |
| Actividades ejecutadas | 8 |
| Actividades exitosas | 8 |
| Actividades fallidas | 0 |
| Duración del flujo de integración | 3 minutos y 15 segundos |
| Región de ejecución | Brazil South |

![Figura 5. Ejecución exitosa](../evidencias/03_Ejecucion_Exitosa_Ames.png)

**Figura 5.** Registro de ejecución del pipeline en Azure Data Factory, consultado el 28 de noviembre de 2026.

El monitoreo confirmó la ejecución correcta de todas las actividades. Posteriormente, el archivo generado fue evaluado mediante el notebook para comprobar su integridad y calidad.

## 6.7. Dificultades y ajustes realizados

Durante el desarrollo fue necesario realizar diferentes ajustes relacionados con:

- Estandarización de los encabezados.
- Tratamiento de valores faltantes.
- Conversión de variables de calidad.
- Eliminación de espacios adicionales en variables categóricas.
- Correspondencia entre el esquema generado y el esquema requerido.

Los hallazgos del notebook permitieron identificar inconsistencias que no impedían la ejecución técnica del pipeline, pero afectaban el cumplimiento de las reglas del proyecto.

Después de incorporar las correcciones, se obtuvo una salida con las 28 pruebas de autovalidación aprobadas.

## 6.8. Artefactos de implementación

La configuración del proyecto se encuentra documentada mediante los siguientes archivos:

- [Plantilla ARM](../../pipelines/ARMTemplateForFactory.json)
- [Parámetros ARM](../../pipelines/ARMTemplateParametersForFactory.json)
- [Documentación del pipeline](../../pipelines/pipelines.md)

Para reproducir la solución en otro entorno es necesario configurar los servicios vinculados, los permisos y las conexiones correspondientes.

No se realizó una prueba independiente de despliegue de la plantilla ARM en una nueva instancia de Azure Data Factory.

---

[Volver al índice](../../report.md)
