# Analitica-de-datos

# Riwi — Panel de control de asistencia

## Descripción del proyecto

Este proyecto reúne una base de datos de asistencia de los coders de Riwi y un panel de control para consultar y analizar información relacionada con la asistencia, la puntualidad y las inasistencias.

La solución permite organizar los registros de asistencia y visualizar indicadores por periodo, clan, día de la semana y coder. Su propósito es facilitar el seguimiento de la asistencia y apoyar la identificación de patrones o novedades que requieran atención.

## Recursos del proyecto

- **[Panel de control — Looker Studio](https://datastudio.google.com/s/k5CzBclidwc):** visualización interactiva de los indicadores y gráficos de asistencia.
- **[Base de datos — Google Sheets](https://docs.google.com/spreadsheets/d/1UK7fWnw1NbFEQQZRyqHZckjmn3IG8ZfrPl5fmgSzgFE/edit?usp=sharing):** fuente de información utilizada para organizar los registros y alimentar el análisis.

## Herramientas

- **Google Sheets:** almacenamiento y organización de los datos.
- **Looker Studio:** construcción del panel de control y visualización de indicadores.

## Estructura de la base de datos

El archivo de datos está organizado en las siguientes hojas:

| Hoja | Descripción |
|---|---|
| `Respuestas de formulario 1` | Respuestas registradas mediante el formulario de asistencia: marca temporal, CoderID, sesión, estado, hora de llegada y justificación. |
| `Coders` | Información de los coders, incluyendo identificador, nombre, clan, cohorte, jornada, ruta y estado. |
| `Clanes` | Relación de clanes, líderes de talento (TL) y jornada. |
| `Sesiones` | Información de las sesiones: identificador, fecha, jornada, horario de inicio y tipo de actividad. |
| `Asistencias` | Registros consolidados de asistencia, con estado, hora de llegada, minutos de retraso, justificación, clan, día de la semana e indicador de asistencia. |
| `Catalogos` | Valores de referencia para estados de asistencia, jornadas y rutas. |
| `KPIs` | Cálculo y organización de indicadores y resúmenes utilizados en el seguimiento. |

## Indicadores del panel

En la vista del panel compartida se muestran los siguientes valores:

| Indicador | Valor mostrado |
|---|---:|
| Porcentaje de asistencia | 80,00 % |
| Porcentaje de puntualidad | 59,17 % |
| Promedio de minutos tarde | 4,43 |
| Ausencias | 15 |

Estos valores corresponden a la vista del dashboard incluida en el material compartido y pueden variar al modificar los filtros o actualizar los datos.

## Visualizaciones y filtros

El panel incluye:

- **Filtros:** selección de periodo, clan y día de la semana.
- **Indicadores generales:** porcentaje de asistencia, porcentaje de puntualidad, promedio de minutos tarde y ausencias.
- **Asistencia por clan:** comparación del porcentaje de asistencia entre los clanes.
- **Asistencia por día de la semana:** visualización de la asistencia según el día.
- **Evolución de la asistencia:** seguimiento del porcentaje de asistencia a través de las fechas.
- **Detalle por coder:** tabla con identificadores y datos de seguimiento individual, incluyendo ausencias y promedio de retraso.
- **Inasistencias por coder:** gráfico para observar la distribución de las inasistencias.

## Alcance

La información permite consultar el comportamiento de la asistencia de manera general y desagregada. Los filtros facilitan enfocar el análisis en un periodo, clan o día específico; las tablas y gráficos permiten complementar los indicadores generales con información por coder.

## Cómo consultar el proyecto

1. Abre la [base de datos en Google Sheets](https://docs.google.com/spreadsheets/d/1UK7fWnw1NbFEQQZRyqHZckjmn3IG8ZfrPl5fmgSzgFE/edit?usp=sharing) para revisar la estructura y los registros.
2. Abre el [panel de control en Looker Studio](https://datastudio.google.com/s/k5CzBclidwc) para explorar los indicadores.
3. Utiliza los filtros disponibles en el panel para seleccionar el periodo, el clan o el día de la semana que deseas analizar.

> **Nota:** el acceso a los enlaces depende de los permisos de uso compartido configurados en Google Sheets y Looker Studio.

---

**Proyecto:** Riwi — Asistencia  
**Componentes:** base de datos y panel de control.
