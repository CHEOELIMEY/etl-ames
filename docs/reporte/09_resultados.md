# 9. Resultados, limitaciones y reproducibilidad

## 9.1. Resultados finales

El proceso ETL permitió integrar ocho fuentes de información y generar un archivo consolidado con las características requeridas.

| Indicador | Resultado |
|---|---:|
| Fuentes integradas | 8 |
| Propiedades consolidadas | 2930 |
| Columnas finales | 81 |
| PID duplicados | 0 |
| PID faltantes | 0 |
| PID adicionales | 0 |
| Actividades exitosas | 8 de 8 |
| Criterios aprobados | 7 de 7 |
| Pruebas aprobadas | 28 de 28 |
| Errores de validación | 0 |

Los resultados evidencian el cumplimiento de las pruebas ejecutadas sobre el archivo final.

## 9.2. Reproducibilidad

Para reproducir el proceso ETL se requiere:

1. Disponer de una instancia de Azure Data Factory.
2. Configurar una cuenta de Azure Blob Storage.
3. Configurar las conexiones a PostgreSQL y MongoDB.
4. Cargar las fuentes originales.
5. Implementar los recursos definidos en las plantillas ARM.
6. Configurar los parámetros y permisos correspondientes.
7. Ejecutar la canalización PL_ProyectoFinal_Ames.
8. Recuperar el archivo salida.csv.
9. Ejecutar el notebook de validación.

## 9.3. Ubicación de los artefactos

| Artefacto | Ubicación |
|---|---|
| Fuentes originales | sources/ |
| Plantillas ARM | pipelines/ |
| Notebook de validación | notebooks/ |
| Archivo final | out/salida.csv |
| Evidencias | docs/evidencias/ |
| Informe técnico | docs/reporte/ |

La caracterización complementaria de las fuentes originales fue realizada el 28 de noviembre de 2026 utilizando los archivos disponibles en el repositorio.

## 9.4. Limitaciones

- La solución depende de la disponibilidad de los servicios externos y de las conexiones configuradas.
- Las credenciales deben ser configuradas en cada entorno de despliegue.
- No se realizó una prueba independiente de despliegue de las plantillas ARM en una nueva instancia de Azure Data Factory.
- Los conteos complementarios de PostgreSQL y MongoDB fueron obtenidos de los archivos originales del repositorio.
- No se registraron mediciones independientes después de cada unión.
- El archivo final no distingue mediante indicadores adicionales los valores originales de todos los valores sustituidos durante la transformación.
- Las pruebas de autovalidación no representan la calificación académica definitiva.

## 9.5. Seguridad

La documentación evita incluir contraseñas, tokens y cadenas de conexión reales.

La configuración de las credenciales debe realizarse directamente en el entorno de ejecución.

## 9.6. Evidencias

- [Archivo final](../../out/salida.csv)
- [Plantilla ARM](../../pipelines/ARMTemplateForFactory.json)
- [Parámetros ARM](../../pipelines/ARMTemplateParametersForFactory.json)
- [Notebook de validación](../../notebooks/validar_salida_ames.ipynb)
- [Evidencias del proyecto](../evidencias/)

---

[Volver al índice](../../report.md)
