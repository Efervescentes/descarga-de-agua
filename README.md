# Analítico de descarga de agua · Reto Auditoría FEMSA

Proyecto TI2006B · Tecnológico de Monterrey · Equipo 1 Efervescentes

Regina Ayala Merla, Alyson Monserrat Domínguez García, Natalia Jaramillo Zamudio, Lucía Paulina Vargas Villalobos y Ximena Yamile Serna Angulo.

## Objetivo

Validar la descarga de agua tratada de las plantas de Coca-Cola FEMSA en México (enero a octubre de 2026): conciliar la bitácora diaria (formato CONAGUA, m³) contra Reporting Factory (Power BI corporativo, litros), detectar lecturas atípicas y huecos de lectura, y priorizar qué plantas y meses revisar primero.

## Contenido

| Carpeta / archivo | Qué contiene |
|---|---|
| `notebooks/Etapa2_Exploracion_Descarga_Agua.ipynb` | Importación de los Excel, exploración y reglas de negocio. Genera las tablas acondicionadas diaria y mensual. |
| `notebooks/etapa3_modelo_dimensional.sql` | Modelo dimensional en PostgreSQL: 2 tablas de hechos (registros diarios y conciliación mensual) y 2 dimensiones (planta y fecha). |
| `Evidencias/` | Entregables de avance del reto. |
| `equipo/` | Integrantes del equipo. |

## Cómo correrlo

1. Abre el notebook de la etapa 2 en Google Colab.
2. Sube los 2 archivos originales que compartió FEMSA, sin modificarlos: la bitácora de descargas 2026 y el export de Reporting Factory de enero a octubre de 2026.
3. Ejecuta todas las celdas. Al final se generan las tablas acondicionadas.
4. Carga esas tablas en PostgreSQL y ejecuta `etapa3_modelo_dimensional.sql` (por ejemplo, desde DBeaver).

Los datos de FEMSA no se suben al repositorio por confidencialidad.

## Siguiente etapa

Semáforo por planta y mes y tablero en Power BI.
