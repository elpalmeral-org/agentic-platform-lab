# ADR 0037 · Integridad de los ficheros del harness: la instalación no puede cambiar el PR

- **Estado:** Aceptada · 2026-12-07 · amplía [ADR 0028](0028-excepcion-adopcion-inicial-harness.md)
  (`harness-ok`) sin sustituirla

## Contexto

Al ensayar la demo (ADR 0036, `meridian-orders` #58), un PR que rebajaba
`.claude/agents/security-gate.md` salió con `apm audit --ci` en verde. El PR se bloqueó igualmente,
pero solo por la regla de OPA sobre rutas del harness (`touches_harness`), no por el *drift*.

Reproducido en un clon desechable con APM 0.35.0:

- `apm audit --ci` **sí** detecta la edición (`content-integrity: hash-drift` contra
  `deployed_file_hashes` de `apm.lock.yaml`, y `drift: modified`), con salida 1.
- `harness-ok` ejecuta `apm install --frozen` **antes** del audit, porque necesita
  `apm_modules/` para evaluar `pr_gates.rego`. Esa instalación restaura los ficheros desplegados,
  así que el audit ve un árbol ya limpio y pasa.

El hueco no era de APM, sino del orden de nuestro *workflow*. Afectaba también al estado que se
publica en Port (`harness_status.audit_ok`), que repite los mismos pasos al fusionar en `main`.

La regla de rutas sigue siendo necesaria, pero cubre otra cosa: quién puede tocar esas rutas. Sin
una comprobación de contenido, un PR del bot con la etiqueta `harness-upgrade` que, además del
*upgrade*, modificara a mano un fichero desplegado pasaría las dos.

## Decisión

1. **Check nuevo `harness-integrity` en el consumidor** (`harness-ok.yml` de `meridian-orders` y de
   `service-template`): después de `apm install --frozen`, `git status --porcelain
   --untracked-files=all` tiene que salir vacío. Si la instalación cambia algo versionado, es que
   el PR lo había editado a mano. Es determinista, no depende de la caché de APM y cubre también
   los ficheros que genera la instalación (`.claude/settings.json`, configuraciones MCP).
2. **`audit_ok` en Port** exige las dos cosas: árbol limpio y `apm audit --ci`.
3. **El harness 0.2.0 lo exige** en `pr_gates.rego`. Así la regla vive en la plataforma y no
   depende de que cada repo lo active por su cuenta.
4. **Un check que falta cuenta como fallo** (`object.get(..., "missing")`). Antes, una clave
   ausente en `input.checks` dejaba la regla sin evaluar y el PR pasaba. Con un check nuevo
   obligatorio, ese caso deja de ser teórico.
5. **Orden de despliegue:** primero el consumidor envía el check (la política 0.1.1 lo ignora) y
   después se corta `harness-v0.2.0`. El PR automático de *upgrade* (ADR 0029) lo lleva a cada
   repo. `minimum_harness_version` no sube: el parque adopta 0.2.0 por el PR de *upgrade*, sin
   bloquear a quien vaya por detrás.

Descartado: ejecutar `apm audit --ci` antes de instalar. Funciona en un Mac con la caché de APM
llena, pero no está probado en un *runner* sin caché, y el check de árbol limpio da la misma
garantía sin depender del comportamiento interno de APM.

## Consecuencias

- La edición a mano de un fichero del harness se rechaza con un motivo propio, aunque el autor
  sea el bot: «ficheros del harness editados a mano: `apm install --frozen` los cambia».
- Un repo que adopte 0.2.0 sin el paso nuevo en `harness-ok.yml` no puede fusionar. Los repos que
  nacen de `service-template` ya lo traen.
- `harness-v0.2.0` es la primera release cortada para ensayar un PR real de *upgrade* (bloque 4 de
  la demo). Su firma queda en Rekor de forma pública y permanente, con la identidad del *workflow*
  de release (ADR 0027).
