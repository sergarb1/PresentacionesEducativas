---
layout: cover
---

# Unidad 09 — Creando APIs con FastAPI<br>Bloque 03

## 2º CFGS DAM · Programación de Servicios y Procesos

---
---

## Lo que veremos en este bloque

<div class="features-grid" style="grid-template-columns:repeat(4,1fr);gap:0.7rem;">
  <div class="feature-item" style="padding:0.6rem 0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.4rem;margin-bottom:0.1rem;">🔎</span><strong>Filtros</strong><br>Query params al WHERE</div>
  <div class="feature-item" style="padding:0.6rem 0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.4rem;margin-bottom:0.1rem;">🔤</span><strong>LIKE</strong><br>Buscar por texto</div>
  <div class="feature-item" style="padding:0.6rem 0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.4rem;margin-bottom:0.1rem;">📄</span><strong>Paginación</strong><br>LIMIT y OFFSET</div>
  <div class="feature-item" style="padding:0.6rem 0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.4rem;margin-bottom:0.1rem;">📖</span><strong>OpenAPI</strong><br>Docs del código</div>
  <div class="feature-item" style="padding:0.6rem 0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.4rem;margin-bottom:0.1rem;">🧪</span><strong>TestClient</strong><br>Probar sin servidor</div>
  <div class="feature-item" style="padding:0.6rem 0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.4rem;margin-bottom:0.1rem;">🔑</span><strong>API key</strong><br>Depends y 401</div>
  <div class="feature-item" style="padding:0.6rem 0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.4rem;margin-bottom:0.1rem;">🌍</span><strong>CORS</strong><br>Navegador y otro origen</div>
  <div class="feature-item" style="padding:0.6rem 0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.4rem;margin-bottom:0.1rem;">🚀</span><strong>Proyecto</strong><br>API de videojuegos</div>
</div>

<p style="margin-top:0.7rem;font-size:0.95rem;">Cerramos la unidad con lo que convierte un ejercicio en una <strong>entrega</strong>: filtros, documentación, pruebas, seguridad y un proyecto completo con SQLite.</p>

---
class: sparse-slide
---

## 06 · Filtros, búsqueda y paginación
### Una ruta, muchas consultas

<div class="key-idea">
  <p class="key-idea-text">Los parámetros de consulta opcionales se traducen en condiciones SQL: filtros, búsqueda por texto, orden y paginación, todo en la misma ruta <code>GET /juegos</code>.</p>
</div>

El cliente pide; el servidor decide qué SQL ejecutar.

---
class: compact-slide
---

## Filtros opcionales

```python
@app.get("/juegos")
def listar_juegos(consola: Optional[int] = None,
                  genero: Optional[str] = None):
    consulta = "SELECT * FROM juegos WHERE 1=1"
    parametros: list = []

    if consola is not None:
        consulta += " AND consola_id = ?"
        parametros.append(consola)
    if genero:
        consulta += " AND genero = ?"
        parametros.append(genero)

    with closing(obtener_conexion()) as conexion, conexion:
        filas = conexion.execute(consulta, parametros).fetchall()
    return [dict(f) for f in filas]
```

<div class="info">
  <code>WHERE 1=1</code> permite encadenar <code>AND</code> sin comprobar si ya había un WHERE. <code>is not None</code> para números (0 es válido); <code>if genero</code> para textos ("" no filtra nada).
</div>

---
class: compact-slide
---

## Búsqueda por texto con LIKE

```python
@app.get("/juegos/buscar")
def buscar_juegos(q: str):
    with closing(obtener_conexion()) as conexion, conexion:
        filas = conexion.execute(
            "SELECT * FROM juegos WHERE titulo LIKE ? ORDER BY titulo",
            (f"%{q}%",),
        ).fetchall()
    return [dict(f) for f in filas]
```

<div class="info">
  <code>%</code> significa «cualquier cosa»: <code>%metroid%</code> casa con Metroid, Metroid Fusion y Super Metroid. En SQLite, LIKE no distingue mayúsculas en ASCII.
</div>

<div class="warning">
  <strong>Orden de rutas otra vez</strong>: <code>/juegos/buscar</code> debe declararse antes que <code>/juegos/{id_juego}</code>. Si no, «buscar» se interpreta como un id y devuelve 422.
</div>

---
class: compact-slide
---

## Ordenación segura
### Lista blanca o inyección

```python
ORDENES = {"titulo": "titulo", "anio": "anio", "genero": "genero"}

@app.get("/juegos")
def listar_juegos(orden: str = "anio", descendente: bool = False):
    columna = ORDENES.get(orden, "anio")   # valor no permitido → por defecto
    direccion = "DESC" if descendente else "ASC"
    consulta = f"SELECT * FROM juegos ORDER BY {columna} {direccion}"
```

| Riesgo | Solución |
| :--- | :--- |
| `ORDER BY {orden}` con valor del cliente | Lista blanca (`ORDENES.get`) |
| Inyección por el sentido | Solo dos valores posibles: ASC o DESC |

<div class="success">
  Regla de oro: los <strong>valores</strong> van con <code>?</code>; los <strong>nombres de columna</strong> no pueden ir con <code>?</code>, por eso se validan contra una lista blanca.
</div>

---
class: compact-slide
---

## Paginación con LIMIT y OFFSET

```python
@app.get("/juegos")
def listar_juegos(pagina: int = 1, tamano: int = 10):
    if pagina < 1 or tamano < 1:
        raise HTTPException(400, detail="pagina y tamano deben ser positivos")
    desplazamiento = (pagina - 1) * tamano
    with closing(obtener_conexion()) as conexion, conexion:
        filas = conexion.execute(
            "SELECT * FROM juegos ORDER BY id LIMIT ? OFFSET ?",
            (tamano, desplazamiento),
        ).fetchall()
        total = conexion.execute(
            "SELECT COUNT(*) FROM juegos").fetchone()[0]
    return {"pagina": pagina, "tamano": tamano,
            "total": total, "resultados": [dict(f) for f in filas]}
```

| Petición | LIMIT | OFFSET | Devuelve |
| :--- | :--- | :--- | :--- |
| `?pagina=1&tamano=10` | 10 | 0 | Filas 1-10 |
| `?pagina=2&tamano=10` | 10 | 10 | Filas 11-20 |

---
class: compact-slide
---

## Un listado con metadatos

```json
{
  "pagina": 2,
  "tamano": 10,
  "total": 36,
  "resultados": [
    {"id": 11, "titulo": "Sonic the Hedgehog", "anio": 1991}
  ]
}
```

<div class="info">
  Devolver solo la lista obliga al cliente a adivinar cuántos resultados hay. Con <code>pagina</code> y <code>total</code> puede dibujar un paginador («página 2 de 4») sin pedir nada más.
</div>

<div class="warning">
  Un OFFSET grande es lento: la base de datos recorre y descarta todas las filas anteriores. Para catálogos pequeños no se nota; para millones, se pagina por «último id visto».
</div>

---
class: compact-slide
---

## Mini-chequeo: filtros y páginas

<div class="question-card">
  <span class="question-icon">🧠</span>
  Responde en 30 segundos:
</div>

1. ¿Por qué se empieza la consulta con `WHERE 1=1`?
2. ¿Qué diferencia hay entre LIMIT y OFFSET?
3. ¿Por qué el nombre de la columna de ordenación no puede ir con `?`

<div class="answer-card">
  <strong>🔄 Respuestas:</strong>
  <ul style="font-size:0.9rem;margin-top:0.4rem;">
    <li>Para poder añadir condiciones con <code>AND</code> sin comprobar si ya existe un <code>WHERE</code></li>
    <li><strong>LIMIT</strong> dice cuántas filas devolver; <strong>OFFSET</strong>, cuántas saltarse antes de empezar</li>
    <li>Porque <code>?</code> solo sustituye <strong>valores</strong>, no identificadores del SQL: se valida contra una lista blanca</li>
  </ul>
</div>

---
class: sparse-slide
---

## 07 · Documentación y pruebas
### Lo que se genera solo y lo que hay que comprobar

<div class="key-idea">
  <p class="key-idea-text">FastAPI genera un esquema <strong>OpenAPI</strong> con tus rutas y tipos, del que salen <code>/docs</code> y <code>/redoc</code>, y te da un <strong>TestClient</strong> para probar la API sin levantar el servidor a mano.</p>
</div>

Documentar y probar dejan de ser un trabajo extra.

---
class: compact-slide
---

## El esquema OpenAPI

| Ruta | Qué es | Para quién |
| :--- | :--- | :--- |
| `/openapi.json` | El esquema en bruto (rutas, cuerpos, respuestas) | Herramientas y generadores de clientes |
| `/docs` | Swagger UI: probar peticiones | Desarrollo y clase |
| `/redoc` | ReDoc: leer la documentación | Entregas y documentación formal |

<div class="success">
  Si cambias un modelo, la documentación cambia sola: desaparece el documento desactualizado que todos odian.
</div>

---
class: compact-slide
---

## Mejorar la documentación

```python
@app.get(
    "/juegos/{id_juego}",
    summary="Ficha de un juego",
    description="Devuelve un juego por su id, con el nombre de su consola.",
    tags=["juegos"],
    responses={404: {"description": "El juego no existe"}},
)
def leer_juego(id_juego: int):
    ...
```

| Campo | Dónde aparece |
| :--- | :--- |
| `summary` | Título corto de la operación |
| `description` | Texto largo explicativo |
| `tags` | Agrupa las rutas por tema (juegos, consolas…) |
| `responses` | Documenta los códigos de error posibles |

---
class: compact-slide
---

## Probar con TestClient

```python
from fastapi.testclient import TestClient
from main import app

cliente = TestClient(app)

def test_inicio():
    respuesta = cliente.get("/")
    assert respuesta.status_code == 200
    assert "juegos" in respuesta.json()

def test_juego_inexistente():
    respuesta = cliente.get("/juegos/9999")
    assert respuesta.status_code == 404
    assert "detail" in respuesta.json()

def test_alta_invalida():
    respuesta = cliente.post("/juegos", json={"titulo": "", "anio": 1000})
    assert respuesta.status_code == 422
```

<div class="info">
  Se ejecuta con <code>pytest -q</code>. Llama a la app <strong>en memoria</strong>: sin abrir puerto ni esperar a que esté libre.
</div>

---
class: compact-slide
---

## Probar con un cliente real

```python
import requests

BASE = "http://127.0.0.1:8000"

r = requests.get(BASE + "/consolas", timeout=10)
print(r.status_code, r.json())

r = requests.post(
    BASE + "/juegos",
    json={"titulo": "Metroid Fusion", "anio": 2002,
          "genero": "acción", "consola_id": 7},
    timeout=10,
)
print(r.status_code, r.json())
```

| Herramienta | Cuándo usarla |
| :--- | :--- |
| `TestClient` | Pruebas automáticas rápidas dentro del proyecto |
| `requests` | Probar el servidor arrancado, como un cliente externo |
| `/docs` | Explorar a mano y enseñar la API |

---
class: compact-slide
---

## Qué conviene comprobar

| Caso | Petición | Esperado |
| :--- | :--- | :--- |
| Camino feliz | `GET /juegos` | 200 con lista |
| Recurso inexistente | `GET /juegos/9999` | 404 con `detail` |
| Creación correcta | `POST /juegos` válido | 201 con `id` |
| Datos inválidos | `POST /juegos` con año 1000 | 422 sin tocar la base de datos |

<div class="warning">
  Un test que no comprueba el código de estado no es un test: <code>r.json()</code> puede devolver un error y el programa seguir. Comprueba siempre <code>status_code</code> antes de leer el cuerpo.
</div>

---
class: compact-slide
---

## Mini-chequeo: documentación y pruebas

<div class="question-card">
  <span class="question-icon">🧠</span>
  Responde en 30 segundos:
</div>

1. ¿De qué se genera el esquema OpenAPI?
2. ¿Qué ventaja tiene `TestClient` frente a arrancar uvicorn?
3. ¿Qué cuatro casos mínimos conviene probar en un CRUD?

<div class="answer-card">
  <strong>🔄 Respuestas:</strong>
  <ul style="font-size:0.9rem;margin-top:0.4rem;">
    <li>De los <strong>decoradores y modelos</strong> de la propia aplicación: se genera solo</li>
    <li>Llama a la app <strong>en memoria</strong>, sin abrir puerto ni depender de un servidor arrancado</li>
    <li>Camino feliz (200), recurso inexistente (404), creación correcta (201) y datos inválidos (422)</li>
  </ul>
</div>

---
class: sparse-slide
---

## 08 · Seguridad y despliegue
### Tres puertas antes de ejecutar tu función

<div class="key-idea">
  <p class="key-idea-text">Una API publicada necesita quién puede entrar (<strong>API key</strong>), quién puede llamarla desde el navegador (<strong>CORS</strong>) y cómo se arranca (<strong>uvicorn</strong> sin <code>--reload</code> y con workers).</p>
</div>

Todo se resuelve con pocas líneas y sin inventar nada.

---
class: compact-slide
---

## API key con Depends

```python
import os
from fastapi import Depends, FastAPI, Header, HTTPException

app = FastAPI()
API_KEY = os.getenv("API_KEY", "clave-de-clase")

def verificar_clave(x_api_key: str = Header(...)):
    if x_api_key != API_KEY:
        raise HTTPException(status_code=401, detail="API key inválida")

@app.get("/juegos", dependencies=[Depends(verificar_clave)])
def listar_juegos():
    return [{"id": 1, "titulo": "Metroid"}]
```

| Pieza | Qué hace |
| :--- | :--- |
| `Header(...)` | Lee la cabecera `x-api-key` (obligatoria) |
| `Depends(...)` | Ejecuta la comprobación **antes** de la ruta |
| `401` | Código correcto para «no te reconozco» |

---
class: compact-slide
---

## CORS: llamar desde un navegador

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:4321"],  # en producción, tu dominio
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

<div class="info">
  El navegador bloquea que una página de <code>localhost:4321</code> llame a <code>localhost:8000</code>: protocolo, dominio y puerto forman el <strong>origen</strong>, y aquí son distintos.
</div>

<div class="warning">
  Nunca pongas <code>allow_origins=["*"]</code> con credenciales en producción: es dejar la puerta abierta y además preguntar el nombre al que entra.
</div>

---
class: compact-slide
---

## Secretos fuera del código

```bash
# .env
API_KEY=una-clave-larga-y-aleatoria
```

```python
from dotenv import load_dotenv
import os

load_dotenv()
API_KEY = os.getenv("API_KEY")
```

```bash
# .gitignore
.env
venv/
__pycache__/
*.db
videojuegos.db
```

<div class="info">
  La BD local tampoco se sube: se regenera con el script de poblado y así el repositorio no arrastra datos de prueba.
</div>

---
class: compact-slide
---

## Arrancar en producción

```bash
# Desarrollo
uvicorn main:app --reload --port 8000

# Producción: varios procesos, sin recarga
uvicorn main:app --host 0.0.0.0 --port 8000 --workers 4
```

| Opción | Efecto |
| :--- | :--- |
| `--host 0.0.0.0` | Escucha en todas las interfaces (accesible desde la red) |
| `--workers 4` | Cuatro procesos atendiendo peticiones en paralelo |
| `--reload` | Solo desarrollo: consume recursos y corta peticiones |

<div class="warning">
  <code>--workers</code> y SQLite se llevan mal: varios procesos escribiendo el mismo fichero pueden bloquearse. Para clase, un worker y listo.
</div>

---
class: compact-slide
---

## Mini-chequeo: seguridad

<div class="question-card">
  <span class="question-icon">🧠</span>
  Responde en 30 segundos:
</div>

1. ¿Qué hace `Depends(verificar_clave)` en una ruta?
2. ¿Por qué el navegador bloquea una llamada de `localhost:4321` a `localhost:8000`?
3. ¿Qué opción de uvicorn no debe usarse en producción?

<div class="answer-card">
  <strong>🔄 Respuestas:</strong>
  <ul style="font-size:0.9rem;margin-top:0.4rem;">
    <li>Ejecuta la función <strong>antes</strong> de la ruta y, si lanza <code>HTTPException</code>, la petición no llega al endpoint</li>
    <li>Porque son <strong>orígenes distintos</strong> (puerto diferente) y falta la cabecera CORS</li>
    <li><code>--reload</code>: reinicia al cambiar ficheros y no está pensado para producción</li>
  </ul>
</div>

---
class: sparse-slide
---

## 09 · Ejemplo completo: API de videojuegos
### Todo lo de la unidad en tres ficheros

<div class="key-idea">
  <p class="key-idea-text">Una API REST de videojuegos retro con FastAPI y SQLite: catálogo de consolas y juegos con lecturas, filtros, altas y borrados, más un cliente que la prueba entera.</p>
</div>

Es el proyecto que reúne todo lo aprendido y que podrías enseñar en una entrega.

---
class: compact-slide
---

## Qué vas a construir

| Pieza | Fichero | Qué hace |
| :--- | :--- | :--- |
| Base de datos | `poblar.py` | Crea las tablas y siembra 9 consolas y 36 juegos |
| API | `main.py` | Expone los endpoints con FastAPI y sqlite3 |
| Cliente de pruebas | `cliente.py` | Comprueba 10 casos con `requests` |
| Dependencias | `requirements.txt` | `fastapi[standard]`, `requests`, `python-dotenv` |

```bash
python3 -m venv venv
source venv/bin/activate        # En Windows: venv\Scripts\activate
pip install -r requirements.txt
```

<div class="info">
  Sin ORM a propósito: ves el SQL que se ejecuta. Más código que con SQLAlchemy, pero no hay magia que ocultar.
</div>

---
class: compact-slide
---

## Los endpoints

| Método | Ruta | Qué hace | Códigos |
| :--- | :--- | :--- | :--- |
| GET | `/` | Bienvenida y número de juegos | 200 |
| GET | `/consolas` | Consolas con su número de juegos | 200 |
| GET | `/consolas/{id}` | Una consola y sus juegos | 200, 404 |
| GET | `/juegos?consola=&genero=` | Listado con filtros opcionales | 200 |
| GET | `/juegos/{id}` | Un juego con el nombre de su consola | 200, 404 |
| POST | `/juegos` | Alta de un juego | 201, 422, 404 |
| DELETE | `/juegos/{id}` | Borrado de un juego | 204, 404 |

<div class="success">
  El contrato está en la tabla y en <code>/docs</code>: un cliente nuevo sabe qué pedir y qué esperar sin leer el código.
</div>

---
class: compact-slide
---

## Unir tablas: LEFT JOIN + COUNT

```python
@app.get("/consolas")
def listar_consolas():
    with closing(obtener_conexion()) as conexion, conexion:
        filas = conexion.execute(
            """SELECT c.id, c.nombre, c.fabricante, c.anio,
                      COUNT(j.id) AS juegos
               FROM consolas c
               LEFT JOIN juegos j ON j.consola_id = c.id
               GROUP BY c.id
               ORDER BY c.anio"""
        ).fetchall()
    return [dict(f) for f in filas]
```

<div class="info">
  <strong>LEFT JOIN</strong> conserva las consolas sin juegos y <code>COUNT(j.id)</code> cuenta solo los juegos reales (0 si no hay). Con INNER JOIN, una consola vacía desaparecería del listado.
</div>

---
class: compact-slide
---

## Los tres finales de un POST

| Situación | Quién lo detecta | Código |
| :--- | :--- | :--- |
| Datos mal formados | Pydantic | **422** |
| Consola inexistente | Tu comprobación de la FK | **404** |
| Todo correcto | INSERT + `commit()` | **201** con id |

```python
cursor = conexion.execute(
    "INSERT INTO juegos (titulo, anio, genero, consola_id)"
    " VALUES (?, ?, ?, ?)",
    (juego.titulo, juego.anio, juego.genero, juego.consola_id),
)
conexion.commit()
return {**juego.model_dump(), "id": cursor.lastrowid}
```

---
class: compact-slide
---

## Ejecutar y comprobar

```bash
# 1. Poblar la base de datos
python3 poblar.py
# BD creada: videojuegos.db
#   consolas: 9
#   juegos:   36

# 2. Arrancar el servidor
uvicorn main:app --reload

# 3. En otra terminal: lanzar el cliente
python3 cliente.py
# Resultado: 10/10 comprobaciones OK
```

<div class="warning">
  Si el cliente falla todo, revisa que el servidor esté arrancado y que hayas ejecutado <code>poblar.py</code>. El error típico es <code>Connection refused</code> o un 500 diciendo que falta <code>videojuegos.db</code>.
</div>

---
class: compact-slide
---

## Ideas para ampliar la entrega

| Ampliación | Qué repasas |
| :--- | :--- |
| Paginación en `/juegos` | LIMIT/OFFSET del punto 06 |
| `PUT /juegos/{id}` | Sustitución completa frente a PATCH |
| `GET /juegos/buscar?q=` | LIKE y orden de rutas |
| API key con `Depends` | Seguridad del punto 08 |
| `pytest` con `TestClient` | Pruebas del punto 07 |

<div class="success">
  Cualquiera de estas ampliaciones demuestra lo mismo: el contrato se amplía sin romper lo que ya funciona.
</div>

---
class: compact-slide
---

## 10 · Cierre: sé la petición al servidor

<div class="step">
  <div class="step-number">1</div>
  <div class="step-content"><strong>requests</strong> construye el POST con su cabecera <code>Content-Type</code> y su cuerpo JSON.</div>
</div>

<div class="step">
  <div class="step-number">2</div>
  <div class="step-content">Abres la conexión TCP al puerto 8000, donde escucha <strong>uvicorn</strong>.</div>
</div>

<div class="step">
  <div class="step-number">3</div>
  <div class="step-content">uvicorn te convierte en objeto ASGI y te pasa a <strong>FastAPI</strong>, que busca la ruta.</div>
</div>

<div class="step">
  <div class="step-number">4</div>
  <div class="step-content"><strong>Pydantic</strong> valida el cuerpo: título no vacío, año entre 1970 y 2030, consola ≥ 1.</div>
</div>

<div class="step">
  <div class="step-number">5</div>
  <div class="step-content">La función comprueba la consola, ejecuta el INSERT, hace <code>commit</code> y devuelve <strong>201</strong> con el id.</div>
</div>

---
class: compact-slide
---

## ¿Y si el año fuera 1000?

<div class="key-idea">
  <p class="key-idea-text">Pydantic te rechaza en el paso 4: <strong>no se llega ni a la base de datos</strong>. La respuesta es un 422 con <code>loc: ["body", "anio"]</code>.</p>
</div>

| Antes de tocar la BD | Después de tocar la BD |
| :--- | :--- |
| 422: el dato no encaja con el modelo | 404: la consola referenciada no existe |
| Lo detecta Pydantic, sin código tuyo | Lo detectas tú, con `HTTPException` |
| El cliente sabe qué campo corregir | El cliente sabe qué recurso falta |

---
class: compact-slide
---

## Fireside chat: Flask vs FastAPI vs Django

> **Flask**: — Yo empecé la fiesta. Minimalista, libre, hago lo que me pidas con cuatro líneas.
>
> **FastAPI**: — Y yo nací después: rutas con tipos, validación y `/docs` gratis.
>
> **Django**: — Yo no soy un framework: soy una familia entera. ORM, admin, autenticación y plantillas.
>
> **FastAPI**: — Por eso estoy en medio: ligero como Flask, con validación como Django y documentación que ninguno da por defecto.

<div class="success">
  <strong>Moraleja:</strong> para APIs JSON modernas, FastAPI es la opción por defecto; Flask sigue ideal para prototipos pequeños; Django brilla cuando necesitas la aplicación web entera.
</div>

---
class: compact-slide
---

## ¿Quién soy?

<div class="question-card">
  <span class="question-icon">🕵️</span>
  Cuatro piezas de esta unidad:
</div>

1. Convierto un dict en un objeto validado y rechazo el año 1000 con un 422.
2. Escucho en un puerto, hablo ASGI y mantengo la API viva.
3. No soy un error del servidor: soy la forma correcta de decir «no existe».
4. Nazco de tus decoradores y modelos, y de mí salen `/docs` y `/redoc`.

<div class="answer-card">
  <strong>🔄 Respuestas:</strong>
  <ul style="font-size:0.9rem;margin-top:0.4rem;">
    <li><strong>Pydantic</strong>, con <code>BaseModel</code> y <code>Field</code></li>
    <li><strong>uvicorn</strong>, el servidor ASGI</li>
    <li><strong>HTTPException</strong> con <code>status_code=404</code></li>
    <li>El esquema <strong>OpenAPI</strong></li>
  </ul>
</div>

---
class: compact-slide
---

## Atrévete a pensar

1. **¿Por qué 422 y no 400?** El JSON está bien formado, pero su contenido no es procesable: eso es «Unprocessable Entity». El 400 se reserva para peticiones mal construidas en general.

2. **¿Dos POST a la vez sobre SQLite?** SQLite bloquea la escritura mientras dura la transacción: la segunda espera o falla con «database is locked».

3. **¿Por qué `response_model` es más seguro que un dict?** Porque filtra: cualquier campo que no declares desaparece de la respuesta.

4. **¿Gana algo ASGI si SQLite es síncrono?** Que las peticiones que esperan red no bloquean el bucle; SQLite se ejecuta en el pool de hilos de Starlette.

5. **¿Es `GET /juegos?genero=rol` una buena URL REST?** Sí: el recurso es `/juegos` y el filtro es un parámetro. Lo que no sería REST es `/getJuegosPorGenero`.

---
class: compact-slide
---

## No hay preguntas tontas

- **¿Puedo usar `def` en vez de `async def`?** Sí. FastAPI ejecuta las síncronas en un pool de hilos; para `sqlite3`, `def` es lo natural.
- **¿Por qué mi POST devuelve 422 si el JSON parece correcto?** Mira el `loc`: casi siempre es un campo que falta, un tipo equivocado o un rango incumplido.
- **¿Dónde está la base de datos si la borro?** En `videojuegos.db`; sin subirla a git, `poblar.py` la regenera en un segundo.
- **¿Hace falta pytest?** No es obligatorio, pero es lo estándar; un cliente `requests` que comprueba códigos ya es una prueba útil.
- **¿`/docs` funciona en producción?** Sí, y suele ser deseable; se desactiva con `docs_url=None`.

---
class: sparse-slide
---

## Lo que te llevas del bloque

<div class="key-idea">
  <p class="key-idea-text">Los filtros son parámetros opcionales, la paginación combina <strong>LIMIT</strong> y <strong>OFFSET</strong> con metadatos, la documentación nace del código y la seguridad se resuelve con <strong>Depends</strong> y <strong>CORS</strong>.</p>
</div>

- Filtra siempre con `?`; ordena siempre con lista blanca.
- Prueba 200, 201, 404 y 422: los cuatro caminos que siempre fallan.
- Una API de entrega: códigos correctos, `/docs` presentable y secretos en `.env`.

---
layout: closing
---
