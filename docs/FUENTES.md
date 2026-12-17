# Fuentes y licencias

Fecha de revisión de datos: **2026-12-12**.

> **Aviso:** las traducciones se revisaron contra las fuentes abiertas
> indicadas. Cada entrada aprobada conserva `source_ref`, nivel, POS y
> `back_translation`. Las traducciones no se inventan ni se duplican. La edición
> gratuita publica **150** entradas revisadas de las **2.000** del pack completo.
> Atribuciones legales completas: [`THIRD_PARTY_NOTICES.md`](../THIRD_PARTY_NOTICES.md).
> Correcciones: [`docs/CORRECCIONES.md`](CORRECCIONES.md).

## Regla de uso

- Solo se copian traducciones de fuentes que permiten uso comercial.
- FreeDict se usa como **verificación independiente**, no como origen de las
  traducciones publicadas.
- Las listas de frecuencia se usan para ordenar candidatos, asignar nivel CEFR y
  filtrar palabras de otra lengua.
- Cada entrada aprobada guarda `source_ref` con el synset OMW, la lista de
  frecuencia y, si se usó, el diccionario FreeDict de verificación.

## Fuentes incorporadas

Portal de FreeDict: <https://freedict.org/>.

| Fuente | Uso | Licencia | Enlace |
|---|---|---|---|
| Open Multilingual WordNet — MCR (es) | Sinónimos, POS y enlaces de synset | CC BY 3.0 | https://github.com/omwn/omw-data/blob/main/wns/mcr/wn-data-spa.tab |
| Open Multilingual WordNet — Princeton (en) | Sinónimos, POS y enlaces de synset | WordNet license | https://github.com/omwn/omw-data/blob/main/wns/eng/wn-data-eng.tab |
| Princeton WordNet 3.0 `index.sense` | Frecuencia de sentido para elegir la acepción principal | WordNet license | https://wordnetcode.princeton.edu/3.0/WordNet-3.0.tar.gz |
| FreeDict eng-spa 2026.12.07 | Verificación de traducciones y POS | CC BY-SA 3.0 US | https://download.freedict.org/dictionaries/eng-spa/ |
| FrequencyWords 2018 (hermitdave) | Candidatos, ranking y bandas de nivel | CC BY-SA 4.0 | https://github.com/hermitdave/FrequencyWords |
| wordfreq 3.1.1 | Bandas CEFR finas para el nivel | Apache-2.0 | https://github.com/rspeer/wordfreq/ |

## Fuentes evaluadas y no incorporadas

| Fuente | Motivo |
|---|---|
| PCIC (Instituto Cervantes) | Consultada como referencia de niveles; no se copió por condiciones de uso y porque OMW ya aporta el enlace léxico. |
| English Vocabulary Profile / Oxford 3000-5000 / NGSL | Consultadas como referencia de nivel; no se copiaron por licencia. |
| Français fondamental | Consultada como referencia; no se copió por licencia. |
| Vocabolario di base della lingua italiana | Consultada como referencia; no se copió por licencia. |
| IATE / UNTERM | No se usó: el pack gratuito es vocabulario general, no terminología técnica. |
| Tatoeba | No se usó como traducción principal; sus pares de frases no son un léxico bilingüe curado. |
| Wiktionary / Kaikki en bloque | No se descargó en bloque; OMW ya integra datos abiertos de wordnets y Wiktionary se usa solo como referencia. |

## Trazabilidad por entrada

Cada `entry_meta` aprobada contiene:

- `source_ref`: por ejemplo
  `omw:wns/mcr/wn-data-spa.tab#02121620-n;freq:en/en_50k.txt;freedict:freedict-eng-spa-2026.12.07;wordfreq`
- `method`: `omw-forward+back-translation+freedict-check+pivot-check+frequency-level`
- `reviewer`: `ai-multisource-review`
- `reviewed_at`: fecha ISO.
- `confidence`: >= 0.95.
- `back_translation`: traducción de vuelta al origen.
- `back_translation_ok`: `true` si FreeDict inverso, OMW inverso o top-3 inverso confirman.
- `audit_status`: `passed` en las aprobadas.
- `audit_notes`: comprobaciones, score, synset y rangos de frecuencia.


## Sinónimos aceptados

Además de `translations`, algunos packs incluyen `accepted`: sinónimos revisados
que se aceptan como respuesta, pero no se muestran como traducción principal ni
se usan en el índice inverso. Solo se añaden si están respaldados por OMW o
FrequencyWords y no duplican una traducción existente. Los alias revisados de packs
anteriores se verifican de nuevo contra OMW y FrequencyWords antes de publicarse.

## Reglas de calidad aplicadas

- No se inventan palabras ni traducciones.
- No se duplican palabras para llegar a 150.
- No se mezclan idiomas en el pack.
- El pack tiene un solo destino: español.
- `approved` exige `confidence >= 0.95` y back-translation coherente.
- Si una entrada no pasa, queda `pending` o `rejected` en la cola de revisión.
- No se usa `source_ref: legacy-curated`.
- La edición gratuita no publica más de 150 entradas.
