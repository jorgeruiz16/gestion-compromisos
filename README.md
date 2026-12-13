# Tablero de Gestión de Compromisos · Gobierno Provincial 2027–2030 · versión 4.3

Aplicación web estática (HTML/CSS/JS), diseñada primero para celular, que se actualiza sola desde Google Sheets.

## Archivos
- `index.html`: la aplicación.
- `assets/logo-horizontal.png`, `assets/logo-vertical.png` (ícono de pestaña), `assets/eslogan.png`.
- `.nojekyll`: para GitHub Pages.

## Publicar en GitHub Pages
1. Suba todo el contenido de esta carpeta (incluida `assets/`) a la raíz de un repositorio.
2. Settings > Pages > Source: «Deploy from a branch» > `main` / `(root)`.
3. Quedará en `https://SU-USUARIO.github.io/NOMBRE-REPO/`.

## Datos (Google Sheets)
- La hoja debe estar compartida como «Cualquier persona con el enlace: lector».
- Fila 1: `codigo, compromiso, dimensiones, fuente, detalle_fuente, organos_municipales, actores_externos, prioridad_semestres`. El orden de las columnas no importa; sí los nombres.
- Valores múltiples separados por `;`. Semestres: `2027-I a 2028-II`, `2029-I en adelante`.
- Se actualiza al abrir, cada 5 minutos, al volver a la pestaña, al recuperar internet y con el botón de actualizar.
- Respaldo opcional: `data.csv` (descarga de la hoja) junto a `index.html`.
- Otra hoja: edite `SHEET_ID` o use `?sheet=ID&tab=Matriz`.

## Novedades de la versión 4.0
- Paleta institucional: azul #00528C y celeste #ADDAF6 como principales; navy #202B43, gris #8D9DA6 y naranja #F6A117 como complementarios.
- Celular: barra inferior (Inicio, Compromisos, Filtros), buscador fijo sobre la lista, tarjetas por compromiso, panel de filtros a pantalla completa.
- Tableta: panel de filtros lateral. Escritorio: filtros fijos a la izquierda y tabla.
- «Compartir»: genera un enlace que conserva los filtros (ej.: los compromisos de un órgano) para enviarlo por WhatsApp.
- Al aplicar un filtro, la página baja al inicio de la lista de compromisos.

## Privacidad
Cualquiera con el enlace de la página o de la hoja puede ver su contenido. Publique solo información que pueda difundirse.

## Cambios de la versión 4.3
- Nuevo nombre: Tablero de Gestión de Compromisos (subtítulo: Gobierno Provincial 2027–2030).
- Se eliminó la sección de estadísticas («Panorama de compromisos») para simplificar la presentación.
- En celular, la tarjeta muestra código, fuente, compromiso, dimensión, página y responsables; «Ver ficha completa» incluye órganos municipales, actores externos e intervención por semestres.

## Cambios de la versión 4.3
- El código de cada compromiso pasó a un texto pequeño y gris; el protagonismo lo tiene el título. En la tabla desapareció la columna «Código» (el código sigue en la búsqueda).
- La primera pantalla ya no lista los compromisos: muestra una guía para elegir fuente, órgano o palabra clave, con la opción «Ver los N compromisos». Al quitar el último filtro se vuelve a esa pantalla.
- El enlace compartido conserva los filtros (`?f=`, `?o=`, `?q=`…) y la opción de ver todos (`?all=1`).

## Cambios de la versión 4.3
- Se eliminaron la descarga de CSV, el botón Imprimir/PDF, el estilo de impresión y el contador «N de N compromisos».
- El buscador está en la portada, bajo los botones de fuente. Se aplica al escribir y, con Enter o «Buscar», la página baja a los resultados.
- Tarjeta móvil: los responsables aparecen solo en la primera vista; la ficha completa trae únicamente actores externos (si hay) e intervención por semestres.
