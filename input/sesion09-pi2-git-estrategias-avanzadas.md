---
layout: cover
author: "Autores: Sergi García, Guillermo Garrido y Alfredo Oltra"
---

# Sesión 09 — Git: gestión y estrategias avanzadas

## 2º CFGS DAW/DAM · Proyecto Intermodular II

---
---

## 🗺️ La sesión en un mapa

Ya sabes hacer `commit`, `push` y `pull`. Hoy aprendes a **trabajar en equipo sin romper nada**: quién puede tocar `main`, cómo se une el trabajo y cómo se deshace un desastre.

<div class="features-grid" style="grid-template-columns:repeat(4,1fr);gap:0.7rem;">
  <div class="feature-item" style="padding:0.5rem 0.6rem;font-size:0.86rem;"><span class="feature-icon" style="font-size:1.3rem;margin-bottom:0.1rem;">🌳</span><strong>Ramificación</strong><br>Git Flow · TBD</div>
  <div class="feature-item" style="padding:0.5rem 0.6rem;font-size:0.86rem;"><span class="feature-icon" style="font-size:1.3rem;margin-bottom:0.1rem;">🔀</span><strong>Fusión</strong><br>merge · squash · rebase</div>
  <div class="feature-item" style="padding:0.5rem 0.6rem;font-size:0.86rem;"><span class="feature-icon" style="font-size:1.3rem;margin-bottom:0.1rem;">📬</span><strong>Pull Request</strong><br>revisión antes del merge</div>
  <div class="feature-item" style="padding:0.5rem 0.6rem;font-size:0.86rem;"><span class="feature-icon" style="font-size:1.3rem;margin-bottom:0.1rem;">⚔️</span><strong>Conflictos</strong><br>leer y resolver</div>
  <div class="feature-item" style="padding:0.5rem 0.6rem;font-size:0.86rem;"><span class="feature-icon" style="font-size:1.3rem;margin-bottom:0.1rem;">⏪</span><strong>Reset</strong><br>soft · mixed · hard</div>
  <div class="feature-item" style="padding:0.5rem 0.6rem;font-size:0.86rem;"><span class="feature-icon" style="font-size:1.3rem;margin-bottom:0.1rem;">🧺</span><strong>Stash</strong><br>aparcar sin commitear</div>
  <div class="feature-item" style="padding:0.5rem 0.6rem;font-size:0.86rem;"><span class="feature-icon" style="font-size:1.3rem;margin-bottom:0.1rem;">✅</span><strong>Consejos</strong><br>commits con criterio</div>
  <div class="feature-item" style="padding:0.5rem 0.6rem;font-size:0.86rem;"><span class="feature-icon" style="font-size:1.3rem;margin-bottom:0.1rem;">🧪</span><strong>Prácticas</strong><br>PR · conflicto · stash</div>
</div>

<div class="info">Todo con el repositorio de taller <strong>pull_request_workshop</strong>: el mismo que usarás en el proyecto.</div>

---
class: compact-slide
---

## 🔁 De dónde venimos, a dónde vamos

| Ya lo sabes | Hoy añades | Por qué importa en el proyecto |
| --- | --- | --- |
| `add`, `commit`, `push`, `pull` | Estrategias de ramas | Varios equipos, un solo `main` |
| Crear y borrar ramas | `merge`, `squash`, `rebase` | Un historial que se puede leer |
| Clonar un repositorio | Pull Requests y revisión | Nadie entra a `main` sin revisión |
| Ver el estado con `git status` | Conflictos, reset, stash | Arreglar sin perder trabajo |

<div class="key-idea">
  <div class="key-idea-text">Git no es «guardar archivos»: es <strong>gestionar historia y colaboración</strong>. Las estrategias son acuerdos de equipo, no caprichos.</div>
</div>

---
---

## 🌳 Una estrategia no es solo técnica

Una **estrategia de ramificación** son las reglas y convenciones que deciden cómo se crean, nombran, gestionan y fusionan las ramas. Su objetivo: que `main` esté **siempre estable y desplegable**.

<div class="comparison-grid">
  <div class="comparison-item good"><strong>✅ Sin estrategia</strong><br><br>Cada uno ramifica como quiere, hay ramas eternas de seis meses y el día del merge nadie entiende el grafo.</div>
  <div class="comparison-item bad"><strong>⚠️ Con estrategia</strong><br><br>Reglas comunes: menos confusión, menos conflictos y un historial que cualquiera puede auditar.</div>
</div>

<div class="info">Elegir modelo depende de dos factores: <strong>frecuencia de despliegue</strong> y <strong>tamaño del equipo</strong>.</div>

---
---

## 🧭 Los tres estados que siempre hay que separar

<div class="step">
  <div class="step-number">1</div>
  <div class="step-content"><strong>Producción</strong> — el código que están usando los usuarios ahora mismo.</div>
</div>

<div class="step">
  <div class="step-number">2</div>
  <div class="step-content"><strong>Desarrollo</strong> — features estables y probadas, todavía sin liberar.</div>
</div>

<div class="step">
  <div class="step-number">3</div>
  <div class="step-content"><strong>Trabajo en curso</strong> — lo que cada persona está haciendo hoy, con seguridad de no estorbar.</div>
</div>

<div class="key-idea">
  <div class="key-idea-text">Si tu modelo no distingue estos tres estados, acabarás desplegando trabajo a medias o bloqueando al equipo.</div>
</div>

---
class: compact-slide
---

## 🌲 Git Flow: el flujo de largo ciclo

Pensado para **releases planificadas** (mensuales, trimestrales) o software que se instala en local. Estructura muy clara, pero **muchas ramas vivas** ⇒ más riesgo de conflicto.

| Rama | Rol | Nomenclatura |
| --- | --- | --- |
| Producción | Solo recibe merges de `release` y `hotfix` | `main` / `master` |
| Desarrollo | Aquí se integran las features terminadas | `develop` |
| Feature | Sale de `develop` y vuelve a `develop` | `feature/nombre-tarea` |
| Release | Pruebas finales antes de pasar a `main` | `release/1.0.0` |
| Hotfix | Bug crítico en producción: va a `main` y a `develop` | `hotfix/bug-critico` |

<div class="warning">El hotfix es el único que nace de <strong>main</strong>: si sale de <code>develop</code>, el arreglo llega tarde a producción.</div>

---
class: compact-slide
---

## 🌿 Git Flow en movimiento

```bash
# Arranca una feature desde develop
git checkout develop
git checkout -b feature/login-oauth

# ... commits de trabajo ...
git commit -m "feat(auth): login con OAuth"

# Vuelve a develop y fusiona
git checkout develop
git merge feature/login-oauth

# Prepara la release: pruebas finales
git checkout -b release/1.0.0
```

<div class="info">En Git Flow, <code>main</code> solo avanza con <code>release</code> y <code>hotfix</code>: es la garantía de que lo desplegado está probado.</div>

---
class: compact-slide
---

## ⚡ Trunk-Based Development: un solo tronco

Todos trabajan sobre `main` con ramas **de horas o un par de días**. Requiere CI/CD: se despliega varias veces al día y cada PR es diminuto.

| Rama | Rol | Nomenclatura |
| --- | --- | --- |
| Tronco | Todo se fusiona aquí a diario; siempre estable | `main` |
| Feature | Vida muy corta (horas), vuelve al tronco | `feature/tarea-pequena` |
| Release / Tag | No hay rama release: se etiqueta la versión | `v1.0.0` (tag) |

<div class="success">Ventajas: menos conflictos (ramas cortas), historial limpio y más escalable que Git Flow. Es el modelo de los equipos grandes con despliegue continuo.</div>

---
class: compact-slide
---

## ⚖️ Git Flow vs Trunk-Based

| Criterio | Git Flow | Trunk-Based |
| --- | --- | --- |
| Ramas de larga vida | `main` y `develop` | Solo `main` |
| Vida de una feature | Días o semanas | Horas o 1-2 días |
| Frecuencia de despliegue | Por release planificada | Varias veces al día |
| Riesgo de conflicto | Alto (ramas largas) | Bajo (merges frecuentes) |
| Requisito técnico | Disciplina de procesos | CI/CD y tests automáticos |
| Ideal para | Releases trimestrales, auditoría | Producto web, equipos grandes |

<div class="key-idea">
  <div class="key-idea-text">Cuanto más corta vive una rama, menos se divorcia del tronco y más barato es el merge.</div>
</div>

---
class: compact-slide
---

## 🚩 Banderas de característica (feature flags)

En TBD el código incompleto **también se fusiona**. ¿Cómo no se ve en producción? Envolviéndolo en una comprobación de bandera.

```java
if (featureFlagService.isEnabled("nueva_interfaz_v2")) {
    mostrarNuevaInterfazDeUsuario();   // bandera ON
} else {
    mostrarInterfazDeUsuarioAntigua(); // bandera OFF
}
```

<div class="info">El código de la V2 está en <code>main</code> y desplegado, pero nadie la ve hasta que el equipo enciende el interruptor. No se hardcodea: se consulta a un servicio centralizado.</div>

---
---

## 🧩 Cuatro tipos de banderas

<div class="features-grid" style="grid-template-columns:repeat(2,1fr);gap:0.7rem;">
  <div class="feature-item" style="padding:0.6rem 0.7rem;font-size:0.92rem;"><strong>🚀 Release toggles</strong><br>Ocultan una funcionalidad grande hasta que está al 100 % y producto decide lanzarla.</div>
  <div class="feature-item" style="padding:0.6rem 0.7rem;font-size:0.92rem;"><strong>🧪 Experiment toggles</strong><br>Pruebas A/B por segmentos de usuarios: mides qué versión rinde mejor.</div>
  <div class="feature-item" style="padding:0.6rem 0.7rem;font-size:0.92rem;"><strong>🛠️ Ops toggles</strong><br>Mantenimiento: apagar una función costosa en un pico de tráfico (kill switch).</div>
  <div class="feature-item" style="padding:0.6rem 0.7rem;font-size:0.92rem;"><strong>🔐 Permission toggles</strong><br>Acceso por cuenta o plan: funciones premium, betas privadas.</div>
</div>

<div class="success">Proveedores libres y autoalojables: <strong>Unleash</strong> y <strong>Flagsmith</strong>. La bandera vive fuera del código.</div>

---
class: compact-slide
---

## 🧠 Mini-chequeo: ¿qué modelo elegir?

<div class="question-card">
  <div class="question-icon">?</div>
  <div>Una app de gestión de incidencias que se instala en los servidores de cada cliente. Hay 4 versiones vivas al mismo tiempo y los clientes no actualizan a la vez. <strong>¿Git Flow o Trunk-Based?</strong></div>
</div>

<div class="answer-card">
  <strong>Git Flow.</strong> Necesitas ramas de release por versión y hotfixes sobre producción; el despliegue no es continuo ni único. TBD exige un solo artefacto desplegado a diario, y aquí conviven varias versiones instaladas.
</div>

---
class: compact-slide
---

## 🌱 Crear y moverse entre ramas

```bash
$ git checkout -b feature/nueva-cancion   # crea y cambia en un paso
$ git branch                              # lista ramas
* feature/nueva-cancion
  main
```

```bash
$ git switch main                         # forma moderna de cambiar
$ git switch -c feature/otra-tarea        # crear + cambiar
```

<div class="info">Adapta el prefijo a tu estrategia: <code>feature/</code>, <code>release/</code>, <code>hotfix/</code>. El nombre de la rama ya cuenta qué se está haciendo.</div>

---
---

## 🔀 Tres formas de unir ramas

<div class="features-grid" style="grid-template-columns:repeat(3,1fr);gap:0.8rem;">
  <div class="feature-item" style="padding:0.7rem 0.75rem;font-size:0.9rem;"><span class="feature-icon" style="font-size:1.5rem;">🪢</span><strong>merge</strong><br>Conserva todo el historial y crea un <em>merge commit</em>.</div>
  <div class="feature-item" style="padding:0.7rem 0.75rem;font-size:0.9rem;"><span class="feature-icon" style="font-size:1.5rem;">🗜️</span><strong>squash</strong><br>Junta los commits de la rama en uno solo.</div>
  <div class="feature-item" style="padding:0.7rem 0.75rem;font-size:0.9rem;"><span class="feature-icon" style="font-size:1.5rem;">📏</span><strong>rebase</strong><br>Reescribe los commits encima de otra rama: lineal.</div>
</div>

<div class="warning">Ninguna es «la mejor»: <strong>merge</strong> para auditar, <strong>squash</strong> para PRs pequeños, <strong>rebase</strong> solo en ramas que no comparte nadie.</div>

---
class: compact-slide
---

## 🪢 merge: el historial tal como ocurrió

```bash
$ git checkout main
$ git merge newUI
```

Crea un commit que une las dos ramas. **Conserva el historial completo y exacto** ⇒ auditoría sencilla. Con muchos merges pequeños, el grafo se vuelve ruidoso.

```bash
# ¿Y al revés? La rama secundaria necesita un bugfix de main
$ git checkout newUI
$ git merge main
```

<div class="info">El merge también funciona en sentido contrario: traer <code>main</code> a tu rama antes de pedir el PR evita conflictos en la revisión.</div>

---
class: compact-slide
---

## 🗜️ squash: un commit por feature

```bash
$ git checkout main
$ git merge --squash newUI   # los cambios quedan en staging
$ git commit -m "feat(ui): nueva interfaz de usuario"
```

<div class="warning">Después de <code>--squash</code> <strong>no</strong> hay commit automático: los cambios están en el área de staging y necesitan su <code>git commit</code>.</div>

<div class="comparison-grid">
  <div class="comparison-item good"><strong>✔ A favor</strong><br>Un commit por feature: `main` limpio y legible.</div>
  <div class="comparison-item bad"><strong>✘ En contra</strong><br>Se pierde el detalle: la rama original queda desvinculada y se suele borrar.</div>
</div>

---
class: compact-slide
---

## 📏 rebase: historial lineal

```bash
$ git checkout newUI
$ git rebase main
```

Git <strong>reaplica</strong> tus commits C y D encima del último de `main`: pasan a ser C' y D' con **IDs nuevos**. Resultado lineal y limpio, con todos los commits.

<div class="warning">Al reescribir IDs, cualquiera que tuviera esa rama clonada se queda descolocado. <strong>Nunca rebases una rama compartida</strong>: solo la tuya, antes de publicarla.</div>

---
class: compact-slide
---

## 📊 merge · squash · rebase de un vistazo

| Acción | ¿Reescribe historial? | ¿Crea merge commit? | Historial | Ideal para |
| --- | --- | --- | --- | --- |
| **merge** | No | Sí | Menos limpio | Equipos grandes, auditoría |
| **squash** | Sí (1 commit nuevo) | No | Muy limpio | Features pequeñas, PRs |
| **rebase** | Sí (todos) | No | Muy limpio | Tu rama, sin compartir |

<div class="key-idea">
  <div class="key-idea-text">La pregunta correcta no es «cuál es mejor», sino <strong>«¿alguien más tiene esta rama?»</strong>. Si la respuesta es sí, no la reescribas.</div>
</div>

---
class: compact-slide
---

## 🧠 Mini-chequeo: el rebase que nadie debe hacer

<div class="question-card">
  <div class="question-icon">?</div>
  <div>Vuestra rama <code>develop</code> la usan los cinco del equipo. Quieres subir los últimos cambios de <code>main</code>. ¿<code>git rebase main</code> desde <code>develop</code>?</div>
</div>

<div class="answer-card">
  <strong>No.</strong> Rebasar una rama compartida reescribe sus commits y obliga a todo el equipo a recolocar su copia (y a resolver los mismos conflictos otra vez). Trae los cambios con <code>git merge main</code>; el rebase, en tus ramas personales y antes de publicarlas.
</div>

---
---

## 📬 Pull Request: pedir permiso para integrar

Un **PR** es una solicitud de integración de una rama (o un fork) hacia otra. Solo ciertos roles pueden fusionar en `main`; el resto **solicita**.

<div class="features-grid" style="grid-template-columns:repeat(3,1fr);gap:0.7rem;">
  <div class="feature-item" style="padding:0.55rem 0.65rem;font-size:0.88rem;"><strong>👀 Revisar</strong><br>Código leído antes de entrar</div>
  <div class="feature-item" style="padding:0.55rem 0.65rem;font-size:0.88rem;"><strong>💬 Discutir</strong><br>Decisiones documentadas</div>
  <div class="feature-item" style="padding:0.55rem 0.65rem;font-size:0.88rem;"><strong>🤖 CI/CD</strong><br>Tests antes del merge</div>
</div>

<div class="info">Solicitar o aceptar PRs es una de las tareas más habituales del día a día de un desarrollador en equipo.</div>

---
class: compact-slide
---

## 🔒 Proteger `main` antes de empezar

<div class="step">
  <div class="step-number">1</div>
  <div class="step-content">En el repo: <strong>Settings → Branches → Add rule</strong>.</div>
</div>

<div class="step">
  <div class="step-number">2</div>
  <div class="step-content"><em>Branch name pattern</em>: <code>main</code>.</div>
</div>

<div class="step">
  <div class="step-number">3</div>
  <div class="step-content">Activa <strong>Require a pull request before merging</strong>: nadie hace push directo.</div>
</div>

<div class="step">
  <div class="step-number">4</div>
  <div class="step-content"><strong>Require approvals</strong>: 1 o 2 revisiones (2 en equipos grandes).</div>
</div>

<div class="info">Opcional pero recomendado: <em>Require review from Code Owners</em>, definido en <code>.github/CODEOWNERS</code>.</div>

---
class: compact-slide
---

## 👥 Dos modelos de colaboración

<div class="comparison-grid">
  <div class="comparison-item good"><strong>🔑 Colaborador directo</strong><br><br>Tienes permisos en el repo: clonas, ramificas, subes la rama y pides PR contra <code>main</code>.<br><br><em>Equipos internos y repos privados.</em></div>
  <div class="comparison-item bad"><strong>🍴 Fork (contribución abierta)</strong><br><br>No tienes permisos: bifurcas el repo, clonas tu fork, ramificas y pides PR desde tu fork al original.<br><br><em>Código abierto.</em></div>
</div>

<div class="info">Un <strong>fork</strong> es un clonado en la nube del repositorio en tu cuenta, congelado en el momento en que lo creas.</div>

---
class: compact-slide
---

## 🛫 Flujo del PR, paso a paso

<div class="step">
  <div class="step-number">1</div>
  <div class="step-content">Fork del repo y <code>git clone</code> de tu copia.</div>
</div>

<div class="step">
  <div class="step-number">2</div>
  <div class="step-content"><code>git checkout -b nueva_cancion</code> y haz el cambio.</div>
</div>

<div class="step">
  <div class="step-number">3</div>
  <div class="step-content"><code>git add</code> + <code>git commit -m "feat: añadida nueva canción"</code>.</div>
</div>

<div class="step">
  <div class="step-number">4</div>
  <div class="step-content"><code>git push --set-upstream origin nueva_cancion</code>.</div>
</div>

<div class="step">
  <div class="step-number">5</div>
  <div class="step-content">En GitHub, <strong>Compare & pull request</strong>: título, descripción de qué y por qué.</div>
</div>

<div class="step">
  <div class="step-number">6</div>
  <div class="step-content">El revisor aprueba o pide cambios; se elige la estrategia de fusión.</div>
</div>

---
class: compact-slide
---

## 📤 El primer push de una rama nueva

```bash
$ git push --set-upstream origin nueva_cancion
remote: Create a pull request for 'nueva_cancion' on GitHub by visiting:
remote:      https://github.com/USUARIO/pull_request_workshop/pull/new/nueva_cancion
```

<div class="info"><code>--set-upstream</code> crea la rama en el remoto y la vincula. A partir de ahí, <code>git push</code> a secas ya sabe a dónde ir.</div>

<div class="success">GitHub te devuelve la URL exacta del PR: cópiala, no la busques a mano.</div>

---
class: compact-slide
---

## 🔄 Después del merge: actualizar tu repo local

```bash
$ git remote add upstream git@github.com:ORG/pull_request_workshop.git
$ git checkout main
$ git branch -d nueva_cancion
$ git push origin --delete nueva_cancion
$ git fetch upstream
$ git merge upstream/main      # o git rebase upstream/main
$ git push origin main
```

<div class="warning">Al clonar un fork, el único remoto es <code>origin</code> (tu fork). Sin el remoto <code>upstream</code> no ves lo que se ha fusionado en el repositorio original.</div>

---
class: compact-slide
---

## 🧠 Mini-chequeo: el PR que no se puede fusionar

<div class="question-card">
  <div class="question-icon">?</div>
  <div>Tu PR lleva una semana abierto y GitHub dice «This branch has conflicts that must be resolved». Nadie ha tocado tu rama. ¿Qué ha pasado y qué haces?</div>
</div>

<div class="answer-card">
  Ha avanzado <code>main</code>: otros PRs han modificado las mismas líneas. Trae los cambios (<code>git fetch upstream</code> + <code>merge</code> o <code>rebase</code> de tu rama), resuelve el conflicto en local, haz commit y <code>git push</code>: el PR se actualiza solo.
</div>

---
---

## ⚔️ Conflictos: Git no adivina

Un conflicto aparece cuando **dos fuentes modifican las mismas líneas de forma distinta**. Git no elige por ti: te lo marca y te pide decidir.

<div class="key-idea">
  <div class="key-idea-text">Un conflicto <strong>no es un error</strong>: es una protección para que no se pierda el trabajo de nadie. Si no se resuelve, la operación (<code>merge</code>, <code>rebase</code>, <code>pull</code>) no termina.</div>
</div>

<div class="info">Aparecen en <code>merge</code>, <code>rebase</code>, <code>pull</code>… y siempre implican a las <strong>mismas líneas</strong> de uno o varios archivos.</div>

---
class: compact-slide
---

## 🔍 Anatomía de un conflicto

```text
| 1 | Visions            | Tample           | DAM | AOO |
<<<<<<< HEAD
| 2 | Way down we go     | Kaleo            | DAM | AOO |
| 3 | Berghain           | Rosalía          | DAM | RPL |
=======
| 2 | Way down we go     | Kaleo            | DAM | AOO |
| 3 | Such great heights | The Postal Service | DAM | AOO |
>>>>>>> 5c5551f
```

<div class="info"><code>HEAD</code> es lo que hay en la rama destino; <code>5c5551f</code> es tu commit local. Eliges, combinas o descartas, pero <strong>los tres marcadores desaparecen</strong> del archivo.</div>

---
class: compact-slide
---

## 🛠️ Resolver un conflicto, paso a paso

<div class="step">
  <div class="step-number">1</div>
  <div class="step-content"><code>git status</code>: localiza las <em>rutas no fusionadas</em>.</div>
</div>

<div class="step">
  <div class="step-number">2</div>
  <div class="step-content">Abre el archivo y decide qué queda (a mano o con el IDE).</div>
</div>

<div class="step">
  <div class="step-number">3</div>
  <div class="step-content">Borra los marcadores, guarda y <code>git add archivo</code>.</div>
</div>

<div class="step">
  <div class="step-number">4</div>
  <div class="step-content"><code>git rebase --continue</code> (o <code>git commit</code> si era un merge).</div>
</div>

<div class="warning">Atajos: <code>git rebase --skip</code> descarta ese commit y <code>git rebase --abort</code> vuelve todo atrás. Úsalos sabiendo qué pierdes.</div>

---
class: compact-slide
---

## 📈 Cuándo aparecen (y cómo prevenirlos)

| Escenario | Frecuencia | Señal |
| --- | --- | --- |
| Ramas propias que editan las mismas líneas | Baja en equipos ordenados | Experimentos locales |
| PR que choca con `main` ya avanzado | Media-alta | Muchos contribuyentes |
| Dos personas en el mismo módulo | Muy alta | Código monolítico |
| Tu rama se queda atrás de `main` | Alta | Proyecto que avanza rápido |

<div class="success">Prevención: commits <strong>pequeños y atómicos</strong>, <code>pull</code>/<code>rebase</code> frecuente, hablar con el equipo sobre archivos «calientes» y ramas cortas (TBD).</div>

---
class: compact-slide
---

## 🧠 Mini-chequeo: ¿merge o rebase tras el conflicto?

<div class="question-card">
  <div class="question-icon">?</div>
  <div>Estás en <code>nueva_cancion</code>, ejecutas <code>git rebase upstream/main</code> y aparece un conflicto. Lo resuelves y haces <code>git add</code>. ¿<code>git commit</code> o <code>git rebase --continue</code>?</div>
</div>

<div class="answer-card">
  <strong><code>git rebase --continue</code></strong>. En un rebase Git está reaplicando tus commits uno a uno y lleva el control; un <code>git commit</code> suelto rompe la secuencia. En un <code>merge</code>, en cambio, sí se cierra con un <code>git commit</code> normal.
</div>

---
class: compact-slide
---

## ⏪ reset: mover HEAD (y algo más)

`git reset` mueve la rama actual a un commit y, según el modo, toca también el **staging** y el **directorio de trabajo**.

| Modo | HEAD | Staging | Cambios en trabajo | Uso |
| --- | --- | --- | --- | --- |
| `--soft` | Se mueve | Se conserva | Se conservan | Rehacer commits |
| `--mixed` | Se mueve | Se limpia | Se conservan | Revisar antes de commitear |
| `--hard` | Se mueve | Se limpia | **Se descartan** | Volver a estado limpio |

<div class="warning"><code>--hard</code> borra lo no commiteado sin preguntar. Y si ya habías hecho push, necesitarás <code>force push</code>: avisa al equipo.</div>

---
class: compact-slide
---

## 🎛️ Los tres modos en código

```bash
# --soft: deshago los dos últimos commits, cambios en staging
$ git reset --soft HEAD~2

# --mixed (por defecto): fuera del staging, pero en el directorio
$ git reset HEAD~1

# --hard: borra también los cambios del directorio
$ git reset --hard HEAD~2
```

<div class="info">Referencias útiles: <code>HEAD~1</code> (un commit atrás), <code>HEAD~3</code>, <code>origin/main</code> (donde está el remoto).</div>

---
class: compact-slide
---

## 🚀 reset + force push, sin sustos

```bash
$ git reset --hard HEAD~2
$ git push --force-with-lease origin mi-rama
```

<div class="comparison-grid">
  <div class="comparison-item bad"><strong>⚠️ --force</strong><br>Sobrescribe el remoto sin comprobar nada: puedes borrar el trabajo de otra persona.</div>
  <div class="comparison-item good"><strong>✅ --force-with-lease</strong><br>Falla si el remoto cambió desde tu último fetch: red de seguridad.</div>
</div>

<div class="warning">Nunca <code>force push</code> en <code>main</code> ni en ramas compartidas sin coordinarlo.</div>

---
class: compact-slide
---

## 🧯 reflog: el botón de deshacer de verdad

```bash
$ git reflog
a1b2c3d HEAD@{0}: reset: moving to HEAD~2
9f8e7d6 HEAD@{1}: commit: feat: formulario de pago
$ git reset --hard 9f8e7d6     # recupero el commit «perdido»
```

<div class="success">Git guarda las referencias unos <strong>30 días</strong>: un <code>reset --hard</code> equivocado casi siempre se recupera con <code>reflog</code>. Antes de entrar en pánico, mira ahí.</div>

---
---

## 🧺 stash: aparcar sin commitear

`git stash` guarda tus cambios **sin hacer commit** y deja el directorio limpio. Los apila, pero puedes recuperar cualquiera, no solo el último.

<div class="features-grid" style="grid-template-columns:repeat(2,1fr);gap:0.7rem;">
  <div class="feature-item" style="padding:0.6rem 0.7rem;font-size:0.9rem;"><strong>🐞 Bug urgente</strong><br>Estás a medias de una feature y hay que arreglar algo en otra rama.</div>
  <div class="feature-item" style="padding:0.6rem 0.7rem;font-size:0.9rem;"><strong>🚧 Estado no válido</strong><br>No quieres commitear algo que aún no funciona.</div>
  <div class="feature-item" style="padding:0.6rem 0.7rem;font-size:0.9rem;"><strong>🧪 Explorar</strong><br>Pruebas una idea y quieres guardar el estado actual.</div>
  <div class="feature-item" style="padding:0.6rem 0.7rem;font-size:0.9rem;"><strong>⬇️ Pull con cambios</strong><br>Necesitas actualizar pero tienes trabajo sin commitear.</div>
</div>

<div class="warning">Por defecto <code>stash</code> <strong>no guarda archivos nuevos</strong>: hay que pedirlo con <code>-u</code>.</div>

---
class: compact-slide
---

## 🧰 Los comandos de stash

| Acción | Comando |
| --- | --- |
| Guardar con mensaje | `git stash save "Cambios en UI"` |
| Listar la pila | `git stash list` |
| Aplicar y borrar uno | `git stash pop stash@{2}` |
| Aplicar sin borrarlo | `git stash apply stash@{2}` |
| Borrar uno | `git stash drop stash@{2}` |
| Borrar todos | `git stash clear` |

<div class="info"><code>stash@{0}</code> es siempre el más reciente; los demás siguen accesibles por su índice.</div>

---
class: compact-slide
---

## 🧪 Práctica guiada: stash en 6 pasos

<div class="step">
  <div class="step-number">1</div>
  <div class="step-content"><code>git checkout -b pruebas_stash</code>; modifica archivos y crea uno nuevo.</div>
</div>

<div class="step">
  <div class="step-number">2</div>
  <div class="step-content"><code>git status</code> para ver el punto de partida.</div>
</div>

<div class="step">
  <div class="step-number">3</div>
  <div class="step-content"><code>git stash save "Prueba de stash"</code> y comprueba con <code>git stash list</code>.</div>
</div>

<div class="step">
  <div class="step-number">4</div>
  <div class="step-content">Verifica que los modificados vuelven atrás… pero <strong>el archivo nuevo sigue ahí</strong>.</div>
</div>

<div class="step">
  <div class="step-number">5</div>
  <div class="step-content">Repite con <code>git stash save "Prueba" -u</code> para incluir los nuevos.</div>
</div>

<div class="step">
  <div class="step-number">6</div>
  <div class="step-content"><code>git stash pop</code> y compara: ahora sí desaparece el archivo nuevo.</div>
</div>

---
class: compact-slide
---

## ✅ Ocho consejos que separan aficionados de profesionales

<div class="step">
  <div class="step-number">1</div>
  <div class="step-content">Usa Git <strong>siempre</strong>, aunque trabajes solo.</div>
</div>

<div class="step">
  <div class="step-number">2</div>
  <div class="step-content">Commits <strong>pequeños y atómicos</strong>: uno = una cosa lógica.</div>
</div>

<div class="step">
  <div class="step-number">3</div>
  <div class="step-content">Mensajes claros: primera línea &lt; 50 caracteres (el <em>qué</em>), cuerpo con el <em>por qué</em>.</div>
</div>

<div class="step">
  <div class="step-number">4</div>
  <div class="step-content">Nunca commitees directamente en <code>main</code>: rama por tarea.</div>
</div>

<div class="step">
  <div class="step-number">5</div>
  <div class="step-content">Ramas cortas, y bórralas al terminar.</div>
</div>

<div class="step">
  <div class="step-number">6</div>
  <div class="step-content"><code>.gitignore</code> desde el primer día: nada de <code>node_modules</code>, <code>.env</code>, <code>bin/</code>, <code>obj/</code>.</div>
</div>

<div class="step">
  <div class="step-number">7</div>
  <div class="step-content">Un commit tiene que <strong>compilar</strong>: pasa linters y tests antes.</div>
</div>

<div class="step">
  <div class="step-number">8</div>
  <div class="step-content">Adopta una convención (Conventional Commits) para dar semántica al historial.</div>
</div>

---
class: compact-slide
---

## 🏷️ Conventional Commits: el mensaje con semántica

```text
feat(ui): botones de cancelar a la derecha del de aceptar

No se seguían correctamente las indicaciones de la guía de estilo.
```

| Prefijo | Se usa para… |
| --- | --- |
| `feat` | Nueva funcionalidad de producto |
| `fix` | Corrección de bugs |
| `docs` / `chore` | Documentación / mantenimiento |
| `ci` / `build` | CI/CD / sistema de build |
| `refactor` / `test` / `perf` | Refactor, tests, rendimiento |
| `style` | Formato (no cambia comportamiento) |

---
class: compact-slide
---

## 🚨 Errores que se pagan caros

<div class="warning"><strong>Rebasar una rama compartida</strong> y dejar al equipo con commits duplicados o perdidos.</div>

<div class="warning"><strong><code>reset --hard</code> sin comprobar el estado</strong>: se lleva por delante trabajo no commiteado (aunque <code>reflog</code> suele salvar los commits).</div>

<div class="warning"><strong><code>force push</code> en <code>main</code></strong> o en una rama con PR abierto: borras la revisión de otros.</div>

<div class="warning"><strong>Olvidar <code>--set-upstream</code></strong> y preguntarte por qué el <code>push</code> falla en una rama nueva.</div>

<div class="info">Antes de cualquier operación destructiva: <code>git status</code> y <code>git log --oneline -5</code>. Diez segundos que ahorran una tarde.</div>

---
class: compact-slide
---

## 🧭 Resumen: qué usar en cada momento

| Situación | Herramienta |
| --- | --- |
| Varias versiones instaladas en clientes | Git Flow |
| Despliegue continuo, equipo grande | Trunk-Based + feature flags |
| Necesito auditar el historial | `git merge` |
| Quiero un commit por PR | `git merge --squash` |
| Mi rama va atrasada y no la comparte nadie | `git rebase` |
| Ningún cambio entra sin revisión | Protección de `main` + Pull Request |
| Mismo archivo, mismas líneas | Resolver conflicto y `add` |
| Me equivoqué con los últimos commits | `git reset` + `reflog` |
| Tengo que cambiar de rama ya | `git stash` |

---
class: sparse-slide
---

## 🎮 Practica jugando

Dos simuladores para coger soltura con las ramas sin miedo a romper nada:

<div class="features-grid" style="grid-template-columns:repeat(2,1fr);gap:1rem;margin-top:0.8rem;">
  <div class="feature-item">
    <span class="feature-icon">🌳</span>
    <strong>Learn Git Branching</strong><br>
    Retos visuales de ramas, rebase y cherry-pick, en castellano.<br>
    <a href="https://learngitbranching.js.org/?locale=es_ES" target="_blank" rel="noopener">learngitbranching.js.org</a>
  </div>
  <div class="feature-item">
    <span class="feature-icon">🏆</span>
    <strong>Git Mastery</strong><br>
    Juegos cortos y progresivos para automatizar los comandos del día a día.<br>
    <a href="https://gitmastery.me/" target="_blank" rel="noopener">gitmastery.me</a>
  </div>
</div>

<div class="info">Los comandos no se memorizan: se aprenden moviendo ramas. Diez minutos al día valen más que una chuleta.</div>

---
class: sparse-slide
---

## 🎯 Tu turno

En el repo de taller, en parejas: **una feature por persona**, PR cruzado, una revisión con comentarios y un conflicto **provocado a propósito** en el mismo archivo.

<div class="info">Objetivo: que resolver un conflicto deje de dar miedo antes del proyecto final.</div>

---
layout: closing
---
