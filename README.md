# Tablero de Gestión de Compromisos · Gobierno Provincial 2027–2030 · versión 4.2

Aplicación web estática (HTML/CSS/JS), pensada primero para celular, que se actualiza sola desde Google Sheets.

## Archivos
- `index.html`: la aplicación.
- `assets/logo-horizontal.png`, `assets/logo-vertical.png` (ícono de pestaña), `assets/eslogan.png`.
- `.nojekyll`: para GitHub Pages.

## Publicar en GitHub Pages
1. Suba todo el contenido de esta carpeta (incluida `assets/`) a la raíz de un repositorio.
2. Settings > Pages > Source: «Deploy from a branch» > `main` / `(root)`.

## Datos (Google Sheets)
- La hoja debe estar compartida como «Cualquier persona con el enlace: lector».
- Fila 1: `codigo, compromiso, dimensiones, fuente, detalle_fuente, organos_municipales, actores_externos, prioridad_semestres` (el orden no importa; sí los nombres).
- Valores múltiples separados por `;`.
- Se actualiza al abrir, cada 5 minutos, al volver a la pestaña, al recuperar internet y con el botón de actualizar.
- Respaldo opcional: `data.csv` junto a `index.html`. Otra hoja: `?sheet=ID&tab=Matriz`.

## Cambios de la versión 4.2
- Se eliminaron el contador «N de N compromisos», el texto «Ordenados según la matriz» y los botones CSV e Imprimir. Se conserva el buscador.
- La ficha completa ya no repite «Órganos municipales»: todos los órganos aparecen en «Responsables» de la tarjeta.

## Privacidad
Cualquiera con el enlace de la página o de la hoja puede ver su contenido. Publique solo información que pueda difundirse.
