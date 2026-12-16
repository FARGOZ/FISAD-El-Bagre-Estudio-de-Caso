# Arquitectura de FISAD El Bagre

[FISAD](../README.md) · [Capturas](../galeria/README.md) · [Decisiones](../decisiones.md) · [Pruebas](../validacion.md)

La lectura se basa en el sitio público de la edición 2026. Las páginas y los recursos entregados al navegador permiten identificar WordPress, el tema y los componentes visibles.

## Contexto

El sitio vincula a la comunidad con los proyectos de la feria y conserva una galería del evento. El rol editorial del diagrama agrupa las tareas de preparación y publicación del contenido.

![Contexto de FISAD con visitantes, equipo editorial, catálogo y galería.](contexto.svg)

## Componentes

WordPress sirve las páginas. Siberia organiza la presentación del catálogo y las fichas. Elementor aparece en los recursos de composición. La ficha del recolector incluye un control de kk Star Ratings. La vista se limita a las piezas que pudo identificar la revisión.

![Arquitectura observable de FISAD en WordPress con Siberia, Elementor y kk Star Ratings.](componentes.svg)

## Navegación pública

Desde la portada se puede entrar al catálogo o a la galería. Cada proyecto tiene una ficha con dirección propia y, en el ejemplo revisado, un control de valoración.

![Navegación entre portada, catálogo, ficha, valoración y galería.](navegacion.svg)

## Modelo editorial

La edición reúne una portada, un catálogo y una galería. Las fichas permiten presentar títulos, categorías, objetivos, descripciones y material visual. El esquema representa cómo se organiza el contenido disponible para el visitante.

![Relación conceptual entre edición, páginas y contenidos de una ficha.](contenido.svg)

## Valoración

La ficha presenta cinco opciones de valoración. La revisión confirmó que se muestran en el navegador. La aceptación del voto, la prevención de duplicados y el cálculo de resultados requieren una comprobación adicional.

![Vista del visitante al llegar al control de estrellas.](valoracion.svg)

## Publicación de contenidos

Como propuesta de mantenimiento, el flujo ordena la recepción del material, la revisión editorial y la comprobación de la ficha después de publicarla.

![Flujo editorial propuesto desde la entrega del proyecto hasta su consulta pública.](publicacion.svg)

[Ver las decisiones técnicas](../decisiones.md) · [Consultar el sitio oficial](https://fisadelbagre.com/)
