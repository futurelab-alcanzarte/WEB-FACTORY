# WEB FACTORY

Sistema de producción de páginas web con inteligencia artificial para pequeños negocios y profesionales. Funciona dentro de [Claude Code](https://claude.com/claude-code).

Un agente principal, **WEB MANAGER**, entrevista, propone, construye y revisa cada web. Tú apruebas los momentos importantes.

> **Estado: versión inicial.** Está definido el agente principal. Los agentes especializados se añadirán más adelante.

## Cómo funciona

1. **Entrevista:** WEB MANAGER completa una ficha con los datos del cliente.
2. **Propuesta:** presenta páginas, secciones y estilo. *Tú apruebas.*
3. **Contenido y construcción:** redacta y crea la web de forma autónoma.
4. **Revisión:** comprueba la calidad y te muestra la vista previa. *Tú apruebas.*
5. **Entrega:** deja los archivos finales listos.
6. **Publicación:** solo si la pides. *Tú apruebas.*

El objetivo es producir una web sencilla en un máximo de **dos horas de trabajo**, desde la ficha completa hasta la entrega y sin contar esperas. Es una meta de diseño, todavía no una medición.

## Principios

- No inventa información de clientes: lo que falta se marca como `PENDIENTE`.
- No publica, instala, gasta ni contacta con nadie sin aprobación.
- Los datos de clientes quedan fuera del repositorio.

## Empezar

Necesitas una cuenta con acceso a Claude Code. No hay que instalar dependencias.

1. Descarga o clona este repositorio.
2. Abre la carpeta `WEB-FACTORY` en Claude Code: en la aplicación de escritorio, elígela como carpeta de una sesión nueva; en la terminal, entra en ella y ejecuta `claude`.
3. Escribe:

   ```
   Iniciar WEB MANAGER
   ```

Para verificar la instalación, escribe `Comprobar sistema`.

## Estructura

| Ruta | Contenido |
|---|---|
| [CLAUDE.md](CLAUDE.md) | Instrucciones de WEB MANAGER |
| [docs/procedimiento.md](docs/procedimiento.md) | Fases y lista de calidad |
| [docs/agentes.md](docs/agentes.md) | Hoja de ruta de los agentes especializados |
| [plantillas/](plantillas/) | Ficha de cliente, seguimiento y molde de agentes |
| [clientes/](clientes/) | Tus proyectos, solo en tu equipo |

## Privacidad

El contenido de `clientes/` no se sube a GitHub, pero Claude Code sí lo procesa para trabajar. Informa a tus clientes y cumple la normativa de protección de datos que te corresponda. No guardes contraseñas ni datos de pago en el proyecto.

## Contribuir

**Licencia:** pendiente de definir por el administrador antes de la publicación.

Para proponer un cambio en la versión oficial, abre una pull request que explique qué cambia y por qué, sin incluir datos de clientes.

Claudio es el administrador principal y el único que aprueba e integra cambios en la versión oficial.
