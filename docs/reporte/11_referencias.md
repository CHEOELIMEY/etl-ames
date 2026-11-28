# 11. Referencias y anexos

## 11.1. Referencias académicas y técnicas

[1] Universidad Icesi. Ingeniería de Datos I. Unidad 4: Proyecto de integración de datos Ames, 2026.

[2] Universidad Icesi. Guía para preparar el reporte del proyecto Ames, 2026.

[3] Universidad Icesi. Notebook de autovalidación del proyecto Ames, 2026.

## 11.2. Recursos técnicos de consulta

- Microsoft Learn. Azure Data Factory.
  https://learn.microsoft.com/azure/data-factory/

- Microsoft Learn. Azure Blob Storage.
  https://learn.microsoft.com/azure/storage/blobs/

- PostgreSQL. Documentación oficial.
  https://www.postgresql.org/docs/

- MongoDB. Documentación oficial.
  https://www.mongodb.com/docs/

- Pandas. Documentación oficial.
  https://pandas.pydata.org/docs/

- GitHub. Documentación oficial.
  https://docs.github.com/

## 11.3. Anexos técnicos

| Anexo | Descripción | Enlace |
|---|---|---|
| A | Fuentes originales | [Consultar](../../sources/) |
| B | Plantilla ARM | [Consultar](../../pipelines/ARMTemplateForFactory.json) |
| C | Parámetros ARM | [Consultar](../../pipelines/ARMTemplateParametersForFactory.json) |
| D | Documentación del pipeline | [Consultar](../../pipelines/pipelines.md) |
| E | Notebook de exploración y validación | [Consultar](../../notebooks/validar_salida_ames.ipynb) |
| F | Archivo final salida.csv | [Consultar](../../out/salida.csv) |

## 11.4. Evidencias gráficas

### Anexo G. Pipeline principal

![Pipeline principal](../evidencias/01_Pipeline_Ames.png)

Canalización de extracción e integración implementada en Azure Data Factory.

### Anexo H. Flujo de datos

![Flujo de datos](../evidencias/02_Flujo_Datos_Ames.png)

Flujo de transformación e integración de las ocho fuentes.

### Anexo I. Ejecución exitosa

![Ejecución exitosa](../evidencias/03_Ejecucion_Exitosa_Ames.png)

Evidencia del resultado de las ocho actividades del pipeline.

### Anexo J. Validación final

![Validación final](../evidencias/04_Validacion_Final_Ames.png)

Evidencia de los siete criterios aprobados mediante el notebook de autovalidación.

---

[Volver al índice](../../report.md)
