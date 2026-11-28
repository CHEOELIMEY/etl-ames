# 8. Tecnologías utilizadas

## 8.1. Herramientas y servicios

| Tecnología | Función dentro del proyecto |
|---|---|
| Azure Data Factory | Orquestación, extracción, integración y transformación de datos |
| Azure Blob Storage | Almacenamiento de archivos originales, intermedios y finales |
| PostgreSQL | Almacenamiento de información relacional |
| Neon | Plataforma de alojamiento de PostgreSQL |
| MongoDB Atlas | Almacenamiento de información documental |
| Python | Exploración y validación de datos |
| Pandas | Análisis de cardinalidades, faltantes, duplicados y reglas de calidad |
| Google Colab | Ejecución del notebook de exploración y validación |
| GitHub | Control de versiones y documentación del proyecto |
| GitHub Desktop | Sincronización de archivos locales con el repositorio |
| ARM Templates | Almacenamiento de la configuración de los recursos de Azure Data Factory |
| Markdown | Elaboración de la documentación técnica |

## 8.2. Justificación tecnológica

Azure Data Factory permitió integrar fuentes heterogéneas mediante una solución visual que facilita la construcción de canalizaciones, la definición de dependencias y el monitoreo de las ejecuciones.

Azure Blob Storage permitió establecer una capa intermedia entre las fuentes originales y el flujo de transformación.

PostgreSQL y MongoDB permitieron trabajar con estructuras relacionales y documentales, respectivamente, evidenciando las diferencias entre ambos modelos de almacenamiento.

Python y Pandas proporcionaron un mecanismo de validación independiente de Azure Data Factory, permitiendo comprobar la calidad del resultado y detectar inconsistencias que no generaban errores durante la ejecución del pipeline.

Finalmente, GitHub permitió centralizar los artefactos, las evidencias, los resultados y la documentación técnica.

---

[Volver al índice](../../report.md)
