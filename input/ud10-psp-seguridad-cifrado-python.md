---
layout: cover
---

# Unidad 10 — Seguridad y cifrado con Python

## 2º CFGS DAM · Programación de Servicios y Procesos

---
---

## La unidad en un mapa

Ya sabes programar con funciones, clases y módulos. Hoy aprendes la otra mitad del oficio: **guardar y mover datos sin que nadie los lea ni los manipule**.

<div class="features-grid" style="grid-template-columns:repeat(3,1fr);gap:0.6rem;">
  <div class="feature-item" style="padding:0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.3rem;margin-bottom:0.1rem;">🏰</span><strong>Principios</strong><br>Zero Trust · mínimo privilegio</div>
  <div class="feature-item" style="padding:0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.3rem;margin-bottom:0.1rem;">👣</span><strong>Hash</strong><br>huellas e integridad</div>
  <div class="feature-item" style="padding:0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.3rem;margin-bottom:0.1rem;">🧂</span><strong>Contraseñas</strong><br>hash + sal</div>
  <div class="feature-item" style="padding:0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.3rem;margin-bottom:0.1rem;">🏛️</span><strong>César</strong><br>cifrado clásico</div>
  <div class="feature-item" style="padding:0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.3rem;margin-bottom:0.1rem;">🗝️</span><strong>AES</strong><br>simétrico</div>
  <div class="feature-item" style="padding:0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.3rem;margin-bottom:0.1rem;">🔑</span><strong>RSA</strong><br>asimétrico</div>
  <div class="feature-item" style="padding:0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.3rem;margin-bottom:0.1rem;">✍️</span><strong>Firmas</strong><br>autenticidad</div>
  <div class="feature-item" style="padding:0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.3rem;margin-bottom:0.1rem;">🌐</span><strong>Híbrido</strong><br>lo que hace HTTPS</div>
  <div class="feature-item" style="padding:0.5rem;font-size:0.85rem;"><span class="feature-icon" style="font-size:1.3rem;margin-bottom:0.1rem;">🎛️</span><strong>RBAC</strong><br>permisos por rol</div>
</div>

---
class: compact-slide
---

## Antes de empezar: dos bibliotecas

| Qué | Cómo se consigue | Para qué |
| --- | --- | --- |
| `hashlib` | Ya viene con Python | MD5, SHA-1, SHA-256 y sal |
| `cryptography` | `pip install cryptography` | AES, RSA y firmas digitales |

```python
import hashlib
texto = b"Hola mundo"
print(hashlib.sha256(texto).hexdigest())
```

<div class="info">Trabaja siempre dentro de un <code>venv</code>: la versión de <code>cryptography</code> que instala un compañero no tiene por qué ser la tuya.</div>

---
class: sparse-slide
---

## 01 · Principios de seguridad

<div class="key-idea">
  <p class="key-idea-text">Los algoritmos caducan (MD5 cayó, SHA-1 cayó, algún día caerá SHA-256), pero los <strong>principios</strong> son eternos. Son la diferencia entre copiar código y diseñar sistemas.</p>
</div>

Sin principios, cualquier herramienta que aprendas después es un martillo mal usado.

---
class: compact-slide
---

## Los seis principios que no puedes olvidar

| Principio | Traducción a la calle |
| :--- | :--- |
| **Zero Trust** | No te fíes ni de tu sombra: verifica siempre |
| **Mínimo privilegio** | Da solo los permisos necesarios |
| **Defensa en profundidad** | No pongas toda la seguridad en una capa |
| **Cifra todo** | En tránsito (TLS) y en reposo (disco) |
| **Rotación de claves** | Una clave de hace 5 años está comprometida |
| **No inventes tu cripto** | Usa bibliotecas auditadas |

<div class="warning"><strong>No inventes tu cripto</strong>: tu algoritmo casero puede tener una puerta trasera que ni tú conoces. <code>hashlib</code> y <code>cryptography</code> llevan décadas siendo atacadas y parcheadas.</div>

---
---

## La casa de las mil cerraduras

<div class="two-cols">
  <div class="left">
    <ul style="font-size:0.98rem;line-height:1.65;margin-top:0.3rem;">
      <li>La <strong>puerta principal</strong> es la contraseña.</li>
      <li>La <strong>alarma</strong> detecta al intruso.</li>
      <li>La <strong>caja fuerte</strong> es el cifrado.</li>
      <li>La llave bajo el felpudo = contraseña en texto plano.</li>
    </ul>
  </div>
  <div class="right">
    <div class="info">
      Una sola cerradura es <strong>seguridad de una capa</strong>: copian la llave y entran. Cerradura + alarma + caja fuerte es <strong>defensa en profundidad</strong>.
    </div>
    <div class="success">
      Y ningún cerrajero serio diseña su propia cerradura: compra una certificada.
    </div>
  </div>
</div>

<div class="key-idea">
  <p class="key-idea-text">«La seguridad no es un producto, es un proceso.» — <strong>Bruce Schneier</strong></p>
</div>

---
class: compact-slide
---

## Mini-chequeo: principios

<div class="question-card">
  <span class="question-icon">🧠</span>
  Responde en 30 segundos:
</div>

1. ¿Por qué «no inventes tu cripto» es un principio y no una sugerencia?
2. ¿Qué relación hay entre mínimo privilegio y RBAC?
3. ¿Por qué el cifrado se aplica «en tránsito» y «en reposo»?

<div class="answer-card">
  <strong>🔄 Respuestas:</strong>
  <ul style="font-size:0.9rem;margin-top:0.4rem;">
    <li>Porque la criptografía necesita años de ataques y auditorías; una biblioteca estándar ya pasó ese proceso</li>
    <li>RBAC es la herramienta: se definen roles y cada rol recibe los permisos mínimos de su función</li>
    <li>Los datos se mueven (TLS) y se guardan (cifrado de campos, hashes de contraseña)</li>
  </ul>
</div>

---
class: sparse-slide
---

## 02 · Hash y huellas digitales

<div class="key-idea">
  <p class="key-idea-text">Un <strong>hash</strong> convierte cualquier entrada en una cadena de <strong>longitud fija</strong>, de forma <strong>unidireccional</strong>: no se puede revertir. Pero no todos valen: MD5 y SHA-1 están rotos.</p>
</div>

Da igual que la entrada tenga 1 carácter o un millón: la huella mide siempre lo mismo.

---
class: compact-slide
---

## La huella digital

| Entrada | SHA-256 |
| :--- | :--- |
| `"a"` | `ca978112ca1bbdcafac231b39a23dc4da786eff8147c4e72b9807785afee48bb` |
| `"Hola mundo"` | `ca8f60b2cc7f05837d98b208b57fb6481553fc5f1219d59618fd025002a66f5c` |
| `"En un lugar de la Mancha"` | `e6ff77084bec551e5c5ae84a1b44d4eed6dd9cabf86bea2abbfd510230bb3ec7` |

<div class="info">Un carácter o un millón: <strong>64 caracteres hexadecimales</strong> en SHA-256. Por eso sirve para comprobar «esto es exactamente lo que esperaba».</div>

---
class: compact-slide
---

## Hash en Python: tres sabores

```python
import hashlib
texto = b"Hola mundo"

print("MD5:   ", hashlib.md5(texto).hexdigest())
print("SHA1:  ", hashlib.sha1(texto).hexdigest())
print("SHA256:", hashlib.sha256(texto).hexdigest())
```

```text
MD5:    f822102f4515609fc31927a84c6db7f8
SHA1:   c083106c930790151165b95bd11860724e3836cb
SHA256: ca8f60b2cc7f05837d98b208b57fb6481553fc5f1219d59618fd025002a66f5c
```

<div class="info">La <code>b</code> delante del texto lo convierte a <strong>bytes</strong>, que es lo que espera <code>hashlib</code>. Si tienes un <code>str</code>, usa <code>.encode()</code>.</div>

---
class: compact-slide
---

## Qué algoritmo usar

| Algoritmo | Bits | Caracteres hex | ¿Seguro? | Uso recomendado |
| :--- | :--- | :--- | :--- | :--- |
| MD5 (1992) | 128 | 32 | ❌ No | Solo checksums no críticos |
| SHA-1 (1995) | 160 | 40 | ❌ No | Solo legacy |
| SHA-256 | 256 | 64 | ✅ Sí | Todo uso general |
| SHA-512 | 512 | 128 | ✅ Sí | Cuando necesites más margen |

<div class="warning">En 2004 se demostraron <strong>colisiones prácticas</strong> en MD5; en 2017, una colisión real en SHA-1. Nunca los uses para seguridad.</div>

---
class: compact-slide
---

## Hash de un archivo: verificar integridad

```python
import hashlib

with open("archivo.pdf", "rb") as f:
    hash_archivo = hashlib.sha256(f.read()).hexdigest()

print(f"SHA256 del archivo: {hash_archivo}")
```

Dos detalles:

- Se abre en modo binario **`"rb"`** porque queremos los bytes exactos.
- **Un solo bit cambiado cambia el hash por completo**: efecto avalancha.

<div class="success">Es el <em>checksum</em> de las descargas: si el hash no coincide, el archivo llegó corrupto o manipulado.</div>

---
class: compact-slide
---

## Las cinco propiedades del hash

<div class="step">
  <div class="step-number">1</div>
  <div class="step-content"><strong>Determinista</strong>: misma entrada, mismo hash. Siempre.</div>
</div>

<div class="step">
  <div class="step-number">2</div>
  <div class="step-content"><strong>Unidireccional</strong>: del hash no se vuelve al original.</div>
</div>

<div class="step">
  <div class="step-number">3</div>
  <div class="step-content"><strong>Longitud fija</strong>: 128, 160, 256 o 512 bits, pase lo que pase.</div>
</div>

<div class="step">
  <div class="step-number">4</div>
  <div class="step-content"><strong>Efecto avalancha</strong>: un cambio mínimo lo altera todo.</div>
</div>

<div class="step">
  <div class="step-number">5</div>
  <div class="step-content"><strong>Resistente a colisiones</strong>: dos entradas con el mismo hash son inviables en SHA-256.</div>
</div>

---
class: compact-slide
---

## Mini-chequeo: hash

<div class="question-card">
  <span class="question-icon">🧠</span>
  Sin abrir el editor:
</div>

1. ¿Qué longitud tiene un hash SHA-256 en hexadecimal? ¿Y en bits?
2. ¿Por qué MD5 y SHA-1 no sirven para seguridad?
3. ¿Por qué «unidireccional» es la propiedad clave para guardar contraseñas?

<div class="answer-card">
  <strong>🔄 Respuestas:</strong>
  <ul style="font-size:0.9rem;margin-top:0.4rem;">
    <li>64 caracteres hex = 256 bits (cada carácter hex son 4 bits)</li>
    <li>Porque tienen colisiones demostradas: dos archivos distintos con el mismo hash</li>
    <li>Porque si roban la base de datos solo obtienen huellas irreversibles: solo les queda adivinar</li>
  </ul>
</div>

---
class: sparse-slide
---

## 03 · Contraseñas seguras

<div class="key-idea">
  <p class="key-idea-text">Cuando un usuario se registra no guardamos su contraseña: guardamos su <strong>hash con sal</strong>. Así, si roban la base de datos, no roban contraseñas.</p>
</div>

Ni siquiera las tablas rainbow sirven.

---
class: compact-slide
---

## Registro y login con hash

```python
import hashlib

def registrar(usuario, contrasena):
    hash_contra = hashlib.sha256(contrasena.encode()).hexdigest()
    print(f"  Usuario '{usuario}' registrado")
    return hash_contra

def login(usuario, contrasena, hash_almacenado):
    hash_intento = hashlib.sha256(contrasena.encode()).hexdigest()
    if hash_intento == hash_almacenado:
        print(f"  ✅ {usuario}: login correcto")
        return True
    print(f"  ❌ {usuario}: contraseña incorrecta")
    return False

hash_ana = registrar("Ana", "MiClaveSecreta123")
login("Ana", "MiClaveSecreta123", hash_ana)   # ✅
login("Ana", "OtraClave", hash_ana)           # ❌
```

<div class="warning">La contra original <strong>nunca</strong> se almacena: solo su hash. Y jamás aparece en un <code>print</code> de log.</div>

---
class: compact-slide
---

## El problema: hashes idénticos

```python
import hashlib
print(hashlib.sha256(b"clave123").hexdigest())
print(hashlib.sha256(b"clave123").hexdigest())
```

Las dos líneas imprimen **exactamente el mismo hash**. Si Ana y Bob usan «clave123», la base de datos tendrá dos filas iguales:

- El atacante ve al instante que **comparten contraseña**.
- Con una **tabla rainbow** (millones de hashes precalculados) la encuentra en segundos.

<div class="info">Cifrar la contraseña en lugar de hashearla tampoco sirve: si roban también la clave de cifrado, recuperan todo.</div>

---
class: compact-slide
---

## La solución: echar sal

La **sal** es un valor aleatorio (16 bytes de `os.urandom`) que se concatena a la contraseña **antes** de hashear.

```python
import hashlib, os

def registrar_con_salt(usuario, contrasena):
    salt = os.urandom(16)                                  # 🧂 nueva cada vez
    hash_contra = hashlib.sha256(salt + contrasena.encode()).hexdigest()
    almacenado = salt.hex() + hash_contra                  # salt + hash juntos
    print(f"  Usuario '{usuario}' registrado: {almacenado[:32]}...")
    return almacenado

def login_con_salt(usuario, contrasena, almacenado):
    salt = bytes.fromhex(almacenado[:32])                  # 🧂 recuperamos la sal
    hash_original = almacenado[32:]
    hash_intento = hashlib.sha256(salt + contrasena.encode()).hexdigest()
    if hash_intento == hash_original:
        print(f"  ✅ {usuario}: login correcto")
        return True
    print(f"  ❌ {usuario}: contraseña incorrecta")
    return False
```

---
class: compact-slide
---

## Por qué la sal destroza las tablas rainbow

```python
hash_ana = registrar_con_salt("Ana", "clave123")
hash_bob = registrar_con_salt("Bob", "clave123")
print(f"¿Son iguales los hashes? {hash_ana == hash_bob}")   # False
login_con_salt("Ana", "clave123", hash_ana)                 # ✅
login_con_salt("Ana", "otra", hash_ana)                     # ❌
```

| Sin sal | Con sal |
| :--- | :--- |
| Misma clave → mismo hash | Hashes distintos siempre |
| La tabla rainbow funciona al instante | La tabla queda inútil |
| Se revelan contraseñas compartidas | Nada se delata |

<div class="info"><strong>Nota de nivel:</strong> un sistema real usa funciones <strong>lentas</strong> y con coste configurable: <code>hashlib.pbkdf2_hmac</code>, <code>bcrypt</code>, <code>scrypt</code> o <code>argon2</code>.</div>

---
class: compact-slide
---

## Mini-chequeo: contraseñas

<div class="question-card">
  <span class="question-icon">🧠</span>
  Imagina que auditas una base de datos:
</div>

1. ¿Qué guardamos exactamente al registrar a un usuario?
2. ¿Qué problema resuelve la sal y contra qué ataque protege?
3. ¿Por qué los 32 primeros caracteres del string guardado son la sal?

<div class="answer-card">
  <strong>🔄 Respuestas:</strong>
  <ul style="font-size:0.9rem;margin-top:0.4rem;">
    <li>Solo el hash de la contraseña con su sal: <code>salt.hex() + hash</code></li>
    <li>Evita hashes idénticos y neutraliza las tablas rainbow: cada hash lleva sal distinta</li>
    <li>Porque <code>os.urandom(16)</code> son 16 bytes y <code>salt.hex()</code> los escribe como 32 caracteres hex</li>
  </ul>
</div>

---
class: sparse-slide
---

## 04 · Cifrado clásico: el César

<div class="key-idea">
  <p class="key-idea-text">El <strong>cifrado César</strong> desplaza cada letra un número fijo de posiciones. Es el más antiguo que se conoce y el más fácil de romper: solo hay 25 claves.</p>
</div>

Julio César usaba desplazamiento **3** para sus mensajes militares: `Hola Mundo` → `Krod Pxqgr`.

---
class: compact-slide
---

## Cifrar y descifrar en Python

```python
def cifrar_cesar(texto, desplazamiento):
    resultado = ""
    for caracter in texto:
        if caracter.isalpha():
            base = ord('A') if caracter.isupper() else ord('a')
            resultado += chr((ord(caracter) - base + desplazamiento) % 26 + base)
        else:
            resultado += caracter
    return resultado

def descifrar_cesar(texto, desplazamiento):
    return cifrar_cesar(texto, -desplazamiento)

original = "Hola Mundo"
cifrado = cifrar_cesar(original, 3)
print(f"Original:   {original}")        # Hola Mundo
print(f"Cifrado:    {cifrado}")         # Krod Pxqgr
print(f"Descifrado: {descifrar_cesar(cifrado, 3)}")   # Hola Mundo
```

<div class="info">Descifrar es cifrar con desplazamiento <strong>negativo</strong>: no hace falta una segunda función.</div>

---
class: compact-slide
---

## Romperlo por fuerza bruta

El desplazamiento solo puede ser del **1 al 25**:

```python
cifrado = "Krod Pxqgr"
for desplazamiento in range(1, 26):
    print(f"Desplazamiento {desplazamiento}: {cifrar_cesar(cifrado, -desplazamiento)}")
```

En **3 intentos** aparece el texto claro.

<div class="warning">Por eso el César no sirve para nada serio: 25 claves se prueban en segundos. No confundas «cifrado histórico» con «seguridad».</div>

---
class: compact-slide
---

## Hash vs cifrado: el ring de los conceptos

|  | Hash | Cifrado |
| :--- | :--- | :--- |
| ¿Qué hace? | Resume en una huella fija | Transforma con una clave |
| ¿Reversible? | ❌ No | ✅ Sí, con la clave |
| Protege | Integridad (y contraseñas) | Confidencialidad |
| Ejemplo típico | Checksum de descarga, login | Enviar un mensaje secreto |

<div class="two-cols">
  <div class="left">
    <div class="warning">
      <strong>Hash</strong>: «Soy la huella. No se puede deshacer. Para contraseñas no quieres poder deshacer.»
    </div>
  </div>
  <div class="right">
    <div class="info">
      <strong>Cifrado</strong>: «Yo tengo clave y devuelvo el mensaje original. Para un secreto que se envía, el hash no sirve.»
    </div>
  </div>
</div>

---
class: compact-slide
---

## La escena que lo aclara todo

Envías un mensaje por una red hostil:

<div class="warning"><strong>Solo cifrado</strong>: nadie lo lee, pero ¿y si lo modifican por el camino? Confidencialidad sí, integridad no.</div>

<div class="warning"><strong>Solo hash</strong>: puedes comprobar que no cambió, pero cualquiera lo lee. Integridad sí, confidencialidad no.</div>

<div class="success"><strong>Cifrado + hash</strong>: cifras (nadie lo lee) y calculas su hash (el destinatario comprueba que nadie lo tocó). Así lo hacen los sistemas serios.</div>

---
class: compact-slide
---

## Mini-chequeo: cifrado clásico

<div class="question-card">
  <span class="question-icon">🧠</span>
  Sin mirar la diapositiva anterior:
</div>

1. ¿Cómo se descifra un mensaje César si conoces el desplazamiento?
2. Si quieres que nadie pueda leer un mensaje, ¿qué necesitas: hash o cifrado?
3. ¿Por qué un hash sirve para contraseñas y el cifrado no es la mejor opción?

<div class="answer-card">
  <strong>🔄 Respuestas:</strong>
  <ul style="font-size:0.9rem;margin-top:0.4rem;">
    <li>Aplicando <code>cifrar_cesar(texto, -desplazamiento)</code></li>
    <li>Cifrado: es reversible con la clave, así que el destinatario puede leerlo</li>
    <li>Porque no queremos recuperar la contraseña, solo comprobar que coincide; el cifrado se deshace si roban la clave</li>
  </ul>
</div>

---
class: sparse-slide
---

## 05 · Cifrado simétrico: AES

<div class="key-idea">
  <p class="key-idea-text">El cifrado <strong>simétrico</strong> usa <strong>una sola clave</strong> para cifrar y descifrar. <strong>AES</strong> es el estándar moderno: rápido, auditado y con un modo para cada necesidad.</p>
</div>

Todo el mundo con la misma llave abre la misma cerradura.

---
class: compact-slide
---

## Una sola clave: lo bueno y lo malo

<div class="comparison-grid">
  <div class="comparison-item good"><strong>✅ Rapidez</strong><br><br>Cifra cantidades enormes en milisegundos: ~1 GB/s.</div>
  <div class="comparison-item bad"><strong>⚠️ El problema</strong><br><br>¿Cómo le haces llegar la clave a Bob sin que nadie la intercepte? Es el <em>problema de la distribución de claves</em>.</div>
</div>

| Característica | AES (simétrico) | RSA (asimétrico) |
| :--- | :--- | :--- |
| Claves | Una | Dos (pública + privada) |
| Velocidad | Rápido (~1 GB/s) | Lento (~1 MB/s) |
| Tamaño máximo | Ilimitado | ~190 bytes (2048 bits) |
| Distribución de clave | Problema | Fácil |

---
class: compact-slide
---

## Componentes de AES

| Componente | Descripción | ¿Se envía? |
| :--- | :--- | :--- |
| **Clave** | 16, 24 o 32 bytes (AES-128/192/256) | ❌ Secreto |
| **Nonce** | Número aleatorio único | ✅ Con el cifrado |
| **Tag** | Código de autenticación (integridad) | ✅ Con el cifrado |
| **Texto cifrado** | El mensaje cifrado | ✅ Con el cifrado |

<div class="info">El <strong>nonce</strong> no es secreto, pero es imprescindible: sin él, el receptor no puede descifrar. <em>Number used once</em>: nunca lo repitas con la misma clave.</div>

---
class: compact-slide
---

## AES con cryptography

```python
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
import os

clave = AESGCM.generate_key(bit_length=256)     # 32 bytes
nonce = os.urandom(12)                          # 12 bytes para GCM
aesgcm = AESGCM(clave)

mensaje = b"Mensaje secreto"
texto_cifrado = aesgcm.encrypt(nonce, mensaje, None)
print(f"Cifrado (hex): {texto_cifrado.hex()}")

texto_descifrado = AESGCM(clave).decrypt(nonce, texto_cifrado, None)
print(f"Descifrado: {texto_descifrado}")
```

<div class="success">Si alguien manipula el cifrado, <code>decrypt</code> lanza una excepción: ahí está la integridad.</div>

---
class: compact-slide
---

## Modos de operación: ECB, CBC, GCM

| Modo | ¿Autentica? | ¿IV/nonce? | ¿Padding? | Veredicto |
| :--- | :--- | :--- | :--- | :--- |
| **ECB** | ❌ | ❌ | Sí | ⚠️ Evitar: muestra patrones |
| **CBC** | ❌ | ✅ IV | Sí | ✅ Clásico y seguro |
| **GCM** | ✅ (tag) | ✅ Nonce | No | ✅ Moderno: cifra y autentica |

<div class="warning"><strong>ECB es la trampa clásica</strong>: cifra cada bloque por separado, así que mismo bloque de entrada → mismo bloque de salida. En imágenes con zonas repetidas el patrón se ve a simple vista.</div>

<div class="info">En los boletines se usa <code>pycryptodome</code> (<code>MODE_EAX</code>, nonce de 16 bytes); en la teoría, <code>cryptography</code> (<code>AESGCM</code>). Elige una y no mezcles APIs.</div>

---
class: compact-slide
---

## Mini-chequeo: AES

<div class="question-card">
  <span class="question-icon">🧠</span>
  Repasa la API antes de programar:
</div>

1. ¿Cuántos bytes de clave usa AES-256? ¿Y AES-128?
2. ¿Qué pasa si el receptor descifra sin el nonce correcto?
3. ¿Por qué no debes usar ECB con datos largos o repetitivos?

<div class="answer-card">
  <strong>🔄 Respuestas:</strong>
  <ul style="font-size:0.9rem;margin-top:0.4rem;">
    <li>AES-256 usa 32 bytes; AES-128, 16 bytes</li>
    <li>No obtiene el mensaje original: el nonce forma parte del descifrado, por eso viaja junto al cifrado</li>
    <li>Porque bloques de entrada iguales producen bloques cifrados iguales y el patrón se ve</li>
  </ul>
</div>

---
class: sparse-slide
---

## 06 · Cifrado asimétrico: RSA

<div class="key-idea">
  <p class="key-idea-text"><strong>RSA</strong> genera un <strong>par de claves</strong>: cifras con la <strong>pública</strong> del destinatario y solo su <strong>privada</strong> puede descifrar. Así se resuelve el reparto de claves del simétrico.</p>
</div>

La pública se puede publicar en cualquier sitio; la privada no sale de casa.

---
class: compact-slide
---

## La regla de oro de las claves

| Operación | ¿Qué clave usas? |
| :--- | :--- |
| Cifrar **para** alguien | La clave **pública** de esa persona |
| Descifrar | Tu clave **privada** |
| Firmar | Tu clave **privada** |
| Verificar una firma | La clave **pública** del firmante |

<div class="warning">Si se filtra tu privada, todo lo cifrado con tu pública queda expuesto y cualquiera puede firmar en tu nombre. Es el secreto absoluto.</div>

---
class: compact-slide
---

## Generar el par de claves

```python
from cryptography.hazmat.primitives.asymmetric import rsa
from cryptography.hazmat.primitives import serialization

clave_privada = rsa.generate_private_key(public_exponent=65537, key_size=2048)

privada_pem = clave_privada.private_bytes(
    encoding=serialization.Encoding.PEM,
    format=serialization.PrivateFormat.PKCS8,
    encryption_algorithm=serialization.NoEncryption(),
)
publica_pem = clave_privada.public_key().public_bytes(
    encoding=serialization.Encoding.PEM,
    format=serialization.PublicFormat.SubjectPublicKeyInfo,
)
print(publica_pem.decode())
```

<div class="info">Generar el par tarda <strong>1-2 segundos</strong>: está buscando números primos enormes. No lo hagas dentro de un bucle.</div>

---
class: compact-slide
---

## Cifrar con la pública, descifrar con la privada

```python
from cryptography.hazmat.primitives.asymmetric import padding
from cryptography.hazmat.primitives import hashes

clave_privada = rsa.generate_private_key(public_exponent=65537, key_size=2048)
clave_publica = clave_privada.public_key()
mensaje = b"Mensaje secreto para Bob"

texto_cifrado = clave_publica.encrypt(mensaje, padding.OAEP(
    mgf=padding.MGF1(algorithm=hashes.SHA256()),
    algorithm=hashes.SHA256(), label=None))

texto_descifrado = clave_privada.decrypt(texto_cifrado, padding.OAEP(
    mgf=padding.MGF1(algorithm=hashes.SHA256()),
    algorithm=hashes.SHA256(), label=None))

print(f"Descifrado: {texto_descifrado}")
```

<div class="info"><strong>OAEP</strong> añade aleatoriedad al relleno: el mismo mensaje cifrado dos veces da resultados distintos.</div>

---
class: compact-slide
---

## El límite de RSA (y por qué existe el híbrido)

- Con claves de 2048 bits, el mensaje máximo es de **~190 bytes**.
- La velocidad ronda **~1 MB/s**, frente a ~1 GB/s de AES.

<div class="warning">No puedes cifrar un archivo de 1 GB con RSA: ni cabe, ni llegarías a tiempo.</div>

<div class="success">Para mensajes largos, RSA cifra la <strong>clave AES</strong> (32 bytes) y AES cifra el mensaje completo: el <strong>cifrado híbrido</strong> del capítulo 8.</div>

---
class: compact-slide
---

## Mini-chequeo: RSA

<div class="question-card">
  <span class="question-icon">🧠</span>
  Piensa en quién tiene cada clave:
</div>

1. ¿Con qué clave cifras un mensaje para que solo lo lea Bob?
2. ¿Qué pasa si se filtra la clave privada de Bob?
3. ¿Por qué no puedes cifrar un archivo de 1 GB con RSA?

<div class="answer-card">
  <strong>🔄 Respuestas:</strong>
  <ul style="font-size:0.9rem;margin-top:0.4rem;">
    <li>Con la clave pública de Bob: su privada es la única que descifra</li>
    <li>Todo lo cifrado con su pública queda expuesto y cualquiera puede firmar en su nombre</li>
    <li>Por su límite de ~190 bytes y su velocidad de ~1 MB/s</li>
  </ul>
</div>

---
class: sparse-slide
---

## 07 · Firmas digitales

<div class="key-idea">
  <p class="key-idea-text">Una <strong>firma digital</strong> demuestra <strong>autenticidad</strong> (quién lo creó) e <strong>integridad</strong> (no fue modificado): se cifra el hash SHA-256 del mensaje con la privada del firmante.</p>
</div>

Cualquiera puede verificarla con la clave pública del firmante.

---
class: compact-slide
---

## Firmar = cifrar un hash con tu privada

<div class="step">
  <div class="step-number">1</div>
  <div class="step-content">Se calcula el SHA-256 del mensaje.</div>
</div>

<div class="step">
  <div class="step-number">2</div>
  <div class="step-content">Se cifra ese hash con tu <strong>clave privada</strong>: eso es la firma.</div>
</div>

<div class="step">
  <div class="step-number">3</div>
  <div class="step-content">Se envía el mensaje <strong>junto a la firma</strong>.</div>
</div>

```python
from cryptography.hazmat.primitives.asymmetric import rsa, padding
from cryptography.hazmat.primitives import hashes

clave = rsa.generate_private_key(public_exponent=65537, key_size=2048)
mensaje = b"Este mensaje es de Ana"

firma = clave.sign(mensaje, padding.PKCS1v15(), hashes.SHA256())
print(f"Firma: {firma.hex()[:32]}...")
```

---
class: compact-slide
---

## Verificar (con la pública del firmante)

```python
try:
    clave.public_key().verify(firma, mensaje, padding.PKCS1v15(), hashes.SHA256())
    print("✅ Firma VÁLIDA — mensaje de Ana, no alterado")
except (ValueError, TypeError):
    print("❌ Firma INVÁLIDA — manipulada o no es de Ana")
```

| Paso | Quién | Qué hace |
| :--- | :--- | :--- |
| 1 | Ana | Calcula el SHA-256 del mensaje |
| 2 | Ana | Cifra el hash con su privada → firma |
| 3 | Ana | Envía mensaje + firma |
| 4 | Bob | Verifica con la pública de Ana y compara hashes |

---
class: compact-slide
---

## Dos garantías en una

<div class="two-cols">
  <div class="left">
    <div class="success"><strong>Integridad</strong><br>Si los hashes no coinciden, el mensaje fue modificado.</div>
  </div>
  <div class="right">
    <div class="success"><strong>Autenticidad</strong><br>Si la pública de Ana no verifica la firma, el mensaje no es de Ana.</div>
  </div>
</div>

<div class="warning">La firma no cifra: el mensaje viaja en claro. Para que además sea secreto, se cifra primero y se firma después.</div>

---
class: compact-slide
---

## Mini-chequeo: firmas

<div class="question-card">
  <span class="question-icon">🧠</span>
  En una entrega firmada:
</div>

1. ¿Con qué clave se firma y con qué clave se verifica?
2. ¿Qué garantiza que el mensaje no fue modificado?
3. ¿Qué falla si el mensaje se altera después de firmar?

<div class="answer-card">
  <strong>🔄 Respuestas:</strong>
  <ul style="font-size:0.9rem;margin-top:0.4rem;">
    <li>Se firma con la privada del firmante y se verifica con su pública</li>
    <li>El hash SHA-256: se recalcula sobre el mensaje recibido y se compara con el de la firma</li>
    <li>Los hashes no coinciden y <code>verify</code> lanza <code>ValueError</code>: detecta incluso un byte cambiado</li>
  </ul>
</div>

---
class: sparse-slide
---

## 08 · Cifrado híbrido

<div class="key-idea">
  <p class="key-idea-text"><strong>RSA</strong> cifra una <strong>clave AES</strong> aleatoria y <strong>AES</strong> cifra el mensaje completo: rápido como el simétrico, con el reparto resuelto por el asimétrico.</p>
</div>

Es exactamente lo que hace **HTTPS** en cada conexión.

---
class: compact-slide
---

## El código completo

```python
from cryptography.hazmat.primitives.asymmetric import rsa, padding
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
from cryptography.hazmat.primitives import hashes
import os

# Claves de Bob
clave_bob_privada = rsa.generate_private_key(public_exponent=65537, key_size=2048)
clave_bob_publica = clave_bob_privada.public_key()

# Ana cifra: AES para el mensaje, RSA para la clave AES
clave_aes = AESGCM.generate_key(bit_length=256)
nonce = os.urandom(12)
mensaje = b"Hola Bob, ¿quedamos mañana?"
cifrado = AESGCM(clave_aes).encrypt(nonce, mensaje, None)
clave_aes_cifrada = clave_bob_publica.encrypt(clave_aes, padding.OAEP(
    mgf=padding.MGF1(algorithm=hashes.SHA256()),
    algorithm=hashes.SHA256(), label=None))

# Se envía: (clave_aes_cifrada, nonce, cifrado). Bob descifra:
clave_aes_recibida = clave_bob_privada.decrypt(clave_aes_cifrada, padding.OAEP(
    mgf=padding.MGF1(algorithm=hashes.SHA256()),
    algorithm=hashes.SHA256(), label=None))
mensaje_descifrado = AESGCM(clave_aes_recibida).decrypt(nonce, cifrado, None)
print(f"Mensaje descifrado: {mensaje_descifrado.decode()}")
```

---
class: compact-slide
---

## Por qué HTTPS usa esto

<div class="step">
  <div class="step-number">1</div>
  <div class="step-content">Tu navegador genera una <strong>clave AES</strong> aleatoria (clave de sesión).</div>
</div>

<div class="step">
  <div class="step-number">2</div>
  <div class="step-content">La cifra con la <strong>clave pública RSA</strong> del servidor (su certificado).</div>
</div>

<div class="step">
  <div class="step-number">3</div>
  <div class="step-content">El servidor la descifra con su <strong>privada</strong>: ambos comparten la clave AES.</div>
</div>

<div class="step">
  <div class="step-number">4</div>
  <div class="step-content">Todo el tráfico va con <strong>AES</strong>: rápido y con integridad.</div>
</div>

<div class="info">RSA solo trabaja al principio, para repartir el secreto. El resto del tráfico, a toda velocidad con AES.</div>

---
class: compact-slide
---

## RBAC: quién puede hacer qué

Los permisos no se asignan a cada persona, sino a su **rol**: mínimo privilegio llevado a la práctica.

```python
PERMISOS = {
    "admin":  ["leer", "escribir", "borrar", "compartir"],
    "editor": ["leer", "escribir"],
    "lector": ["leer"],
}

def puede(usuario, accion):
    return accion in PERMISOS.get(usuario["rol"], [])

print(puede({"rol": "admin"}, "borrar"))      # True
print(puede({"rol": "lector"}, "borrar"))     # False
print(puede({"rol": "desconocido"}, "leer"))  # False (por defecto, nada)
```

<div class="warning">El rol desconocido no hereda permisos: el valor por defecto es <strong>lista vacía</strong>, no «acceso libre».</div>

---
class: compact-slide
---

## El sistema completo: cifrar + firmar

| Fase | Pieza | Garantía |
| :--- | :--- | :--- |
| Cifrar mensaje | AES (GCM) | Confidencialidad del contenido |
| Proteger la clave AES | RSA (OAEP) | Solo Bob la descifra |
| Firmar | SHA-256 + RSA privada | Autenticidad de Ana |
| Descifrar | RSA privada + AES | Confidencialidad |
| Verificar | SHA-256 + RSA pública | Autenticidad + integridad |

<div class="success">Un sistema seguro completo = cifrado híbrido + firma digital + RBAC. Cada pieza cubre lo que las otras no.</div>

---
class: compact-slide
---

## 09 · Aprieta el lápiz

<div class="step">
  <div class="step-number">1</div>
  <div class="step-content"><strong>AES básico</strong>: cifra un mensaje con <code>AESGCM</code> y descífralo. Muestra el nonce.</div>
</div>

<div class="step">
  <div class="step-number">2</div>
  <div class="step-content"><strong>RSA</strong>: genera un par, cifra un mensaje corto y descífralo con la privada.</div>
</div>

<div class="step">
  <div class="step-number">3</div>
  <div class="step-content"><strong>Híbrido</strong>: cifra un mensaje largo con AES y la clave AES con RSA.</div>
</div>

<div class="step">
  <div class="step-number">4</div>
  <div class="step-content"><strong>Firma</strong>: firma un mensaje, modifícalo y comprueba que la verificación falla.</div>
</div>

<div class="step">
  <div class="step-number">5</div>
  <div class="step-content"><strong>RBAC</strong>: implementa un sistema con 3 roles y 4 acciones.</div>
</div>

---
class: compact-slide
---

## ¿Quién soy?

| Pista | Respuesta |
| :--- | :--- |
| Me genero con `os.urandom(16)` y soy distinto para cada usuario | |
| Soy un diccionario precomputado de hashes de contraseñas comunes | |
| Tuve colisiones demostradas en 2004: ya no se me usa para seguridad | |
| Un solo bit distinto en la entrada y cambio por completo | |
| Soy el estándar de 256 bits que nunca debes sustituir por MD5 | |
| Soy el cifrado que desplaza cada letra y se rompe en 25 intentos | |
| Soy el número aleatorio único que viaja para poder descifrar | |
| Soy el código de autenticación que detecta si el mensaje fue manipulado | |
| Soy el cifrado simétrico estándar, con claves de 16, 24 o 32 bytes | |
| Soy el modo de AES que cifra cada bloque solo y deja ver patrones | |
| Soy la clave que se reparte por todos los sitios, pero no descifro sola | |
| Soy el resultado de cifrar el SHA-256 con la privada del firmante | |

---
class: compact-slide
---

## Soluciones y errores que se pagan caros

<div class="success">sal · tabla rainbow · MD5 · efecto avalancha · SHA-256 · cifrado César · nonce · tag · AES · ECB · clave pública · firma digital</div>

<div class="warning"><strong>«Guardé las contraseñas con MD5 y sin sal»</strong>: MD5 tiene colisiones desde 2004, sin sal las tablas rainbow funcionan y los hashes idénticos delatan contraseñas repetidas.</div>

<div class="warning"><strong>«Cifré el mensaje y no puedo descifrarlo»</strong>: clave que no mide 16/24/32 bytes, nonce perdido, clave distinta al descifrar o ECB con datos estructurados.</div>

---
class: compact-slide
---

## Qué usar en cada momento

| Necesito… | Herramienta |
| :--- | :--- |
| Guardar contraseñas | Hash + sal (SHA-256, o mejor bcrypt/argon2) |
| Comprobar que un archivo no cambió | SHA-256 (checksum) |
| Cifrar un mensaje o un archivo | AES-GCM con clave de 32 bytes |
| Que solo el destinatario lo lea | RSA: cifrar la clave AES con su pública |
| Demostrar quién envió algo | Firma con mi privada + SHA-256 |
| Cifrar y firmar a la vez | Híbrido + firma |
| Decidir quién puede hacer qué | RBAC por roles |

<div class="key-idea">
  <p class="key-idea-text">Principios primero, bibliotecas después: <strong>no inventes tu cripto</strong>, cifra todo, rota las claves y da el mínimo privilegio.</p>
</div>

---
layout: closing
---
