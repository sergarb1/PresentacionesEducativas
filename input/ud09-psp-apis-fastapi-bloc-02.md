---
layout: cover
---

# Unidad 09 — Creando APIs con FastAPI<br>Bloque 02

## 2º CFGS DAM · Programación de Servicios y Procesos

---
---

## Lo que veremos en este bloque

<div class="features-grid" style="grid-template-columns:repeat(4,1fr);gap:0.7rem;">
  <div class="feature-item" style="padding:0.6rem 0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.4rem;margin-bottom:0.1rem;">🧱</span><strong>BaseModel</strong><br>El contrato del dato</div>
  <div class="feature-item" style="padding:0.6rem 0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.4rem;margin-bottom:0.1rem;">⚖️</span><strong>Field</strong><br>Rangos y longitudes</div>
  <div class="feature-item" style="padding:0.6rem 0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.4rem;margin-bottom:0.1rem;">❌</span><strong>422</strong><br>Error por campo</div>
  <div class="feature-item" style="padding:0.6rem 0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.4rem;margin-bottom:0.1rem;">📤</span><strong>response_model</strong><br>Filtrar la salida</div>
  <div class="feature-item" style="padding:0.6rem 0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.4rem;margin-bottom:0.1rem;">📮</span><strong>VERBOS</strong><br>GET, POST, PUT, PATCH, DELETE</div>
  <div class="feature-item" style="padding:0.6rem 0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.4rem;margin-bottom:0.1rem;">🚨</span><strong>HTTPException</strong><br>Errores con criterio</div>
  <div class="feature-item" style="padding:0.6rem 0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.4rem;margin-bottom:0.1rem;">🗄️</span><strong>SQLite</strong><br>Datos que persisten</div>
  <div class="feature-item" style="padding:0.6rem 0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.4rem;margin-bottom:0.1rem;">🔗</span><strong>Claves foráneas</strong><br>Sin basura en la BD</div>
</div>

<p style="margin-top:0.7rem;font-size:0.95rem;">Del «hola mundo» a una API que <strong>valida, guarda y responde con códigos correctos</strong>: Pydantic para entrar, SQLite para quedarse.</p>

---
class: sparse-slide
---

## 03 · Modelos Pydantic
### El dato tiene una forma declarada

<div class="key-idea">
  <p class="key-idea-text">Un modelo Pydantic declara con tipos qué forma tiene un dato; FastAPI lo usa para validar el cuerpo de la petición y rechazar con <strong>422</strong> cualquier cosa que no encaje.</p>
</div>

Menos `if`, más contrato: la validación se escribe una vez y se documenta sola.

---
class: compact-slide
---

## El problema que resuelve
### Este POST no debería llegar a la base de datos

```json
{"titulo": "", "anio": 1200, "genero": 42, "consola_id": "uno"}
```

Sin validación acabarías guardando basura. Validar a mano son veinte líneas:

```python
if not isinstance(datos.get("titulo"), str) or not datos["titulo"]:
    return error_400()
if not isinstance(datos.get("anio"), int) or datos["anio"] < 1970:
    return error_400()
# ...y así con cada campo
```

<div class="info">
  Con Pydantic esas comprobaciones se reducen a una <strong>clase de cuatro campos</strong>, y el error sale con formato estándar y documentado en <code>/docs</code>.
</div>

---
class: compact-slide
---

## BaseModel y Field

```python
from pydantic import BaseModel, Field

class JuegoNuevo(BaseModel):
    titulo: str = Field(..., min_length=1)
    anio: int = Field(..., ge=1970, le=2030)
    genero: str
    consola_id: int = Field(..., ge=1)
```

| Pieza | Qué hace |
| :--- | :--- |
| `BaseModel` | Clase base: convierte un dict en objeto validado |
| `Field(...)` | Metadatos del campo: obligatorio, longitud, rango, ejemplo |
| `...` | Significa **obligatorio** (si falta, error) |
| `ge / le` | Mayor o igual / menor o igual (`ge=1970`) |
| `examples` | Ejemplo que aparece en `/docs` |

---
class: compact-slide
---

## Usar el modelo en una ruta

```python
from fastapi import FastAPI
from pydantic import BaseModel, Field

app = FastAPI()

class JuegoNuevo(BaseModel):
    titulo: str = Field(..., min_length=1)
    anio: int = Field(..., ge=1970, le=2030)
    genero: str
    consola_id: int = Field(..., ge=1)

@app.post("/juegos")
def crear_juego(juego: JuegoNuevo):
    print(juego.titulo, juego.anio)
    return {"id": 1, **juego.model_dump()}
```

<div class="info">
  <code>juego.titulo</code> funciona con atributos, no con corchetes; <code>model_dump()</code> lo devuelve a dict. Si el cliente manda un campo de más, Pydantic lo ignora por defecto.
</div>

---
class: compact-slide
---

## El 422 en detalle
### El cliente sabe qué campo falla y por qué

```json
{
  "detail": [
    {
      "type": "greater_than_equal",
      "loc": ["body", "anio"],
      "msg": "Input should be greater than or equal to 1970",
      "input": 1200
    }
  ]
}
```

| Campo del error | Qué dice |
| :--- | :--- |
| `loc` | Dónde está el problema: `["body", "anio"]` |
| `type` | Qué regla se incumplió: `greater_than_equal` |
| `msg` | Explicación legible de la regla |
| `input` | El valor que llegó (aquí, `1200`) |

<div class="warning">
  Un JSON mal formado también da 422, con <code>loc: ["body"]</code>.
</div>

---
class: compact-slide
---

## Modelos de respuesta
### `response_model` valida y filtra

```python
class JuegoLeido(BaseModel):
    id: int
    titulo: str
    anio: int
    genero: str
    consola: str

@app.get("/juegos/{id_juego}", response_model=JuegoLeido)
def leer_juego(id_juego: int):
    return {
        "id": id_juego, "titulo": "Metroid", "anio": 1986,
        "genero": "acción", "consola": "NES",
        "campo_interno": "esto no sale",
    }
```

<div class="success">
  <code>campo_interno</code> desaparece de la respuesta: el modelo <strong>filtra</strong> lo que no declara. Es la forma elegante de no filtrar datos internos por accidente.
</div>

---
class: compact-slide
---

## Modelos anidados y listas

```python
class ConsolaLeida(BaseModel):
    id: int
    nombre: str
    anio: int
    juegos: list[JuegoLeido]

@app.get("/consolas/{id_consola}", response_model=ConsolaLeida)
def leer_consola(id_consola: int):
    ...
```

<div class="info">
  Al declarar <code>list[JuegoLeido]</code>, FastAPI valida <strong>cada elemento</strong> de la lista. Si uno no encaja, la respuesta falla en desarrollo y te avisa antes de publicar. En Python 3.9+ basta <code>list[...]</code>.
</div>

---
class: compact-slide
---

## Mini-chequeo: Pydantic

<div class="question-card">
  <span class="question-icon">🧠</span>
  Responde en 30 segundos:
</div>

1. ¿Qué significa `Field(..., ge=1970)`?
2. ¿Qué código devuelve FastAPI si falta un campo obligatorio del modelo?
3. ¿Para qué sirve `response_model`?

<div class="answer-card">
  <strong>🔄 Respuestas:</strong>
  <ul style="font-size:0.9rem;margin-top:0.4rem;">
    <li>Que el campo es <strong>obligatorio</strong> (<code>...</code>) y su valor debe ser <strong>mayor o igual que 1970</strong></li>
    <li><strong>422 Unprocessable Entity</strong>, con el detalle del campo y la regla que falló</li>
    <li>Para declarar la forma de la salida: valida los datos y <strong>elimina</strong> los campos que no estén en el modelo</li>
  </ul>
</div>

---
class: sparse-slide
---

## 04 · Métodos HTTP y códigos
### Cada verbo, su decorador; cada resultado, su código

<div class="key-idea">
  <p class="key-idea-text">En FastAPI cada método HTTP es un decorador y cada código de estado se declara con <code>status_code</code> o con <code>HTTPException</code>: el cliente sabe siempre qué ha pasado.</p>
</div>

Un 200 para todo es una API muda.

---
class: compact-slide
---

## Los cinco verbos, con ejemplo

| Método | Decorador | Para qué | Éxito |
| :--- | :--- | :--- | :--- |
| GET | `@app.get` | Leer uno o varios recursos | 200 |
| POST | `@app.post` | Crear un recurso nuevo | 201 |
| PUT | `@app.put` | Sustituir un recurso entero | 200 |
| PATCH | `@app.patch` | Modificar algunos campos | 200 |
| DELETE | `@app.delete` | Borrar un recurso | 204 |

```python
from fastapi import status

@app.post("/juegos", status_code=status.HTTP_201_CREATED)
def crear_juego(juego: JuegoNuevo):
    ...
```

<div class="warning">
  Los datos en memoria se pierden al reiniciar el servidor. Sirven para entender los verbos; en el punto 05 los cambias por SQLite.
</div>

---
class: compact-slide
---

## HTTPException: el error como respuesta

```python
from fastapi import HTTPException

@app.get("/juegos/{id_juego}")
def leer_juego(id_juego: int):
    if id_juego not in JUEGOS:
        raise HTTPException(
            status_code=404,
            detail=f"No existe el juego {id_juego}",
        )
    return JUEGOS[id_juego]
```

| Ventaja | Por qué importa |
| :--- | :--- |
| Código correcto | El cliente distingue «no existe» (404) de «me equivoqué» (422) |
| Formato uniforme | Siempre `{"detail": ...}` |
| Documentado | `/docs` muestra los errores posibles |
| No rompe el servidor | Evita un `KeyError` con traza de 500 |

---
class: compact-slide
---

## PUT frente a PATCH

| Aspecto | PUT | PATCH |
| :--- | :--- | :--- |
| Alcance | Sustituye el recurso completo | Modifica algunos campos |
| Campos omitidos | Se pierden o toman valor por defecto | Se conservan |
| Modelo típico | Todos los campos obligatorios | Todos opcionales |
| Idempotente | Sí | Sí |

```python
class JuegoParcial(BaseModel):
    titulo: Optional[str] = None
    anio: Optional[int] = None
    genero: Optional[str] = None

datos = cambios.model_dump(exclude_unset=True)
JUEGOS[id_juego].update(datos)
```

<div class="info">
  <code>exclude_unset=True</code> evita sobrescribir con <code>None</code> lo que el cliente no tocó: sin él, un PATCH del título borraría el año.
</div>

---
class: compact-slide
---

## Del código al mensaje

| Código | Significado | Quién lo lanza en tu API |
| :--- | :--- | :--- |
| 200 | OK | Una lectura o modificación correcta |
| 201 | Created | Un POST que crea un recurso |
| 204 | No Content | Un DELETE correcto, sin cuerpo |
| 400 | Bad Request | Regla de negocio incumplida |
| 404 | Not Found | El id no existe |
| 422 | Unprocessable Entity | El cuerpo no valida contra el modelo |
| 500 | Internal Server Error | Excepción no controlada en tu código |

<div class="warning">
  Un 500 significa «el servidor se rompió». No lo uses para decir «no encontrado»: eso es un 404.
</div>

---
class: compact-slide
---

## Mini-chequeo: verbos y errores

<div class="question-card">
  <span class="question-icon">🧠</span>
  Responde en 30 segundos:
</div>

1. ¿Qué código declaras para un POST que crea un recurso?
2. ¿Qué diferencia hay entre PUT y PATCH?
3. ¿Por qué no debe usarse 500 para un recurso inexistente?

<div class="answer-card">
  <strong>🔄 Respuestas:</strong>
  <ul style="font-size:0.9rem;margin-top:0.4rem;">
    <li><strong>201 Created</strong>, con <code>status_code=status.HTTP_201_CREATED</code> en el decorador</li>
    <li>PUT sustituye el recurso completo; PATCH modifica <strong>solo los campos enviados</strong></li>
    <li>Porque 500 es un fallo del servidor; un id que no existe es un error del cliente: <strong>404</strong></li>
  </ul>
</div>

---
class: sparse-slide
---

## 05 · Persistencia con SQLite
### Los datos sobreviven al reinicio

<div class="key-idea">
  <p class="key-idea-text">SQLite es una base de datos en un solo fichero y viene incluida en Python: abres una conexión por petición, ejecutas SQL y haces <code>commit</code> para que el cambio no se pierda.</p>
</div>

Cero instalación, SQL de verdad y sin ORM que esconda lo que pasa.

---
class: compact-slide
---

## El esquema: dos tablas

```sql
CREATE TABLE consolas (
    id         INTEGER PRIMARY KEY AUTOINCREMENT,
    nombre     TEXT NOT NULL UNIQUE,
    fabricante TEXT NOT NULL,
    anio       INTEGER NOT NULL
);

CREATE TABLE juegos (
    id         INTEGER PRIMARY KEY AUTOINCREMENT,
    titulo     TEXT NOT NULL,
    anio       INTEGER NOT NULL,
    genero     TEXT NOT NULL,
    consola_id INTEGER NOT NULL,
    FOREIGN KEY (consola_id) REFERENCES consolas (id)
);
```

| Clave | Para qué |
| :--- | :--- |
| `PRIMARY KEY AUTOINCREMENT` | El id se genera solo y nunca se repite |
| `UNIQUE` | No puede haber dos consolas con el mismo nombre |

---
class: compact-slide
---

## Ejecutar el esquema desde Python

```python
import sqlite3
from pathlib import Path

RUTA_BD = Path(__file__).parent / "videojuegos.db"

conexion = sqlite3.connect(RUTA_BD)
conexion.executescript(ESQUEMA)   # las dos CREATE TABLE
conexion.commit()
conexion.close()
```

<div class="info">
  <code>Path(__file__).parent</code> funciona aunque arranques uvicorn desde otra carpeta: la BD vive junto al código. <code>NOT NULL</code> y <code>FOREIGN KEY</code> rechazan datos incompletos aunque el código se equivoque.
</div>

---
class: compact-slide
---

## Una conexión por petición
### SQLite no comparte conexiones entre hilos

```python
import sqlite3
from contextlib import closing

def obtener_conexion():
    conexion = sqlite3.connect(RUTA_BD)
    conexion.row_factory = sqlite3.Row
    return conexion

@app.get("/juegos")
def listar_juegos():
    with closing(obtener_conexion()) as conexion, conexion:
        filas = conexion.execute("SELECT * FROM juegos").fetchall()
    return [dict(f) for f in filas]
```

| `with` | Qué gestiona |
| :--- | :--- |
| `closing(conexion)` | Cierra la conexión al salir del bloque |
| `conexion` | `commit` si todo va bien, `rollback` si hay excepción |

---
class: compact-slide
---

## Leer: `fetchone`, `fetchall` y `row_factory`

```python
fila = conexion.execute(
    "SELECT * FROM consolas WHERE id = ?", (id_consola,)
).fetchone()

if fila is None:
    raise HTTPException(404, detail=f"No existe la consola {id_consola}")

return dict(fila)
```

<div class="warning">
  <code>?</code> es el marcador de parámetro: <strong>nunca</strong> concatenes el valor en el SQL (una f-string), porque abres la puerta a la <strong>inyección SQL</strong>.
</div>

<div class="info">
  <code>fetchone()</code> devuelve una fila o <code>None</code>; <code>fetchall()</code>, una lista. Con <code>row_factory = sqlite3.Row</code> lees <code>fila["nombre"]</code> en vez de <code>fila[1]</code>.
</div>

---
class: compact-slide
---

## Escribir: INSERT, `lastrowid` y `commit`

```python
@app.post("/juegos", status_code=201)
def crear_juego(juego: JuegoNuevo):
    with closing(obtener_conexion()) as conexion, conexion:
        cursor = conexion.execute(
            "INSERT INTO juegos (titulo, anio, genero, consola_id)"
            " VALUES (?, ?, ?, ?)",
            (juego.titulo, juego.anio, juego.genero, juego.consola_id),
        )
        conexion.commit()
        nuevo_id = cursor.lastrowid
    return {**juego.model_dump(), "id": nuevo_id}
```

<div class="warning">
  Sin <strong>commit</strong> no hay guardado: un INSERT que no llega a confirmarse se pierde al cerrar la conexión. Es el error número uno con sqlite3.
</div>

---
class: compact-slide
---

## Integridad referencial: el 404 que evita basura
### SQLite no comprueba la FK por defecto

```python
consola = conexion.execute(
    "SELECT id FROM consolas WHERE id = ?", (juego.consola_id,)
).fetchone()

if consola is None:
    raise HTTPException(
        status_code=404,
        detail=f"No existe la consola {juego.consola_id}",
    )
```

<div class="success">
  Regla: los errores del cliente (id inexistente, datos inválidos) se responden con <strong>4xx</strong>; los fallos del servidor (base de datos caída), con <strong>5xx</strong>.
</div>

---
class: compact-slide
---

## Mini-chequeo: SQLite

<div class="question-card">
  <span class="question-icon">🧠</span>
  Responde en 30 segundos:
</div>

1. ¿Qué pasa si haces un INSERT y no llamas a `commit()`?
2. ¿Para qué sirve `row_factory = sqlite3.Row`?
3. ¿Por qué se usa `?` en lugar de meter el valor con una f-string?

<div class="answer-card">
  <strong>🔄 Respuestas:</strong>
  <ul style="font-size:0.9rem;margin-top:0.4rem;">
    <li>El cambio no se guarda: al cerrar la conexión se descarta</li>
    <li>Para leer cada fila por <strong>nombre de columna</strong> (<code>fila["titulo"]</code>) en vez de por posición</li>
    <li>Porque concatenar permite <strong>inyección SQL</strong>; el marcador <code>?</code> envía el valor como dato, no como código</li>
  </ul>
</div>

---
class: sparse-slide
---

## Lo que te llevas del bloque

<div class="key-idea">
  <p class="key-idea-text">Pydantic define el <strong>contrato</strong> de entrada y salida, los decoradores y <code>status_code</code> dicen <strong>qué ha pasado</strong>, y SQLite guarda los datos en un fichero con una conexión por petición.</p>
</div>

- 422 lo pone Pydantic; 404 y 400 los lanzas tú con `HTTPException`.
- `response_model` filtra la salida y evita escapes de campos internos.
- INSERT + `commit()` + `lastrowid`: sin commit no hay nada guardado.

---
layout: closing
---
