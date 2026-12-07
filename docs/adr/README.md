# Decisiones de arquitectura (ADR)

Formato: contexto → decisión → consecuencias. Una ADR aceptada no se edita; si cambia la
decisión, se escribe otra que la sustituye.

| ADR | Título | Estado | Fecha |
|---|---|---|---|
| [0001](0001-repo-nuevo-y-tres-capas.md) | Repo nuevo y separación setup · lab · demo | Aceptada | 2026-10-23 |
| [0002](0002-repos-publicos-org-free.md) | Repos públicos en una org GitHub Free | Aceptada | 2026-10-23 |
| [0003](0003-k3s-un-nodo-recortando-docker01.md) | k3s de un nodo en VM nueva, recortando docker01 | Aceptada | 2026-10-23 |
| [0004](0004-monorepo-app-y-gitops-aparte.md) | Monorepo de aplicación y repo GitOps aparte | Aceptada | 2026-10-23 |
| [0005](0005-port-como-idp.md) | Port.io (Free) como IDP | Aceptada | 2026-10-23 |
| [0006](0006-uhp-harnessrouter-gateway.md) | UHP con HarnessRouter CE como gateway de agentes | Aceptada | 2026-10-23 |
| [0007](0007-argocd-gitops.md) | Argo CD como motor GitOps | Aceptada | 2026-10-24 |
| [0008](0008-secretos-eso-1password.md) | Secretos con External Secrets Operator y 1Password | Aceptada | 2026-10-24 |
| [0009](0009-tls-letsencrypt-dns01-route53.md) | TLS con Let's Encrypt por DNS-01 en Route 53 | Aceptada | 2026-10-24 |
| [0010](0010-nombres-publicos-gitops-y-doh.md) | Nombres del lab en `platform-gitops` y comprobación DNS-01 por DoH | Aceptada | 2026-10-24 |
| [0011](0011-trunk-based-release-please.md) | Trunk-based y release-please en `meridian-orders` | Aceptada | 2026-10-25 |
| [0012](0012-promocion-por-pr-gitops.md) | Promoción entre entornos por PR en `platform-gitops` | Aceptada | 2026-10-25 |
| [0013](0013-postgresql-cloudnativepg.md) | PostgreSQL con CloudNativePG | Aceptada | 2026-10-25 |
| [0014](0014-github-app-platform-bot.md) | Una GitHub App como identidad de la plataforma | Aceptada | 2026-10-25 |
| [0015](0015-puerta-gitops-ok.md) | La plataforma hace cumplir las reglas de promoción con `gitops-ok` | Aceptada | 2026-10-27 |
| [0016](0016-linaje-mixto-port.md) | Linaje en Port: inventario por integraciones, eventos por los pipelines | Aceptada | 2026-10-27 |
| [0017](0017-port-como-codigo-terraform.md) | El modelo de Port como código con Terraform, aplicado por PR | Aceptada | 2026-10-27 |
| [0018](0018-adoptar-plantillas-port.md) | Adoptar las plantillas de Port que cuentan la historia; el resto, como escaparate | Aceptada | 2026-10-27 |
| [0019](0019-exportador-kubernetes-gitops.md) | El exportador de Kubernetes de Port como addon GitOps, con su mapping en `platform-gitops` | Aceptada | 2026-10-27 |
| [0020](0020-linaje-accion-plataforma-y-argo.md) | Linaje con una acción de plataforma; el despliegue lo confirma Argo CD | Aceptada | 2026-10-27 |
| [0021](0021-workflows-port-en-lugar-de-acciones.md) | Lo que se pide desde Port se construye como Workflow, no como acción clásica | Aceptada | 2026-10-28 |
| [0022](0022-harness-repo-propio-formatos-abiertos.md) | El harness corporativo vive en su propio repo y se escribe en formatos abiertos | Aceptada | 2026-10-28 |
| [0023](0023-apm-distribucion-harness-ok.md) | APM distribuye el harness a los repos; `harness-ok` lo hace cumplir | Aceptada | 2026-10-28 |
| [0024](0024-harnessrouter-en-f4-proveedores.md) | HarnessRouter llega en F4 y aloja el harness por rol y versión; tres proveedores | Aceptada · modificada por 0025 | 2026-10-28 |
| [0025](0025-dos-motores-un-harness.md) | Un harness, dos motores: abierto (UHP) y Claude Code con suscripción | Aceptada | 2026-10-29 |
| [0026](0026-ci-obligatorio-platform-harness.md) | CI obligatorio de `platform-harness`: `apm-cli` por pip, un único check `validate-ok` | Aceptada | 2026-11-13 |
| [0027](0027-release-firmada-platform-harness.md) | Release firmada de `platform-harness`: bundle `claude-plugin`, firma keyless con la identidad del workflow | Aceptada | 2026-11-13 |
| [0028](0028-excepcion-adopcion-inicial-harness.md) | Excepción visible para la adopción inicial del harness: etiqueta `harness-adopt` | Aceptada | 2026-11-13 |
| [0029](0029-pr-automatico-upgrade-harness.md) | PR automático de *upgrade* del harness: el bot, por sondeo, no por *dispatch* | Aceptada | 2026-11-13 |
| [0030](0030-harnessrouter-ce-despliegue-k3s.md) | HarnessRouter CE en k3s01: `StatefulSet`, imagen por digest, sin configurar proveedores todavía | Aceptada | 2026-11-13 |
| [0031](0031-arc-runners-k3s01.md) | ARC en k3s01: `gha-runner-scale-set`, GitHub App dedicada de un solo repo | Aceptada | 2026-11-13 |
| [0032](0032-f6-observabilidad-coste.md) | F6: reutilizar el obs-stack existente, sin Langfuse; coste de OpenRouter en Port | Aceptada | 2026-11-13 |
| [0033](0033-f4-7-harness-sync-prueba-humo.md) | F4.7: conectar OpenRouter y Bonsai, publicar los 5 roles, prueba de humo | Aceptada | 2026-11-13 |
| [0034](0034-f7-kit-de-demo.md) | F7: kit de demo — guion con lo que es real hoy, *reset* sin tocar k3s01 | Aceptada | 2026-11-13 |
| [0035](0035-golden-path-crear-servicio.md) | Golden path para crear un servicio nuevo | Aceptada | 2026-11-14 |
| [0036](0036-demo-ciclo-completo.md) | Demo del ciclo completo: seis bloques, servicio nuevo en directo y PR de Dependabot reservados | Aceptada | 2026-12-06 |
| [0037](0037-integridad-ficheros-harness.md) | Integridad de los ficheros del harness: la instalación no puede cambiar el PR | Aceptada | 2026-12-07 |
| [0038](0038-golden-path-desde-port.md) | Golden path desde Port: acceso de la App, servicios en el catálogo y pin del harness | Aceptada | 2026-12-08 |
