# Estructura / Structure

| Carpeta / Folder | Contenido / What it holds |
| --- | --- |
| `corte-de-constitucionalidad/<año>/<mes>/` | Una decisión por archivo: `<expediente>-<proceso>.md` (p. ej. `655-2024-amparo-en-unica-instancia.md`) |

Cada archivo: el proceso (amparo en única instancia, apelación de sentencia de amparo, inconstitucionalidad general o
en caso concreto, exhibición personal, opinión consultiva...), el sentido del fallo (CON LUGAR / SIN LUGAR ...), la
fecha de la sentencia, el número de la Gaceta Jurisprudencial y su resumen, tal como lo imprime la Gaceta. Each file is
one decision with the Gaceta's own summary; the commit date is the decision day (noon America/Guatemala), repeated in
the `Decided:` trailer. Gacetas 119-152 are published on cc.gob.gt as `SUMARIO-<n>.pdf`.
