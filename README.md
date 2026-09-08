# Prompts RCI — Dirección Jurídica Arturo Calle

Herramienta de apoyo para la capacitación en escritura de prompts bajo la
metodología **Rol · Contexto · Instrucción**, adaptada al trabajo del área
jurídica de Arturo Calle.

**Publicado en:** https://next-leap-s-a-s.github.io/prompts-rci-arturocalle/

## Qué contiene

- **Biblioteca** — 36 prompts listos para usar, 9 por cada una de las 4 áreas
  de la Dirección Jurídica: **Laboral**, **Contratos**, **Vigilancia en
  propiedad intelectual** y **Corporativo** (societario, cumplimiento, datos
  personales y consumidor). Los campos entre corchetes son editables en la
  propia página; al copiar se copia el texto ya editado. Cada prompt trae el
  "antes" (la versión vaga), por qué falla y un tip.
- **Laboratorio** — constructor con medidor de calidad en vivo sobre 8
  criterios, más un detector de datos personales y de identificadores de
  expediente (cédulas, NIT, radicados, matrículas) antes de copiar.
- **Ejercicio** — clasificación de fragmentos en Rol / Contexto / Instrucción,
  con tres rondas y temporizador para facilitación en sala.

## Cómo está construido

Un único archivo `index.html` **autocontenido**: tipografías (Inter, IBM Plex
Mono) y logo van incrustados en base64; la foto del hero tambien va incrustada. No hace
ninguna petición externa, así que funciona sin conexión.

El archivo es **ASCII puro**: las tildes van como entidades HTML y como escapes
`\uXXXX` en el JavaScript, de modo que se ve correctamente sin importar la
codificación con la que el navegador lo sirva.

### Editar el contenido

El `index.html` se genera desde `src/`:

```
src/
  template.html          marcado, estilos y logica (UTF-8, legible)
  prompts-laboral.js     9 prompts del area laboral
  prompts-contratos.js   9 prompts de contratos (incluye arrendamientos y locales)
  prompts-vigilancia.js  9 prompts de vigilancia en propiedad intelectual
  prompts-corporativo.js 9 prompts corporativos
  rondas.js              rondas del ejercicio
  assets/                tipografias .woff2 y logo
  build.py               ensambla y convierte a ASCII
```

Edita los `.js` o la plantilla con tildes normales y corre:

```
python3 src/build.py
```

Cada prompt es un objeto `{a, t, r, c, i, mal, por, tip}`: área, título, rol,
contexto, instrucción, prompt "antes", por qué falla y tip. Los marcadores
editables se escriben entre corchetes: `[plazo]`.

## Agentes con Snowflake Cortex Agents

Además del `index.html` de prompts, el repo tiene una segunda página:
`agentes-cortex-arturocalle.html`, publicada en
https://next-leap-s-a-s.github.io/prompts-rci-arturocalle/agentes-cortex-arturocalle.html

Enseña a armar un agente de IA en **Snowflake Cortex Agents**, con el mismo
marco Rol · Contexto · Instrucción, y ejemplos de instrucciones para las
4 áreas de la Dirección Jurídica (Laboral, Contratos, Vigilancia en
Propiedad Intelectual, Corporativo). Mismo formato autocontenido, con la
foto de fachada y el logo de `src/assets`.

## Manejo de información

Los prompts están diseñados para trabajar con información anonimizada. Antes
de pegar contenido en una herramienta de IA hay que reemplazar nombres,
cédulas, NIT, números de radicado y datos de contacto por marcadores
genéricos; no pegar documentos sujetos a reserva o secreto profesional, y usar
únicamente las herramientas aprobadas por la compañía. La salida del modelo
es un borrador: el concepto jurídico y la decisión siguen siendo del abogado
responsable.

---

Next Leap S.A.S. · Arturo Calle — Dirección Jurídica
