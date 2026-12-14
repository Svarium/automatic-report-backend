# Referencia Detallada de la Respuesta JSON (`POST /analyze-report`)

Este documento describe en detalle la estructura, el cálculo exacto, las reglas de negocio, las excepciones y la interpretación de cada campo devuelto por el endpoint `POST /analyze-report`. Está pensado como referencia técnica y de negocio tanto para el equipo de frontend como para cualquier persona o IA que necesite entender o consumir la respuesta del backend.

---

## 1. Reglas generales de procesamiento (antes de armar el JSON)

Antes de calcular cualquier métrica, `app/analyzer.py` aplica las siguientes reglas sobre el archivo `.csv` o `.xlsx` recibido:

1. **Normalización de columnas (`_normalize_columns_and_school`)**:
   - Se eliminan espacios al inicio y final de los encabezados.
   - No importa la posición/letra de la columna (A, H, L, etc.): el backend trabaja **exclusivamente por nombre de encabezado**.
   - Se mapean nombres en Español, Inglés y Portugués a un esquema canónico interno (`MULTILINGUAL_COLUMN_MAP`).
   - Se valida la presencia de las columnas obligatorias (`Estudiante`, `Ruta`, `Cursos completos`, `Clases completas`, `Último progreso (UTC-3)`, `Último inicio de sesión (UTC-3)`). Si falta alguna, el endpoint responde con error HTTP `500` detallando las columnas faltantes.
   - Las columnas `Clases obligatorias completas`, `Cursos obligatorios completos` y `Fecha de inscripción` son **opcionales**: si no están en el archivo, el backend no falla y devuelve `null` en los campos dependientes.

2. **Limpieza de filas**:
   - Se descartan filas donde `Ruta` esté vacía o contenga `"Filtros aplicados"` (case-insensitive).

3. **Separación absoluta Alumnos vs. Docentes (PLD)**:
   - `df["is_pld"] = df["Ruta"].str.contains("PLD", case=False, na=False)`
   - Toda fila cuya ruta contenga `"PLD"` va a **`teachers_pld`**.
   - El resto va a **`students`**.
   - Ambos conjuntos nunca se mezclan en conteos, promedios ni agrupaciones.

4. **Redondeo y valores por defecto**:
   - Todos los números flotantes pasan por `safe_round(value, digits=1)` (1 decimal; convierte `NaN` o `None` en `0.0`).
   - Las fechas de login y progreso usan `days_since(value)`: si una celda está vacía o es inválida, devuelve `999` (por lo que no entra en las ventanas de 15 o 30 días).
   - La fecha de inscripción usa `parse_date(value)`: si está vacía o es inválida, devuelve `None` y se excluye del cálculo (no distorsiona promedios ni medianas).

---

## 2. Ejemplo completo de respuesta JSON

```json
{
  "school": {
    "id": "NUEVO REPORTE EJEMPLO",
    "total_students": 118,
    "total_student_groups": 4
  },
  "students": {
    "summary": {
      "digital_vitality_30d_avg": 91.5,
      "recent_progress_15d_avg": 33.9,
      "mandatory_courses_full_completion_percent": 87.3,
      "mandatory_classes_avg_percent": 92.8,
      "mandatory_classes_pace_percent_per_week": 2.4,
      "enrollment_reference_date": "2026-03-13",
      "avg_weeks_enrolled": 39
    },
    "groups": [
      {
        "route_name": "NES1 SENIOR TRACKS DMT CERTIFICATE  4TO 2026",
        "route_type": "students",
        "students_count": 31,
        "metrics": {
          "classes_completion_percent": "21.5 de 31 clases totales",
          "digital_vitality_30d_percent": 87.1,
          "digital_vitality_15d_percent": 3.2,
          "courses_completion_percent": "48.4 de 4 cursos totales",
          "recent_progress_15d_percent": 3.2,
          "recent_progress_30d_percent": 90.3,
          "mandatory_courses_completion_percent": "1.0 de 1 cursos obligatorios totales",
          "mandatory_classes_completion_percent": "20.6 de 23 clases obligatorias totales",
          "mandatory_classes_pace_percent_per_week": 2.3,
          "enrollment_reference_date": "2026-03-13",
          "avg_weeks_enrolled": 39
        }
      },
      {
        "route_name": "NES1 WEB BASICS 1 1RO 2026",
        "route_type": "students",
        "students_count": 29,
        "metrics": {
          "classes_completion_percent": "25.7 de 35 clases totales",
          "digital_vitality_30d_percent": 100,
          "digital_vitality_15d_percent": 65.5,
          "courses_completion_percent": "52.4 de 5 cursos totales",
          "recent_progress_15d_percent": 58.6,
          "recent_progress_30d_percent": 100,
          "mandatory_courses_completion_percent": "89.7 de 2 cursos obligatorios totales",
          "mandatory_classes_completion_percent": "16.5 de 17 clases obligatorias totales",
          "mandatory_classes_pace_percent_per_week": 2.5,
          "enrollment_reference_date": "2026-03-13",
          "avg_weeks_enrolled": 39
        }
      },
      {
        "route_name": "NES1 WEB BASICS 2 2DO 2026",
        "route_type": "students",
        "students_count": 30,
        "metrics": {
          "classes_completion_percent": "26.1 de 36 clases totales",
          "digital_vitality_30d_percent": 96.7,
          "digital_vitality_15d_percent": 73.3,
          "courses_completion_percent": "66.7 de 7 cursos totales",
          "recent_progress_15d_percent": 70,
          "recent_progress_30d_percent": 96.7,
          "mandatory_courses_completion_percent": "91.1 de 3 cursos obligatorios totales",
          "mandatory_classes_completion_percent": "16.7 de 18 clases obligatorias totales",
          "mandatory_classes_pace_percent_per_week": 2.4,
          "enrollment_reference_date": "2026-03-13",
          "avg_weeks_enrolled": 39
        }
      },
      {
        "route_name": "NES1 WEB BASICS 3 3RO 2026",
        "route_type": "students",
        "students_count": 28,
        "metrics": {
          "classes_completion_percent": "18.2 de 29 clases totales",
          "digital_vitality_30d_percent": 82.1,
          "digital_vitality_15d_percent": 7.1,
          "courses_completion_percent": "50.7 de 5 cursos totales",
          "recent_progress_15d_percent": 3.6,
          "recent_progress_30d_percent": 82.1,
          "mandatory_courses_completion_percent": "0.9 de 1 cursos obligatorios totales",
          "mandatory_classes_completion_percent": "14.7 de 16 clases obligatorias totales",
          "mandatory_classes_pace_percent_per_week": 2.4,
          "enrollment_reference_date": "2026-03-13",
          "avg_weeks_enrolled": 39
        }
      }
    ]
  },
  "teachers_pld": {
    "summary": {
      "total_teachers": 2,
      "certified_teachers": 0,
      "certification_rate_percent": 0
    },
    "teachers": [
      {
        "name": "Casiano, Ezequiel",
        "plds": [
          {
            "certification_name": "PLD DMST(2026.ES) 2026 CAL A",
            "progress_percent": 0,
            "certified": false
          },
          {
            "certification_name": "PLD WEB1 (VS1-2026.ES) 2026 CAL A",
            "progress_percent": 0,
            "certified": false
          }
        ]
      },
      {
        "name": "Stefan, Nidia",
        "plds": [
          {
            "certification_name": "PLD DMST(2026.ES) 2026 CAL A",
            "progress_percent": 0,
            "certified": false
          },
          {
            "certification_name": "PLD WEB1 (VS1-2026.ES) 2026 CAL A",
            "progress_percent": 0,
            "certified": false
          },
          {
            "certification_name": "PLD WEB2 (VS1-26.ES) 2026 CAL A",
            "progress_percent": 0,
            "certified": false
          }
        ]
      }
    ]
  },
  "metadata": {
    "generated_at": "2026-12-11T14:53:36.384233",
    "vitality_window_days": 30,
    "recent_progress_window_days": 15
  }
}
```

---

## 3. Detalle campo por campo

### 3.1. Objeto `school`

| Campo | Tipo | Ejemplo | Descripción y cálculo |
|---|---|---|---|
| `id` | `string` | `"NUEVO REPORTE EJEMPLO"` | Identificador del colegio. Si el archivo tiene columna `Escuela` (formato antiguo), toma el primer valor de esa columna; si no (formato nuevo), toma el **nombre del archivo subido sin extensión** (`school_id_from_filename`). |
| `total_students` | `int` | `118` | Cantidad total de filas en `df_students` (todas las filas válidas cuya `Ruta` no contiene `"PLD"`). En el ejemplo: `31 + 29 + 30 + 28 = 118`. |
| `total_student_groups` | `int` | `4` | Cantidad de valores únicos de `Ruta` en `df_students` (sin contar rutas vacías ni rutas `"PLD"`). |

---

### 3.2. Objeto `students.summary`

Agrupa métricas globales de todos los alumnos del colegio (`df_students`). Si el reporte solo trae docentes (`df_students` vacío), los promedios de vitalidad/progreso valen `0.0` y los campos opcionales valen `null`.

#### `digital_vitality_30d_avg` (`number`, ej. `91.5`)
- **Columna fuente**: `Último inicio de sesión (UTC-3)` / `Último login` / `Last login`.
- **Cómo se calcula**: Para cada alumno se evalúa `days_since(fecha) <= 30`. Luego se calcula el promedio de ese booleano multiplicado por `100`, redondeado a 1 decimal.
- **Qué busca mostrar**: Qué porcentaje del alumnado total del colegio ingresó a la plataforma al menos una vez en los últimos 30 días.

#### `recent_progress_15d_avg` (`number`, ej. `33.9`)
- **Columna fuente**: `Último progreso (UTC-3)` / `Último progreso` / `Latest Progress` / `Último progresso`.
- **Cómo se calcula**: Para cada alumno se evalúa `days_since(fecha) <= 15`. Se promedia y multiplica por `100`, redondeado a 1 decimal.
- **Qué busca mostrar**: Qué porcentaje del alumnado registró avance real (completó clases/actividades, no solo login) en las últimas 2 semanas.

#### `mandatory_courses_full_completion_percent` (`number | null`, ej. `87.3`)
- **Columna fuente**: `Progreso de cursos obligatorios` (`"X/Y"`). Si la columna no existe en el archivo, devuelve `null`.
- **Cómo se calcula**:
  - En rutas estándar: el alumno cuenta como completo (`True`) si `X == Y` y `Y > 0` (`is_fraction_xy_complete`).
  - En rutas de excepción (`config.json`): el alumno cuenta como completo (`True`) si `X >= 1` (ver sección 4).
  - Se promedia ese booleano sobre todos los alumnos del colegio y se multiplica por `100`.
- **Qué busca mostrar**: Tasa de certificación/finalización de cursos obligatorios a nivel colegio (indicador binario: completó todo o no).

#### `mandatory_classes_avg_percent` (`number | null`, ej. `92.8`)
- **Columna fuente**: `Clases obligatorias completas` (`"X/Y"`). Si la columna no existe, devuelve `null`.
- **Cómo se calcula**: Para cada alumno se convierte `"X/Y"` a porcentaje `(X / Y) * 100` (`parse_fraction`). Luego se promedia entre todos los alumnos del colegio.
- **Qué busca mostrar**: A diferencia del indicador anterior (que solo mide quién llegó al 100%), este muestra el **grado de avance promedio** del colegio en clases obligatorias, capturando también el progreso parcial.

#### `mandatory_classes_pace_percent_per_week` (`number | null`, ej. `2.4`)
- **Columnas fuente**: `Clases obligatorias completas` + `Fecha de inscripción`. Si falta cualquiera de las dos o no hay fechas válidas, devuelve `null`.
- **Cómo se calcula**:
  - Para cada alumno con fecha de inscripción válida (`parse_date`):
    - `días = max((hoy - fecha_inscripción).days, 0)`
    - `semanas = max(días / 7.0, 1.0)` *(se fija un piso de 1 semana para evitar porcentajes disparados en alumnos inscriptos hace menos de 7 días).*
    - `ritmo_alumno = mandatory_classes_percent / semanas`
  - Se promedia `ritmo_alumno` entre los alumnos con fecha válida.
- **Qué busca mostrar**: Velocidad promedio de avance semanal del colegio (en puntos porcentuales por semana). En el ejemplo, `92.8% / 39 semanas = 2.4%` por semana.

#### `enrollment_reference_date` (`string | null`, ej. `"2026-03-13"`)
- **Columna fuente**: `Fecha de inscripción` (`Enrollment date` / `Data de registro`). Si falta la columna o no hay fechas válidas, devuelve `null`.
- **Cómo se calcula**: Se calcula la **mediana** de las fechas de inscripción válidas y se formatea como `"YYYY-MM-DD"`.
- **Qué busca mostrar**: Cuándo empezó a trabajar **el grueso** de los alumnos del colegio. Se eligió la mediana (y no el promedio) para que alumnos que ingresan tarde no muevan artificialmente la fecha real de inicio de la cohorte.

#### `avg_weeks_enrolled` (`number | null`, ej. `39`)
- **Columna fuente**: `Fecha de inscripción`. Si falta o no hay fechas válidas, devuelve `null`.
- **Cómo se calcula**: Promedio de `(hoy - fecha_inscripción).days / 7.0` entre los alumnos con fecha válida, redondeado a 1 decimal.
- **Qué busca mostrar**: Antigüedad promedio en semanas desde la inscripción hasta la fecha del reporte. Da contexto temporal para interpretar el avance acumulado.

---

### 3.3. Lista `students.groups[]`

Contiene un objeto por cada `Ruta` única en `df_students` (agrupación `df_students.groupby("Ruta")`).

| Campo | Tipo | Ejemplo | Descripción |
|---|---|---|---|
| `route_name` | `string` | `"NES1 WEB BASICS 1 1RO 2026"` | Nombre exacto de la ruta educativa. |
| `route_type` | `string` | `"students"` | Valor fijo `"students"` para identificar que es un grupo de alumnos. |
| `students_count` | `int` | `29` | Cantidad de filas/alumnos pertenecientes a esa ruta. |
| `metrics` | `object` | `{ ... }` | Métricas calculadas exclusivamente sobre los alumnos de esa ruta. |

#### Detalle de `students.groups[].metrics`

> **Nota clave para el consumo en UI**: los 4 campos `*_completion_percent` vienen formateados como **strings con texto** (`"{valor} de {total} ... totales"`). Sin embargo, los de **clases** promedian cantidad de clases (`X`), mientras que los de **cursos** promedian porcentaje (`%`) o proporción (`0.0–1.0` en rutas de excepción).

1. **`classes_completion_percent`** *(string — ej. `"25.7 de 35 clases totales"`)*
   - **Cómo se calcula**:
     - `{valor}`: promedio de `X` (cantidad de clases completadas, `parse_completed_classes`) entre los alumnos del grupo.
     - `{total}`: denominador `Y` de `Clases completas` (tomado de la primera fila del grupo, asumiendo que todas las filas de la misma ruta comparten el total).
   - **Qué significa**: En promedio, los alumnos de ese grupo completaron `25.7` clases sobre `35` totales.

2. **`mandatory_classes_completion_percent`** *(string | null — ej. `"16.5 de 17 clases obligatorias totales"`)*
   - **Cómo se calcula**: Misma lógica que `classes_completion_percent`, pero sobre la columna `Clases obligatorias completas`. Promedia `X` (`16.5`) sobre el denominador `Y` (`17`). Devuelve `null` si la columna no viene en el archivo.
   - **Qué significa**: Avance promedio en cantidad de clases obligatorias. **No está afectado por la excepción de `config.json`**, por lo que conserva el detalle real incluso en *Senior Tracks* o *Web Basics 3*.

3. **`courses_completion_percent`** *(string — ej. `"52.4 de 5 cursos totales"`)*
   - **Cómo se calcula**:
     - `{valor}`: promedio de `(X / Y) * 100` (`parse_fraction`) de la columna `Progreso en cursos` en el grupo (es un **porcentaje** `0–100`).
     - `{total}`: denominador `Y` de `Progreso en cursos` (`5`).
   - **Qué significa**: El grupo tiene un avance promedio del `52.4%` en cursos, dentro de una ruta que consta de `5` cursos totales.

4. **`mandatory_courses_completion_percent`** *(string | null)*
   - Devuelve `null` si el archivo no incluye `Progreso de cursos obligatorios`.
   - **En rutas estándar** (ej. `"89.7 de 2 cursos obligatorios totales"`):
     - `{valor}`: promedio de `(X / Y) * 100` de `Progreso de cursos obligatorios` (**porcentaje** `0–100`).
     - `{total}`: denominador `Y` (`2`).
   - **En rutas de excepción de `config.json`** (ej. `"1.0 de 1 cursos obligatorios totales"` o `"0.9 de 1 cursos obligatorios totales"`):
     - `{total}` se fuerza a `1`.
     - `{valor}` es la proporción promedio (`0.0` a `1.0`) de alumnos con `X >= 1` curso obligatorio completo (`1.0` = 100%, `0.9` = 90%). Ver sección 4.

5. **`digital_vitality_30d_percent`** *(number — ej. `100`)*
   - % de alumnos del grupo con `Último inicio de sesión <= 30 días`.

6. **`digital_vitality_15d_percent`** *(number — ej. `65.5`)*
   - % de alumnos del grupo con `Último inicio de sesión <= 15 días`.

7. **`recent_progress_30d_percent`** *(number — ej. `100`)*
   - % de alumnos del grupo con `Último progreso <= 30 días`.

8. **`recent_progress_15d_percent`** *(number — ej. `58.6`)*
   - % de alumnos del grupo con `Último progreso <= 15 días`.
   - *Uso recomendado en UI*: comparar las ventanas de 30d y 15d permite detectar caídas recientes de actividad (ej. en *Senior Tracks* del ejemplo: `90.3%` de progreso a 30 días vs. `3.2%` en los últimos 15 días).

9. **`mandatory_classes_pace_percent_per_week`** *(number | null — ej. `2.5`)*
   - Mismo cálculo de ritmo semanal (`% clases obligatorias / semanas desde inscripción`, piso 1 semana), aplicado solo a los alumnos del grupo.

10. **`enrollment_reference_date`** *(string | null — ej. `"2026-03-13"`)*
    - Mediana de `Fecha de inscripción` de los alumnos de ese grupo (`"YYYY-MM-DD"`).

11. **`avg_weeks_enrolled`** *(number | null — ej. `39`)*
    - Promedio de semanas transcurridas desde la inscripción para los alumnos de ese grupo.

---

## 4. Excepción especial: Certificaciones de 1 curso obligatorio (`config.json`)

### ¿Por qué existe?
En algunas certificaciones, el reporte exportado de Power BI puede traer fracciones desfasadas en `Progreso de cursos obligatorios` (por ejemplo `"1/3"` o `"2/4"`). Sin embargo, la regla pedagógica del programa indica que **con completar al menos 1 curso obligatorio (`X >= 1`), el alumno ya cumplió el requisito y se considera certificado**.

### ¿Cómo se detecta?
El archivo `config.json` en la raíz del backend define la lista `single_course_certifications`:

```json
{
  "single_course_certifications": [
    "DATA", "DMST", "KOF3", "PYTH", "WEB3",
    "ST1P", "ST2P", "ST3P", "ST1J", "ST2J", "ST3J",
    "AVJS", "SENIOR TRACKS", "SENIOR TRACK", "KICK OFF 3", "WEB BASICS 3"
  ]
}
```

La función `is_single_course_certification(route_name)` verifica (sin distinguir mayúsculas/minúsculas) si alguno de estos códigos o frases aparece como palabra completa (`\bCODE\b`) dentro del nombre de la ruta.
- Esta configuración se lee dinámicamente en cada request: se pueden agregar o quitar códigos en `config.json` sin reiniciar el servidor.

### ¿Qué cambia en el JSON cuando una ruta matchea esta excepción?
1. **Afecta a `students.summary.mandatory_courses_full_completion_percent`**:
   - Todo alumno de esa ruta con `X >= 1` suma como `True` (100% completo) en el promedio general del colegio.
2. **Afecta a `students.groups[].metrics.mandatory_courses_completion_percent`**:
   - El denominador `{total}` pasa a ser siempre **`1`**.
   - Cada alumno aporta `1.0` si `X >= 1` o `0.0` si `X < 1`.
   - El `{valor}` promediado queda en escala **`0.0` a `1.0`** (donde `1.0` equivale al 100% de alumnos y `0.9` al 90%).
   - *En el ejemplo*:
     - `"NES1 SENIOR TRACKS DMT CERTIFICATE  4TO 2026"` matchea `"SENIOR TRACKS"` → `"1.0 de 1 cursos obligatorios totales"` (100% cumplió).
     - `"NES1 WEB BASICS 3 3RO 2026"` matchea `"WEB BASICS 3"` → `"0.9 de 1 cursos obligatorios totales"` (90% cumplió).
3. **NO afecta a `mandatory_classes_completion_percent`**:
   - Las clases obligatorias siempre muestran la cantidad promedio real de clases completadas sobre el total real de clases obligatorias (`"20.6 de 23..."`, `"14.7 de 16..."`).

---

## 5. Objeto `teachers_pld` (Docentes)

Se construye exclusivamente a partir de `df_teachers` (filas donde `Ruta` contiene `"PLD"`). Si no hay docentes en el archivo, `teachers` es `[]` y todos los contadores del `summary` son `0` / `0.0`.

> **Importante**: las nuevas métricas de clases obligatorias, fecha de inscripción y ritmo **no** se aplican a `teachers_pld`.

### `teachers_pld.summary`
| Campo | Tipo | Ejemplo | Descripción y cálculo |
|---|---|---|---|
| `total_teachers` | `int` | `2` | Cantidad de **docentes únicos** (agrupados por columna `Estudiante`/`Usuario`). Si un docente cursa 3 PLD distintos, cuenta como `1` persona. |
| `certified_teachers` | `int` | `0` | Cantidad de docentes que tienen **al menos un** PLD con `certified: true`. |
| `certification_rate_percent` | `number` | `0` | `(certified_teachers / total_teachers) * 100`, redondeado a 1 decimal (`0.0` si `total_teachers == 0`). |

### `teachers_pld.teachers[]`
Cada elemento representa a una persona (docente único):
- **`name`** *(string)*: Nombre del docente (ej. `"Casiano, Ezequiel"`).
- **`plds`** *(array)*: Lista de todas las certificaciones PLD en las que figura ese docente:
  - **`certification_name`** *(string)*: Nombre de la ruta PLD (ej. `"PLD DMST(2026.ES) 2026 CAL A"`).
  - **`progress_percent`** *(number)*: Porcentaje `(X / Y) * 100` calculado desde `Clases completas` (`parse_fraction`), redondeado a 1 decimal.
  - **`certified`** *(boolean)*: `true` si `progress_percent == 100`, `false` en cualquier otro caso.

---

## 6. Objeto `metadata`

| Campo | Tipo | Ejemplo | Descripción |
|---|---|---|---|
| `generated_at` | `string` | `"2026-12-11T14:53:36.384233"` | Timestamp ISO-8601 del momento en que el backend generó la respuesta (`datetime.now().isoformat()`). |
| `vitality_window_days` | `int` | `30` | Constante `VITALITY_DAYS` usada como ventana principal de vitalidad digital en `summary`. |
| `recent_progress_window_days` | `int` | `15` | Constante `RECENT_PROGRESS_DAYS` usada como ventana principal de progreso reciente en `summary`. |

---

## 7. Matriz rápida de valores `null` (retrocompatibilidad)

Para que el frontend maneje reportes antiguos o incompletos sin errores:

| Si falta en el archivo... | Campos que devuelven `null` |
|---|---|
| `Progreso de cursos obligatorios` | `students.summary.mandatory_courses_full_completion_percent`<br>`students.groups[].metrics.mandatory_courses_completion_percent` |
| `Clases obligatorias completas` | `students.summary.mandatory_classes_avg_percent`<br>`students.summary.mandatory_classes_pace_percent_per_week`<br>`students.groups[].metrics.mandatory_classes_completion_percent`<br>`students.groups[].metrics.mandatory_classes_pace_percent_per_week` |
| `Fecha de inscripción` (o todas las fechas están vacías/inválidas) | `students.summary.mandatory_classes_pace_percent_per_week`<br>`students.summary.enrollment_reference_date`<br>`students.summary.avg_weeks_enrolled`<br>`students.groups[].metrics.mandatory_classes_pace_percent_per_week`<br>`students.groups[].metrics.enrollment_reference_date`<br>`students.groups[].metrics.avg_weeks_enrolled` |
