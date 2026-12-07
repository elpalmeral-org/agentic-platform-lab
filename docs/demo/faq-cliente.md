# FAQ cliente · preguntas habituales y respuestas con hechos reales

> Cada respuesta cita algo que se puede enseñar, no una afirmación de folleto. Si la pregunta no
> está aquí y no se sabe la respuesta con un hecho real detrás: "lo compruebo y te lo confirmo" es
> mejor que improvisar un número.

## Modelo operativo

**"¿Quién mantiene todo esto? ¿No es otro equipo más?"**
Sí, y es intencionado: un equipo de plataforma que trata la plantilla, el harness, las puertas y
el catálogo como productos, con versiones y *releases*. Lo que ahorra es que cada equipo de
producto no tenga que montarlo ni mantenerlo por su cuenta. En la demo, el servicio nuevo nace con
todo puesto en un minuto.

**"¿Y si un equipo necesita algo distinto (otro lenguaje, otra regla)?"**
Abre un PR a la plataforma: ampliar el formulario de «Crear servicio» es añadir una opción a una
lista; cambiar una regla es un PR a `platform-harness` que pasa por su CI y sale en una *release*
firmada. Lo que no puede hacer es rebajarla solo en su repo: lo vimos en el bloque 3c.

**"¿Cómo se actualiza el harness en 200 repos?"**
Cada *release* abre un PR de *upgrade* en cada repo, y la plataforma puede subir la versión mínima
aceptada: los repos que se queden atrás dejan de poder fusionar hasta que se actualicen. El
mecanismo está probado en el lab: la release `0.2.0` llegó a `meridian-orders` como PR del bot
(#62). El primer intento lo paró la propia puerta, porque el pin no coincidía con la release
firmada: un fallo de la automatización, y la verificación hizo su trabajo.

## Seguridad

**"¿Los agentes pueden escribir código sin que nadie lo revise?"**
No. Dos puertas humanas obligatorias: el PR de la *spec* (antes de que exista código) y el PR del
código (antes de fusionar a `main`). Los agentes proponen; las personas deciden
([ADR 0025](../adr/0025-dos-motores-un-harness.md)).

**"¿Qué pasa si el agente mete un fallo de seguridad?"**
Pasó de verdad, no es hipotético: en la primera ejecución real de esta *feature*, `security-gate`
encontró que un dato personal se filtraba al log de acceso. Bloqueó el PR, se corrigió de raíz
(no un parche) y se volvió a validar antes de fusionar. Es el ejemplo del acto 2.

**"¿Dónde van los datos de clientes? ¿A qué modelo?"**
Hay una clasificación de datos (C1-C4) en el corpus corporativo, y los validadores la comprueban
en cada PR. Los datos C3 (personales) solo pueden llegar al modelo local (Bonsai), nunca a un
proveedor externo — lo aplica `security-gate`, no una política en un documento sin dientes.

**"¿Las imágenes están firmadas?"**
Sí, con *cosign* y la identidad OIDC del propio *workflow* de CI — nunca una identidad personal
(evita publicar un correo personal en el registro público de Sigstore). Se verifica en cada
despliegue, no solo al construir.

## Coste

**"¿Cuánto cuesta un agente?"**
Por ejecución, no por asiento. El motor abierto (OpenRouter/Bonsai) cuesta tokens reales — la
última prueba de humo gastó 0,0068 $ por una respuesta completa con *grounding*. El motor Claude
Code va por la suscripción de la empresa, coste fijo conocido.

**"¿Y si se descontrola el gasto?"**
La clave de OpenRouter tiene un tope duro de 10 $ sin recarga automática — no hay sorpresa posible
salvo que alguien suba el límite a propósito. El remanente es visible en el catálogo de servicios,
no en una factura a fin de mes.

## *Lock-in*

**"¿Esto nos ata a un proveedor de modelos?"**
No: el mismo harness (mandato, herramientas, validadores) corre por dos motores — uno abierto
(cualquier proveedor compatible con OpenAI, incluido un modelo propio en la LAN) y uno con Claude
Code. Cambiar de proveedor es una variable de conexión, no un reescritura de los agentes.

**"¿Y si queremos un modelo propio, sin salir a Internet?"**
Ya está probado: Bonsai es un modelo local (27B), conectado al mismo harness, mismo mandato, coste
cero. Más lento que la nube (~19 s frente a unos pocos segundos en la última prueba), pero
funcional para tareas de un solo turno; un bucle agéntico largo con herramientas todavía no se ha
medido.

## Gobierno

**"¿Cómo sabemos qué versión del harness usa cada servicio?"**
Cada servicio tiene su versión del harness fijada, verificada (sin *drift*, firma comprobada,
versión mínima cumplida) visible en su ficha — scorecard `harness_governance`, no una hoja aparte.

**"¿Qué pasa si alguien edita el harness a mano, sin pasar por el proceso?"**
Una política determinista (OPA) lo bloquea en el PR: cambiar ficheros del harness sin la etiqueta
y el autor correctos frena el *merge*, para personas y para bots por igual.

**"¿Esto funciona con nuestro stack, o es solo para este caso de ejemplo?"**
El laboratorio corre sobre Kubernetes, GitOps y GitHub Actions — pieza por pieza, cada decisión
(ADR) explica el motivo y la alternativa descartada. El servicio de ejemplo es intercambiable; la
plataforma (harness, puertas, gobierno) no está atada a él.

## Preguntas incómodas (mejor tenerlas preparadas)

**"¿Todo esto es real, o es una maqueta para la demo?"**
Real: cada PR, cada firma, cada hallazgo de un *gate* tiene un número de PR auditable en GitHub.
Si algo falla en directo (puede pasar: en noviembre una CVE real bloqueó los despliegues tres
semanas, y la causa resultó ser nuestra caché de imágenes, no la imagen base), es un hallazgo real
de una puerta real, no un fallo de guion.

**"¿Qué es lo que todavía NO impedís?"**
Está en el guion, tabla «Lo que todavía no impedimos»: no hay políticas de admisión en el clúster
(un administrador podría aplicar algo a mano), Grype solo corre tras fusionar, el motor abierto no
cierra todavía el ciclo hasta el PR, Bonsai no se ha medido en bucles largos y no hay cuotas por
namespace. Mejor decirlo antes de que lo encuentren.

**"¿Cuánto tardaría en funcionar esto con nuestros repos reales?"**
Depende del punto de partida (CI ya existente, catálogo de servicios, política de datos ya
escrita o no). No hay un número genérico honesto — es la primera pregunta de un diagnóstico, no
de esta demo.
