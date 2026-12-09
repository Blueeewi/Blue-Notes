# Flujo de trabajo del equipo multiagente

## Reglas fijas

1. Ningún agente toca la rama `main`. Todo cambio va en una rama propia y entra por Pull Request.
2. Un humano (Juanito) aprueba cada etapa antes de pasar a la siguiente.
3. Los agentes no están conectados: se comunican solo por archivos en `agents/handoffs/`.
4. Solo se usan herramientas gratuitas. Nada de API de pago ni saldo.
5. Un agente nunca borra trabajo existente sin que el humano lo apruebe.
6. Antes de modificar código, el agente explica qué va a cambiar y por qué.

## Orden de las etapas

1. Coordinador: recibe el objetivo, lo divide en tareas y define el orden.
2. Analista: documenta requisitos y problemas existentes.
3. Arquitecto: propone estructura y solución técnica.
4. Programador: implementa en una rama de trabajo.
5. QA: prueba y reporta errores.
6. Revisor: revisa calidad, seguridad y mantenimiento del código.
7. Documental: actualiza la documentación.
8. Humano: revisa el Pull Request y decide si se integra a `main`.

Si QA o el Revisor encuentran problemas, la tarea vuelve al Programador y se repiten las etapas 4 a 6.

## Cómo se pasan el trabajo

Cada tarea tiene su carpeta dentro de `agents/handoffs/`:

    agents/handoffs/<nombre-tarea>/
      00-tarea.md        (Coordinador)
      01-requisitos.md   (Analista)
      02-diseno.md       (Arquitecto)
      03-implementacion.md (Programador)
      04-qa.md           (QA)
      05-revision.md     (Revisor)
      06-documentacion.md (Documental)

Cada archivo debe incluir al inicio: quién lo escribió, la fecha, el estado (borrador / aprobado) y qué espera recibir el siguiente agente.

## Ramas y Pull Requests

- Una rama por tarea, con prefijo: `feat/`, `fix/`, `docs/` o `chore/`.
- Commits pequeños y con mensaje claro.
- El Pull Request enlaza la carpeta de handoffs de esa tarea.
- Solo el humano hace el merge a `main`.