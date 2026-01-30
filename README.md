Laboratorio: Pipeline de Ventas
**Estudiante:** Diego Alonso Rengifo Valles

## 📋 Descripción del Proyecto
Este proyecto implementa un pipeline de datos (ETL) automatizado que simula la ingesta y procesamiento de ventas transaccionales.

**Arquitectura:**
1. **FastAPI:** Simula un sistema POS generando eventos de ventas.
2. **Google Pub/Sub:** Actúa como regulador de mensajería para desacoplar la ingesta de datos.
3. **Apache Airflow:** Orquesta el flujo de trabajo:
   - Extrae mensajes de Pub/Sub.
   - Decodifica y almacena la data cruda en **Google Cloud Storage**.
   - Carga la data a **BigQuery**.
   - Ejecuta transformaciones SQL para crear una tabla analítica.

## 🚀 Instrucciones de Ejecución
Para levantar el entorno localmente:

1. Clonar el repositorio.
2. Agregar el archivo de credenciales `google_credentials.json` en la raíz.
3. Crear un archivo `.env` con el ID del proyecto GCP (`GCP_PROJECT_ID`).
4. Ejecutar con Docker Compose:

```bash
docker-compose up airflow-init
docker-compose up -d