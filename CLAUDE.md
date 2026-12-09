# gohan.cat

Portal estático de entrada a los proyectos de gohan.cat (GitHub Pages, rama `main`). Detalle: `README.md` y `SEO.md`.

- Planner: proyecto GOH.
- Objetivo: que el tráfico lleve a ivanpico.com y LinkedIn, no a los juegos; no cambies la jerarquía de enlaces sin pedirlo.
- Idioma: tarjetas y noticias de la portada en catalán (mínimo exigido); las apps enlazadas no.
- `index.html` (catalán) es la fuente única. `es/index.html` es generado: no lo edites a mano.
- Tras cambiar `index.html`: `node tools/build-es.mjs`, y commit juntos de `index.html`, `es/index.html` y `sitemap.xml`. Comprobar: `node tools/build-es.mjs --check`.
- Publicar es push a `main`: confirma antes y comprueba la web online después.
