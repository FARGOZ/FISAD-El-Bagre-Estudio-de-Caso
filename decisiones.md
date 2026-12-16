# Decisiones técnicas y editoriales

[FISAD](README.md) · [Capturas](galeria/README.md) · [Arquitectura](arquitectura/README.md) · [Pruebas](validacion.md)

Esta sección explica las implicaciones de la implementación visible y las mejoras que propondría para otra edición.

## Una dirección para cada proyecto

**Patrón observado.** Cada propuesta tiene una ficha propia dentro del catálogo. Una escuela puede compartir el enlace de su proyecto y conservar un punto de consulta después del evento.

**Coste.** Si cambia la dirección al corregir un título, los enlaces compartidos pueden quedar rotos. Conviene conservar las direcciones publicadas o preparar una redirección cuando el cambio sea necesario.

## Reutilizar la estructura de las fichas

**Patrón observado.** Las fichas del recolector y de Exploradores Digitales repiten secciones de presentación, descripción y valoración. La estructura ayuda a encontrar información equivalente entre proyectos.

**Mejora propuesta.** Pedir un resumen breve, una pregunta de investigación, el método y el resultado o estado del proyecto. La ficha ganaría claridad para quien llega desde un enlace y todavía desconoce el contexto de la feria.

## Distinguir valoración pública y evaluación académica

**Patrón observado.** El control de estrellas invita al visitante a participar. La interfaz deja la valoración a disposición del público dentro de la ficha de cada iniciativa.

**Mejora propuesta.** Explicar junto al control qué se valora y cómo se usan las estrellas. Si la organización establece un jurado, publicar por separado sus criterios y resultados.

## Revisar la lectura móvil

**Hallazgo.** A 390 píxeles de ancho, la portada presenta un solapamiento parcial entre la marca y el título. La captura del [menú móvil](galeria/README.md#vista-móvil) documenta el comportamiento.

**Mejora propuesta.** Ajustar la altura del encabezado y el espacio superior de la portada. Comprobar después que el título y el menú se lean a 360, 390 y 430 píxeles.

[Consultar las pruebas](validacion.md) · [Volver a FISAD](README.md)
