# Destino Dragón — sitio público

Sitio estático con los manuales públicos de **Destino Dragón**, un juego de rol de fantasía heroica.

Versión actual: 1.1.0 (29/12/2026) para Lore y Razas; Manual de Reglas: 1.0.0 (27/12/2026).

## Contenido

- `index.html` — portada con enlaces a los tres manuales.
- `lore.html` — Manual de Lore: compendio del mundo conocido.
- `razas.html` — Manual de Razas: las nueve razas jugables.
- `reglas.html` — Manual de Reglas: el sistema de juego.
- `.nojekyll` — evita el procesamiento de Jekyll al publicar en GitHub Pages.

Cada manual es un documento HTML autocontenido: lleva el CSS incrustado y su propio índice, sin recursos externos ni scripts.

## Verlo en local

Abrí `index.html` en el navegador o levantá un servidor estático desde esta carpeta:

```powershell
python -m http.server 8000
```

Después entrá a `http://localhost:8000/`.

## Licencia

Los textos de este sitio y los manuales publicados en él se distribuyen bajo la licencia [Creative Commons Atribución-CompartirIgual 4.0 Internacional (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/deed.es), con atribución a **Proyecto Destino Dragón**.

El texto legal completo está en el archivo [`LICENSE`](LICENSE) de este repositorio.
