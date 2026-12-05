# Implementación de Pausa

Versión del 23/11/2026. Equipo: Chao Chen, Alvaro Enrique Arnaiz, Alexandru David Raboaca y Marcos Rodriguez.

La web implementa los recorridos definidos en la memoria con un acabado editorial inspirado en la portada: logo propio junto al nombre, fondo marfil, azul oscuro, titulares serif e imágenes. Conserva los documentos de diseño y la presentación existentes.

## Abrir y comprobar

La aplicación usa HTML, CSS y JavaScript sin framework ni compilación. Se puede abrir `src/index.html` directamente en un navegador moderno. Se recomienda usar un servidor local para obtener un origen estable para el almacenamiento:

```sh
npm start
```

Abrir `http://127.0.0.1:3000/src/`. 
El servidor solo necesita Node.js; no hay que instalar paquetes para usar la web.
Para ejecutar la verificación automática, usar Node.js 24 y:

```sh
npm ci
npm run check
```

La entrada raíz `index.html` lleva a `src/`. Las rutas con fragmentos (`#/articulo/ciudad`) funcionan en alojamiento estático, incluido GitHub Pages, sin reglas especiales de reescritura. Esta implementación no activa ni configura el alojamiento del repositorio.

## Funciones implementadas

F01. Revista adaptable. La retícula cambia entre escritorio y tablet, y el menú se adapta a móvil.

F02. Artículos legibles. Hay seis artículos completos con fotografía, autoría ficticia, fecha, secciones y contenido relacionado. Cada artículo está disponible en español e inglés.

F03. Temas. Se ofrecen claro, oscuro y sepia, con nombre visible, borde y estado seleccionado.

F04. Tamaño. El texto del artículo puede mostrarse pequeño, mediano o grande.

F05. Guardados. Los artículos se pueden añadir, consultar y quitar. También puede deshacerse la última retirada.

F06. Buscador. Busca en el título, la descripción, la autoría, las etiquetas y el cuerpo. No distingue mayúsculas ni acentos, muestra el número de resultados y resalta las coincidencias. Si el término aparece en el cuerpo, presenta además un fragmento contextual.

F07. Etiquetas. Las categorías se pueden combinar con la consulta. Cada filtro muestra su estado activo y existe una opción para limpiar los filtros.

F08. Índice. Se genera desde el catálogo y enlaza directamente con todos los artículos. Dentro de cada artículo también aparecen enlaces a sus secciones.

F09. Progreso. Una barra superior refleja el desplazamiento dentro del cuerpo de la lectura y alcanza el 100 % antes de llegar a los comentarios.

F10. Tiempo de lectura. Se cuentan las palabras del cuerpo y sus epígrafes, se dividen entre 200 y se redondean hacia arriba. El resultado se recalcula al cambiar el idioma o el texto. Menús, controles y comentarios quedan fuera del cálculo.

F11. Accesibilidad. La estructura usa HTML semántico, incluye un salto al contenido y mantiene un foco visible. Los controles pueden recorrerse con el teclado, las imágenes tienen textos alternativos y la web respeta la preferencia de movimiento reducido.

F12. Comentarios. El alias debe tener entre 2 y 40 caracteres y el mensaje entre 1 y 500. La validación identifica cada campo por separado, muestra un contador y confirma el envío.

F13. Persistencia. Las preferencias, los guardados y los comentarios se guardan localmente. Los datos se validan al cargarse y, si el navegador bloquea el almacenamiento, la aplicación sigue funcionando en memoria durante la sesión.

F14. Idioma. La interfaz y los seis artículos están disponibles en español e inglés. La preferencia queda registrada.

## Archivos

- `src/index.html`: entrada, cabecera, logo, navegación y diálogo de lectura.
- `style/main.css`: diseño adaptable, tres temas y tamaños.
- `images/`: recursos gráficos locales y sus créditos.
- `script/data.js`: catálogo y textos bilingües de demostración.
- `script/core.js`: búsqueda, resaltado seguro, cómputo de palabras, progreso y validación.
- `script/app.js`: rutas, vistas, acciones, comentarios y persistencia.
- `tools/serve.mjs`: servidor local sin dependencias de ejecución.
- `tests/`: pruebas de funciones, recorridos en DOM, semántica, contraste de la paleta y servidor.

## Estado y límites

La clave de almacenamiento es `pausa:v1`. Guardados, comentarios y preferencias permanecen en ese navegador y dispositivo. No existen cuentas, servidor de comentarios ni sincronización entre usuarios. La interfaz informa de ello antes de publicar un comentario. El contenido de los campos se escapa antes de insertarlo en HTML; no se interpreta como código.

Los textos y las firmas editoriales son ficticios y sirven para demostrar el proyecto. Los recursos se identifican en `images/CREDITOS.txt`.

La memoria de diseño original mantiene su alcance de puntos 1 a 5. Este documento añade la implementación; no sustituye los informes finales de accesibilidad y usabilidad. La evidencia disponible y las comprobaciones pendientes están en `VALIDACION_WEB.md`.
