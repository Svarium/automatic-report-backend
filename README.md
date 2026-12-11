# 📊 Reporte Automático Educativo — Backend

Este proyecto es un **backend en Python** que procesa reportes educativos (CSV o Excel) exportados desde plataformas educativas y genera un **análisis estructurado en JSON**, separando claramente:

- 📘 **Alumnos**
- 👩‍🏫 **Docentes (PLD)**

El objetivo es transformar un archivo "crudo" en un **reporte limpio, consistente y reutilizable**, listo para ser consumido por:
- Dashboards
- PDFs automáticos
- APIs
- Análisis posteriores con IA

---

## 🧠 Concepto clave del sistema

El archivo de entrada contiene **alumnos y docentes mezclados**.

La **clave conceptual** del sistema es:

> 🔥 **Toda ruta cuyo nombre contiene "PLD" corresponde a DOCENTES, no a alumnos**

Esto impacta directamente en:
- Conteo de alumnos
- Conteo de grupos
- Métricas de progreso
- Certificación docente

---

## 🏗️ Arquitectura general

```
backend/
│
├── app/
│   ├── main.py          # FastAPI app + endpoint
│   ├── analyzer.py      # Lógica central de análisis (core)
│   ├── utils.py         # Helpers de parsing y normalización
│   └── __init__.py
│
├── config.json          # Configuración de códigos de certificaciones especiales (1 curso = certificado)
├── .venv/               # Entorno virtual (local)
├── requirements.txt
└── README.md
```

---

## 🔄 Flujo de información (end-to-end)

### Paso a paso detallado:

1. **Recepción**: El usuario envía un archivo (`.csv` o `.xlsx`) vía POST al endpoint `/analyze-report`
2. **Lectura**: FastAPI recibe el archivo y lo pasa a `analyzer.py`
3. **Procesamiento inicial** (`analyzer.py`):
   - Lee el archivo con pandas
   - Detecta formato (original vs nuevo) y normaliza nombres de columnas al esquema canónico
   - Identifica el colegio: columna `Escuela` (formato original) o **nombre del archivo sin extensión** (formato nuevo)
   - Filtra filas inválidas (rutas vacías, "Filtros aplicados", etc.)
4. **Separación alumnos/docentes**:
   - Detecta rutas que contienen "PLD" (case-insensitive)
   - Crea dos datasets completamente separados: `df_students` y `df_teachers`
5. **Cálculo de métricas**:
   - **Alumnos**: Se agrupan por ruta y se calculan métricas por grupo
   - **Docentes**: Se agrupan por nombre (persona); cada docente puede tener varias certificaciones (PLD), cada una con su progreso y estado de certificación
6. **Respuesta**: Se devuelve un JSON estructurado con toda la información organizada

---

## 📥 Entrada esperada (archivo)

El backend acepta **dos formatos de reporte**. Se detecta automáticamente por la presencia de las columnas `Certificación` y `Usuario` (formato nuevo) o las columnas originales.

### Formato original (reporte antiguo)

- `Escuela`: Identificador del colegio (se usa para `school.id`)
- `Estudiante`: Nombre del estudiante o docente
- `Ruta`: Nombre de la ruta educativa (si contiene "PLD" → es docente)
- `Cursos completos`: Formato fracción `"X/Y"` (ej: `"30/47"` o `"47.0/47"`)
- `Clases completas`: Formato fracción `"X/Y"`
- `Último inicio de sesión (UTC-3)`: Fecha del último login
- `Último progreso (UTC-3)`: Fecha del último progreso registrado

### Formato nuevo (reporte con certificaciones por fila)

Soporta exportaciones automáticas en **Español, Inglés y Portugués**:

| Columna en Español | Columna en Inglés | Columna en Portugués | Equivale a (lógica interna) |
|---|---|---|---|
| **Usuario** | `User` | `Usuário` | Estudiante (nombre) |
| **Certificación** | `Certification` | `Formaçao` / `Formação` | Ruta (si contiene "PLD" → docente) |
| **Progreso de cursos obligatorios** | `Required courses progress` | `Progresso dos cursos obrigatórios` | Cursos obligatorios completos (`X/Y`) |
| **Progreso en cursos** | `Progress in courses` | `Progresso nos cursos` | Cursos completos (`X/Y`) |
| **Clases completas** | `Completed lessons` | `Lições concluídas` | Clases completas (`X/Y`) |
| **Clases obligatorias completas** | `Completed required lessons` / `Required lessons completed` | `Lições obrigatórias concluídas` / `Aulas obrigatórias concluídas` | Clases obligatorias completas (`X/Y`) |
| **Fecha de inscripción** | `Enrollment date` | `Data de registro` | Fecha de inscripción |
| **Último progreso** | `Latest Progress` | `Último progresso` | Último progreso (UTC-3) |
| **Último login** | `Last login` | `Último login` | Último inicio de sesión (UTC-3) |

- **Nombre del colegio (`school.id`)**: En el formato nuevo no hay columna "Escuela". El nombre del colegio se toma del **nombre del archivo** subido (sin extensión, espacios al inicio/final eliminados). Se recomienda que los mentores guarden el reporte con el nombre correcto del colegio.
- **Columnas ignoradas**: `Email`, `Documento` (`Document`), `Número` (`Number`), `track_id`, `user_id`.
- **Validación defensiva**: Si al archivo le falta alguna de las columnas obligatorias para el cálculo, el backend responde con un mensaje de error detallado indicando los nombres esperados en cada idioma y las columnas detectadas.

### Tolerancia del sistema:
- ✅ Celdas vacías
- ✅ Valores NaN
- ✅ Formatos inconsistentes (dentro de lo razonable)
- ✅ Rutas vacías (se filtran automáticamente)
- ✅ Fracciones con enteros (`44/47`) o decimales (`44.0/47`)

---

## 🔍 Lógica clave de negocio

### 1️⃣ Identificación de docentes (PLD)

```python
df["is_pld"] = df["Ruta"].str.contains("PLD", case=False, na=False)
# Si una fila tiene PLD en la ruta → es docente
# Nunca se mezcla con alumnos
```

### 2️⃣ Separación absoluta de datasets

```python
df_students = df[~df["is_pld"]].copy()
df_teachers = df[df["is_pld"]].copy()
```

A partir de acá:

- ❌ Nunca se cruzan métricas
- ❌ Nunca se agrupan juntos
- ❌ Nunca se cuentan juntos

### 👨‍🎓 Métricas de alumnos

#### Conteos a nivel colegio

- `total_students`: Cantidad total de alumnos (filas que NO tienen "PLD" en la ruta)
- `total_student_groups`: Cantidad de rutas únicas de alumnos (sin contar PLD ni rutas vacías)

⚠️ **Importante**: Las rutas PLD y rutas vacías NO cuentan como grupos de estudiantes

#### Procesamiento por grupo

1. Los alumnos se **agrupan por ruta** (`Ruta`)
2. Para cada grupo se calculan las métricas promedio de todos sus alumnos
3. Cada grupo aparece como un objeto en el array `students.groups`

#### Métricas calculadas (por grupo/ruta)

Cada grupo de estudiantes tiene las siguientes métricas:

| Métrica | Descripción | Fuente de datos |
|---------|-------------|-----------------|
| `classes_completion_percent` | String con plantilla "{valor} de {clases_totales} clases totales". El valor es el promedio de clases completadas por alumno (se toma solo `X` de `"X/Y"`). | Denominador `Y` de `Clases completas` (más el valor actual que ya calculaba el backend) |
| `courses_completion_percent` | String con plantilla "{valor} de {cursos_totales} cursos totales". El valor es el cálculo actual del backend para cursos. | Denominador `Y` de `Cursos completos` (más el valor actual que ya calculaba el backend) |
| `mandatory_courses_completion_percent` | String con plantilla "{valor} de {total} cursos obligatorios totales" (misma lógica que `courses_completion_percent`, sobre obligatorios). Si no hay columna, `null`. | Columna `Progreso de cursos obligatorios` (`X/Y`) |
| `mandatory_classes_completion_percent` | String con plantilla "{valor} de {total} clases obligatorias totales" (promedio de `X` sobre denominador `Y`). Si no hay columna, `null`. | Columna `Clases obligatorias completas` (`X/Y`) |
| `mandatory_classes_pace_percent_per_week` | Ritmo promedio de avance semanal (% de clases obligatorias / semanas desde inscripción, mínimo 1 semana). Si falta alguna columna, `null`. | `Clases obligatorias completas` + `Fecha de inscripción` |
| `enrollment_reference_date` | Mediana de la fecha de inscripción del grupo en formato `"YYYY-MM-DD"`. Si no hay columna o fechas válidas, `null`. | Columna `Fecha de inscripción` |
| `avg_weeks_enrolled` | Promedio de semanas transcurridas desde la inscripción. Si no hay columna o fechas válidas, `null`. | Columna `Fecha de inscripción` |
| `digital_vitality_30d_percent` | % de alumnos del grupo con login en los últimos **30** días | Columna `Último inicio de sesión (UTC-3)` |
| `digital_vitality_15d_percent` | Igual que vitalidad digital, ventana de **15** días (campo adicional para el front) | Misma columna de login |
| `recent_progress_15d_percent` | % de alumnos del grupo con progreso en los últimos **15** días | Columna `Último progreso (UTC-3)` |
| `recent_progress_30d_percent` | Igual que progreso reciente, ventana de **30** días (campo adicional para el front) | Misma columna de progreso |

**Nota importante (front)**: `classes_completion_percent` y `courses_completion_percent` vienen como **string con texto** (plantilla “X de Y … totales”).  
`mandatory_courses_completion_percent` y `mandatory_classes_completion_percent` por grupo también son **strings** con la misma plantilla (o `null` si la columna no viene). En **`students.summary`** se incluyen la tasa de certificación por obligatorios completos (**`mandatory_courses_full_completion_percent`**), el promedio de avance en clases obligatorias (**`mandatory_classes_avg_percent`**), el ritmo semanal (**`mandatory_classes_pace_percent_per_week`**), la mediana de fecha de inscripción (**`enrollment_reference_date`**) y las semanas promedio (**`avg_weeks_enrolled`**).
Ahora vienen como **string con texto** usando la plantilla:
- `"{valor} de {total} clases totales"`
- `"{valor} de {total} cursos totales"`
- `mandatory_courses_completion_percent`: string `"{valor} de {total} cursos obligatorios totales"`; si no aplica, `null`.
- `mandatory_classes_completion_percent`: string `"{valor} de {total} clases obligatorias totales"`; si no aplica, `null`.

Para `classes_completion_percent`:
1. Para cada alumno de la ruta, se toma `Clases completas` (ej: `"2/31"`) y se extrae solo `X` → `2`.
2. Se promedian esos `X` entre todos los alumnos del grupo y se redondea a **1 decimal** (esto es `{valor}`).
3. El `{total}` (denominador) se toma del `Y` de `Clases completas` (ej: `31` en `"2/31"`) y se muestra como entero.

#### 🎯 Regla especial: Certificaciones de 1 curso obligatorio (`config.json`)

En ciertas certificaciones (ej. Senior Tracks, Kick Off 3, Web Basics 3, etc.), el reporte de Power BI puede exportar una fracción desfasada como `1/3` o `2/4`. Sin embargo, la regla pedagógica establece que **con completar al menos 1 curso obligatorio (`X >= 1`), el alumno ya se considera certificado**:

- **Impacto en `mandatory_courses_full_completion_percent`**: Alumno con `X >= 1` suma como certificado al 100% para la tasa general.
- **Impacto en `mandatory_courses_completion_percent`**: El denominador `{total}` se corrige a `1` (ej. `"1.0 de 1 cursos obligatorios totales"`).
- **Configuración dinámica sin tocar código**: La lista de códigos o nombres de certificaciones que aplican a esta regla se define en **`config.json`**:
  ```json
  {
    "single_course_certifications": [
      "DATA", "DMST", "KOF3", "PYTH", "WEB3",
      "ST1P", "ST2P", "ST3P", "ST1J", "ST2J", "ST3J",
      "AVJS", "SENIOR TRACKS", "SENIOR TRACK", "KICK OFF 3", "WEB BASICS 3"
    ]
  }
  ```
  *Podés agregar nuevos códigos o variaciones a `config.json` y el backend los toma en la siguiente consulta sin necesidad de reiniciar.*

### 👩‍🏫 Métricas de docentes (PLD)

#### Reglas de procesamiento

- **Un mismo docente puede aparecer en varias filas** (una por certificación/PLD que está cursando).
- El backend **agrupa por nombre** (persona) y, para cada docente, lista **todas las certificaciones (PLD)** en las que figura.
- El progreso de cada PLD se calcula desde la columna `Clases completas` usando `parse_fraction()` (formato `"X/Y"`).
- Por cada PLD: `progress_percent == 100%` → `certified = true` en esa certificación.

#### Summary docentes

- `total_teachers`: cantidad de **docentes únicos** (personas).
- `certified_teachers`: cantidad de docentes que tienen **al menos una** certificación al 100%.
- `certification_rate_percent`: `certified_teachers / total_teachers * 100`.

#### Listado de docentes

Cada docente incluye su nombre y la lista de PLD en los que figura:

```json
{
  "name": "Nombre Apellido",
  "plds": [
    { "certification_name": "PLD Matemáticas", "progress_percent": 100.0, "certified": true },
    { "certification_name": "PLD Lengua", "progress_percent": 75.0, "certified": false }
  ]
}
```

---

## 🧪 Endpoint disponible

**POST** `/analyze-report`

### Request

- **Tipo**: `multipart/form-data`
- **Campo**: `file` (archivo `.csv` o `.xlsx`)

### Response

JSON estructurado con la siguiente arquitectura:

```json
{
  "school": {
    "id": "Nombre del colegio",
    "total_students": 150,
    "total_student_groups": 8
  },
  "students": {
    "summary": {
      "digital_vitality_30d_avg": 75.5,
      "recent_progress_15d_avg": 60.2,
      "mandatory_courses_full_completion_percent": 42.3,
      "mandatory_classes_avg_percent": 68.4,
      "mandatory_classes_pace_percent_per_week": 2.4,
      "enrollment_reference_date": "2026-03-13",
      "avg_weeks_enrolled": 28.5
    },
    "groups": [
      {
        "route_name": "Ruta de Matemáticas",
        "route_type": "students",
        "students_count": 25,
        "metrics": {
          "classes_completion_percent": "26.9 de 46 clases totales",
          "courses_completion_percent": "71.0 de 36 cursos totales",
          "mandatory_courses_completion_percent": "4.2 de 6 cursos obligatorios totales",
          "mandatory_classes_completion_percent": "18.5 de 24 clases obligatorias totales",
          "mandatory_classes_pace_percent_per_week": 2.5,
          "enrollment_reference_date": "2026-03-13",
          "avg_weeks_enrolled": 28.5,
          "digital_vitality_30d_percent": 80.0,
          "digital_vitality_15d_percent": 72.0,
          "recent_progress_15d_percent": 65.0,
          "recent_progress_30d_percent": 78.0
        }
      },
      {
        "route_name": "Ruta de Lengua",
        "route_type": "students",
        "students_count": 30,
        "metrics": {
          "classes_completion_percent": "29.7 de 46 clases totales",
          "courses_completion_percent": "78.3 de 40 cursos totales",
          "mandatory_courses_completion_percent": "5.0 de 6 cursos obligatorios totales",
          "mandatory_classes_completion_percent": "20.1 de 24 clases obligatorias totales",
          "mandatory_classes_pace_percent_per_week": 2.7,
          "enrollment_reference_date": "2026-03-13",
          "avg_weeks_enrolled": 28.5,
          "digital_vitality_30d_percent": 85.0,
          "digital_vitality_15d_percent": 78.0,
          "recent_progress_15d_percent": 70.0,
          "recent_progress_30d_percent": 82.0
        }
      }
    ]
  },
  "teachers_pld": {
    "summary": {
      "total_teachers": 10,
      "certified_teachers": 7,
      "certification_rate_percent": 70.0
    },
    "teachers": [
      {
        "name": "María González",
        "plds": [
          { "certification_name": "PLD Matemáticas", "progress_percent": 100.0, "certified": true },
          { "certification_name": "PLD Lengua", "progress_percent": 75.0, "certified": false }
        ]
      },
      {
        "name": "Juan Pérez",
        "plds": [
          { "certification_name": "PLD Ciencias", "progress_percent": 75.0, "certified": false }
        ]
      }
    ]
  },
  "metadata": {
    "generated_at": "2024-01-15T10:30:00",
    "vitality_window_days": 30,
    "recent_progress_window_days": 15
  }
}
```

### Estructura de la respuesta explicada:

- **`school`**: Información general del colegio y conteos totales
- **`students.summary`**: Métricas agregadas de todos los alumnos (sin agrupar por ruta): vitalidad digital (30 d), progreso reciente (15 d), **`mandatory_courses_full_completion_percent`** (% de alumnos con obligatorios completos), **`mandatory_classes_avg_percent`** (promedio de avance % en clases obligatorias), **`mandatory_classes_pace_percent_per_week`** (ritmo semanal promedio en clases obligatorias), **`enrollment_reference_date`** (mediana de fecha de inscripción) y **`avg_weeks_enrolled`** (semanas promedio desde la inscripción). Si alguna columna opcional no viene en el archivo, su campo correspondiente es `null`.
- **`students.groups`**: Array con un objeto por cada ruta de alumnos, incluyendo:
  - Nombre de la ruta y cantidad de estudiantes
  - Métricas específicas de esa ruta (incluyendo `classes_completion_percent`, `mandatory_classes_completion_percent`, ritmo semanal y fechas de inscripción)
- **Importante**: `classes_completion_percent`, `courses_completion_percent`, `mandatory_courses_completion_percent` y `mandatory_classes_completion_percent` vienen como **string de texto** (plantilla “X de Y … totales”). Si el archivo no incluye las columnas de obligatorios, esos campos son `null`.
- **`teachers_pld.summary`**: Resumen de docentes (totales únicos y cuántos tienen al menos una certificación al 100%)
- **`teachers_pld.teachers`**: Lista de docentes; cada uno tiene `name` y `plds` (array de certificaciones con `certification_name`, `progress_percent`, `certified`)
- **`metadata`**: Información sobre cuándo se generó el reporte y parámetros usados

---

## 📱 Guía para el front: consumir la nueva estructura de docentes (PLD)

Esta sección explica en detalle el cambio en `teachers_pld` para que el front pueda mostrar correctamente a los docentes y sus certificaciones.

### ¿Qué cambió y por qué?

**Antes** (reporte antiguo): cada docente aparecía como máximo una vez. La respuesta traía un objeto por docente con un único progreso y un único estado de certificación:

```json
{
  "name": "María González",
  "progress_percent": 100.0,
  "certified": true
}
```

**Ahora** (reporte nuevo): un mismo docente puede estar cursando **varias certificaciones (PLD)** a la vez. Por eso la respuesta agrupa por persona y, dentro de cada docente, lista **todas** sus certificaciones con el progreso y el estado de cada una.

La estructura actual es:

```json
{
  "name": "María González",
  "plds": [
    { "certification_name": "PLD Matemáticas", "progress_percent": 100.0, "certified": true },
    { "certification_name": "PLD Lengua", "progress_percent": 75.0, "certified": false }
  ]
}
```

- **`name`**: nombre del docente (persona). Es único en la lista `teachers`.
- **`plds`**: array de certificaciones en las que figura ese docente. Cada elemento es una certificación distinta (PLD) con:
  - **`certification_name`**: nombre de la certificación/ruta (ej. "PLD Matemáticas").
  - **`progress_percent`**: progreso en esa certificación (0–100). Viene de la columna "Clases completas" (fracción X/Y convertida a %).
  - **`certified`**: `true` si en esa certificación llegó al 100%; `false` si no.

### Cómo consumirlo en el front

1. **Listar docentes**: iterar sobre `response.teachers_pld.teachers`. Cada elemento es un docente (persona) con `name` y `plds`.
2. **Por cada docente, listar sus certificaciones**: iterar sobre `teacher.plds`. Cada elemento es una certificación con `certification_name`, `progress_percent` y `certified`.
3. **Dejar de usar** en cada docente:
   - `progress_percent` (ya no existe a nivel docente).
   - `certified` (ya no existe a nivel docente).
4. **Usar en su lugar**:
   - Para mostrar “progreso del docente”: puede ser el progreso de cada PLD en `teacher.plds[].progress_percent`, o un resumen (ej. “X de Y certificaciones al 100%”).
   - Para “¿está certificado?”: depende del diseño. Opciones típicas:
     - “Certificado” = tiene **al menos una** certificación al 100% → `teacher.plds.some(p => p.certified)`.
     - Mostrar por certificación: “PLD Matemáticas: 100% ✓” y “PLD Lengua: 75%”.

### Resumen (`teachers_pld.summary`)

- **`total_teachers`**: cantidad de **personas** (docentes únicos). No es la cantidad de filas ni de certificaciones.
- **`certified_teachers`**: cantidad de docentes que tienen **al menos una** certificación con `certified: true`.
- **`certification_rate_percent`**: `(certified_teachers / total_teachers) * 100`. Porcentaje de docentes que tienen al menos un PLD al 100%.

Ejemplo: 10 docentes, 7 con al menos una certificación al 100% → `total_teachers: 10`, `certified_teachers: 7`, `certification_rate_percent: 70.0`.

### Ejemplo de uso en código (pseudocódigo)

```javascript
// Listar docentes y sus certificaciones
response.teachers_pld.teachers.forEach(teacher => {
  console.log(teacher.name);
  teacher.plds.forEach(pld => {
    console.log(`  - ${pld.certification_name}: ${pld.progress_percent}% ${pld.certified ? '✓' : ''}`);
  });
});

// Saber si un docente tiene al menos una certificación al 100%
const hasAnyCertified = teacher.plds.some(p => p.certified);

// Contar cuántas certificaciones completó (al 100%)
const certifiedCount = teacher.plds.filter(p => p.certified).length;
```

### Compatibilidad con el reporte antiguo

Si el backend recibe un **reporte en formato antiguo**, cada docente sigue teniendo una sola fila, así que cada uno tendrá **un solo elemento** en `plds`. La estructura es la misma: `name` + `plds` (array de uno o más elementos). El front puede asumir siempre que existe `teachers[].plds` y recorrerlo; no hace falta una rama especial para “formato viejo”.

---

## 🚀 Cómo levantar el proyecto (paso a paso)

### 1️⃣ Clonar o copiar el proyecto

```bash
git clone <repo>
cd backend
```

### 2️⃣ Crear entorno virtual (recomendado)

```bash
python -m venv .venv
```

**Activar:**

**Windows:**
```bash
.venv\Scripts\activate
```

**Mac / Linux:**
```bash
source .venv/bin/activate
```

### 3️⃣ Instalar dependencias

```bash
pip install -r requirements.txt
```

### 4️⃣ Levantar el servidor

Ejecutar el módulo `app.main` (que internamente levanta `uvicorn`):

```bash
python -m app.main
```

Por defecto, el servidor queda disponible en:

```
http://127.0.0.1:8000
```

### 5️⃣ Probar con Postman

- **Método**: POST
- **URL**: `http://127.0.0.1:8000/analyze-report`
- **Body** → `form-data`
  - **Key**: `file`
  - **Value**: archivo `.csv` o `.xlsx`

---

## 🧰 Utilidades internas (utils.py)

El proyecto incluye funciones helper para:

- **`parse_percentage(value)`**: Convierte strings como `"75%"` a número `75.0`
- **`parse_fraction(value)`**: Convierte fracciones como `"30/47"` o `"44/47"` a porcentaje `(X/Y)*100`
- **`parse_completed_classes(value)`**: Devuelve `X` de `"X/Y"`
- **`parse_total_fraction(value)`**: Devuelve `Y` de `"X/Y"` (como entero)
- **`is_fraction_xy_complete(value)`**: `True` si `"X/Y"` tiene `X == Y` y `Y > 0` (obligatorios completos, sin parcial)
- **`parse_date(value)`**: Convierte fechas (`Timestamp`, `datetime` o string) a `datetime` naive; devuelve `None` si está vacía o es inválida
- **`days_since(date_str)`**: Calcula días transcurridos desde una fecha hasta hoy
- **`safe_round(value)`**: Redondea valores de forma segura, manejando NaN y None
- **`school_id_from_filename(filename)`**: Extrae el nombre del colegio desde el nombre del archivo (sin extensión, sin espacios al inicio/final)

**Uso en el código**:
- `Cursos completos` y `Clases completas` usan `parse_fraction()` porque vienen en formato `"X/Y"`
- Las fechas usan `days_since()` para calcular actividad reciente
- Todos los valores finales pasan por `safe_round()` para evitar decimales infinitos

Todo el procesamiento es **defensivo** (no rompe ante errores comunes como celdas vacías, formatos raros, etc.).

---

## 🧩 Diseño pensado para extender

Este backend está preparado para:

- Agregar nuevos indicadores
- Exportar a PDF
- Guardar resultados en DB
- Integrar IA para insights automáticos
- Versionar reglas pedagógicas

---

## ✅ Estado actual

- ✔ Separación correcta alumnos / docentes
- ✔ PLD interpretado correctamente
- ✔ Métricas consistentes y bien calculadas
- ✔ `classes_completion_percent` basado en la cantidad promedio de clases completadas (X en `Clases completas = "X/Y"`)
- ✔ `courses_completion_percent` basado en columna `Cursos completos` (formato fracción)
- ✔ `mandatory_courses_completion_percent` por grupo: string de avance en obligatorios (mismo formato que cursos)
- ✔ `mandatory_classes_completion_percent` por grupo y `mandatory_classes_avg_percent` en summary: avance en clases obligatorias
- ✔ Ritmo semanal (`mandatory_classes_pace_percent_per_week`), mediana de inscripción (`enrollment_reference_date`) y semanas promedio (`avg_weeks_enrolled`)
- ✔ Cálculo de vitalidad digital y progreso reciente funcionando
- ✔ Certificación docente basada en progreso 100%
- ✔ Listo para producción / dashboards

---

## 🧠 TL;DR

Subís un Excel → obtenés un JSON limpio, correcto y pedagógicamente consistente.
