# Equipo multiagente de Blue Notes

Esta carpeta contiene las instrucciones del equipo de IA que ayuda a desarrollar Blue Notes. Los agentes no están conectados entre sí: son roles especializados que trabajan por turnos y se pasan el trabajo mediante archivos. El humano (Juanito) coordina y aprueba cada etapa.

**Regla principal:** todo funciona con herramientas gratuitas, sin API de pago y sin depender de beneficios estudiantiles.

## Contenido

- `WORKFLOW.md`: reglas fijas, orden de las etapas y flujo de ramas y Pull Requests.
- `roles/`: un archivo de instrucciones por agente.
- `handoffs/`: una carpeta por tarea, con los documentos que los agentes se pasan.

## Roles y herramienta sugerida

| Rol | Archivo | Herramienta sugerida |
|---|---|---|
| Coordinador | `roles/01-coordinador.md` | ChatGPT Free |
| Analista | `roles/02-analista.md` | Claude Free (web) |
| Arquitecto | `roles/03-arquitecto.md` | ChatGPT Free |
| Programador | `roles/04-programador.md` | GitHub Copilot Free (VS Code) |
| QA | `roles/05-qa.md` | Copilot o Claude para el plan; navegador y DevTools para ejecutar |
| Revisor | `roles/06-revisor.md` | Claude Free (web), en una conversación nueva |
| Documental | `roles/07-documental.md` | Claude Free o Copilot |

La herramienta es una sugerencia: cualquiera de las tres puede hacer cualquier rol si el cupo gratuito del día se acaba.

## Cómo usar un agente

1. Abre una conversación nueva en la herramienta elegida.
2. Pega el contenido del archivo del rol como primer mensaje.
3. Adjunta o pega los documentos de entrada que ese rol necesita (están listados en su archivo).
4. Guarda su entregable en `handoffs/<nombre-tarea>/` con el nombre indicado.
5. Revisa el resultado y apruébalo antes de pasar al siguiente rol.

## Cómo arrancar una tarea nueva

1. Crea una rama desde `main` con el prefijo adecuado (`feat/`, `fix/`, `docs/` o `chore/`).
2. Crea la carpeta `handoffs/<nombre-tarea>/`.
3. Empieza con el Coordinador y sigue el orden de `WORKFLOW.md`.
4. Al terminar, abre un Pull Request. Solo el humano hace el merge a `main`.

## Límites del plan gratuito

Las herramientas gratuitas tienen cupos limitados que pueden cambiar. Si se agota el cupo de una, se usa otra o se espera. Nunca se compra saldo para continuar.