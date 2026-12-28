# bloodshot-render-test

Prueba sencilla de render de una película [Bloodshot](https://github.com/anomalyco/bloodshot) en GitHub Actions.

- Un único job en `ubuntu-24.04`, sin matriz ni troceo.
- Escena: `scenes/marcos_estrategia_asturias.blood` (10 s, 1920×1080, 30 fps).
- Bloodshot se clona en el commit fijado en el workflow y la escena se copia a `src/examples/flagship/` antes de verificar y renderizar.
- El workflow mide tiempos por fase y sube el MP4 y un informe como artifact con retención de 7 días.

Es una prueba de viabilidad y tiempos, no una granja de render.
