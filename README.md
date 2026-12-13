# Tablero de Gestión de Compromisos · Gobierno Provincial 2027–2030 · versión 4.5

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

## Cambios de la versión 4.5
- Nuevo nombre: Tablero de Gestión de Compromisos (subtítulo: Gobierno Provincial 2027–2030).
- Se eliminó la sección de estadísticas («Panorama de compromisos») para simplificar la presentación.
- En celular, la tarjeta muestra código, fuente, compromiso, dimensión, página y responsables; «Ver ficha completa» incluye órganos municipales, actores externos e intervención por semestres.

## Cambios de la versión 4.5
- El código de cada compromiso pasó a un texto pequeño y gris; el protagonismo lo tiene el título. En la tabla desapareció la columna «Código» (el código sigue en la búsqueda).
- La primera pantalla ya no lista los compromisos: muestra una guía para elegir fuente, órgano o palabra clave, con la opción «Ver los N compromisos». Al quitar el último filtro se vuelve a esa pantalla.
- El enlace compartido conserva los filtros (`?f=`, `?o=`, `?q=`…) y la opción de ver todos (`?all=1`).

## Cambios de la versión 4.5
- Se eliminaron la descarga de CSV, el botón Imprimir/PDF, el estilo de impresión y el contador «N de N compromisos».
- Tarjeta móvil: los responsables aparecen solo en la primera vista; la ficha completa trae únicamente actores externos (si hay) e intervención por semestres.

## Cambios de la versión 4.5
- El buscador por palabra clave o código está dentro de «Filtros» (columna izquierda en escritorio; pestaña «Filtros» en celular), no en la portada.
- Las fuentes son dinámicas: cualquier valor nuevo de la columna `fuente` crea automáticamente su botón en la portada, en el panel de filtros y en la pantalla de inicio. Los botones se redistribuyen en filas equilibradas. Plan de Gobierno, Proclama Ciudadana y Ofertas de campaña conservan su nombre, ícono y color; las demás fuentes toman nombre tal como está en la hoja y colores de la paleta.
- Escriba la fuente siempre igual en la hoja (se ignoran mayúsculas, tildes y espacios, pero «Acta» y «Actas» serían fuentes distintas).

## Cambios de la versión 4.5
- El botón «Compartir» envía `https://mpch.s.gy/tablero` (constante `SHARE_URL` al inicio del script). Si hay filtros activos, se agregan al final (`?f=…&o=…`). Compruebe que el acortador conserve esos parámetros al redirigir; si no, los filtros no llegarán.
