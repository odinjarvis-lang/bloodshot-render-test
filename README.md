# bloodshot-render-test

Render de películas [Bloodshot](https://github.com/anomalyco/bloodshot) en GitHub Actions para la presentación de la Estrategia de Transición Energética Justa de Asturias.

Dos variantes con enfoques distintos, fieles a la paleta y al estilo institucional de la portada:

- **Variante A, mapa/datos** — `scenes/marcos_estrategia_mapa.blood`: fondo crema de plano técnico, contorno de Asturias como cartografía, curvas de nivel, nodos y flujos energéticos, telemetría 2026→2035 y los cinco ejes como leyenda de mapa.
- **Variante B, paisaje/amanecer** — `scenes/marcos_estrategia_amanecer.blood`: viaje continuo con parallax sobre mar, costa, cordilleras por capas, campo solar y aerogeneradores en estilo cartel plano, con luz de amanecer crema.

El workflow `.github/workflows/render.yml` tiene dos jobs explícitos en paralelo, uno por variante, en `ubuntu-24.04`. Cada job clona Bloodshot en el commit fijado, instala dependencias, copia su escena a `src/examples/flagship/`, verifica, renderiza a 1920×1080 y 30 fps con 2 muestras de obturador, mide tiempos por fase y sube el MP4 y un informe como artifact con retención de 7 días:

- `bloodshot-asturias-mapa`
- `bloodshot-asturias-amanecer`
