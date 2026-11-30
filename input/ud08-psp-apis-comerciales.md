---
layout: cover
---

# Unidad 08 — APIs comerciales con Python

## 2º CFGS DAM · Programación de Servicios y Procesos

---
---

## Lo que veremos en esta unidad

<div class="features-grid" style="grid-template-columns:repeat(4,1fr);gap:0.7rem;">
  <div class="feature-item" style="padding:0.6rem 0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.4rem;margin-bottom:0.1rem;">🔑</span><strong>API keys</strong><br>El carnet de identidad</div>
  <div class="feature-item" style="padding:0.6rem 0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.4rem;margin-bottom:0.1rem;">🌱</span><strong>.env</strong><br>Claves fuera del código</div>
  <div class="feature-item" style="padding:0.6rem 0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.4rem;margin-bottom:0.1rem;">🌤️</span><strong>OpenWeatherMap</strong><br>El tiempo en un GET</div>
  <div class="feature-item" style="padding:0.6rem 0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.4rem;margin-bottom:0.1rem;">🤖</span><strong>OpenAI</strong><br>Chat como función</div>
  <div class="feature-item" style="padding:0.6rem 0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.4rem;margin-bottom:0.1rem;">🐢</span><strong>Rate limit</strong><br>Cuotas y 429</div>
  <div class="feature-item" style="padding:0.6rem 0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.4rem;margin-bottom:0.1rem;">🚨</span><strong>Errores</strong><br>401, 403, 500 y timeouts</div>
  <div class="feature-item" style="padding:0.6rem 0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.4rem;margin-bottom:0.1rem;">🛡️</span><strong>Seguridad</strong><br>Rotar y no filtrar</div>
  <div class="feature-item" style="padding:0.6rem 0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.4rem;margin-bottom:0.1rem;">🛠️</span><strong>Práctica</strong><br>Tiempo + cerebro</div>
</div>

<p style="margin-top:0.7rem;font-size:0.95rem;">RA4a-b: <strong>consumir APIs comerciales</strong> con clave, gestionar cuotas y errores y proteger las credenciales. Se practica con <strong>OpenWeatherMap</strong> y <strong>OpenAI</strong>, las dos APIs que ya conoces de la UD 07.</p>

---
class: sparse-slide
---

## 01 · API keys
### El carnet de identidad de las APIs comerciales

<div class="key-idea">
  <p class="key-idea-text">Una <strong>API key</strong> es una cadena secreta que el proveedor te asigna al registrarte: identifica <strong>quién eres</strong>, <strong>cuánto puedes usar</strong> y <strong>quién paga</strong> si te pasas.</p>
</div>

Sin ella, el servidor no distingue a un estudiante probando de un robot lanzando 10.000 peticiones por segundo.

---
class: compact-slide
---

## ¿Qué es una API key?
### Tres cosas que el servidor sabe de ti

| Qué sabe el servidor | Ejemplo |
| :--- | :--- |
| **Quién eres** | El usuario «sergio» tiene la key `abc123…` |
| **Cuánto puedes usar** | Tu plan gratis permite 60 peticiones/minuto |
| **Quién paga el exceso** | Si pasas del plan, la factura cae en tu cuenta |

<div class="info">
  Se obtiene registrándote en la web del proveedor y creando una clave en el panel de control («API Keys», «Tokens» o «Credentials»). En el curso se usa siempre el marcador <code>TU_API_KEY</code>.
</div>

---
class: compact-slide
---

## Dónde viaja la clave
### Dos sitios posibles en la petición HTTP

| Dónde | Ejemplo | Quién lo usa |
| :--- | :--- | :--- |
| **Query string** | `?q=Sevilla&appid=TU_API_KEY` | OpenWeatherMap |
| **Cabecera** | `Authorization: Bearer TU_API_KEY` | OpenAI, GitHub |

```http
GET /data/2.5/weather?q=Sevilla&appid=TU_API_KEY&units=metric
Authorization: Bearer TU_API_KEY
```

<div class="warning">
  Si la clave va en la <strong>query string</strong>, queda registrada en los logs del servidor y en tu historial. Las cabeceras son más discretas: por eso OpenAI exige <code>Bearer</code> y OpenWeatherMap (más antiguo) usa <code>appid</code>.
</div>

---
class: compact-slide
---

## Las dos formas con `requests`

```python
import requests

API_KEY = "TU_API_KEY"   # ⚠️ nunca en el código: aquí solo como ejemplo

# Opción 1: la clave en la query string (params)
resp = requests.get(
    "https://api.openweathermap.org/data/2.5/weather",
    params={"q": "Sevilla", "appid": API_KEY, "units": "metric"},
)

# Opción 2: la clave en la cabecera Authorization
resp = requests.get(
    "https://api.github.com/user",
    headers={"Authorization": f"Bearer {API_KEY}"},
)
```

<div class="info">
  En el punto 2 verás dónde se guarda de verdad esta clave: nunca en una variable incrustada en el fichero.
</div>

---
class: compact-slide
---

## La analogía del llavero
### Sin llavero no entras; con llavero, entras a lo que te dejan

<div class="features-grid" style="grid-template-columns:repeat(3,1fr);gap:0.8rem;">
  <div class="feature-item" style="padding:0.7rem;"><span class="feature-icon" style="font-size:1.6rem;">🚪</span><strong>Sin llavero</strong><br>El servidor no te reconoce: responde <code>401 Unauthorized</code></div>
  <div class="feature-item" style="padding:0.7rem;"><span class="feature-icon" style="font-size:1.6rem;">🔐</span><strong>Nivel del llavero</strong><br>El de estudiante abre el laboratorio, no la sala de servidores: <code>403 Forbidden</code></div>
  <div class="feature-item" style="padding:0.7rem;"><span class="feature-icon" style="font-size:1.6rem;">🔄</span><strong>Si lo pierdes</strong><br>No vale «olvidé dónde lo dejé»: se cambia la cerradura, es decir, se <strong>rota</strong> la clave</div>
</div>

<div class="success">
  <strong>401</strong> = no te has autenticado (falta la clave o está mal). <strong>403</strong> = te has autenticado, pero no tienes permiso para esa acción.
</div>

---
class: compact-slide
---

## Mini-chequeo: API keys

<div class="question-card">
  <span class="question-icon">🧠</span>
  Responde en 30 segundos:
</div>

1. ¿Qué tres cosas sabe el servidor cuando le envías tu API key?
2. ¿Dónde puede viajar la clave en una petición HTTP? Pon un ejemplo de cada sitio.
3. ¿Qué te devuelve la API si la clave es incorrecta?

<div class="answer-card">
  <strong>🔄 Respuestas:</strong>
  <ul style="font-size:0.9rem;margin-top:0.4rem;">
    <li><strong>Quién eres</strong>, <strong>cuánto puedes usar</strong> (plan/cuota) y <strong>quién paga</strong> los excesos</li>
    <li>En la <strong>query string</strong> (<code>?appid=TU_API_KEY</code>, OpenWeatherMap) o en la <strong>cabecera</strong> <code>Authorization: Bearer TU_API_KEY</code> (OpenAI)</li>
    <li><strong>401 Unauthorized</strong>: el servidor no te reconoce y rechaza la petición</li>
  </ul>
</div>

---
class: sparse-slide
---

## 02 · Variables de entorno
### Las claves nunca van en el código

<div class="key-idea">
  <p class="key-idea-text">Las claves se guardan en un archivo <code>.env</code>, se cargan con <strong>python-dotenv</strong> y se leen con <code>os.getenv()</code>. El código queda limpio y las claves viven fuera del repositorio.</p>
</div>

Si alguien abre tu repo en GitHub debe encontrar el código, nunca el `.env`.

---
class: compact-slide
---

## El archivo .env
### Texto plano, en la raíz del proyecto y fuera de git

```bash
# .env — cada línea define una variable
OPENWEATHER_API_KEY=abc123...
OPENAI_API_KEY=sk-...
```

<div class="warning">
  El <code>.env</code> es <strong>tuyo y de tu máquina</strong>: cada persona (o cada CI) tiene el suyo. Es texto plano sin cifrar, así que su seguridad depende de que <strong>no salga del equipo</strong>.
</div>

---
class: compact-slide
---

## Cargarlo con python-dotenv

`pip install python-dotenv`

```python
from dotenv import load_dotenv
import os

load_dotenv()                        # lee el .env y lo vuelca al entorno

API_KEY = os.getenv("OPENWEATHER_API_KEY")
if not API_KEY:
    raise ValueError("❌ Falta OPENWEATHER_API_KEY en .env")
```

| Línea | Qué hace |
| :--- | :--- |
| `load_dotenv()` | Lee el `.env` y mete cada variable en el entorno del proceso |
| `os.getenv("...")` | Devuelve el valor, o `None` si no existe |
| `raise ValueError(...)` | Frena el programa al instante diciendo **qué** clave falta |

---
class: compact-slide
---

## No subir claves al repo
### Git no adivina qué es secreto: hay que decírselo

```bash
# .gitignore (en la raíz del proyecto)
.env
```

<div class="info">
  Con esa línea, <code>git add .</code> ya no se lleva el <code>.env</code>. Compruébalo con <code>git status</code>: el <code>.env</code> <strong>no</strong> debe aparecer entre los «Untracked files».
</div>

<div class="warning">
  Si una clave sube por error, <strong>borrarla del código no la borra del historial</strong>. La única solución es <strong>rotarla</strong>: revocar la vieja y generar una nueva.
</div>

---
class: compact-slide
---

## Mini-chequeo: variables de entorno

<div class="question-card">
  <span class="question-icon">🧠</span>
  Sin mirar el código:
</div>

1. ¿Qué hace `load_dotenv()` exactamente?
2. ¿Qué devuelve `os.getenv("MI_CLAVE")` si la variable no existe?
3. ¿Por qué el `.env` no se sube a git y cómo se lo dices a git?

<div class="answer-card">
  <strong>🔄 Respuestas:</strong>
  <ul style="font-size:0.9rem;margin-top:0.4rem;">
    <li>Lee el archivo <code>.env</code> y <strong>carga cada variable en el entorno del proceso</strong>, para que <code>os.getenv</code> las encuentre</li>
    <li><code>None</code>, por eso conviene comprobarlo y lanzar un <code>raise ValueError</code></li>
    <li>Porque contiene <strong>secretos</strong>: se añade <code>.env</code> al archivo <code>.gitignore</code></li>
  </ul>
</div>

---
class: sparse-slide
---

## 03 · OpenWeatherMap
### Tu primera API key de verdad

<div class="key-idea">
  <p class="key-idea-text"><strong>OpenWeatherMap</strong> devuelve el tiempo de cualquier ciudad con un solo GET: <code>q</code>, <code>appid</code>, <code>units</code> y <code>lang</code> en los parámetros, y un JSON anidado de vuelta.</p>
</div>

Es la API comercial más sencilla del módulo: perfecta para estrenar la clave.

---
class: compact-slide
---

## La URL y sus parámetros

`GET https://api.openweathermap.org/data/2.5/weather`

| Parámetro | Qué hace | Ejemplo |
| :--- | :--- | :--- |
| `q` | La ciudad (o «ciudad,país») | `q=Sevilla` |
| `appid` | Tu API key | `appid=TU_API_KEY` |
| `units` | Unidades: `metric`, `imperial`, `standard` | `units=metric` |
| `lang` | Idioma de las descripciones | `lang=es` |

<div class="info">
  Sin <code>units=metric</code> la temperatura llega en <strong>kelvin</strong>. El plan gratis permite <strong>60 peticiones/minuto</strong> y una clave recién creada puede tardar un rato en activarse: si recibes 401 al principio, espera unos minutos.
</div>

---
class: compact-slide
---

## Llamada y parseo

```python
import requests
from dotenv import load_dotenv
import os

load_dotenv()
API_KEY = os.getenv("OPENWEATHER_API_KEY")

def clima(ciudad):
    url = "https://api.openweathermap.org/data/2.5/weather"
    params = {"q": ciudad, "appid": API_KEY, "units": "metric", "lang": "es"}
    resp = requests.get(url, params=params, timeout=10)
    if resp.status_code != 200:
        print(f"❌ Error {resp.status_code}: {resp.text}")
        return
    datos = resp.json()
    print(f"🌤️  {datos['name']}: {datos['main']['temp']}°C")
    print(f"   Sensación: {datos['main']['feels_like']}°C")
    print(f"   Humedad: {datos['main']['humidity']}%")
    print(f"   {datos['weather'][0]['description']}")

clima("Sevilla")
```

---
class: compact-slide
---

## La respuesta y sus rutas

```json
{
  "name": "Sevilla",
  "main": { "temp": 18.5, "feels_like": 17.2, "humidity": 65 },
  "weather": [{ "description": "cielo claro" }]
}
```

| Ruta en el JSON | Qué es |
| :--- | :--- |
| `datos["name"]` | El nombre de la ciudad |
| `datos["main"]["temp"]` | Temperatura actual |
| `datos["main"]["feels_like"]` | Sensación térmica |
| `datos["main"]["humidity"]` | Humedad en % |
| `datos["weather"][0]["description"]` | Texto descriptivo del cielo |

<div class="info">
  <code>weather</code> es una <strong>lista</strong> de condiciones (puede haber varias): el <code>[0]</code> coge la principal.
</div>

---
class: compact-slide
---

## Mini-chequeo: OpenWeatherMap

<div class="question-card">
  <span class="question-icon">🧠</span>
  Responde en 30 segundos:
</div>

1. ¿Qué parámetro convierte la temperatura a grados centígrados?
2. ¿Por qué `datos['weather'][0]['description']` necesita el `[0]`?
3. ¿Qué compruebas antes de hacer `resp.json()` en la función `clima`?

<div class="answer-card">
  <strong>🔄 Respuestas:</strong>
  <ul style="font-size:0.9rem;margin-top:0.4rem;">
    <li><code>units=metric</code>: sin él, la API devuelve kelvin</li>
    <li>Porque <code>weather</code> es una <strong>lista</strong> de condiciones: el <code>[0]</code> coge la principal</li>
    <li>Que <code>resp.status_code == 200</code>; si no, se muestra el mensaje de error de la API (<code>resp.text</code>)</li>
  </ul>
</div>

---
class: sparse-slide
---

## 04 · OpenAI
### Un chat convertido en función

<div class="key-idea">
  <p class="key-idea-text">La API de OpenAI recibe una <strong>lista de mensajes con roles</strong> y devuelve el texto de la respuesta en <code>choices[0].message.content</code>.</p>
</div>

La clave viaja en `Authorization: Bearer sk-...` y cada llamada consume saldo.

---
class: compact-slide
---

## Chat completions

```python
from openai import OpenAI
import os
from dotenv import load_dotenv

load_dotenv()
cliente = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))

respuesta = cliente.chat.completions.create(
    model="gpt-4o-mini",
    messages=[
        {"role": "system", "content": "Eres un profesor de Python divertido."},
        {"role": "user", "content": "Explica qué es un Lock en 2 frases."},
    ],
    max_tokens=100,
    temperature=0.7,
)
print(respuesta.choices[0].message.content)
```

<div class="warning">
  La clave de OpenAI empieza por <code>sk-</code>, viaja en la <strong>cabecera</strong> y es <strong>de pago</strong>: cada llamada consume saldo.
</div>

---
class: compact-slide
---

## Las piezas de la llamada

| Pieza | Qué hace |
| :--- | :--- |
| `OpenAI(api_key=...)` | Crea el cliente con tu clave del `.env` |
| `model` | Qué modelo usar (`gpt-4o-mini`, barato y suficiente para clase) |
| `messages` | La conversación como lista de mensajes con rol |
| `max_tokens` | Longitud máxima de la respuesta (y tope de gasto) |
| `temperature` | Creatividad: `0` = literal, valores altos = más variado |
| `respuesta.choices[0].message.content` | El texto de la respuesta |

---
class: compact-slide
---

## Mensajes y roles

| Rol | Quién habla | Ejemplo |
| :--- | :--- | :--- |
| `system` | Las instrucciones del asistente | «Eres un profesor de Python divertido.» |
| `user` | El humano | «Explica qué es un Lock en 2 frases.» |
| `assistant` | Las respuestas previas del modelo | Lo añade tu código al acumular historial |

<div class="info">
  El mensaje <code>system</code> define el <strong>carácter y las reglas</strong> del asistente. En una conversación larga vas encadenando <code>user → assistant → user → …</code> dentro de la lista.
</div>

---
class: compact-slide
---

## Alternativa con `httpx`
### La librería oficial no es magia: es este POST

```python
import httpx, os
from dotenv import load_dotenv

load_dotenv()
API_KEY = os.getenv("OPENAI_API_KEY")

resp = httpx.post(
    "https://api.openai.com/v1/chat/completions",
    headers={"Authorization": f"Bearer {API_KEY}"},
    json={
        "model": "gpt-4o-mini",
        "messages": [{"role": "user", "content": "Hola!"}],
    },
    timeout=30,
)
print(resp.json()["choices"][0]["message"]["content"])
```

<div class="success">
  Es un <strong>POST con JSON en el cuerpo</strong> y la clave en la cabecera. Entenderlo así te sirve para cualquier API de chat.
</div>

---
class: compact-slide
---

## Consumo y coste

| Dato | Valor aproximado |
| :--- | :--- |
| Precio de `gpt-4o-mini` | ~0,15 $ por 1M tokens de entrada + ~0,60 $ por 1M de salida |
| Tokens de una pregunta normal | ~100 tokens |
| Coste de esa pregunta | centésimas de céntimo |

<div class="info">
  Un <strong>token</strong> es, aproximadamente, una pieza de palabra. Con <code>max_tokens</code> controlas cuánto gastas por llamada.
</div>

<div class="warning">
  Los precios cambian: consulta la tabla oficial del proveedor antes de fiarte de una cifra.
</div>

---
class: compact-slide
---

## Mini-chequeo: OpenAI

<div class="question-card">
  <span class="question-icon">🧠</span>
  Sin mirar la tabla:
</div>

1. ¿En qué cabecera y con qué esquema viaja la clave de OpenAI?
2. ¿Qué rol define el comportamiento del asistente? ¿Cuál lleva la pregunta?
3. ¿Qué hace `temperature=0.9` frente a `temperature=0`?

<div class="answer-card">
  <strong>🔄 Respuestas:</strong>
  <ul style="font-size:0.9rem;margin-top:0.4rem;">
    <li>En <code>Authorization</code> con el esquema <strong>Bearer</strong>: <code>Authorization: Bearer sk-...</code></li>
    <li><code>system</code> define el comportamiento; <code>user</code> lleva la pregunta</li>
    <li><code>0.9</code> da respuestas <strong>más creativas</strong>; <code>0</code> es literal y repetitivo</li>
  </ul>
</div>

---
class: sparse-slide
---

## 05 · Rate limiting
### Una API no es tu base de datos

<div class="key-idea">
  <p class="key-idea-text">Toda API comercial <strong>limita cuánto puedes pedir</strong>: si te pasas responde <strong>429 Too Many Requests</strong> y tu programa debe esperar antes de reintentar. No es un castigo, es protección.</p>
</div>

El límite es la cuota que tu API key puede consumir en un intervalo de tiempo.

---
class: compact-slide
---

## ¿Cuánto puedo pedir?

| API | Límite típico del plan gratis |
| :--- | :--- |
| OpenWeatherMap | 60 peticiones/minuto |
| GitHub API | 60 peticiones/hora (sin token) |
| OpenAI | Por tokens por minuto (varía con el plan) |

<div class="info">
  Los límites existen por una razón sencilla: <strong>una API no es tu base de datos</strong>. Un bucle sin freno que pregunta el tiempo de 1.000 ciudades en un segundo es exactamente lo que quieren cortar.
</div>

---
class: compact-slide
---

## El error 429

```http
HTTP/1.1 429 Too Many Requests
```

```json
{ "cod": 429, "message": "You have exceeded your quota." }
```

<div class="warning">
  Algunas APIs van más allá y <strong>bloquean tu IP temporalmente</strong> si insistes. Por eso el 429 se toma en serio: se espera, no se machaca.
</div>

---
class: compact-slide
---

## Esperar antes de reintentar

```python
import requests
import time

resp = requests.get(
    "https://api.openweathermap.org/data/2.5/weather",
    params={"q": "Sevilla", "appid": "TU_API_KEY", "units": "metric"},
)

if resp.status_code == 429:
    print("🐢 Demasiadas peticiones. Esperando...")
    time.sleep(5)      # respiramos antes de reintentar
```

<div class="info">
  Muchas APIs mandan cabeceras con la cuota restante (<code>X-RateLimit-Remaining</code>) y con los segundos que debes esperar (<code>Retry-After</code>). Leerlas es más elegante que esperar a ciegas.
</div>

---
class: compact-slide
---

## Backoff exponencial
### Reintentos que se espacian cada vez más

```python
import time, requests

def conectar_con_backoff(url, params=None, max_intentos=5):
    for intento in range(max_intentos):
        try:
            resp = requests.get(url, params=params, timeout=5)
            resp.raise_for_status()
            return resp.json()
        except requests.exceptions.RequestException:
            espera = 2 ** intento          # 1, 2, 4, 8, 16 segundos
            print(f"⚠️ Intento {intento + 1} fallido. Espero {espera}s")
            time.sleep(espera)
    raise Exception("No se pudo conectar tras varios intentos")
```

<div class="success">
  La espera se duplica entre intentos (1, 2, 4, 8, 16 s) para <strong>no saturar un servidor que ya está tocado</strong>. Es la técnica de los clientes profesionales.
</div>

---
class: compact-slide
---

## Mini-chequeo: rate limiting

<div class="question-card">
  <span class="question-icon">🧠</span>
  Responde en 30 segundos:
</div>

1. ¿Qué código HTTP indica que te has pasado del límite de peticiones?
2. ¿Por qué no es buena idea reintentar sin parar cuando ves un 429?
3. ¿Cuánto espera `conectar_con_backoff` antes del intento 4?

<div class="answer-card">
  <strong>🔄 Respuestas:</strong>
  <ul style="font-size:0.9rem;margin-top:0.4rem;">
    <li><strong>429 Too Many Requests</strong></li>
    <li>Porque machacas un servidor ya saturado y puede acabar <strong>bloqueando tu IP</strong>; lo correcto es esperar con backoff</li>
    <li>Con <code>espera = 2 ** intento</code> e <code>intento</code> empezando en 0: 1, 2, 4, 8… antes del intento 4 espera <strong>8 segundos</strong></li>
  </ul>
</div>

---
class: sparse-slide
---

## 06 · Errores HTTP
### Los 4xx son tuyos, los 5xx son del servidor

<div class="key-idea">
  <p class="key-idea-text"><strong>requests no lanza errores por sí solo</strong>: tú compruebas el <code>status_code</code> o llamas a <code>raise_for_status()</code>, y capturas las excepciones para que tu programa no reviente.</p>
</div>

---
class: compact-slide
---

## Los códigos que verás

| Código | Qué significa | Causa típica |
| :--- | :--- | :--- |
| **400** | Bad Request | Enviaste mal el JSON o los parámetros |
| **401** | Unauthorized | La API key falta o es inválida |
| **403** | Forbidden | La key es válida pero sin permiso para eso |
| **404** | Not Found | La URL o el recurso no existe |
| **429** | Too Many Requests | Te pasaste del rate limit |
| **500** | Internal Server Error | El servidor de la API está tocado |
| **503** | Service Unavailable | La API está de mantenimiento o caída |

---
class: compact-slide
---

## `raise_for_status()` y try/except

```python
import requests

resp = requests.get(
    "https://api.openweathermap.org/data/2.5/weather",
    params={"q": "Sevilla", "appid": "falsa", "units": "metric"},
)
print(resp.status_code)   # 401 — la key es inválida
resp.raise_for_status()   # lanza HTTPError si es 4xx o 5xx
```

```python
try:
    resp.raise_for_status()
except requests.exceptions.HTTPError as e:
    print(f"❌ Error {e.response.status_code}: {e.response.text}")
```

<div class="warning">
  <strong>Error típico de novato:</strong> llamar a <code>resp.json()</code> sin comprobar el código. Si el cuerpo es un error (o no es JSON), <code>resp.json()</code> lanza una excepción y el programa revienta con un mensaje que no dice nada útil.
</div>

---
class: compact-slide
---

## Una llamada segura de verdad
### Timeout, reintentos y errores clasificados en una función

```python
import time, requests

def llamada_segura(url, params=None, intentos=3):
    """GET con timeout, reintentos y errores clasificados."""
    for intento in range(1, intentos + 1):
        try:
            resp = requests.get(url, params=params, timeout=5)
            if resp.status_code == 200:
                return resp.json()
            if resp.status_code == 401:
                raise ValueError("🔑 API key inválida o ausente")
            if resp.status_code == 429:
                espera = int(resp.headers.get("Retry-After", 2 ** intento))
                time.sleep(espera)
                continue
            print(f"⚠️ Código {resp.status_code}: {resp.text[:120]}")
            return None
        except requests.exceptions.RequestException as e:
            print(f"⚠️ {type(e).__name__} en el intento {intento}")
        time.sleep(2 ** intento)
    return None
```

---
class: compact-slide
---

## El flujo de decisión, en un vistazo

| Situación | Qué hacer | Por qué |
| :--- | :--- | :--- |
| **Timeout** | Reintentar con backoff | La red puede ir lenta un momento |
| **429** | Esperar (mejor con `Retry-After`) y reintentar | Te has pasado de la cuota |
| **401** | **No** reintentar: revisar la clave | La clave está mal o falta |
| **5xx** | Reintentar | El fallo es del servidor |
| **200** | `resp.json()` y usar los datos | Todo ha ido bien |

<div class="success">
  Regla de oro: <strong>nunca</strong> reintentes un 401 ni un 400. La paciencia no arregla una clave mala ni una petición mal montada.
</div>

---
class: compact-slide
---

## Mini-chequeo: errores HTTP

<div class="question-card">
  <span class="question-icon">🧠</span>
  Sin mirar la tabla:
</div>

1. ¿Qué diferencia hay entre 401 y 403?
2. ¿Qué hace `raise_for_status()` y qué excepción lanza?
3. ¿Por qué no debes llamar a `resp.json()` sin comprobar antes el código de estado?

<div class="answer-card">
  <strong>🔄 Respuestas:</strong>
  <ul style="font-size:0.9rem;margin-top:0.4rem;">
    <li><strong>401</strong> = no te has autenticado. <strong>403</strong> = te has autenticado, pero no tienes permiso para esa acción</li>
    <li>Comprueba la respuesta y, si es 4xx o 5xx, lanza una <code>requests.exceptions.HTTPError</code> con la respuesta dentro</li>
    <li>Porque un cuerpo de error puede no ser JSON: <code>resp.json()</code> lanzaría una excepción poco útil</li>
  </ul>
</div>

---
class: sparse-slide
---

## 07 · Seguridad y buenas prácticas
### Una clave filtrada es una factura en tu nombre

<div class="key-idea">
  <p class="key-idea-text">Una clave <strong>nunca</strong> se sube a GitHub, se <strong>rota</strong> si se filtra y vive siempre en el <code>.env</code>. Cualquiera con tu clave puede gastar tu cuota… o tu dinero.</p>
</div>

La seguridad no es una función: es un hábito en cada commit.

---
class: compact-slide
---

## Mal y bien, en dos bloques

```python
# ❌ MAL: la clave incrustada en el código
import requests
API_KEY = "sk-1234567890abc"   # 🚨 ¡Alguien la verá!
```

```python
# ✅ BIEN: la clave vive en el .env
import requests, os
from dotenv import load_dotenv

load_dotenv()
API_KEY = os.getenv("OPENWEATHER_API_KEY")
```

<div class="warning">
  En cuanto hagas <code>git push</code>, esa cadena viaja a GitHub y queda ahí <strong>para siempre</strong>, aunque luego la borres del fichero.
</div>

---
class: compact-slide
---

## Rotar una clave
### Si se filtra, el arreglo no es borrar: es sustituir

<div class="step">
  <div class="step-number">1</div>
  <div class="step-content">Entra en el <strong>panel del proveedor</strong> y localiza la clave comprometida.</div>
</div>
<div class="step">
  <div class="step-number">2</div>
  <div class="step-content"><strong>Revoca</strong> la clave filtrada: se anula al momento y deja de gastar tu cuota.</div>
</div>
<div class="step">
  <div class="step-number">3</div>
  <div class="step-content"><strong>Genera una nueva</strong>, actualiza el <code>.env</code> y comprueba que <code>.env</code> sigue en el <code>.gitignore</code>.</div>
</div>

<div class="info">
  Antes de cada commit, <code>git status</code> debe mostrar el <code>.env</code> como ignorado. Si aparece en la lista, <strong>para</strong>: no hagas <code>git add .</code> sin mirar.
</div>

---
class: compact-slide
---

## Checklist de buenas prácticas

| Práctica | Por qué |
| :--- | :--- |
| Claves en el `.env` | El código queda limpio y sin secretos |
| `.gitignore` con `.env` | Git no se lleva tus claves al repo |
| Revisar `git status` antes de commitear | Cazas errores antes de que sean públicos |
| Rotar la clave si se filtra | Anulas el daño al momento |
| Clave en la cabecera, no en la URL | La URL queda en logs e historial |
| No reutilizar la misma clave en varios proyectos | Un fallo no compromete todo |
| `timeout` en cada petición | Evita programas colgados |

---
class: compact-slide
---

## Mini-chequeo: seguridad

<div class="question-card">
  <span class="question-icon">🧠</span>
  Responde en 30 segundos:
</div>

1. ¿Por qué borrar una clave del código no basta si ya subió a GitHub?
2. ¿Qué es rotar una clave y cuándo se hace?
3. Escribe el `.gitignore` mínimo de este módulo.

<div class="answer-card">
  <strong>🔄 Respuestas:</strong>
  <ul style="font-size:0.9rem;margin-top:0.4rem;">
    <li>Porque la clave <strong>ya está en el historial de git</strong>: el commit la conserva aunque borres el fichero</li>
    <li><strong>Revocar la clave filtrada y generar una nueva</strong>, actualizando el <code>.env</code>. Se hace cuando sospechas que alguien pudo verla</li>
    <li>Una línea: <code>.env</code></li>
  </ul>
</div>

---
class: sparse-slide
---

## 08 · Práctica: tiempo + cerebro
### Un cliente de APIs comerciales completo

<div class="key-idea">
  <p class="key-idea-text">Se juntan las tres piezas de la unidad: <strong>claves del .env</strong> → <strong>llamada a la API</strong> → <strong>parseo y uso de los datos</strong>. El esqueleto se repite en toda la unidad.</p>
</div>

El programa pide el tiempo de tres ciudades y charla con OpenAI, sin una sola clave en el código.

---
class: compact-slide
---

## El programa (1/2): tiempo

```python
import requests, os
from dotenv import load_dotenv
from openai import OpenAI

load_dotenv()
OPENWEATHER_KEY = os.getenv("OPENWEATHER_API_KEY")
OPENAI_KEY = os.getenv("OPENAI_API_KEY")
if not OPENWEATHER_KEY or not OPENAI_KEY:
    raise ValueError("❌ Faltan claves en .env")

def clima(ciudad):
    """Muestra el tiempo actual de una ciudad."""
    url = "https://api.openweathermap.org/data/2.5/weather"
    params = {"q": ciudad, "appid": OPENWEATHER_KEY,
              "units": "metric", "lang": "es"}
    resp = requests.get(url, params=params, timeout=10)
    if resp.status_code != 200:
        print(f"❌ {ciudad}: {resp.text}")
        return
    datos = resp.json()
    print(f"🌤️  {datos['name']}: {datos['main']['temp']}°C "
          f"({datos['weather'][0]['description']})")
```

---
class: compact-slide
---

## El programa (2/2): cerebro

```python
def preguntar_a_gpt(pregunta):
    """Envía una pregunta a OpenAI y devuelve la respuesta."""
    cliente = OpenAI(api_key=OPENAI_KEY)
    respuesta = cliente.chat.completions.create(
        model="gpt-4o-mini",
        messages=[
            {"role": "system", "content": "Eres un profesor de Python divertido."},
            {"role": "user", "content": pregunta},
        ],
        max_tokens=100,
        temperature=0.7,
    )
    return respuesta.choices[0].message.content

if __name__ == "__main__":
    clima("Madrid")
    clima("Barcelona")
    clima("Sevilla")
    print("\n💬 GPT dice:", preguntar_a_gpt("¿Qué es un Lock en 2 frases?"))
```

---
class: compact-slide
---

## Sé el código: la consulta meteorológica
### De `python clima.py` al resultado en pantalla

<div class="step">
  <div class="step-number">1</div>
  <div class="step-content"><code>load_dotenv()</code> carga el <code>.env</code> → <code>API_KEY</code> disponible.</div>
</div>
<div class="step">
  <div class="step-number">2</div>
  <div class="step-content">Construye la URL: <code>…/weather?q=Barcelona&amp;appid=abc123…&amp;units=metric&amp;lang=es</code>.</div>
</div>
<div class="step">
  <div class="step-number">3</div>
  <div class="step-content"><code>requests.get()</code> abre el socket: DNS lookup → TLS → envía el <code>GET</code>.</div>
</div>
<div class="step">
  <div class="step-number">4</div>
  <div class="step-content">⏳ Latencia de red (~200 ms) y llega <code>200 OK</code> con el JSON.</div>
</div>
<div class="step">
  <div class="step-number">5</div>
  <div class="step-content"><code>resp.json()</code> → dict; <code>datos["main"]["temp"]</code> → <code>21.3</code>.</div>
</div>
<div class="step">
  <div class="step-number">6</div>
  <div class="step-content"><code>print</code> → «🌤️ Barcelona: 21.3°C». <strong>Lo nuevo frente a la UD 07 es el paso 1</strong>: la clave que viaja en la petición.</div>
</div>

---
class: compact-slide
---

## Herramientas para probar APIs

| Herramienta | Tipo | Para qué |
| :--- | :--- | :--- |
| **Postman** | GUI | Probar APIs, colecciones y tests |
| **curl** | CLI | `curl https://api.github.com/users/python` |
| **httpie** | CLI moderno | `http https://api.github.com/users/python` |
| **Insomnia** | GUI | Alternativa open source a Postman |

<div class="info">
  Con Postman o <code>curl</code> ves la <strong>respuesta cruda</strong> (estado, cabeceras, JSON y tu clave en <code>appid</code>) antes de escribir una línea de Python. Cuando la API responde en la herramienta, pasas el mismo GET a <code>requests</code>.
</div>

---
class: compact-slide
---

## Aprieta el lápiz
### Cuatro ejercicios contra APIs de verdad

<div class="step">
  <div class="step-number">1</div>
  <div class="step-content"><strong>Clima en 3 ciudades</strong>: muestra el tiempo de Madrid, Barcelona y Sevilla.</div>
</div>
<div class="step">
  <div class="step-number">2</div>
  <div class="step-content"><strong>Chat con GPT</strong>: pregunta qué es un semáforo en Python y pide un ejemplo.</div>
</div>
<div class="step">
  <div class="step-number">3</div>
  <div class="step-content"><strong>API con errores</strong>: conéctate a una URL que no existe y a otra con API key falsa (401).</div>
</div>
<div class="step">
  <div class="step-number">4</div>
  <div class="step-content"><strong>Backoff test</strong>: reintenta contra <code>https://192.0.2.1</code> (IP de test que nunca responde) mostrando la espera entre intentos.</div>
</div>

<div class="warning">
  En los cuatro, el patrón es el mismo: clave del <code>.env</code> → petición → comprobar el código → usar los datos. Si el programa revienta, casi siempre falta una de esas cuatro piezas.
</div>

---
class: compact-slide
---

## Fireside Chat: REST vs SOAP vs GraphQL

<div class="comparison-item good" style="padding:0.5rem 0.8rem;">
  <strong>REST</strong> — «Soy el estándar: recursos, JSON y URLs claras como <code>/usuarios/5</code>. Todo el mundo me conoce.»
</div>
<div class="comparison-item bad" style="padding:0.5rem 0.8rem;">
  <strong>SOAP</strong> — «Yo fui el rey en los 2000: XML, WSDL, muy estructurado. Aún vivo en los bancos.»
</div>
<div class="comparison-item good" style="padding:0.5rem 0.8rem;">
  <strong>GraphQL</strong> — «Yo soy el moderno: una sola URL y pides exactamente lo que necesitas. ¿Quieres nombre, correo y los títulos de sus posts? Yo lo hago en <em>una</em> petición.»
</div>
<div class="comparison-item bad" style="padding:0.5rem 0.8rem;">
  <strong>REST</strong> — «Vale, eres más eficiente. Pero yo soy más simple para empezar… y en este módulo mando yo.»
</div>

<div class="info">
  OpenWeatherMap y OpenAI son APIs <strong>REST con JSON</strong>. SOAP sobrevive en la banca y GraphQL es la alternativa eficiente para APIs grandes.
</div>

---
class: compact-slide
---

## ¿Quién soy?

<div class="question-card">
  <span class="question-icon">🕵️</span>
  Adivina el término:
</div>

1. Soy el carnet de identidad que la API comercial te da al registrarte.
2. Soy el código de estado cuando te pasas del límite de peticiones.
3. Soy el rol de mensaje de OpenAI que define el comportamiento del asistente.
4. Soy la función de `requests` que lanza una excepción si la respuesta es 4xx o 5xx.
5. Soy el archivo donde guardas tus claves y que nunca se sube a git.
6. Soy la técnica que duplica la espera entre reintentos (1, 2, 4, 8…).

<div class="answer-card">
  <strong>🔄 Respuestas:</strong> API key · 429 · <code>system</code> · <code>raise_for_status()</code> · <code>.env</code> · backoff exponencial
</div>

---
class: compact-slide
---

## Atrévete a pensar

Cinco preguntas para cerrar la unidad:

1. ¿Por qué las API keys no deben ir en la URL ni en el código?
2. ¿Qué diferencia hay entre 401 y 403?
3. ¿Qué es el rate limit y por qué las APIs comerciales lo imponen?
4. ¿Por qué el backoff exponencial es mejor que esperar siempre lo mismo?
5. ¿Qué harías si descubres que tu API key se ha subido a GitHub?

<div class="answer-card">
  <strong>🔄 Respuestas:</strong>
  <ul style="font-size:0.8rem;margin-top:0.3rem;">
    <li>URL y código quedan en logs y GitHub: cualquiera gasta tu cuota</li>
    <li><strong>401</strong> = sin autenticar; <strong>403</strong> = autenticado sin permiso</li>
    <li>Cuota de peticiones por tiempo: protege al servidor</li>
    <li>No machaca un servidor saturado: espacia los reintentos</li>
    <li><strong>Rotar</strong>: revocar, generar otra, actualizar <code>.env</code> y <code>.gitignore</code></li>
  </ul>
</div>

---
class: compact-slide
---

## Entrevista de trabajo

<div class="question-card">
  <span class="question-icon">💬</span>
  Las cinco preguntas que te van a hacer:
</div>

1. ¿Qué es una API key y cómo la enviarías al servidor?
2. ¿Cómo guardas las credenciales en una aplicación Python? ¿Por qué no en el código?
3. ¿Qué es un rate limit? ¿Cómo gestionarías un 429?
4. Escribe en Python una llamada a OpenWeatherMap con `requests` y procesa el JSON.
5. ¿Qué diferencia hay entre REST, SOAP y GraphQL? ¿Cuál usarías y por qué?

<div class="info">
  La 1 y la 4 son las «preguntas reina»: la key es el carnet de identidad, va en la query (<code>appid</code>) o en <code>Authorization: Bearer</code> y nunca en el código; y el esqueleto de la 4 es <code>params</code> con <code>units=metric</code> → <code>status_code</code> → <code>resp.json()</code> → <code>main</code> y <code>weather</code>.
</div>

---
class: compact-slide
---

## Conrad vs el mundo: «clave subida a GitHub»

<div class="warning" style="margin-bottom:0.6rem;">
  <strong>CONRAD:</strong> «Clásico: <code>git add . &amp;&amp; git commit &amp;&amp; git push</code> con la API key en el código. Estás vendido por tres razones: 1) la clave queda en el <strong>historial de git para siempre</strong>; 2) cualquiera que encuentre tu repo la usa y tu cuota se agota en una tarde; 3) la clave no caduca sola: es tu llavero y lo dejaste en la puerta.»
</div>

<div class="info" style="margin-bottom:0.6rem;">
  «Y lo mejor: <em>“es que era un repo privado”</em>. Los repos privados se hacen públicos, se comparten, se filtran. La seguridad no depende de la visibilidad del repo, sino de que el secreto <strong>no esté ahí</strong>.»
</div>

<div class="success">
  «Y no me vengas con <em>“¿será que la clave no se ve?”</em>: <strong>rota</strong>. Revoca la clave filtrada, genera una nueva, ponla en el <code>.env</code> y añade <code>.env</code> al <code>.gitignore</code>. Primero el daño, luego el arreglo.»
</div>

---
class: compact-slide
---

## Resumen en 3 frases

<div class="step">
  <div class="step-number">1</div>
  <div class="step-content">Una <strong>API key</strong> es el carnet de identidad: se guarda en el <code>.env</code>, se carga con <code>load_dotenv()</code> y viaja en <code>appid</code> o en <code>Authorization: Bearer</code>.</div>
</div>
<div class="step">
  <div class="step-number">2</div>
  <div class="step-content">OpenWeatherMap y OpenAI se consumen con el mismo patrón: clave → petición → comprobar <code>status_code</code> → parsear el JSON y usar los datos.</div>
</div>
<div class="step">
  <div class="step-number">3</div>
  <div class="step-content">Las APIs limitan y fallan: <strong>429</strong> se espera con backoff, <strong>401</strong> no se reintenta y una clave filtrada <strong>se rota</strong>.</div>
</div>

<div class="success">
  Siguiente parada, UD 09: servicios en red y concurrencia. La misma disciplina de claves y timeouts, con más hilos.
</div>

---
layout: closing
---
