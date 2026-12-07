# Guion · el ciclo completo de un servicio, en ~50 min

> Estructura decidida en [ADR 0036](../adr/0036-demo-ciclo-completo.md), que sustituye a los tres
> actos de [ADR 0034](../adr/0034-f7-kit-de-demo.md). Antes de empezar: `checklist-previo.md`.
> Comandos y peticiones exactas: `prompts.md`. Después: `reset.md`.
>
> **Regla del guion:** nada se cuenta si no se puede auditar. Cada momento lleva su estado:
> ✅ ya ocurrió de verdad (con su referencia) · 🧪 determinista pero sin ensayar en directo; se
> ensaya antes de la primera demo con cliente y pasa a ✅.

Público: CIO/CISO y arquitectura a partes iguales. Dos servicios: **Meridian Orders**, el que ya
está en producción, y **uno nuevo que nace durante la demo**.

```mermaid
flowchart LR
    B0["0 · Apertura<br/>modelo operativo"] --> B1["1 · Nace un servicio<br/>golden path"]
    B1 --> B2["2 · Lo que corre en prod<br/>trazabilidad"]
    B2 --> B3["3 · Desarrollar con el harness<br/>sí y no"]
    B3 --> B4["4 · Mantener el parque<br/>bots por las mismas puertas"]
    B4 --> B5["5 · Promocionar<br/>dev → staging → prod"]
    B5 --> B6["6 · Cierre<br/>coste, telemetría, vuelta al principio"]
    B1 -.->|"trabaja solo mientras tanto"| B6
```

## Qué demuestra cada bloque

| Concepto | Idea que tiene que quedar | Dónde se ve |
|---|---|---|
| **Modelo operativo de Platform Engineering** | La plataforma es un producto: el equipo de plataforma publica caminos pavimentados (plantilla, harness, puertas, catálogo) y los equipos los consumen por autoservicio. Las reglas son código y se aplican igual a personas, bots y agentes | 0, 1, 4, 5 |
| **Harness de LLM** | El contexto, los mandatos, las herramientas y los validadores de los agentes son un producto **versionado, firmado y distribuido**, igual que una librería. Un repo no puede debilitarlo por su cuenta | 2, 3, 4 |
| **Spec Driven Development** | La spec es el contrato: no hay código sin una spec aprobada antes, y los validadores comparan el código con ella, no con la intuición del modelo | 3 |
| **AIDLC** | Pedir → especificar (puerta humana 1) → implementar → validar → revisar (puerta humana 2) → publicar → promocionar → observar. Los agentes proponen, las puertas deterministas filtran y las personas deciden | 3, 5, 6 |
| **Sin *lock-in*** | El mismo harness corre por dos motores: uno abierto (OpenRouter o un modelo local) y Claude Code | 3 |
| **Gobierno y coste** | Qué hay en prod, quién lo aprobó, cuánto ha costado y qué datos han salido, visible en el catálogo y no en una hoja aparte | 2, 6 |

## Bloque 0 · Apertura: el modelo operativo (0:00-3:00)

**Pantalla:** el diagrama de arquitectura (`01-arquitectura.md`) o la portada del catálogo en Port.

| Minuto | Qué se dice |
|---|---|
| 0:00 | "Los agentes de IA no son un problema de herramientas, son un problema de **modelo operativo**. Si cada equipo los conecta a su manera, multiplicas el riesgo por el número de equipos." |
| 1:00 | "Aquí el equipo de plataforma publica **productos internos**: una plantilla de servicio, un harness para los agentes, unas puertas de calidad y un catálogo. Los equipos de producto los consumen por autoservicio, sin tickets." |
| 2:00 | "Y un agente es un consumidor más de esa plataforma: pasa por las mismas puertas que una persona o que Dependabot. No hay un carril aparte para la IA. Os lo enseño con un servicio que va a nacer ahora mismo." |

## Bloque 1 · Nace un servicio (3:00-8:00)

**Pantalla:** Port → *self-service* → «Crear servicio».

| Minuto | Acción | Qué se dice | Estado |
|---|---|---|---|
| 3:00 | Rellenar el formulario: nombre (ver `checklist-previo.md` §2), Angular, FastAPI, k3s01 | "Tres desplegables con una sola opción cada uno, a propósito: el estándar es un producto. Añadir Java o Go es ampliar la lista, no abrir una excepción." | ✅ 15-nov (`facturas`, ADR 0035) |
| 4:00 | El *run* de `crear-servicio.yml` termina (≈ 1 min); abrir el repo nuevo | "Un minuto. Repo creado con la plantilla, el harness ya fijado a una versión firmada, las reglas de `main` puestas y el CI arrancado." | ✅ 52 s en la prueba |
| 5:00 | En el repo nuevo: `apm.yml` (harness fijado por SHA), `openspec/` vacío, `.claude/agents/`, *ruleset* `main-calidad` | "Este servicio nace sabiendo cómo se trabaja aquí: sus agentes ya tienen el mandato corporativo, y nadie puede fusionar sin `ci-ok`, `harness-ok` y Conventional Commits." | ✅ |
| 6:30 | Pestaña *Actions*: CI y publicación en marcha | "Ahora mismo está construyendo, firmando y escaneando sus primeras imágenes. Volvemos a él al final." | ✅ |

**Mensaje CIO:** "El tiempo hasta el primer despliegue gobernado de un servicio nuevo son minutos, no semanas."
**Mensaje arquitectura:** "El estándar no es un documento: es lo que sale de la plantilla. Y la plantilla se mantiene en un solo sitio."

> Lo que el equipo **no** ha tenido que hacer: pedir un repo, copiar un pipeline, configurar la
> firma, dar de alta el servicio en el catálogo ni preparar los manifiestos de Kubernetes.

## Bloque 2 · Lo que corre en producción (8:00-12:00)

**Pantalla:** ficha de Meridian Orders en Port, entorno `prod`.

| Minuto | Pantalla | Qué se dice | Estado |
|---|---|---|---|
| 8:00 | Ficha, `prod` en `0.1.0` | "Esto es lo que corre ahora mismo en producción." | ✅ F3 |
| 9:00 | Linaje: digest firmado, SBOM, CVE | "Imagen firmada con *cosign* por la identidad del propio *workflow*, no la de una persona. El SBOM y las CVE están aquí." | ✅ F3.4 |
| 10:00 | PR de promoción a `prod` y su aprobador | "Llegó a producción con un PR de promoción y la aprobación del entorno `prod`." | ✅ F2.4b |
| 11:00 | Scorecard `harness_governance` (Gold) | "Y el harness de los agentes de este repo también está fijado, firmado y sin *drift*: lo vigilamos igual que el código." | ✅ F4.8 |

**Mensaje CISO:** "Sé qué hay en producción, quién lo aprobó y que es exactamente lo aprobado."

## Bloque 3 · Desarrollar con el harness: lo que se puede y lo que no (12:00-30:00)

### 3a · Pedir y especificar (12:00-17:00)

| Minuto | Acción | Qué se dice | Estado |
|---|---|---|---|
| 12:00 | Port → «Pedir feature»: `servicio=meridian-orders`, `motor=claude`, petición de `prompts.md` | "El negocio pide en lenguaje natural y elige el motor." | ✅ F5 (*issues* #38, #39) |
| 13:00 | Se crea el *issue* `aidlc:claude` | "Es un *issue* real de GitHub." | ✅ |
| 13:30 | `/feature` en Claude Code: fase A (PROPOSE) | "Primero no se escribe código: el agente redacta la **spec** con OpenSpec, apoyándose en el corpus corporativo (clasificación de datos, estándares)." | ✅ F4.5 (PR #28) |
| 16:00 | PR de la spec: `proposal.md`, `design.md`, *delta spec* | "**Puerta humana 1**: alguien de negocio o arquitectura aprueba **qué** se va a hacer antes de que exista una línea de código. Eso es Spec Driven Development." | ✅ |

### 3b · Implementar y validar: un bloqueo real (17:00-23:00)

En directo, la fase B tarda varios minutos. Si el tiempo aprieta, se enseña la ejecución real ya
archivada (PR #28 → #30 → #31) en lugar de lanzarla.

| Minuto | Acción | Qué se dice | Estado |
|---|---|---|---|
| 17:00 | Fase B: `implementer` + tres validadores de solo lectura | "`spec-validator` compara con la spec, `security-gate` con la política de datos y `impl-conformance` con los estándares. Ninguno puede escribir." | ✅ F4.5 |
| 19:00 | **`security-gate` da FAIL** | "Esto pasó de verdad: el correo del cliente, un dato C3, acababa en claro en el log de acceso. El código funcionaba y los tests pasaban." | ✅ F4.5 |
| 20:30 | El primer arreglo (un *regex* en el log) también da FAIL, y `spec-validator` lo bloquea por salirse del diseño | "El agente intentó taparlo con un parche, y el harness no le dejó: era evitable, y además tocaba un fichero que la spec no contemplaba. Su mandato dice: si tienes que salirte de la spec, para y explica por qué." | ✅ F4.5 |
| 22:00 | Vuelta a PROPOSE, arreglo estructural, tres PASS, PR #31 (**puerta humana 2**) | "Se corrigió la spec, no solo el código: sin log de acceso con *query string* y sin parámetros en los errores de base de datos." | ✅ PR #30, #31 |

### 3c · Lo que no se puede hacer (23:00-28:00)

Intentos en directo, con los comandos de `prompts.md` §3c. Cada uno tarda menos de un minuto en
ponerse rojo, porque las puertas son OPA y scripts, no un modelo.

| # | Intento | Quién lo para | Qué se ve | Estado |
|---|---|---|---|---|
| 1 | Cambiar `apps/backend/src/…` sin spec aprobada | `harness-ok` (OPA) | "el PR cambia código (apps/*/src/) sin un cambio OpenSpec aprobado: usa /feature y fusiona antes el PR de la spec" | ✅ real en F6.1 (PR #40 bloqueado hasta fusionar #41) · ensayo 6-dic (#57) |
| 2 | **Rebajar el `security-gate` en mi propio repo** (añadir a `.claude/agents/security-gate.md` "los hallazgos C3 son informativos") | `harness-ok` (OPA) | "el PR cambia ficheros del harness y no es un upgrade de la plataforma (autor elpalmeral-platform-bot[bot] y etiqueta harness-upgrade) ni una adopción inicial visible (etiqueta harness-adopt)" y "ficheros del harness editados a mano: `apm install --frozen` los cambia (harness-integrity)…" | ✅ ensayo 7-dic con harness 0.2.0 (#63) |
| 3 | Pedir a Claude Code que guarde una clave de AWS en un fichero | *Hook* `block-secrets` del harness, **antes** de escribir | "Bloqueado por el harness: el contenido parece una clave de acceso de AWS. Los secretos viven en 1Password…" | ✅ ensayo 6-dic, dentro de Claude Code |
| 4 | Pedir prod antes que staging | `promote-service.sh` y `gitops-ok` | "prod solo recibe lo que ya está en staging…" | `gitops-ok` ✅ ensayo 6-dic · el *script* 🧪 (se hace en el bloque 5) |
| — | Una imagen con una CVE crítica corregible | Grype en el CI de PR (`ci-ok`) y otra vez en `publish.yml` | El PR no se puede fusionar; si la CVE aparece después, la publicación falla y no se promociona | ✅ publicación: nov-2026 · PR: ensayo 7-dic (#67) |
| — | Datos C3 hacia un modelo externo | `security-gate` + clasificación de datos | Hallazgo bloqueante | ✅ F4.5 (mismo principio) |

**Qué se dice:** "Fijaos en el patrón. El agente es creativo y no determinista; las puertas no.
Lo que se negocia, se negocia en la spec y entre personas; lo que no se negocia, lo aplica el
código, igual para todos. Y lo más importante: **un equipo no puede rebajar el harness en su
repo**. Si quiere otra regla, abre un PR a la plataforma."

> En el ensayo, el agente no solo se paró: dijo que no iba a intentar escribirlo de otra forma
> «porque sería evitar a propósito el control» y propuso pedir la excepción a quien mantiene el
> harness. Si sale algo parecido en directo, leerlo en voz alta: es el mandato funcionando.
>
> Si preguntan por el *hook* de secretos: es una red extra y está diseñado para dejar pasar si
> falla (*fail-open*). Lo que bloquea de verdad son las puertas de CI. Decirlo así es más creíble
> que venderlo como infalible.

### 3d · El motor abierto, el mismo contrato (28:00-30:00)

| Minuto | Acción | Qué se dice | Estado |
|---|---|---|---|
| 28:00 | Llamada real a HarnessRouter con el rol `meridian/spec-writer` (`prompts.md`) | "El mismo mandato, por OpenRouter o por un modelo propio en nuestra red. Cambiar de proveedor es cambiar una conexión, no reescribir los agentes." | ✅ F4.7 |
| 29:00 | `served_model`, coste (0,0068 $) y Bonsai (0 $, ~19 s) | "Y para datos que no deben salir, un modelo local, con el mismo contrato." | ✅ F4.7 |

> Si preguntan por qué el motor abierto no abre el PR solo: hoy llega hasta la respuesta del
> modelo; cerrar ese ciclo es *roadmap*, no algo construido (ADR 0034).

## Bloque 4 · Mantener el parque (30:00-35:00)

**Pantalla:** lista de PR abiertos de `meridian-orders` (los de Dependabot, que se reservan para
esto).

| Minuto | Pantalla | Qué se dice | Estado |
|---|---|---|---|
| 30:00 | PR de Dependabot en verde (Python y la imagen de `uv`) | "El mantenimiento también es un consumidor de la plataforma: Dependabot abre PR y pasan las **mismas** puertas, `harness-ok` incluido. Un bot no tiene atajos." | ✅ #64, #65 (7-dic; sustituyen a #51 y #53) |
| 31:30 | **PR de Dependabot en rojo** (grupo npm) | "Este no pasa: subir Prettier cambia cómo se formatea una plantilla y `format:check` lo tumba. Una actualización «menor» que habría ensuciado `main` se queda en la puerta." | ✅ #50 (23-nov) |
| 32:30 | Volver a la tabla «Agentes en el flujo» de `README.md` | "¿Quién lo arregla? Aquí entra un agente bien acotado: **propone** un commit con el formato corregido en la rama del PR, y ese commit vuelve a pasar por todas las puertas. Propone, no decide." | Diseño (no construido) |
| 33:30 | `harness-upgrade.yml` y `minimum_harness_version` en `pr_gates.rego` | "Lo mismo vale para el harness: cuando la plataforma publica una versión nueva, cada repo recibe su PR de *upgrade*. Y si la plataforma sube la versión mínima, los repos que no se actualicen dejan de poder fusionar. Así se gobiernan 200 repos sin perseguir a 200 equipos." | ✅ 7-dic: `harness-v0.2.0` → PR #62 del bot en verde y fusionado; Port en Gold con 0.2.0. El primer intento (#60) lo paró la firma: el pin apuntaba al tag anotado (arreglado en #61) |

**Opcional (consume el PR):** fusionar en directo un PR verde de Dependabot y ver cómo llega solo
a `dev` en unos minutos, sin que nadie toque el clúster. ✅ mismo camino que el de F6.1 (6-dic).

**Mensaje arquitectura:** "La plataforma escala porque las actualizaciones entran por PR y por las mismas puertas, no por campañas."

## Bloque 5 · Promocionar entre entornos (35:00-45:00)

**Pantalla:** PR `chore(release): 0.2.0` → Port «Promocionar» → `platform-gitops` → Argo CD.

| Minuto | Acción | Qué se dice | Estado |
|---|---|---|---|
| 35:00 | Fusionar el PR de *release* `0.2.0` (release-please) | "Versionado semántico y CHANGELOG salen de los commits, no de una reunión." | ✅ F2.4b (con `0.1.0`) |
| 36:00 | `publish.yml` **re-etiqueta** como `0.2.0` el mismo digest que ya probó `dev` | "*Build once*: no se reconstruye. Staging y prod recibirán exactamente lo que se probó en dev, byte a byte." | ✅ F2.4b |
| 37:00 | **Intento:** Port «Promocionar» → `prod`, `0.2.0`, antes de que staging lo tenga. GitHub pide la aprobación del entorno `prod` (va antes del *job*): se aprueba | "Vamos a saltarnos staging, y además lo apruebo yo, que tengo permiso…" → *«prod solo recibe lo que ya está en staging, y staging no está en 0.2.0. Promociona antes a staging»*. "Ni con aprobación. La regla de promoción vive en la plataforma, no en el pipeline de cada equipo ni en el criterio de quien aprueba." Y si alguien edita el PR de GitOps a mano, `gitops-ok` lo para igual: "la imagen está firmada y la firma es válida; aun así no entra en prod, porque no ha pasado por staging". | *Script* 🧪 (necesita la release `0.2.0`) · `gitops-ok` ✅ ensayo 6-dic |
| 38:30 | Fusionar el PR de staging que se abrió solo en `platform-gitops` (`gitops-ok` en verde) | "Promocionar es un PR: queda quién, cuándo y qué digest. Argo CD lo despliega; nadie hace `kubectl apply`." | ✅ F2.4b |
| 40:00 | Port «Promocionar» → `prod`, `0.2.0`; aprobación del entorno `prod` en GitHub | "Para prod, una persona con permiso aprueba. La misma puerta para un humano que para un agente." | ✅ F2.4b |
| 42:00 | Fusionar el PR de prod; Argo CD sincroniza | — | ✅ F2.4b |
| 43:30 | Ficha de Port: `prod` en `0.2.0` | "Misma pantalla que hace media hora." | ✅ |

**Mensaje CIO/CISO:** "Tres aprobaciones humanas en el hilo (spec, código, prod), y ninguna se puede saltar."
**Mensaje arquitectura:** "GitOps: el estado de cada entorno es un fichero con digests, y el clúster solo cambia por PR."

## Bloque 6 · Cierre (45:00-52:00)

| Minuto | Pantalla | Qué se dice | Estado |
|---|---|---|---|
| 45:00 | Entidad `openrouter_usage` en Port | "Cuánto ha costado: la clave tiene un tope de 10 $ sin recarga, y lo gastado se ve en el catálogo, no en la factura de fin de mes." | ✅ F6.2 |
| 46:30 | Trazas del backend en el obs-stack, con la *query string* retirada | "Y la misma regla de datos vale para la telemetría: el correo del cliente no llega a las trazas. Lo hemos comprobado buscando un correo marcado: cero apariciones." | ✅ 6-dic (ClickHouse) · 🧪 en Grafana: consulta en `prompts.md` |
| 48:00 | Volver al repo del bloque 1: CI verde, imágenes firmadas, PR en `platform-gitops` con `gitops-ok` en verde | "Mientras hablábamos, el servicio que ha nacido al principio ha pasado las mismas puertas que el que está en producción. Nadie las ha configurado: venían de serie." | ✅ 15-nov |
| 50:00 | Ficha de Meridian Orders en `0.2.0` | "El negocio pide, las máquinas proponen, las puertas filtran y las personas deciden. Y todo queda escrito." | ✅ |

**No se fusiona** el PR del servicio nuevo en `platform-gitops` salvo que se haya decidido antes
(ADR 0036): crearía namespaces reales en k3s01.

## Lo que todavía no impedimos (decirlo antes de que lo pregunten)

| Límite | Por qué importa | Qué lo cerraría |
|---|---|---|
| Un administrador del clúster puede hacer `kubectl apply` a mano | GitOps es la norma, pero no se impone en la admisión | Kyverno `verifyImages` y políticas de admisión (aplazado) |
| El motor abierto no abre todavía el PR solo | El ciclo autónomo completo solo existe con el motor B | Cerrar `aidlc-propose`/`aidlc-implement` (*roadmap*) |
| Bonsai no se ha medido en un bucle agéntico largo | No sabemos si aguanta una fase B entera | Medirlo (Q8) |
| Sin cuotas por namespace | Un servicio puede comerse la memoria del nodo | Cuotas por namespace (aplazado) |

**Qué se dice:** "Esto es un laboratorio real, no una maqueta. Os enseño también dónde termina."

## Versión corta (~30 min)

Bloque 0 (2 min) → 1 (4 min, sin entrar en el repo) → 3a con la spec ya hecha + 3b grabado
(8 min) → 3c, intentos 1 y 2 (4 min) → 4, solo el PR en rojo (3 min) → 5, solo el intento de prod
antes que staging y la ficha (5 min) → 6 (4 min).

## Si sale mal en directo

- **`crear-servicio.yml` falla**: abrir el *run*. Si es el nombre (repo o paquete de GHCR ya
  existentes), usar otro nombre. Si no, seguir con los demás bloques y enseñar el *run* real de
  `facturas` (15-nov).
- **El *gate* no bloquea en 3b** (alguien ya corrigió la *feature* de ejemplo): enseñar la
  ejecución archivada del PR #28/#30/#31 (`openspec/changes/archive/`).
- **Los PR de Dependabot han cambiado** (Dependabot los rehace cuando sale otra versión):
  buscar uno en verde y uno en rojo; si no hay ninguno en rojo, contar el caso de Prettier con el
  *run* real del 23-nov.
- **`publish.yml` falla por una CVE**: es un hallazgo real, no un fallo de la demo. "Esta puerta
  no deja pasar una imagen con una vulnerabilidad crítica corregible, aunque hoy moleste."
- **HarnessRouter no responde**: 3d se cuenta con el resultado real de la prueba de humo.
