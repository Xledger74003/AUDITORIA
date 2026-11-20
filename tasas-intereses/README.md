# tasas-intereses

Tasas de **interés resarcitorio** que usa la herramienta **Interés Bolton** (ALTAC INTERNATIONAL – RZBI).

La herramienta lee este archivo al abrirse:

    https://raw.githubusercontent.com/11121739525ryu/AUDITORIA/main/tasas-intereses/tasas.json

Si no hay internet, usa la última copia descargada o las tasas incorporadas en el propio HTML.

## Formato de `tasas.json`

- `arca.tramos`: IVA y demás obligaciones nacionales (art. 37 Ley 11.683).
- `iibb.tramos`: Ingresos Brutos, un tramo por jurisdicción (`jur`: `ARBA`, `CABA`, …).
- Cada tramo: `desde` / `hasta` (AAAA-MM-DD; `hasta` vacío = vigente), `tasa` mensual en tanto por uno (`0.0275` = 2,75 %), `norma`.
- `estado.ultimaRevision`: fecha de la última revisión.

## Actualización

Una tarea programada revisa las tasas el día 1 de cada mes y, si cambió alguna, cierra el tramo anterior (`hasta`) y agrega el nuevo. Si no cambió nada, sólo actualiza `estado.ultimaRevision`.

> Las tasas son informativas: verificalas contra la norma antes de presentar una liquidación.
