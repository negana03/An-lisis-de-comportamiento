# Análisis de comportamiento estudiantil en Aula Virtual (Moodle)

**Detección de patrones de uso mediante clustering, validación estadística y análisis temporal sobre +109.000 eventos de actividad.**

Proyecto grupal — Universitat de València.
Mi contribución: diseño del pipeline de análisis en R, construcción de variables para el clustering, validación estadística (codo, silhouette, ANOVA) y redacción de conclusiones.

---

## Contexto

Cada interacción de un estudiante con el Aula Virtual —abrir un tema, entregar una tarea, repetir un cuestionario— queda registrada por Moodle. Ese rastro digital, bien analizado, puede responder preguntas útiles no solo para investigación académica sino para la gestión real de un curso: ¿cuándo se concentra el esfuerzo de los estudiantes? ¿hay perfiles de comportamiento distintos que requieran acompañamiento diferente? ¿la comunicación de recordatorios llega en el momento adecuado?

Este proyecto analiza **más de 109.000 eventos de actividad de 87 usuarios** a lo largo de un cuatrimestre completo, con el objetivo de convertir ese registro en información accionable.

## Resultados clave

| Hallazgo | Detalle |
|---|---|
| **Concentración de actividad antes de entregas** | La actividad se multiplica por **~7** en los 2 días previos a una entrega, frente a la actividad de días normales |
| **3 perfiles de comportamiento diferenciados** | Identificados mediante clustering (k-means) y confirmados estadísticamente (ANOVA, p < 0.001 en las 4 variables) |
| **Un perfil con fuerte componente nocturno** | ~23% de su actividad ocurre entre las 22h y las 6h — una recomendación enviada por la tarde-noche les alcanzaría mejor que una matutina |
| **El pico de actividad no es en exámenes** | Contra la hipótesis inicial del equipo, el mayor volumen de actividad se da en febrero (inicio de curso), no en mayo (exámenes) |
| **Conexiones geolocalizadas** | Concentradas en la Comunidad Valenciana, coherente con el carácter presencial de la asignatura, con puntos aislados en Italia (probablemente Erasmus) |

## De la descripción a la recomendación

Este proyecto no se queda en "qué pasó", sino que traduce los patrones detectados en implicaciones prácticas:

- El perfil nocturno sugiere ajustar el horario de envío de recordatorios de entrega.
- El aumento x7 de actividad antes de una entrega sugiere reforzar la comunicación 2-3 días antes, no el mismo día, para repartir mejor la carga de trabajo.
- El perfil de uso más puntual y de menor actividad sostenida podría servir como señal temprana de nivel de interacción (no de rendimiento) para orientar el acompañamiento durante el curso.

## Metodología

1. **Preparación de datos**: limpieza, extracción de variables temporales (día, hora, mes) y separación de eventos de alumnos vs. profesores según patrones de uso administrativo.
2. **Análisis exploratorio**: distribución de eventos por día/hora, componentes más usados, tasas de participación por actividad.
3. **Clustering (k-means)**: construcción de 5 variables de comportamiento por estudiante (volumen, días activos, hora media, % nocturno, % fin de semana), validado con método del codo y puntuación silhouette.
4. **Validación estadística**: ANOVA de una vía para confirmar que las diferencias entre perfiles no son producto del azar.
5. **Análisis temporal**: evolución de la actividad a lo largo del curso y en torno a fechas de entrega (aproximadas por picos de actividad en los logs).
6. **Análisis geográfico**: geolocalización de IPs para estudiar la distribución de conexiones.

## Stack técnico

`R` · `tidyverse` (dplyr, ggplot2, lubridate) · `k-means` · `factoextra` (validación de clusters) · `ANOVA` · `bookdown` (informe reproducible en PDF/HTML) · `tidygeocoder` / `locateip` (geolocalización)

## Cómo reproducirlo

```r
install.packages(c("tidyverse", "lubridate", "hms", "kableExtra",
                    "factoextra", "cluster", "maps",
                    "locateip", "tidygeocoder", "bookdown"))
```

```r
rmarkdown::render("Proyecto2026.Rmd", output_format = "bookdown::pdf_document2")
```

> Los datos originales (`data/logs_moodle_anon.csv`) están anonimizados y no se incluyen en este repositorio por privacidad de los estudiantes de la asignatura.

## Estructura del repositorio

```
├── Proyecto2026.Rmd      # Informe completo (código + análisis)
├── Proyecto2026.pdf      # Informe compilado
├── data/                   # (no incluido — ver nota de privacidad)
└── README.md
```

## Limitaciones

- Las fechas de entrega no estaban disponibles como dato oficial; se aproximaron a partir de los picos de actividad en los logs.
- El resultado exacto del clustering (k-means) puede variar ligeramente entre entornos de software distintos incluso fijando una semilla aleatoria, debido a diferencias numéricas subyacentes — la interpretación de los 3 perfiles se mantiene estable a través de estas variaciones.
- La actividad registrada refleja la huella digital del estudiante en la plataforma, no su esfuerzo o rendimiento real en la asignatura.

## Equipo

Proyecto desarrollado en grupo dentro del (Grado en Ciencia de Datos, Universitat de València). Este repositorio recoge mi contribución individual al pipeline de análisis y a la validación estadística del clustering.
