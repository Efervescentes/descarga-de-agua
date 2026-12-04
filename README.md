# Analítico de descarga de agua · Reto Auditoría FEMSA

Proyecto TI2006B · Tecnológico de Monterrey · Equipo 1 Efervescentes

Regina Ayala Merla, Alyson Monserrat Domínguez García, Natalia Jaramillo Zamudio, Lucía Paulina Vargas Villalobos y Ximena Yamile Serna Angulo.

## Objetivo

Validar la descarga de agua tratada de las plantas de Coca-Cola FEMSA en México (enero a octubre de 2026): conciliar la bitácora diaria (formato CONAGUA, m³) contra Reporting Factory (Power BI corporativo, litros), detectar lecturas atípicas y huecos de lectura, y priorizar qué plantas y meses revisar primero.

## Resultado

Un semáforo por planta y mes que combina las 3 validaciones que pidió Auditoría FEMSA (conciliación con Reporting Factory, continuidad de lecturas y lecturas atípicas), con un puntaje de prioridad y el motivo de cada alerta. De los 230 planta-mes, 117 quedaron en verde, 75 en amarillo y 38 en rojo. El tablero de Power BI permite revisarlos por planta, mes, color y causa.

Un rojo significa "revisar primero", no incumplimiento. Los umbrales son una propuesta del equipo para validar con Auditoría FEMSA.

## Contenido

| Carpeta / archivo | Etapa | Qué contiene |
|---|---|---|
| `Evidencias/` | Etapas 1 a 3 | Documentos de avance: justificación y planeación, exploración de los datos y modelo dimensional. |
| `notebooks/Etapa2_Exploracion_Descarga_Agua.ipynb` | Etapa 2 | Importación de los Excel, exploración y reglas de negocio. Genera las tablas acondicionadas diaria y mensual. |
| `notebooks/etapa3_modelo_dimensional.sql` | Etapa 3 | Modelo dimensional en PostgreSQL: 2 tablas de hechos (registros diarios y conciliación mensual) y 2 dimensiones (planta y fecha), todo en litros. |
| `notebooks/04-reto-femsa-semaforo-metodo-E.ipynb` | Etapa 4 | Semáforo por planta y mes, puntaje de prioridad, motivo de cada alerta, matriz de prioridad por planta y las 5 tablas que alimentan el tablero. |
| `powerbi/FEMSA_Efervescentes.pbix` | Etapa 5 | Tablero de Power BI de 5 páginas: resumen, semáforo, conciliación, calidad y detalle. Se abre con Power BI Desktop. |
| `powerbi/FEMSA_Efervescentes.pdf` | Etapa 5 | El mismo tablero exportado a PDF, para verlo sin instalar nada. |
| `presentacion/TratamientoDeAgua_Equipo1_AuditoriaFEMSA.pdf` | Cierre | Presentación final a Auditoría FEMSA. |
| `equipo/` | | Integrantes del equipo. |

## Cómo correrlo

1. Abre el notebook de la etapa 2 en Google Colab.
2. Sube los 2 archivos originales que compartió FEMSA, sin modificarlos: la bitácora de descargas 2026 y el export de Reporting Factory de enero a octubre de 2026.
3. Ejecuta todas las celdas. Al final se generan las tablas acondicionadas.
4. Carga esas tablas en PostgreSQL y ejecuta `etapa3_modelo_dimensional.sql` (por ejemplo, desde DBeaver).
5. Exporta `ConciliacionMensual.csv` y `RegistrosDiarios.csv` y corre el notebook de la etapa 4. Genera las tablas que usa el tablero de Power BI.

Los datos de FEMSA no se suben al repositorio por confidencialidad.

## Siguientes pasos

1. Corregir Reporting Factory en las plantas donde suma el riego y en los meses capturados en m³.
2. Revisar con las plantas los rojos que quedan después de esa corrección, en el orden del puntaje.
3. Validar con Auditoría FEMSA los umbrales y los pesos del semáforo.
