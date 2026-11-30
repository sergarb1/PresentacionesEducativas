---
layout: cover
---

# Unidad 1 — Bases de datos<br>El almacén ordenado del negocio

## 1º FPB Comercio · Aplicaciones básicas de ofimática

---
class: sparse-slide
---

## Lo que vas a saber hacer al final

- Explicar qué es una base de datos y en qué se diferencia de Excel.
- Crear tablas con el tipo de dato correcto y su clave principal.
- Relacionar tablas sin repetir los mismos datos por todas partes.
- Sacar respuestas con consultas, totales e informes.
- Tratar datos personales —y una huella dactilar— sin saltarte el RGPD.

---
---

## La trastienda de una tienda real

<div class="media-banner">
  <img src="/images/stock-tienda.jpg" alt="Interior de una tienda de ropa con perchas y estanterías" />
</div>
<p class="credit">Foto de stock: Unsplash</p>

Cajas apiladas, etiquetas a medio poner y un cuaderno donde alguien apuntó las ventas del mes. Si mañana quieres saber qué producto se vende más, tardas dos horas. Si quieres saberlo de hace cinco años, no puedes.

---
---

## El cuaderno se queda corto

<div class="step">
  <div class="step-number">1</div>
  <div class="step-content">Ana cambia de teléfono: hay que tacharlo en las <strong>12 líneas</strong> donde aparece su número.</div>
</div>
<div class="step">
  <div class="step-number">2</div>
  <div class="step-content">¿Cuánto he vendido este mes? Toca <strong>sumar a mano</strong> 300 líneas.</div>
</div>
<div class="step">
  <div class="step-number">3</div>
  <div class="step-content">Dos personas apuntan a la vez y <strong>una pisa</strong> lo del otro.</div>
</div>
<div class="step">
  <div class="step-number">4</div>
  <div class="step-content">Una letra mal escrita y la búsqueda <strong>no encuentra nada</strong>.</div>
</div>

<div class="key-idea">
  <div class="key-idea-text">Una base de datos guarda cada dato <strong>una sola vez</strong>, deja preguntar lo que quieras y permite que varias personas trabajen a la vez sin pisarse.</div>
</div>

---
class: sparse-slide
---

## ¿Qué es una base de datos?

<div class="key-idea">
  <div class="key-idea-text">Un <strong>almacén ordenado</strong> donde los datos están guardados de forma que se pueden <strong>buscar</strong>, <strong>relacionar</strong> y <strong>actualizar</strong> sin volverse loco.</div>
</div>

<div class="info">Fíjate en las tres palabras: buscar, relacionar y actualizar. Un cuaderno ordenado puede buscar; solo una base de datos relaciona y actualiza sin repetir.</div>

---
---

## Cuatro herramientas que trabajan juntas

<img class="illus" src="/images/bd-objetos.svg" alt="Tabla, consulta, formulario e informe con su función" />

<div class="info">Se llaman casi igual en Access y en LibreOffice Base. Hay dos objetos más (macros y módulos) para automatizar, pero en este curso no los tocamos.</div>

---
---

## El truco para no liarte

<div class="features-grid">
  <div class="feature-item">
    <span class="feature-icon">🗃️</span>
    <strong>La tabla guarda</strong>
  </div>
  <div class="feature-item">
    <span class="feature-icon">🔎</span>
    <strong>La consulta pregunta</strong>
  </div>
  <div class="feature-item">
    <span class="feature-icon">📝</span>
    <strong>El formulario introduce</strong>
  </div>
  <div class="feature-item">
    <span class="feature-icon">📄</span>
    <strong>El informe presenta</strong>
  </div>
</div>

<div class="success">En <strong>Listas de Microsoft</strong> todo se reduce a la tabla y a las vistas (filtros y agrupaciones guardados). No hay formularios ni informes.</div>

---
---

## La tabla, por dentro

<img class="illus" src="/images/bd-anatomia-tabla.svg" alt="Tabla de productos con la columna ID marcada como clave principal" />

<div class="credit">El nombre se puede repetir; el ID no. Por eso la clave principal es el ID.</div>

---
---

## ¿Y no me vale Excel?

| | Excel | Base de datos (Base / Access) |
| :--- | :--- | :--- |
| Para qué nace | Calcular y hacer gráficos | Guardar y relacionar datos |
| Varias listas | Copiar datos de aquí para allá | Tablas enlazadas por claves |
| Varias personas | Conflictos y copias | Registros bloqueados bien |
| Repetir un dato | Se repite en cada fila | Una vez, y se referencia |
| Preguntas complejas | Filtros y tablas dinámicas | Consultas y SQL |

<div class="warning">Regla práctica: si tu tabla cabe en una pantalla y solo sumas columnas, <strong>Excel</strong>. Si hay varias listas que se relacionan (clientes → ventas → productos), <strong>base de datos</strong>.</div>

---
class: compact-slide
---

## Manos al teclado: tu primera base de datos

<div class="two-cols">
<div class="left">

### 🖥️ LibreOffice Base (gratis)

<div class="step">
  <div class="step-number">1</div>
  <div class="step-content">Inicio → LibreOffice → Base.</div>
</div>
<div class="step">
  <div class="step-number">2</div>
  <div class="step-content">Crear una nueva base de datos → Siguiente.</div>
</div>
<div class="step">
  <div class="step-number">3</div>
  <div class="step-content">Guárdala como <code>2026-11-04_tienda.odb</code> en OneDrive.</div>
</div>
<div class="step">
  <div class="step-number">4</div>
  <div class="step-content">Mira el panel izquierdo: Tablas, Consultas, Formularios, Informes. Ese es el mapa.</div>
</div>

</div>
<div class="right">

### 🗄️ Access · ☁️ Listas

<div class="step">
  <div class="step-number">1</div>
  <div class="step-content"><strong>Access:</strong> Base de datos en blanco → guarda <code>.accdb</code> en OneDrive.</div>
</div>
<div class="step">
  <div class="step-number">2</div>
  <div class="step-content"><strong>Listas:</strong> office.com → Listas → Lista en blanco «Tienda».</div>
</div>
<div class="step">
  <div class="step-number">3</div>
  <div class="step-content">Columna <em>Texto de una línea</em> «Nombre» y columna <em>Moneda</em> «Precio».</div>
</div>
<div class="step">
  <div class="step-number">4</div>
  <div class="step-content">Pulsa <strong>+ Nuevo</strong> y añade tres productos. Ya tienes tu primera tabla.</div>
</div>

</div>
</div>

---
class: sparse-slide
---

## Guardar no es sincronizar

<div class="warning">Un archivo <code>.odb</code> o <code>.accdb</code> se guarda en OneDrive y se sincroniza, pero <strong>no se abre en el navegador</strong>: necesita el programa instalado.</div>

<div class="success">Las <strong>Listas</strong>, en cambio, viven en la nube: se editan desde cualquier navegador, sin instalar nada.</div>

---
class: sparse-slide
---

# 2 · Tablas
### Los cajones donde se guarda todo

---
class: sparse-slide
---

## La idea

<div class="key-idea">
  <div class="key-idea-text">Una tabla bien hecha es una tabla que <strong>no permite meter basura</strong>: cada campo tiene su tipo, su clave y sus reglas.</div>
</div>

---
---

## Dos vistas para la misma tabla

| Vista | Para qué sirve | En Access | En Base |
| :--- | :--- | :--- | :--- |
| Hoja de datos | Ver y escribir datos, como una cuadrícula | Doble clic en la tabla | Doble clic en la tabla |
| Diseño | Definir campos, tipos y clave | Clic derecho → Vista Diseño | Clic derecho → Editar |

<div class="info">Si no puedes cambiar el tipo de un campo, es que estás en la hoja de datos. Pasa al diseño.</div>

---
class: compact-slide
---

## Los tipos de datos que vas a usar

| Tipo | Para qué | Ejemplo | En LibreOffice Base |
| :--- | :--- | :--- | :--- |
| Texto corto | Hasta 255 caracteres | Nombre, DNI, teléfono, CP | Texto [VARCHAR] |
| Número | Cantidades y medidas | Stock, unidades | Número [INTEGER] |
| Moneda | Dinero | Precio, total | Número [DECIMAL] |
| Fecha y hora | Fechas | Fecha de venta | Fecha [DATE] |
| Autonumeración | Clave principal automática | ID 1, 2, 3… | Número + AutoValor: Sí |
| Sí/No | Verdadero o falso | Pagado, activo | Sí/No [BOOLEAN] |
| Calculado | Resultado de una fórmula | Total = Precio × Cantidad | Se calcula en la consulta |

<div class="warning">Elegir mal el tipo rompe los cálculos y las búsquedas. Es el error número uno de quien empieza.</div>

---
---

## Cuatro errores clásicos

<div class="comparison-grid">
  <div class="comparison-item bad">
    <strong>❌ Teléfono como Número</strong><br />
    El programa borra el 0 inicial y no admite espacios.
  </div>
  <div class="comparison-item good">
    <strong>✅ Teléfono como Texto</strong><br />
    Un teléfono no se suma: se guarda tal cual.
  </div>
  <div class="comparison-item bad">
    <strong>❌ Precio como Texto</strong><br />
    No puedes sumar ni ordenar bien.
  </div>
  <div class="comparison-item good">
    <strong>✅ Precio como Moneda</strong><br />
    Suma, ordena y muestra el símbolo €.
  </div>
</div>

<div class="warning">Y ojo con la clave: si pones <strong>Nombre</strong> como clave principal, dos clientes que se llamen igual rompen la tabla. Para eso está el ID.</div>

---
class: compact-slide
---

## Crear la tabla Clientes paso a paso

<div class="two-cols">
<div class="left">

<div class="step">
  <div class="step-number">1</div>
  <div class="step-content">Tablas → <strong>Crear tabla en vista de diseño</strong>.</div>
</div>
<div class="step">
  <div class="step-number">2</div>
  <div class="step-content">Escribe los campos y elige el tipo de cada uno.</div>
</div>
<div class="step">
  <div class="step-number">3</div>
  <div class="step-content">Selecciona <code>IDCliente</code> y pulsa la <strong>llave</strong> (clave principal).</div>
</div>
<div class="step">
  <div class="step-number">4</div>
  <div class="step-content">En <code>IDCliente</code>, abajo: <strong>AutoValor = Sí</strong>.</div>
</div>
<div class="step">
  <div class="step-number">5</div>
  <div class="step-content">Guarda como <strong>Clientes</strong> (Ctrl+G) y métete a escribir cinco registros.</div>
</div>

</div>
<div class="right">

| Campo | Tipo | Propiedad clave |
| :--- | :--- | :--- |
| IDCliente | Autonumeración | Clave principal |
| Nombre | Texto (50) | Requerido = Sí |
| Apellidos | Texto (80) | — |
| Telefono | Texto (15) | — |
| Email | Texto (60) | Índice sin duplicados |
| Ciudad | Texto (40) | Valor predet. Valencia |
| FechaAlta | Fecha | dd/mm/aaaa |
| Activo | Sí/No | Valor predet. Sí |

</div>
</div>

---
class: compact-slide
---

## Propiedades de campo que más te sirven

| Propiedad | Qué hace | Ejemplo |
| :--- | :--- | :--- |
| Tamaño del campo | Limita los caracteres | Teléfono: 15 |
| Formato | Cómo se muestra | Fecha dd/mm/aaaa, moneda € |
| Máscara de entrada | Obliga a un patrón | DNI 00000000-A |
| Valor predeterminado | Se rellena solo al crear | Ciudad = Valencia |
| Regla de validación | Condición que debe cumplir | Stock >= 0 |
| Texto de validación | Mensaje si no la cumple | «El stock no puede ser negativo» |
| Requerido | No admite vacío | Nombre = Sí |
| Indexado | Acelera búsquedas; puede prohibir duplicados | Email sin duplicados |

<div class="success">Prueba tú: pon <code>>=0</code> en Stock y luego intenta guardar <strong>-5</strong>. Debe negarse.</div>

---
---

## Relaciones: unir tablas sin repetir datos

<img class="illus" src="/images/bd-relacion-1n.svg" alt="Relación uno a muchos entre Clientes y Ventas" />

<div class="credit">Si copiaras el nombre y el teléfono en cada venta, un cambio de teléfono habría que hacerlo en 200 sitios.</div>

---
---

## Integridad referencial

<div class="comparison-grid">
  <div class="comparison-item bad">
    <strong>Sin integridad</strong><br />
    Puedes crear una venta de un cliente que no existe. Es una <em>venta huérfana</em>: el informe la cuenta y nadie sabe de quién es.
  </div>
  <div class="comparison-item good">
    <strong>Con integridad</strong><br />
    El programa exige que el cliente exista antes de dejar guardar la venta. Y si intentas borrar un cliente con ventas, te avisa.
  </div>
</div>

<div class="info">En Access: marca <strong>Exigir integridad referencial</strong> en la relación. En Base: <strong>Herramientas → Relaciones</strong>. En Listas no existe: lo tienes que vigilar tú.</div>

---
---

## Muchos a muchos: la tabla intermedia

<img class="illus" src="/images/bd-nm-intermedia.svg" alt="Ventas, DetalleVenta y Productos: tabla intermedia para resolver el N:M" />

---
---

## Preguntas rápidas

<div class="question-card">
  <span class="question-icon">1</span>
  ¿En qué vista se cambia el tipo de dato de un campo?
</div>
<div class="question-card">
  <span class="question-icon">2</span>
  ¿Por qué el teléfono se guarda como texto y no como número?
</div>
<div class="question-card">
  <span class="question-icon">3</span>
  ¿Qué es una clave externa y en qué tabla va?
</div>
<div class="question-card">
  <span class="question-icon">4</span>
  ¿Para qué sirve la integridad referencial?
</div>

<!--
1. En el diseño de la tabla (Vista Diseño en Access / clic derecho → Editar en Base).
2. Porque un teléfono no se calcula y puede llevar espacios, guiones o un 0 delante que un número perdería.
3. Un campo que apunta a la clave principal de otra tabla; va en la tabla del lado «muchos» (por ejemplo IDCliente en Ventas).
4. Para que no existan ventas de clientes inexistentes y los datos no queden descoordinados.
-->

---
class: sparse-slide
---

# 3 · Datos e información
### De un número suelto a una decisión

---
---

## Dato, información y conocimiento

<img class="illus" src="/images/bd-dato-informacion.svg" alt="Escalera: dato, información y conocimiento" />

<div class="info">El ordenador no sabe de comercio; tú sí. La base de datos solo te quita el trabajo de buscar.</div>

---
---

## Un dato de calidad, ¿qué tiene?

| Característica | Significa | Ejemplo malo |
| :--- | :--- | :--- |
| 🧩 **Completa** | No le falta nada importante | Cliente sin teléfono ni email |
| 🎯 **Exacta** | Refleja la realidad | Precio 12 € cuando cuesta 12,50 € |
| 🕒 **Actualizada** | No se ha quedado vieja | Dirección de hace tres mudanzas |
| 🔗 **Coherente** | No se contradice | Fecha de alta 2030 en un cliente de 2026 |
| 1️⃣ **Única** | No está duplicada | «Ana Pérez» y «ANA PEREZ» como dos clientes |

<div class="warning">Basura entra, basura sale. Si los datos de entrada están mal, el informe más bonito del mundo está mal.</div>

---
class: compact-slide
---

## Cómo se protege un dato al introducirlo

| Herramienta | Qué evita | Ejemplo |
| :--- | :--- | :--- |
| Requerido | Campos vacíos | Nombre obligatorio |
| Regla de validación | Valores imposibles | Precio >= 0 |
| Texto de validación | Que no se sepa por qué falla | «El precio no puede ser negativo» |
| Máscara de entrada | Formatos raros | DNI 00000000-A |
| Lista de valores | Erratas al escribir | Ciudad: Valencia / Castellón / Alicante |
| Valor predeterminado | Rellenar lo habitual | Fecha = hoy, Activo = Sí |
| Índice sin duplicados | Dos registros iguales | Email único por cliente |

<div class="info">Todas estas reglas se ponen en el <strong>diseño</strong> de la tabla, no en la hoja de datos.</div>

---
class: compact-slide
---

## La lista de valores: nadie escribe «pagaod»

<div class="two-cols">
<div class="left">

<div class="step">
  <div class="step-number">1</div>
  <div class="step-content"><strong>Access:</strong> tipo <em>Asistente para búsqueda</em> → «Escribiré los valores que quiero».</div>
</div>
<div class="step">
  <div class="step-number">2</div>
  <div class="step-content">Escribe: Pendiente, Pagado, Enviado, Cancelado.</div>
</div>
<div class="step">
  <div class="step-number">3</div>
  <div class="step-content"><strong>Base:</strong> condición de validación <code>IN ('Pendiente','Pagado','Enviado','Cancelado')</code>.</div>
</div>
<div class="step">
  <div class="step-number">4</div>
  <div class="step-content"><strong>Listas:</strong> columna de tipo <em>Opción</em> y marca que sea obligatoria.</div>
</div>

</div>
<div class="right">

<div class="success"><strong>Ventaja:</strong> nadie escribirá «pagaod» ni «PAGADO».</div>

<div class="warning"><strong>Desventaja:</strong> si un día necesitas un estado nuevo, hay que volver a Diseño.</div>

Para estados de un pedido, merece la pena.

</div>
</div>

---
class: compact-slide
---

## Formularios e informes

<div class="two-cols">
<div class="left">

### 📝 El formulario introduce

Una pantalla amable con las casillas de **un solo registro**, en vez de toda la tabla.

- Access: Crear → Formulario.
- Base: Formularios → Asistente.
- Puedes poner un desplegable en Ciudad, un botón «Nuevo registro» y ocultar el ID.

En Listas no hay formularios: se rellena el formulario de la propia lista.

</div>
<div class="right">

### 📄 El informe presenta

La versión «bonita» de una consulta: título, agrupaciones, subtotales y totales.

```text
INFORME DE VENTAS — NOVIEMBRE 2026

Ana Pérez
  04/11  Camiseta azul   2   24,00 €
  18/11  Gorra negra     1    9,00 €
  Subtotal Ana Pérez        33,00 €

Luis Gómez
  07/11  Camiseta roja   1   12,00 €

TOTAL NOVIEMBRE             45,00 €
```

</div>
</div>

---
class: compact-slide
---

## Datos personales: la parte seria

| Principio | En la práctica de un comercio |
| :--- | :--- |
| Finalidad | Pides datos para algo concreto (enviar el pedido), no «por si acaso» |
| Minimización | Pides los datos justos: si no necesitas la fecha de nacimiento, no la pidas |
| Exactitud | Los datos deben estar correctos y actualizados |
| Seguridad | Contraseñas, permisos y copias de seguridad |
| Conservación limitada | No guardas datos eternamente |
| Derechos | El cliente puede pedir ver, corregir o borrar sus datos |

<div class="warning">Esto no es teoría: es el <strong>RGPD</strong> (Europa) y la <strong>LOPDGDD</strong> (España). Una base de datos con nombres y teléfonos ya es datos personales.</div>

---
---

## Datos sensibles: la huella

<img class="illus" src="/images/bd-rgpd-biometria.svg" alt="Escudo con huella dactilar y requisitos del RGPD" />

<div class="warning">La salud, la religión, la ideología, la orientación sexual y los datos biométricos tienen <strong>protección especial</strong>. Para tratarlos hace falta consentimiento explícito y una razón muy justa.</div>

---
class: sparse-slide
---

# 4 · Las consultas
### Preguntar y que te respondan

---
class: compact-slide
---

## La consulta de selección

Selecciona registros y campos, **no modifica nada**.

```text
┌──────────────────────────────────────────────┐
│  Productos   Ventas          ← tablas        │
├──────────────────────────────────────────────┤
│ Campo:     Nombre   Precio   Stock           │
│ Tabla:     Productos Productos Productos     │
│ Orden:     Ascendente                        │
│ Mostrar:   ☑        ☑        ☑               │
│ Criterios:                   <10             │
│ o:                                           │
└──────────────────────────────────────────────┘
```

<div class="info"><strong>Campo</strong>: lo que quieres ver. <strong>Orden</strong>: ascendente o descendente. <strong>Mostrar</strong>: si la columna sale o solo filtra. <strong>Criterios</strong>: la condición.</div>

---
class: compact-slide
---

## Criterios: el diccionario del filtro

| Quiero… | Access | LibreOffice Base |
| :--- | :--- | :--- |
| Los de Valencia | "Valencia" | 'Valencia' |
| Precio mayor que 10 | >10 | >10 |
| Precio entre 5 y 15 | Entre 5 Y 15 | BETWEEN 5 AND 15 |
| Todo menos gorras | <>"Gorra negra" | <>'Gorra negra' |
| Nombres que empiezan por A | Como "A*" | LIKE 'A%' |
| Que contienen «camiseta» | Como "*camiseta*" | LIKE '%camiseta%' |
| Los que no tienen teléfono | Es nulo | IS NULL |
| Fechas de noviembre | Entre #01/11/2026# Y #30/11/2026# | BETWEEN DATE '2026-11-01' AND DATE '2026-11-30' |

<div class="warning">Los símbolos cambian de un programa a otro: comillas dobles y <code>*</code> en Access; comillas simples y <code>%</code> en Base. Si copias un criterio y falla, mira primero esto.</div>

---
---

## Y y O: la diferencia que suspende

<div class="comparison-grid">
  <div class="comparison-item good">
    <strong>Y → misma fila</strong><br />
    Debe cumplir <em>todo</em>.<br /><br />
    Ciudad = "Valencia" <strong>Y</strong> Activo = Sí<br />
    → solo valencianos activos.
  </div>
  <div class="comparison-item bad">
    <strong>O → filas distintas</strong><br />
    Basta con cumplir <em>una</em>.<br /><br />
    Fila 1: Ciudad = "Valencia"<br />
    Fila <em>o</em>: Ciudad = "Alicante"<br />
    → valencianos o alicantinos.
  </div>
</div>

<div class="key-idea">
  <div class="key-idea-text">Regla de oro: <strong>misma fila = más restrictivo (Y)</strong>; <strong>filas distintas = más permisivo (O)</strong>.</div>
</div>

---
---

## Campos calculados

<div class="two-cols">
<div class="left">

### Access

```text
Importe: [Cantidad] * [Precio]
ConIVA: [Precio] * 1,21
NombreCompleto: [Nombre] & " " & [Apellidos]
```

</div>
<div class="right">

### LibreOffice Base

```text
"Cantidad" * "Precio" AS "Importe"
"Precio" * 1.21 AS "ConIVA"
"Nombre" || ' ' || "Apellidos" AS "NombreCompleto"
```

</div>
</div>

<div class="info">Lo de la izquierda es el <strong>nombre de la columna</strong>. Los campos van entre corchetes en Access y entre comillas dobles en Base. El <code>&</code> (Access) y el <code>||</code> (Base) unen textos.</div>

---
class: compact-slide
---

## Totales, parámetros y acción

<div class="two-cols">
<div class="left">

### Totales

Access: botón **Σ** → aparece *Agrupar por*.
Base: botón **Función** → Group, Sum, Count…

| Ciudad | SumaDeImporte |
| :--- | :--- |
| Alicante | 340,00 € |
| Castellón | 125,50 € |
| Valencia | 890,00 € |

</div>
<div class="right">

### Parámetros

En el criterio escribes una pregunta:

- Access: `[Escribe la ciudad:]`
- Base: `:ciudad`

Al abrirla, el programa te pide el valor. Es la base de los buscadores de los formularios.

</div>
</div>

<div class="warning">Las <strong>consultas de acción</strong> (actualizar, anexar, eliminar, crear tabla) cambian datos y <strong>no tienen deshacer</strong>: haz copia y compruébalas antes con una consulta de selección.</div>

---
---

## Mirar el SQL: lo que la cuadrícula genera

```sql
SELECT Productos.Nombre, Productos.Precio, Productos.Stock
FROM Productos
WHERE Productos.Stock < 10
ORDER BY Productos.Precio DESC;
```

<div class="step">
  <div class="step-number">1</div>
  <div class="step-content"><code>SELECT</code> → qué columnas quiero.</div>
</div>
<div class="step">
  <div class="step-number">2</div>
  <div class="step-content"><code>FROM</code> → de qué tabla.</div>
</div>
<div class="step">
  <div class="step-number">3</div>
  <div class="step-content"><code>WHERE</code> → con qué condición.</div>
</div>
<div class="step">
  <div class="step-number">4</div>
  <div class="step-content"><code>ORDER BY</code> → cómo lo ordeno (<code>DESC</code> = de mayor a menor).</div>
</div>

---
class: compact-slide
---

## Practica: cinco consultas

| Consulta | Pregunta |
| :--- | :--- |
| 1 · Stock bajo | Productos con stock menor que 10, ordenados de menor a mayor. |
| 2 · Solo accesorios | Productos de la categoría Accesorios que cuesten menos de 10 €. |
| 3 · Ventas de Valencia | Ventas hechas en Valencia, de la más reciente a la más antigua. |
| 4 · Total por ciudad | Suma de importes agrupada por ciudad. |
| 5 · Precio con IVA | Todos los productos con una columna calculada PVP (precio × 1,21). |

<div class="success"><strong>Resultados:</strong> 1 → gorra blanca, sudadera gris, camiseta roja · 2 → gorra negra y gorra blanca · 3 → 21/11, 12/11, 04/11 · 4 → Valencia 131,70 €, Alicante 9,00 €, Castellón 12,00 € · 5 → 14,52 / 14,52 / 10,89 / 10,89 / 36,18 €.</div>

---
class: sparse-slide
---

# Los dos retos
### Como en una empresa de verdad

---
---

## Reto 1 · Gimnasio con huella

<div class="two-cols">
<div class="left">

<div class="media-banner">
  <img src="/images/stock-gimnasio.jpg" alt="Sala de un gimnasio con cintas de correr" />
</div>
<p class="credit">Foto de stock: Unsplash</p>

</div>
<div class="right">

**De:** Dirección de FitZone Valencia
**Asunto:** Control de accesos con huella dactilar

Queremos que los socios entren solos, sin recepcionista por la noche. Necesitamos saber **quién entra, cuándo y por qué puerta**, detectar socios que han dejado de venir y pasar lista de morosos.

Y la huella es un dato delicado: el sistema tiene que ser legal desde el primer día.

</div>
</div>

---
class: compact-slide
---

## Reto 1 · El modelo: tres tablas

<div class="step">
  <div class="step-number">1</div>
  <div class="step-content"><strong>Socios</strong> — IDSocio (clave), Nombre, Apellidos, DNI (único), Email (único), CuotaPagada, <strong>ConsentimientoBiometrico</strong> y su fecha.</div>
</div>
<div class="step">
  <div class="step-number">2</div>
  <div class="step-content"><strong>Huellas</strong> — IDHuella (clave), IDSocio (clave externa), Dedo, Plantilla cifrada, FechaRegistro.</div>
</div>
<div class="step">
  <div class="step-number">3</div>
  <div class="step-content"><strong>Accesos</strong> — IDAcceso (clave), IDSocio (clave externa), FechaHora, Puerta, Resultado (Permitido / Denegado).</div>
</div>

<div class="info">Fíjate: en <strong>Accesos</strong> no se guarda el nombre del socio, solo su IDSocio. Si cambia de nombre, se corrige en un único sitio.</div>

<div class="warning">Consultas que te piden: accesos de hoy · socios sin venir desde hace 30 días · accesos por puerta · cuotas pendientes · intentos denegados.</div>

---
---

## Reto 2 · La librería El Lápiz Feliz

<div class="two-cols">
<div class="left">

<div class="media-banner">
  <img src="/images/stock-libros.jpg" alt="Estanterías llenas de libros en una librería" />
</div>
<p class="credit">Foto de stock: Unsplash</p>

</div>
<div class="right">

**De:** Carmen, dueña de la librería
**Asunto:** Dejar el cuaderno y pasar al ordenador

«Llevo 20 años apuntando las ventas en un cuaderno y ya no me aclaro. Quiero saber qué libros se venden más, qué me queda en el almacén y quiénes son mis mejores clientes. Y hacer facturas sin copiar el mismo nombre cien veces.»

</div>
</div>

---
class: compact-slide
---

## Reto 2 · Seis tablas relacionadas

| Tabla | Campos principales |
| :--- | :--- |
| **Autores** | IDAutor (auto), Nombre, Nacionalidad |
| **Editoriales** | IDEditorial (auto), Nombre, Pais |
| **Libros** | IDLibro (auto), Titulo, IDAutor, IDEditorial, ISBN (único), Precio, Stock, Genero |
| **Clientes** | IDCliente (auto), Nombre, Apellidos, Email (único), Telefono, Ciudad, FechaAlta |
| **Ventas** | IDVenta (auto), IDCliente, Fecha, FormaPago |
| **DetalleVenta** | IDDetalle (auto), IDVenta, IDLibro, Cantidad, PrecioUnitario |

<div class="info"><strong>DetalleVenta</strong> resuelve el muchos-a-muchos y guarda el <strong>precio del día de la venta</strong>: si mañana sube el precio del libro, la factura de ayer no cambia.</div>

---
class: compact-slide
---

## Las cinco consultas del reto

| Consulta | Qué debe devolver |
| :--- | :--- |
| LibrosStockBajo | Título, autor y stock de los libros con menos de 5 unidades |
| LibrosMasVendidos | Título y unidades vendidas, de más a menos |
| VentasPorMes | Mes, número de ventas e importe total |
| MejoresClientes | Cliente y gasto total, de mayor a menor |
| VentasPorGenero | Género y unidades vendidas |

<div class="warning">Y no lo olvides: <strong>copia de seguridad</strong> en OneDrive, porque un archivo en el Escritorio del aula desaparece en junio.</div>

---
---

## Autoevaluación: ¿lo sabrías explicar sin mirar?

<div class="two-cols">
<div class="left">

- Qué es una base de datos y qué la diferencia de Excel.
- Tabla, registro, campo y clave principal.
- Los tipos de datos de un comercio.
- Una relación 1:N con integridad referencial.

</div>
<div class="right">

- Qué es un dato de calidad y cómo se protege.
- Cómo se hace una consulta con criterios y totales.
- Qué es un dato biométrico y qué exige el RGPD.

<div class="success">Si marcas seis o más, estás listo para la Unidad 2: OneDrive y Outlook.</div>

</div>
</div>

---
layout: closing
---
