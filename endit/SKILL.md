---
name: endit
description: Cierra el trabajo del chat cuando el usuario escribe `endit`, solo o al final de su mensaje, o documenta en Obsidian cuando el usuario lo pide expresamente. Verifica, revisa el diff, documenta en el vault, completa commits, integra la rama de trabajo en `main`, hace push y elimina la rama.
---

# Endit: cierre del chat

Un `endit`, solo o al final del mensaje, autoriza todos los pasos siguientes; antes, haz lo que pida el resto del mensaje. Una peticion expresa de documentar autoriza solo el paso 3. No preguntes al cerrar cada tarea si debe documentarse.

Omite los pasos que no correspondan (sin repositorio, sin cambios de codigo o sin nada util que documentar).

## 1. Verificar

- Revisa el estado del repositorio y ejecuta las comprobaciones relevantes del cambio.
- Si fallan o el trabajo no esta terminado, detente y explica el bloqueo.

## 2. Revisar

Si hay cambios de codigo, revisa el diff de la rama frente a la rama principal (mas lo que este sin commitear) con dos revisores en paralelo que no hayan visto el chat, uno de Claude y otro de ChatGPT, porque fallan en sitios distintos:

| Revisor | Modelo | Razonamiento |
|---|---|---|
| Claude | `claude-opus-5-5` | `effort: high` |
| ChatGPT | `gpt-6.2-sol` | `reasoningEffort: high` |

- Lanza los dos con `delegate_task` de T3 (`role: review`, checkout compartido, asincronos) en una instancia autenticada de cada proveedor (`orchestrator_capabilities`). Espera a que terminen los dos siguiendo el `next` de cada tarea, sin sondear.
- Dales el mismo encargo y solo esto: el objetivo del cambio en una o dos frases, como obtener el diff, los criterios de abajo, que lean el `SPEC.md` y el `AGENTS.md` que toque el diff, que no editen nada y que devuelvan cada hallazgo con archivo:linea, el escenario concreto que falla y su confianza. No les pases tus conclusiones ni el historial.
- Fuera de T3, o si un proveedor no esta disponible: revisa con el que haya (en Claude Code, la skill `code-review` a nivel `high`; en Codex, un subagente revisor) y di en el resumen que falto el otro revisor.

Criterios:

- Busca fallos reales: logica incorrecta, casos que se rompen, cambios que no se pidieron y parches en lugar de soluciones. No revises estilo.
- En TXT de Navision, revisa ademas la indentacion, los IDs de objeto y que se pueda importar.

Con los dos informes:

- Une los hallazgos repetidos y anota que revisor encontro cada uno. Que los dos coincidan sube la prioridad, pero no lo confirma.
- Comprueba cada hallazgo tu mismo antes de corregirlo y descarta los que no se confirmen. Corrige los confirmados y vuelve a pasar las comprobaciones.
- Si un hallazgo necesita una decision del usuario, detente y preguntalo.

## 3. Documentar en Obsidian

Vault: `C:\Users\jcaro\OneDrive\segundo-cerebro-obsidian`.

- Hallazgos reutilizables en `04 Recursos`; funcionalidades terminadas y verificadas en `02 Proyectos`.
- Hazlo tu mismo, sin subagente, salvo que el usuario lo pida.
- Antes de crear una nota, busca las relacionadas y actualizalas para evitar duplicados. Respeta la estructura y las plantillas existentes.
- Notas breves: fecha, proyecto o contexto, que se descubrio o hizo, como se comprobo y que queda pendiente. Enlaza archivos, pruebas o commits relevantes.
- No presentes hipotesis como hallazgos ni trabajo incompleto como terminado. No guardes contrasenas, tokens ni otros secretos.
- Verifica que la nota se guardo. Si no puedes acceder al vault, informa de lo que falta sin afirmar que se documento.

## 4. Commits, integracion y push

- Completa los commits pendientes con la skill `commit` (solo archivos de la resolucion, sin trabajo ajeno).
- Integra la rama de trabajo en `main`.
- Antes del push, comprueba que el remoto y la rama de destino son los esperados. Nunca uses `--force`.
- Haz push de `main`.
- Elimina la rama de trabajo solo despues de comprobar la integracion y el push.

Detente y explica el bloqueo si `main` o el remoto esperado no existen, hay cambios ajenos que impiden operar con seguridad o hay conflictos que no puedas resolver con seguridad. No elimines la rama si la integracion o el push no se completaron.

## 5. Responder

Resume en pocas frases que se cerro, que encontro cada revisor, que se confirmo y se corrigio y que se descarto, y enlaza las notas creadas o actualizadas.
