# ADR 0038 · Golden path desde Port: acceso de la App, servicios en el catálogo y pin del harness

- **Estado:** Aceptada · 2026-12-08 · completa [ADR 0035](0035-golden-path-crear-servicio.md) (no la
  sustituye: el diseño sigue en pie; corrige tres huecos que solo aparecieron al usarlo de verdad)

## Contexto

El 7-dic, Pablo lanzó por primera vez «Crear servicio» **desde Port**. Las cuatro ejecuciones del
15-nov que cerraron ADR 0035 se lanzaron a mano (`gh workflow run`). La comprobación de entonces
sobre Port fue que el *workflow* vivo coincidía con el Terraform, no un disparo real. Salieron tres
fallos:

1. **El despacho falló** con `Resource not accessible by integration`. La GitHub App de Port
   (`port-elpalmeral-org-github`, la que usa GitHub Ocean) se instaló en el paso 07 con *Only
   select repositories* (`meridian-orders` y `platform-gitops`). `crear-servicio.yml` vive en
   `agentic-platform-lab`, fuera de esa lista. Que el repo apareciera en el catálogo no lo
   delataba: todos los repos de la organización son públicos y la integración los lee igual.
2. **El servicio nuevo no aparecía en el catálogo.** El *mapping* de Ocean (`port/github-ocean.tf`)
   solo convertía en entidad `service` los repos de una lista fija (`["meridian-orders"]`). ADR 0035
   generalizó `platform-gitops`, pero este *mapping* se quedó cableado.
3. **El servicio nacía con `harness-ok` en rojo.** `crear-servicio.yml` fijaba el harness con
   `git/ref/tags/<tag>` → `.object.sha`, que en un tag anotado es el SHA del objeto tag
   (`3590b4c…`), no el del commit (`ac72810…`). La verificación de firma lo rechaza con razón. Es el
   mismo fallo que el 7-dic se encontró y corrigió en `harness-upgrade.yml` de `meridian-orders`
   (#61), pero sin llevarlo a `crear-servicio.yml` ni a la plantilla `service-template`.

## Decisión

1. **La App de Port, instalada en todos los repositorios** (decisión de Pablo, aplicada el 7-dic).
   Mismo criterio que ADR 0035 aplicó a `elpalmeral-platform-bot`: «Pedir feature» y «Promocionar»
   despachan en el repo de cada servicio, así que una lista cerrada obligaría a un paso manual por
   servicio nuevo. La App no gana permisos, solo alcance.
2. **Servicio del catálogo = repo de la organización que no es de plataforma.** El *mapping* usa
   una lista de exclusión (`platform_repos_jq`: `agentic-platform-lab`, `platform-gitops`,
   `platform-harness`, `service-template`, `.github`), y también la usa para enlazar PR, *releases* y
   ejecuciones con su servicio. Se excluyen además los repos archivados. Así, un servicio nuevo
   entra solo en el catálogo; lo que hay que mantener a mano es la lista de repos de plataforma,
   que cambia muy de vez en cuando.
   Descartado: un *topic* de GitHub para marcar los servicios. Es más explícito, pero las cargas de
   PR, *releases* y ejecuciones que procesa Ocean no traen los *topics* del repo, así que haría
   falta una segunda regla para las relaciones.
3. **El pin del harness siempre es el commit**: `commits/<tag>` → `.sha`, en `crear-servicio.yml` y
   en `harness-upgrade.yml` de `service-template` (como ya está en `meridian-orders`).
4. **Un servicio creado con el pin roto se repara con un PR con la etiqueta `harness-adopt`**: es la
   excepción visible ya prevista para adoptar el harness (ADR 0028). Cualquier otro PR del servicio
   queda bloqueado hasta entonces, precisamente por la firma.

## Consecuencias

- «Crear servicio» desde Port deja el servicio en el catálogo en la siguiente sincronización de
  Ocean, con `harness-ok` en verde desde el primer PR.
- Al crear un repo de plataforma nuevo hay que añadirlo a `platform_repos_jq`. Si no, aparecerá
  como servicio en el catálogo (se ve enseguida y se corrige con un PR a `port/`).
- Lección: un golden path no está verificado hasta que se ha lanzado por el camino que usará la
  gente, en este caso Port. Comprobar que la configuración coincide con el código no basta.
