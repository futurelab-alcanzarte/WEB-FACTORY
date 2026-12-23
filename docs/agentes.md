# Agentes especializados

**Situación actual: no hay ninguno creado.** WEB MANAGER realiza todas las fases.

## Candidatos

Es una lista orientativa, no un compromiso. El orden se decidirá con los tiempos y errores observados en proyectos reales.

| Agente | Fase | Función |
|---|---|---|
| `entrevistador` | 0 | Extraer datos de los materiales y detectar huecos en la ficha |
| `redactor` | 2 | Escribir los textos |
| `disenador` | 1 y 3 | Definir el estilo visual |
| `constructor` | 3 | Programar la web |
| `revisor` | 4 | Comprobar la calidad con una mirada independiente |

## Cómo funcionarán

- WEB MANAGER es el único que habla con el operador, pide aprobaciones y actualiza `estado.md`.
- Cada agente tiene una misión, recibe archivos concretos y entrega un resultado comprobable.
- WEB MANAGER revisa cada entrega antes de usarla.
- Dos agentes no escriben a la vez en los mismos archivos.

## Cómo añadir uno

1. Justifica qué problema resuelve que WEB MANAGER no resuelva bien solo.
2. Obtén aprobación antes de crearlo.
3. Copia `plantillas/agente.md` en `.claude/agents/<nombre>.md` y complétalo. El nombre va en minúsculas y con guiones.
4. Concede solo las herramientas que necesite. El molde solo permite leer; un agente que cree archivos necesita además `Write` y `Edit`.
5. Actualiza `CLAUDE.md` (quién hace cada fase y la descripción de `.claude/agents/`), el estado en `README.md` y la situación actual en este documento.
6. Abre una sesión nueva y pruébalo con un proyecto ficticio claramente identificado como tal.
7. Para incluirlo en la versión oficial, abre una pull request. La aprueba Claudio.

En `.claude/agents/` solo deben guardarse agentes: Claude Code intenta cargar como agente cualquier archivo `.md` de esa carpeta.
