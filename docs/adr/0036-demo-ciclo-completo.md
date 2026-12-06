# ADR 0036 · Demo del ciclo completo: seis bloques, servicio nuevo en directo y PR de Dependabot reservados

- **Estado:** Aceptada · 2026-12-06 · sustituye en parte a [ADR 0034](0034-f7-kit-de-demo.md) (estructura
  del guion; el *reset* sin tocar k3s01 y el motor B como único ciclo completo en directo siguen en
  pie)

## Contexto

El guion de F7 (ADR 0034) tiene tres actos y un solo servicio, y en su momento dejó «crear un
servicio» (D1) como escenario extra «cuando haya más de un servicio». Desde entonces:

- El golden path «Crear servicio» (ADR 0035) está cerrado y probado de principio a fin: el
  *workflow* `crear-servicio.yml` crea el repo en menos de un minuto, y después el propio repo
  corre CI, publica imágenes firmadas y abre su PR en `platform-gitops`.
- F6.1 está desplegado (6-dic): hay trazas reales del backend en el obs-stack, sin el dato C3.
- `publish.yml` vuelve a pasar, así que la promoción dev → staging → prod se puede enseñar en
  directo, incluido el PR de *release* `0.2.0` que ADR 0034 reservó para el cierre.
- Hay cuatro PR de Dependabot abiertos en `meridian-orders`. Dos están en verde, uno está en rojo
  por un motivo real (la subida de Prettier cambia el formato y `format:check` lo tumba) y uno
  está `BLOCKED` sin causa aclarada todavía.

Pablo pidió una demo que recorra el ciclo entero: crear un servicio, desarrollar con el harness
(lo que se puede y lo que no), promocionar entre entornos y poner en valor el modelo operativo de
Platform Engineering, el harness de LLM, Spec Driven Development y AIDLC. Pidió también que los PR
de Dependabot se queden abiertos para usarlos en la demo.

## Decisión

1. **Seis bloques en lugar de tres actos**, en este orden: apertura (modelo operativo) → nace un
   servicio → lo que corre en prod → desarrollar con el harness (sí y no) → mantener el parque →
   promocionar → cierre. Se mantiene la idea de «acabar donde se empieza»: el cierre vuelve a la
   ficha de prod y al servicio creado al principio.
2. **El servicio nuevo se crea en directo al principio** y se deja trabajar solo mientras pasan
   los demás bloques; se vuelve a él en el cierre. **Su PR en `platform-gitops` no se fusiona en la
   demo por defecto**: fusionarlo crea namespaces reales en k3s01, que va justo de memoria (Q7).
   Basta con enseñar `gitops-ok` en verde.
3. **«Lo que no se puede hacer» se demuestra con intentos en directo**, rápidos y deterministas
   (las puertas son OPA y scripts, no un modelo): código sin spec, editar el harness a mano, un
   secreto en un fichero y prod antes que staging. Se acompaña de los bloqueos reales ya ocurridos
   (F4.5, F6.1).
4. **Cada momento del guion lleva su estado**: ✅ ya ocurrió de verdad (con su referencia) o 🧪
   determinista pero sin ensayar en directo todavía. Un 🧪 se ensaya antes de la primera demo con
   cliente y pasa a ✅ con su referencia. Así se cumple la regla de ADR 0034 («nada que no se pueda
   auditar») sin dejar fuera lo que aún no se ha ensayado.
5. **Los PR de Dependabot de `meridian-orders` no se fusionan fuera de una demo.** Son el material
   del bloque «mantener el parque». Fusionar uno en directo es opcional y lo consume.
6. **Un apartado «lo que todavía no impedimos»** forma parte del guion, no solo de la FAQ: un
   público CISO confía más en una lista honesta de límites que en una demo sin fisuras.

## Consecuencias

- ✅ La demo cubre el ciclo de vida completo de un servicio, no solo un cambio.
- ✅ Los bloques son independientes: hay una versión corta de unos 30 minutos que elige bloques.
- ⚠️ Una demo completa consume tres cosas que tardan en reponerse: el PR de *release*
  (release-please abre otro tras el siguiente *merge* a `main`), un nombre de servicio (repo y
  paquetes de GHCR que hay que borrar a mano) y, si se fusiona alguno, un PR de Dependabot.
- ⚠️ Dependabot cierra o rehace sus PR cuando sale una versión nueva: los números (#50-53) pueden
  cambiar entre demos. El checklist comprueba el estado real, no los números.
- ⚠️ `scripts/demo-reset.sh` aún no detecta servicios creados en la demo: la limpieza de un
  servicio nuevo está en `reset.md` como pasos manuales.
- 🧪 Hay que ensayar antes de la primera demo con cliente los momentos marcados con 🧪.
