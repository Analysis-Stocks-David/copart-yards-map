# Mapa Global de Campas de Copart (CPRT)

Web interactiva autocontenida (`index.html`) con:
- **296 campas globales** de Copart en 11 países (datos 10-K FY2026).
- **Valoración estimada del suelo** con metodología y fuentes verificadas en cada ficha (selector global **Acres / m²**).
- **74 polígonos parcelarios reales** (45 Catastro Oficial EE.UU. en 10 estados + 29 OpenStreetMap) superponibles sobre **Vector**, **Google Maps** y **Satélite** hasta zoom Z19.
- **Comparador satélite histórico integrado** (*Esri World Imagery Wayback*, 2010–2012 ↔ 2022–2026) dentro de la ficha de los 74 polígonos reales.
- **Índice de consolidación urbana Sentinel-2 (2017–2025)** y 62 «Joyas Urbanas».

## Despliegue automático en Netlify
Este repositorio incluye `index.html` y `netlify.toml` (`publish = "."`). Al vincularlo en Netlify, cada `push` a `main` actualiza automáticamente el sitio web sin pasos de compilación.
