---
layout: cover
---

# Unidad 07 — HTTP y APIs REST<br>Bloque 02

## 2º CFGS DAM · Programación de Servicios y Procesos

---
---

## Lo que veremos en este bloque

<div class="features-grid" style="grid-template-columns:repeat(4,1fr);gap:0.7rem;">
  <div class="feature-item" style="padding:0.6rem 0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.4rem;margin-bottom:0.1rem;">🔓</span><strong>Sin clave</strong><br>API pública, sin registro</div>
  <div class="feature-item" style="padding:0.6rem 0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.4rem;margin-bottom:0.1rem;">🛡️</span><strong>pedir()</strong><br>Timeout, 404 y 429</div>
  <div class="feature-item" style="padding:0.6rem 0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.4rem;margin-bottom:0.1rem;">📄</span><strong>Paginar</strong><br>info["next"] hasta el final</div>
  <div class="feature-item" style="padding:0.6rem 0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.4rem;margin-bottom:0.1rem;">🎯</span><strong>Filtros</strong><br>name, status, species</div>
  <div class="feature-item" style="padding:0.6rem 0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.4rem;margin-bottom:0.1rem;">📦</span><strong>Lote</strong><br>Varias IDs en una petición</div>
  <div class="feature-item" style="padding:0.6rem 0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.4rem;margin-bottom:0.1rem;">📊</span><strong>Counter</strong><br>Contar sin más peticiones</div>
  <div class="feature-item" style="padding:0.6rem 0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.4rem;margin-bottom:0.1rem;">🖼️</span><strong>Pillow</strong><br>Avatares y rejillas</div>
  <div class="feature-item" style="padding:0.6rem 0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.4rem;margin-bottom:0.1rem;">🧩</span><strong>Ficha</strong><br>Componer una imagen</div>
</div>

<p style="margin-top:0.7rem;font-size:0.95rem;">Partimos del bloque 01 (HTTP, REST, <code>requests</code>). Aquí montamos un <strong>cliente completo</strong> contra una API pública <strong>sin clave ni registro</strong>, con paginación y errores, y mostramos los resultados con <strong>Pillow</strong>.</p>

---
class: sparse-slide
---

## 01 · La API de Rick y Morty
### Un catálogo público, gratuito y sin token

<div class="key-idea">
  <p class="key-idea-text">La <strong>Rick and Morty API</strong> es una API REST abierta: <strong>826 personajes</strong> repartidos en <strong>42 páginas</strong>, más episodios y localizaciones. No hay clave ni cuota: el patrón es el mismo que en cualquier API comercial.</p>
</div>

`GET https://rickandmortyapi.com/api/character` → JSON con `info` y `results`.

---
class: compact-slide
---

## Paso 0 · Míralo a mano primero
### Antes de escribir código, lee la respuesta

```json
{
  "info": {
    "count": 826,
    "pages": 42,
    "next": "https://rickandmortyapi.com/api/character?page=2",
    "prev": null
  },
  "results": [
    { "id": 1, "name": "Rick Sanchez", "status": "Alive", "image": "..." }
  ]
}
```

<div class="info">
  Abre <code>https://rickandmortyapi.com/api</code> en el navegador y mira la forma de la respuesta antes de programar: te ahorra media hora de suposiciones.
</div>

---
class: compact-slide
---

## Tres cosas que hay que mirar

| Lo que ves | Qué significa | Por qué importa |
| :--- | :--- | :--- |
| `info` + `results` | La paginación viaja **en el cuerpo**, no en cabeceras | Tú decides cuándo pedir la página siguiente |
| `info.next` | URL de la página siguiente; `null` en la última | Es el freno del bucle `while` |
| `404` + `{"error": …}` | El filtro no devuelve nada | No es un fallo del programa: es una lista vacía |

| Recurso | Contenido | Forma |
| :--- | :--- | :--- |
| `/character` | 826 personajes en 42 páginas | `info` + `results` |
| `/episode` | 51 episodios | `info` + `results` |
| `/location` | 126 localizaciones | `info` + `results` |

<div class="success">
  El patrón se repite: cambia la URL, no la forma de leer la respuesta.
</div>

---
class: sparse-slide
---

## 02 · El cliente completo
### Cuatro piezas y ningún `try/except` por todas partes

<div class="key-idea">
  <p class="key-idea-text">Un cliente REST serio se monta con cuatro piezas: <strong>pedir()</strong> con timeout y errores, <strong>paginar</strong> con <code>info["next"]</code>, <strong>filtrar</strong> con <code>params=</code> y <strong>tratar cada código según su significado</strong>.</p>
</div>

Primero se baja todo a un JSON local; después se procesa sin volver a llamar a la API.

---
class: compact-slide
---

## Paso 1 · Una función que pide con cabeza
### Timeout, 404 que sí queremos y 429 con espera

```python
import time
import requests

BASE = "https://rickandmortyapi.com/api"
TIMEOUT = 10
REINTENTOS = 5

def pedir(sesion, url, params=None):
    """GET con timeout: 404 → None; 429 → espera y reintenta."""
    for intento in range(REINTENTOS):
        resp = sesion.get(url, params=params, timeout=TIMEOUT)
        if resp.status_code == 404:
            return None                  # "no hay nada aquí"
        if resp.status_code != 429:
            resp.raise_for_status()      # 401, 500… → excepción
            return resp.json()
        espera = min(2 ** intento, 30)   # backoff exponencial
        print(f"  429 → espero {espera} s")
        time.sleep(espera)
    raise RuntimeError("La API sigue devolviendo 429")
```

---
---

## Qué hace `pedir()` con cada código

| Código | Qué hace | Por qué |
| :--- | :--- | :--- |
| **200** | `return resp.json()` | Hay datos: se devuelven ya parseados |
| **404** | `return None` | «Ese filtro no da resultados» no es un fallo |
| **429** | Espera 1, 2, 4, 8 y 16 s, y reintenta | La API se protege de quien va demasiado rápido |
| **401 / 500** | `raise_for_status()` | Un fallo real debe romper con un mensaje claro |
| **5 × 429** | `RuntimeError` | Mejor fallar que devolver datos a medias |

<div class="warning">
  El <strong>timeout</strong> no es opcional: sin él, una red lenta deja tu programa colgado para siempre y el usuario cree que la aplicación se ha muerto.
</div>

---
class: compact-slide
---

## Paso 2 · Traer una página

```python
def traer_pagina(sesion, url, params=None):
    """Devuelve (info, results). Sin resultados → ({}, [])."""
    datos = pedir(sesion, url, params)
    if datos is None:
        return {}, []
    return datos.get("info", {}), datos.get("results", [])
```

<div class="success">
  El <code>404</code> de <code>?name=zzz</code> se convierte en una <strong>lista vacía</strong>: el programa sigue adelante sin <code>try/except</code> repartidos por todas partes.
</div>

---
class: compact-slide
---

## Paso 3 · Paginar hasta el final
### `info["next"]` es el freno del bucle

```python
def traer_todo(sesion, recurso, params=None, pausa=1.0):
    url = BASE + recurso
    todos = []
    while url:
        info, resultados = traer_pagina(sesion, url, params=params)
        todos.extend(resultados)
        url = info.get("next")   # None en la última página
        params = None            # los filtros solo van en la 1ª
        if url:
            time.sleep(pausa)    # cortesía: no martillear
    return todos
```

<div class="info">
  <code>info["next"]</code> ya trae los filtros montados en la URL: reenviarlos con <code>params</code> los duplicaría y la API respondería con otro resultado.
</div>

---
class: compact-slide
---

## Guardar es oro
### Bajar una vez, consultar mil

```python
from pathlib import Path
import json

with requests.Session() as sesion:
    personajes = traer_todo(sesion, "/character")
    Path("personajes.json").write_text(
        json.dumps(personajes, ensure_ascii=False, indent=2),
        encoding="utf-8",
    )

print(len(personajes), "personajes")   # 826
```

<div class="success">
  42 peticiones seguidas en un segundo es exactamente lo que provoca un <strong>429</strong>: de ahí la pausa de un segundo entre páginas.
</div>

---
class: compact-slide
---

## Paso 4 · Filtros con `params=`
### `requests` monta la query string por ti

```python
# Filtros que acepta /character: name, status, species, gender
vivos = pedir(sesion, BASE + "/character", params={"status": "alive"})
# 404 si no hay ninguno → pedir() devuelve None → se trata como []
```

<div class="warning">
  <strong>Error típico de novato:</strong> pegar <code>?status=alive</code> a mano en la URL y además pasar <code>params=</code>. <code>requests</code> <strong>no fusiona</strong> las dos cosas: si la URL ya lleva <code>?</code>, lo que pases en <code>params</code> se pierde.
</div>

---
class: compact-slide
---

## Paso 5 · De JSON a datos
### Procesar en local, sin más peticiones

```python
import json
from collections import Counter
from pathlib import Path

personajes = json.loads(
    Path("personajes.json").read_text(encoding="utf-8")
)
estados = Counter(p["status"] for p in personajes)
especies = Counter(p["species"] for p in personajes)

print("estados:", dict(estados))
# {'Alive': 439, 'unknown': 100, 'Dead': 287}
print("especies top8:", especies.most_common(8))
# [('Human', 366), ('Alien', 205), ('Humanoid', 68), …]
```

---
class: compact-slide
---

## Paso 6 · Un caso de verdad: el reparto
### De una URL salen las URLs de otras

```python
episodio = pedir(sesion, f"{BASE}/episode/1")
# episodio["characters"] = [".../character/1", ".../character/2", ...]

lote = ",".join(
    url.rsplit("/", 1)[-1] for url in episodio["characters"]
)
reparto = pedir(sesion, f"{BASE}/character/{lote}")

print(f"{episodio['name']} → {len(reparto)} personajes")
# Pilot → 19 personajes
```

<div class="success">
  Así navegan los clientes REST de verdad: <strong>sigues los enlaces</strong> que devuelve la API, no inventas rutas.
</div>

---
class: compact-slide
---

## Mini-chequeo: el cliente

<div class="question-card">
  <span class="question-icon">🧠</span>
  Responde en 30 segundos:
</div>

1. ¿Por qué `pedir()` devuelve `None` ante un 404 en lugar de lanzar una excepción?
2. ¿Qué papel juega `info["next"]` y por qué se pone `params = None` en el bucle?
3. ¿Qué pasaría si bajaras las 42 páginas sin pausa?

<div class="answer-card">
  <strong>🔄 Respuestas:</strong>
  <ul style="font-size:0.9rem;margin-top:0.4rem;">
    <li>Porque en esta API el 404 significa «ese filtro no da resultados», no un fallo: <code>None</code> se convierte en lista vacía</li>
    <li>Es la URL de la página siguiente; cuando es <code>None</code>, el bucle termina. <code>params = None</code> evita reenviar filtros que <code>next</code> ya trae montados</li>
    <li>Llegaría un <strong>429 Too Many Requests</strong>: por eso se espera entre páginas y se reintenta con backoff</li>
  </ul>
</div>

---
class: sparse-slide
---

## 03 · Verlo con Pillow
### Datos que se convierten en imágenes

<div class="key-idea">
  <p class="key-idea-text"><strong>Pillow</strong> es la librería de imágenes de Python (la versión moderna de PIL). Solo hacen falta dos ideas: <strong>abrir</strong> una imagen desde bytes y <strong>componer</strong> un lienzo con <code>paste()</code> y <code>text()</code>.</p>
</div>

Los avatares son JPEG de 300×300 que cuelgan de `personaje["image"]`.

---
class: compact-slide
---

## Paso 7 · Descargar un avatar
### De bytes a imagen, sin pasar por el disco

```python
from io import BytesIO
from PIL import Image

def descargar_avatar(sesion, url):
    resp = sesion.get(url, timeout=TIMEOUT)
    resp.raise_for_status()
    return Image.open(BytesIO(resp.content)).convert("RGB")
```

<div class="info">
  <code>BytesIO</code> convierte los bytes de la respuesta en algo con cara de fichero, para que <code>Image.open</code> lo entienda <strong>sin escribir nada en el disco</strong>.
</div>

---
class: compact-slide
---

## Paso 8 · Montar la rejilla
### Un lienzo, una foto por celda y el nombre debajo

```python
from PIL import ImageDraw

def montar_rejilla(sesion, personajes, columnas=4, celda=300, ruta=None):
    filas = (len(personajes) + columnas - 1) // columnas
    lienzo = Image.new("RGB", (columnas * celda, filas * (celda + 34)), "#f8f9fa")
    dibujo = ImageDraw.Draw(lienzo)
    texto = fuente(15)
    for i, p in enumerate(personajes):
        foto = descargar_avatar(sesion, p["image"]).resize((celda, celda))
        x, y = (i % columnas) * celda, (i // columnas) * (celda + 34)
        lienzo.paste(foto, (x, y))
        dibujo.text((x + 6, y + celda + 8), p["name"], fill="#212529", font=texto)
    if ruta:
        lienzo.save(ruta)        # → rejilla-personajes.png
    return lienzo
```

---
class: compact-slide
---

## La fuente con tildes
### La fuente por defecto de Pillow no las trae

```python
from PIL import ImageFont

def fuente(tam=16):
    for ruta in (
        "/usr/share/fonts/truetype/dejavu/DejaVuSans.ttf",
        "C:/Windows/Fonts/segoeui.ttf",
        "/System/Library/Fonts/Supplemental/Arial.ttf",
    ):
        try:
            return ImageFont.truetype(ruta, tam)
        except OSError:
            continue
    return ImageFont.load_default()
```

<div class="info">
  Se prueban rutas de Linux, Windows y macOS y se cae en <code>load_default()</code> si no hay ninguna: así el programa funciona en cualquier equipo del aula.
</div>

---
class: compact-slide
---

## Paso 9 · Mostrar no es guardar

```python
# Solo enseñar: abre el visor del sistema (Fotos, Preview, eog…)
montar_rejilla(sesion, personajes[:8]).show()

# Guardar el PNG en disco
montar_rejilla(sesion, personajes[:8], ruta="rejilla-personajes.png")
```

| Función | Qué hace | Cuándo usarla |
| :--- | :--- | :--- |
| `save(ruta)` | Escribe el fichero en disco | Entregas, memoria, correo |
| `show()` | Abre la imagen en el visor del sistema | Comprobar el resultado al momento |

<div class="warning">
  <code>show()</code> puede <strong>bloquear</strong> el programa hasta que cierres el visor: en un script que debe seguir, guarda con <code>save()</code> y abre el fichero después.
</div>

---
class: compact-slide
---

## Paso 10 · La ficha de un personaje
### Componer es pegar: lienzo, marco, foto y cuatro líneas

```python
def ficha(sesion, personaje, ruta=None):
    foto = descargar_avatar(sesion, personaje["image"])   # 300x300
    lienzo = Image.new("RGB", (360, 470), "#ffffff")
    dibujo = ImageDraw.Draw(lienzo)
    lienzo.paste(Image.new("RGB", (360, 8), "#306998"), (0, 0))
    lienzo.paste(foto, (30, 30))
    dibujo.text((30, 348), personaje["name"],
                fill="#212529", font=fuente(22))
    dibujo.text((30, 386), f"{personaje['species']} · {personaje['status']}",
                fill="#495057", font=fuente(16))
    dibujo.text((30, 416), f"Origen: {personaje['origin']['name']}",
                fill="#868e96", font=fuente(14))
    dibujo.text((30, 442), f"Última: {personaje['location']['name']}",
                fill="#868e96", font=fuente(14))
    if ruta:
        lienzo.save(ruta)        # → ficha-personaje.png
    return lienzo
```

---
class: compact-slide
---

## Errores que cuestan un punto

| Error | Qué pasa | Cómo evitarlo |
| :--- | :--- | :--- |
| Query a mano **y** `params=` | `requests` descarta `params` | Elige una sola vía: `params=` |
| Sin `timeout` | El programa se cuelga | `timeout=10` siempre |
| `resp.json()` sin mirar el código | Un HTML de error revienta | `status_code` o `raise_for_status()` |
| 42 páginas a toda velocidad | Llega el `429` | `time.sleep(pausa)` entre páginas |
| Reenviar filtros en cada página | `next` ya los trae | `params = None` tras la primera |
| Tratar el 404 del filtro como caída | Se aborta sin motivo | 404 → lista vacía |

---
class: compact-slide
---

## Mini-chequeo: cliente y Pillow

<div class="question-card">
  <span class="question-icon">🧠</span>
  Sin mirar el código:
</div>

1. ¿Para qué sirve `BytesIO` en `descargar_avatar()`?
2. ¿Qué diferencia hay entre `save()` y `show()`?
3. ¿Por qué `pedir()` reintenta solo cuando el código es 429?

<div class="answer-card">
  <strong>🔄 Respuestas:</strong>
  <ul style="font-size:0.9rem;margin-top:0.4rem;">
    <li>Convierte los bytes de la respuesta en un fichero en memoria, para abrir la imagen sin escribirla antes en disco</li>
    <li><code>save()</code> escribe el PNG; <code>show()</code> lo abre en el visor del sistema</li>
    <li>Porque el 429 es «vas demasiado rápido» y se resuelve esperando; un 401 o un 500 no se arreglan con paciencia</li>
  </ul>
</div>

---
class: compact-slide
---

## Aprieta el lápiz
### Cuatro ejercicios con la API real

<div class="step">
  <div class="step-number">1</div>
  <div class="step-content"><strong>Bajar todo</strong>: trae los 826 personajes con <code>traer_todo()</code> y guárdalos en <code>personajes.json</code>.</div>
</div>
<div class="step">
  <div class="step-number">2</div>
  <div class="step-content"><strong>Contar</strong>: muestra el total por estado y el top 8 de especies con <code>Counter</code>.</div>
</div>
<div class="step">
  <div class="step-number">3</div>
  <div class="step-content"><strong>Rejilla</strong>: monta una cuadrícula de 3×4 con los 12 primeros y guárdala como <code>rejilla.png</code>.</div>
</div>
<div class="step">
  <div class="step-number">4</div>
  <div class="step-content"><strong>Ficha</strong>: genera la de Rick Sanchez con especie, estado, origen y última localización.</div>
</div>

<div class="warning">
  Comprueba el <strong>404</strong> de <code>?name=zzz</code>: tu programa debe devolver una lista vacía, no un traceback.
</div>

---
class: compact-slide
---

## Resumen en 3 frases

<div class="step">
  <div class="step-number">1</div>
  <div class="step-content">Un cliente REST completo = <code>pedir()</code> (timeout, 404 → <code>None</code>, 429 con espera) + paginar con <code>info["next"]</code> + filtrar con <code>params=</code>.</div>
</div>
<div class="step">
  <div class="step-number">2</div>
  <div class="step-content">Los datos se procesan <strong>en local</strong> con <code>Counter</code> y se guardan en JSON para no repetir 42 peticiones cada vez que pruebas.</div>
</div>
<div class="step">
  <div class="step-number">3</div>
  <div class="step-content">Pillow convierte bytes en imágenes: <code>Image.open(BytesIO(...))</code>, <code>paste()</code>, <code>text()</code> y <code>save()</code>/<code>show()</code>.</div>
</div>

<div class="success">
  El mismo esqueleto sirve para cualquier API: cambia la URL y los campos, no la estructura del programa.
</div>

---
layout: closing
---
