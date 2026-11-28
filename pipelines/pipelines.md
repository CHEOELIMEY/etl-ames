# Documentación del pipeline ETL Ames

## 1. Información general

- **Herramienta:** Azure Data Factory.
- **Canalización:** PL_ProyectoFinal_Ames.
- **Flujo de datos:** DF_Integracion_Ames.
- **Estado:** Ejecutado y validado correctamente.

## 2. Arquitectura del proceso

El pipeline integra tres fuentes de información:

- Archivo CSV AmesProperty.
- Base de datos PostgreSQL en Neon.
- Colecciones de MongoDB Atlas.

Los datos se almacenan temporalmente en Azure Blob Storage para su posterior integración y transformación.

## 3. Actividades de extracción

| Actividad | Función |
|---|---|
| PL_ProyectoFinal_Ames | Extracción de AmesDBTemp |
| CopiarGarage | Extracción de garage |
| CopiarPool | Extracción de pool |
| CopiarBsmt | Extracción de bsmt |
| CopiarMisc | Extracción de misc |
| CopiarSaleProperty | Extracción de información de ventas |
| CopiarFloorDetail | Extracción de información por piso |
| IntegrarDatosAmes | Integración y transformación de las fuentes |

## 4. Transformaciones realizadas

- Integración mediante LEFT JOIN utilizando PID.
- Agregación de habitaciones y baños por propiedad.
- Cálculo de Gr Liv Area.
- Obtención del mes y año de venta.
- Tratamiento de valores faltantes mediante NA y 0.
- Sustitución del año de remodelación faltante.
- Estandarización de los 81 encabezados en camelCase.
- Homologación de los códigos de calidad según TypeQuality.
- Eliminación de espacios sobrantes.
- Conservación de los valores originales en las transformaciones opcionales.

## 5. Resultado final

El pipeline genera el archivo salida.csv con:

- 2.930 registros.
- 81 columnas.
- 0 PID duplicados.
- 7 de 7 criterios de autovalidación aprobados.
- 28 de 28 pruebas aprobadas.

## 6. Archivos del pipeline

- [Plantilla ARM](ARMTemplateForFactory.json)
- [Parámetros ARM](ARMTemplateParametersForFactory.json)
- [Archivo CSV definitivo](../out/salida.csv)
- [Notebook de validación](../notebooks/validar_salida_ames.ipynb)

## 7. Seguridad y despliegue

Las plantillas ARM fueron depuradas para conservar los recursos correspondientes al proyecto Ames y evitar la publicación de credenciales y datos reales de conexión.

Para un nuevo despliegue se requiere configurar las conexiones de PostgreSQL, MongoDB Atlas y Azure Blob Storage. El nuevo despliegue de la plantilla depurada no ha sido probado.
