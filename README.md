# Fichalisto · panel web de la empresa

Página del panel, instalable como app, en una dirección propia: **no** cuelga de la carpeta de la app de fichar
(`../app/`). Si colgara, con las dos apps instaladas en el mismo Android el móvil abría una por la otra.

- `index.html` es copia exacta de `../programa/Panel.html` y `fichar.html` de `../programa/Pagina.html` (para la
  pestaña «Fichar»). Una prueba lo vigila: `cp ../programa/Panel.html index.html && cp ../programa/Pagina.html fichar.html`.
- No lleva datos de nadie: cada empresa entra con su enlace `…/#s=<programa>&p=<clave>` (lo da el menú Fichaje ▸ Panel web).
- Se publica en GitHub Pages; la dirección, acabada en «/», va en `APP_PANEL` de `../programa/Codigo.gs`.

---
© 2026 Mario. Todos los derechos reservados. Prohibida su copia, modificación, distribución o uso sin autorización escrita del autor.
