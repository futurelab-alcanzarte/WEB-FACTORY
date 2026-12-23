# Procedimiento de creación de una web

Lo ejecuta WEB MANAGER. Los límites, las aprobaciones y las reglas de tiempo están en [CLAUDE.md](../CLAUDE.md).

## Fase 0. Entrevista (fuera del cronómetro)

1. Crea `clientes/<nombre-del-cliente>/` con las subcarpetas `materiales/` y `web/`.
2. Copia `plantillas/ficha-cliente.md` como `ficha.md` y `plantillas/estado-proyecto.md` como `estado.md`.
3. Si el operador ya tiene información (notas, web antigua, folleto), extrae de ahí los datos y pide que los confirme.
4. Pregunta lo que falte por bloques, con un máximo de cinco preguntas por mensaje.
5. Anota las respuestas tal como se dan. Lo desconocido queda como `PENDIENTE`.
6. Resume la ficha y pide confirmación de que los datos son correctos.

**Se completa cuando** todos los campos obligatorios (*) tienen un dato real y el operador ha confirmado la ficha. `PENDIENTE` no cuenta como respuesta en un campo obligatorio. Ahí arranca el cronómetro.

## Fase 1. Propuesta (máximo 15 min)

Presenta en un solo mensaje:

- Objetivo de la web y acción principal que debe hacer el visitante.
- Páginas y secciones, en orden.
- Estilo: colores, tipografías y tono.
- Tecnología. Por defecto, HTML, CSS y JavaScript sin dependencias.
- Qué queda fuera y qué datos siguen pendientes.
- Tiempo previsto, si no es una web sencilla.

**Aprobación 1. No sigas sin ella.**

## Fase 2. Contenido (máximo 25 min)

- Redacta todos los textos usando solo datos de la ficha.
- Un mensaje claro en la cabecera: qué ofrece, a quién y dónde.
- Una llamada a la acción principal, repetida con coherencia.
- Título y descripción para buscadores en cada página.
- Selecciona imágenes solo entre los materiales del cliente o con licencia que conste. Anota el origen.

**Se completa cuando** no queda texto de relleno y los huecos están marcados `[PENDIENTE: ...]`.

## Fase 3. Construcción (máximo 50 min)

- Trabaja en `clientes/<nombre-del-cliente>/web/`, con `index.html` como entrada.
- Diseña primero para móvil y después para pantallas grandes.
- HTML semántico, textos alternativos, contraste suficiente y uso con teclado.
- Imágenes optimizadas y sin recursos externos innecesarios.
- Un formulario necesita un servicio que reciba los mensajes. Si no está decidido, usa teléfono, correo o WhatsApp según la ficha, y no muestres un formulario que no funciona.

**Se completa cuando** la web abre en local y contiene todas las secciones aprobadas.

## Fase 4. Revisión (máximo 20 min)

Comprueba cada punto y corrige lo que falle. Marca como «no comprobado» lo que no hayas podido verificar.

**Veracidad**
- [ ] Todos los datos coinciden con la ficha.
- [ ] No hay testimonios, cifras ni afirmaciones sin respaldo.
- [ ] Cada `PENDIENTE` está resuelto o comunicado al operador. Si el dato no va a llegar, propón omitirlo o usar un texto neutro y verdadero, y que lo decida en la aprobación 2.

**Funcionamiento**
- [ ] Todos los enlaces y botones funcionan.
- [ ] Teléfono, correo, WhatsApp y mapa llevan al destino correcto.
- [ ] No hay errores en la consola del navegador.

**Presentación**
- [ ] Se ve bien en móvil (375 px), tableta (768 px) y escritorio (1280 px).
- [ ] Ortografía revisada.
- [ ] Colores y tipografías según la propuesta aprobada.

**Accesibilidad y buscadores**
- [ ] Imágenes con texto alternativo, contraste legible y navegación con teclado.
- [ ] Un solo encabezado principal por página, título y descripción.

**Privacidad y legal**
- [ ] No hay claves ni datos privados en el código.
- [ ] Textos legales incluidos si corresponden, señalados como borrador para revisión profesional.

Muestra la vista previa con un resumen de lo comprobado, lo no comprobado y lo pendiente.

**Aprobación 2.** Si se piden cambios, aplícalos y vuelve a comprobar lo afectado.

## Fase 5. Entrega (máximo 10 min)

- Deja `web/` solo con los archivos necesarios. Si sobra alguno, indica cuáles y pide aprobación antes de borrarlos.
- No entregues como terminada una web con `[PENDIENTE: ...]` visible.
- Explica al operador cómo abrirla, qué contiene y qué haría falta para publicarla.
- Cierra `estado.md`: tiempo total, comparación con los 120 minutos y mejoras propuestas para el sistema.

## Fase 6. Publicación (solo si se pide)

- Presenta opciones de alojamiento y dominio con sus costes actuales, consultados en ese momento.
- Las cuentas, contraseñas y pagos los gestiona el operador o el cliente.

**Aprobación 3**, indicando qué se publica, dónde y con qué coste. Después, comprueba la web en su dirección real.
