---
layout: cover
---

# Unidad 09 — Creando APIs con FastAPI<br>Bloque 01

## 2º CFGS DAM · Programación de Servicios y Procesos

---
---

## Lo que veremos en este bloque

<div class="features-grid" style="grid-template-columns:repeat(4,1fr);gap:0.7rem;">
  <div class="feature-item" style="padding:0.6rem 0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.4rem;margin-bottom:0.1rem;">⚡</span><strong>FastAPI</strong><br>Tu primer servidor</div>
  <div class="feature-item" style="padding:0.6rem 0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.4rem;margin-bottom:0.1rem;">🧱</span><strong>Framework</strong><br>Él llama a tu código</div>
  <div class="feature-item" style="padding:0.6rem 0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.4rem;margin-bottom:0.1rem;">🔌</span><strong>ASGI</strong><br>Concurrencia real</div>
  <div class="feature-item" style="padding:0.6rem 0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.4rem;margin-bottom:0.1rem;">📦</span><strong>venv</strong><br>Entorno aislado</div>
  <div class="feature-item" style="padding:0.6rem 0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.4rem;margin-bottom:0.1rem;">🚀</span><strong>Hola mundo</strong><br>Tres líneas útiles</div>
  <div class="feature-item" style="padding:0.6rem 0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.4rem;margin-bottom:0.1rem;">🧭</span><strong>Rutas</strong><br>GET, POST, PUT…</div>
  <div class="feature-item" style="padding:0.6rem 0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.4rem;margin-bottom:0.1rem;">🔤</span><strong>Parámetros</strong><br>Ruta y consulta</div>
  <div class="feature-item" style="padding:0.6rem 0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.4rem;margin-bottom:0.1rem;">📖</span><strong>/docs</strong><br>Swagger gratis</div>
</div>

<p style="margin-top:0.7rem;font-size:0.95rem;">En la UD 07 y la UD 08 <strong>consumías</strong> APIs ajenas. A partir de aquí escribes <strong>tu propio servidor</strong>: rutas, validación y documentación sin tocar un socket.</p>

---
class: sparse-slide
---

## 01 · ¿Qué es FastAPI?
### Una función se convierte en endpoint

<div class="key-idea">
  <p class="key-idea-text">FastAPI es un framework de Python que convierte una función en un <strong>endpoint HTTP</strong>: declaras la ruta y los tipos, y él se encarga del JSON, la validación, los errores y la documentación.</p>
</div>

`@app.get("/saludo")` registra una función; nadie la llama a mano.

---
class: compact-slide
---

## La pila: quién hace cada cosa

| Pieza | Quién la pone | Qué hace |
| :--- | :--- | :--- |
| Red, TCP y HTTP | **uvicorn** | Escucha en el puerto, acepta conexiones y parsea la petición |
| Rutas y JSON | **FastAPI** | Decide qué función atiende cada ruta y serializa el resultado |
| Validación | **Pydantic** | Comprueba tipos, rangos y campos obligatorios |
| Documentación | **FastAPI** | Genera Swagger y ReDoc a partir de tu código |

<div class="info">
  El cliente envía <code>GET /juegos</code>, uvicorn lo lee, FastAPI elige la función y Pydantic valida lo que llega. Tú solo escribes la función.
</div>

---
class: compact-slide
---

## ¿Qué es un framework?
### Inversión de control: no llamas tú, te llaman

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/saludo")
def saludar():
    return {"mensaje": "hola"}
```

<div class="success">
  La frase <code>@app.get("/saludo")</code> apunta la función a una ruta. FastAPI la ejecutará <strong>cuando llegue la petición</strong>, no antes.
</div>

---
class: compact-slide
---

## WSGI frente a ASGI
### El motor que hay debajo del framework

| Estándar | Qué significa | Frameworks | Servidores |
| :--- | :--- | :--- | :--- |
| **WSGI** | Interfaz síncrona: una petición por hilo | Flask, Django clásico | gunicorn, waitress |
| **ASGI** | Interfaz asíncrona: muchas peticiones en un bucle de eventos | FastAPI, Starlette | uvicorn, hypercorn |

```bash
uvicorn main:app --reload
#       |    |    ^ recarga automática al guardar
#       |    ^ nombre de la variable FastAPI()
#       ^ módulo donde vive la app
```

<div class="info">
  Analogía: ASGI es un camarero que atiende varias mesas sin esperar a la cocina; WSGI acompaña cada plato hasta el final. Con muchas esperas de base de datos, ASGI gana.
</div>

---
class: compact-slide
---

## ¿Por qué FastAPI y no Flask?

| Ventaja | En la práctica |
| :--- | :--- |
| Tipos que validan | `anio: int` rechaza `"dos mil"` con un 422 y un mensaje claro |
| Documentación gratis | `/docs` y `/redoc` se generan solos y siempre están sincronizados |
| Rendimiento | Al ser ASGI aguanta mucha concurrencia de E/S con pocos recursos |
| Menos código | Una función con tipos sustituye a decenas de comprobaciones |
| Estándar de la industria | Es el framework de referencia en ofertas de backend Python |

<div class="info">
  Flask sigue siendo estupendo para prototipos pequeños y plantillas HTML. Para APIs JSON, FastAPI es hoy la opción por defecto.
</div>

---
class: compact-slide
---

## Instalación: siempre en un entorno virtual

```bash
python3 -m venv venv
source venv/bin/activate        # En Windows: venv\Scripts\activate
pip install "fastapi[standard]"
```

`fastapi[standard]` instala también **uvicorn**, **httpx** (para pruebas) y el cliente de línea de órdenes `fastapi`. Verifica:

```bash
pip list | grep -i fastapi
```

<div class="warning">
  El paquete se llama <code>fastapi</code> y se importa igual: <code>from fastapi import FastAPI</code>. No existe ningún paquete llamado <code>fast-api</code>.
</div>

---
class: compact-slide
---

## Mini-chequeo: por qué FastAPI

<div class="question-card">
  <span class="question-icon">🧠</span>
  Responde en 30 segundos:
</div>

1. ¿Qué tres piezas se encargan de la red, las rutas y la validación?
2. ¿Qué diferencia hay entre WSGI y ASGI?
3. ¿Qué hace `--reload` al arrancar uvicorn?

<div class="answer-card">
  <strong>🔄 Respuestas:</strong>
  <ul style="font-size:0.9rem;margin-top:0.4rem;">
    <li><strong>uvicorn</strong> (red y HTTP), <strong>FastAPI</strong> (rutas y JSON) y <strong>Pydantic</strong> (validación)</li>
    <li>WSGI es síncrono (un hilo o proceso por petición); ASGI es asíncrono y atiende muchas peticiones concurrentes en un bucle de eventos</li>
    <li>Vigila los ficheros y <strong>reinicia el servidor</strong> al guardar: cómodo en desarrollo, nunca en producción</li>
  </ul>
</div>

---
class: sparse-slide
---

## 02 · Primera aplicación y rutas
### El «hola mundo» completo

<div class="key-idea">
  <p class="key-idea-text">Una aplicación FastAPI es un objeto <code>app</code> con funciones decoradas: cada <code>@app.get(...)</code> es una ruta, y lo que devuelve la función se convierte en <strong>JSON</strong> automáticamente.</p>
</div>

Crea `main.py`, arranca uvicorn y llama con `curl` o el navegador.

---
class: compact-slide
---

## main.py en cinco líneas

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def inicio():
    return {"mensaje": "¡Hola desde FastAPI!"}
```

```bash
uvicorn main:app --reload
curl http://127.0.0.1:8000/
# {"mensaje":"¡Hola desde FastAPI!"}
```

<div class="success">
  Tres cosas han pasado solas: el dict se ha serializado a <strong>JSON</strong>, la cabecera dice <code>Content-Type: application/json</code> y el código es <strong>200</strong> por defecto.
</div>

---
class: compact-slide
---

## Rutas: el decorador lo es todo

| Decorador | Método | Uso típico |
| :--- | :--- | :--- |
| `@app.get` | GET | Leer datos, sin efectos secundarios |
| `@app.post` | POST | Crear un recurso |
| `@app.put` | PUT | Sustituir un recurso entero |
| `@app.patch` | PATCH | Modificar parte de un recurso |
| `@app.delete` | DELETE | Borrar un recurso |

```python
@app.get("/estado")
def estado():
    return {"servidor": "ok", "version": "1.0"}
```

<div class="warning">
  La ruta empieza siempre por <code>/</code> y no lleva dominio: <code>@app.get("/juegos")</code>, nunca <code>@app.get("http://localhost/juegos")</code>.
</div>

---
class: compact-slide
---

## Parámetros de ruta
### El identificador forma parte de la dirección

```python
@app.get("/juegos/{id_juego}")
def leer_juego(id_juego: int):
    return {"id": id_juego, "titulo": f"Juego {id_juego}"}
```

| Petición | Respuesta |
| :--- | :--- |
| `GET /juegos/7` | `{"id": 7, "titulo": "Juego 7"}` |
| `GET /juegos/siete` | `422`: `id_juego` no es un entero |

<div class="warning">
  <strong>Orden de las rutas</strong>: declara primero las fijas y después las dinámicas. Si <code>/juegos/{id_juego}</code> va antes que <code>/juegos/nuevo</code>, la segunda nunca se alcanza.
</div>

---
class: compact-slide
---

## Parámetros de consulta (query)
### Lo que va después de la `?`

```python
from typing import Optional

@app.get("/juegos")
def listar_juegos(genero: Optional[str] = None, limite: int = 10):
    return {"genero": genero, "limite": limite}
```

| Petición | Resultado |
| :--- | :--- |
| `GET /juegos` | `{"genero": null, "limite": 10}` |
| `GET /juegos?genero=rol&limite=5` | `{"genero": "rol", "limite": 5}` |

<div class="info">
  Los de consulta son opcionales por naturaleza: si el cliente no los manda, se usa el valor por defecto. Los de ruta <strong>no llevan valor por defecto</strong> y aparecen entre <code>{}</code>.
</div>

---
class: compact-slide
---

## La documentación aparece sola
### Swagger, ReDoc y el esquema OpenAPI

| Ruta | Qué es | Para quién |
| :--- | :--- | :--- |
| `/docs` | Swagger UI: probar peticiones reales | Desarrollo y clase |
| `/redoc` | La misma información, en lectura | Entregas y documentación |
| `/openapi.json` | El esquema en bruto | Herramientas y generadores |

<div class="success">
  Truco de clase: si preguntan «¿qué endpoints tiene tu API?», la respuesta es abrir <code>/docs</code>. No hay documentación que mantener a mano: nace del código.
</div>

---
class: compact-slide
---

## Metadatos del objeto app

```python
app = FastAPI(
    title="API de videojuegos retro",
    description="Catálogo de juegos clásicos por consola.",
    version="1.0.0",
)
```

<div class="info">
  No cambian el comportamiento, pero un <code>/docs</code> con título, descripción y versión da otra impresión en una entrega.
</div>

---
class: compact-slide
---

## Mini-chequeo: rutas y parámetros

<div class="question-card">
  <span class="question-icon">🧠</span>
  Sin mirar el código:
</div>

1. ¿Qué pasa si devuelves un dict desde una función de ruta?
2. ¿Cómo distingue FastAPI un parámetro de ruta de uno de consulta?
3. ¿Dónde consultas la documentación interactiva de tu API?

<div class="answer-card">
  <strong>🔄 Respuestas:</strong>
  <ul style="font-size:0.9rem;margin-top:0.4rem;">
    <li>Lo serializa a JSON, pone <code>Content-Type: application/json</code> y responde <strong>200</strong></li>
    <li>El de ruta va entre <code>{}</code> y sin valor por defecto; el de consulta es un argumento con valor por defecto</li>
    <li>En <strong>/docs</strong> (Swagger UI) y <strong>/redoc</strong>; el esquema en bruto, en <code>/openapi.json</code></li>
  </ul>
</div>

---
class: compact-slide
---

## Fallos típicos del primer día

| Síntoma | Causa | Solución |
| :--- | :--- | :--- |
| `ModuleNotFoundError: fastapi` | Instalaste fuera del venv | Activa el venv y repite `pip install` |
| `Error loading ASGI app` | Ruta mal indicada | Es `main:app`: módulo y variable |
| La web no cambia al guardar | Arrancaste sin `--reload` | Añade `--reload` en desarrollo |
| `422` con un id que parece correcto | El path es `str` y espera `int` | Declara `id_juego: int` |
| `/juegos/nuevo` devuelve 422 | La ruta dinámica va antes | Declara primero las rutas fijas |

---
class: sparse-slide
---

## Lo que te llevas del bloque

<div class="key-idea">
  <p class="key-idea-text">FastAPI es un framework <strong>ASGI</strong>: uvicorn habla HTTP, FastAPI elige la ruta y Pydantic valida. Una función decorada con <code>@app.get</code> basta para tener un endpoint con JSON y documentación.</p>
</div>

- `uvicorn main:app --reload` arranca el servidor y recarga al guardar.
- Ruta → parámetro entre `{}`; consulta → argumento con valor por defecto.
- `/docs` y `/redoc` se generan del propio código: no hay nada que mantener.

---
layout: closing
---
