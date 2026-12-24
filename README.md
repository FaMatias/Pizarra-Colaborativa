# Pizarra Colaborativa

Una pizarra para dibujar entre varias personas a la vez: lo que traza uno lo ven los demás en tiempo real, cada uno con su color.

**Demo:** https://famatias.github.io/Pizarra-Colaborativa/

## Cómo funciona

Abrís la página, se te asigna un usuario anónimo y ya podés dibujar sobre el lienzo. Los trazos se guardan y se sincronizan con Firebase (Firestore), así que cualquiera que entre a la misma pizarra ve el dibujo actualizarse al instante. Hay selector de color y botón para borrar.

A diferencia de mis otras herramientas, esta sí depende de un servicio externo: sin conexión o si el proyecto de Firebase deja de estar activo, la sincronización no funciona.

## Tecnologías

Un solo `index.html` con HTML, CSS (Tailwind por CDN) y JavaScript, usando el SDK web de Firebase (Auth anónima + Firestore) para la parte colaborativa.

## Estado

Publicada y funcional como experimento de tiempo real. Es un proyecto de práctica: la pizarra es pública para quien entre al enlace, sin salas privadas ni permisos finos.
