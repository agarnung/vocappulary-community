# Registro de revisión

Fecha: 2026-12-12.

Atribuciones, licencias y URLs: [`THIRD_PARTY_NOTICES.md`](../THIRD_PARTY_NOTICES.md)
y [`docs/FUENTES.md`](FUENTES.md). Canal de correcciones:
[`docs/CORRECCIONES.md`](CORRECCIONES.md).

Traducciones revisadas contra las fuentes abiertas indicadas. El pack gratuito se
valida con `scripts/validate_pack.py`.

## Resultado del pack gratuito

| Pack | Candidatos | Aprobadas Pro | Publicadas gratis | Pendientes | Rechazadas | Duplicados | Errores críticos | Avisos POS | Faltan |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| EN → ES (gratis) | 8.000 | 2.000 | 150 | 624 | 545 | 0 | 0 | 654 | 0 |

El pack gratuito conserva **150** entradas revisadas de las **2.000** del pack
completo. No se publican las 2.000 en la edición gratuita.

## Rondas

### Ronda 0 — Synset primario

- Se elige el synset con mayor frecuencia de sentido en WordNet, no solo por
  rango de frecuencia de la palabra.
- Se prefiere la traducción respaldada por FreeDict cuando existe.
- Esto evita casos como `have → give birth` o `go → destroy`.
### Ronda 1 — Candidatos

- Fuente principal: Open Multilingual WordNet.
- Listas de frecuencia: FrequencyWords 2018.
- FreeDict se descarga como verificación independiente.
- Se generaron 8.000 candidatos para el pack completo.
- No se copiaron fuentes sin licencia comercial clara.

### Ronda 2 — Normalización y deduplicación

- Tildes, mayúsculas, artículos, espacios y apóstrofos normalizados.
- Se eliminaron vacíos, palabras de una letra, formas conjugadas frecuentes y
  entradas con espacios.
- Se deduplicó por origen normalizado y por traducción normalizada dentro de la
  misma entrada.
- Se descartaron traducciones que pertenecen a otra lengua.
- El pack tiene un solo destino: español.

### Ronda 3 — Traducción al destino

- Traducción forward solo al español.
- FreeDict directo/inverso se usa como segunda comprobación.
- Pivote por una tercera lengua como comprobación adicional.
- Si las fuentes no coinciden, la entrada queda `pending` o `rejected`.

### Ronda 4 — Back-translation

- Se traduce la traducción de vuelta al origen.
- Se guarda `back_translation` y `back_translation_ok` en `entry_meta`.
- `approved` exige back-translation coherente con FreeDict inverso, OMW inverso
  o top-3 inverso.
- Si no coincide, la entrada no se aprueba.

### Ronda 5 — Categoría, nivel y POS

- Categoría desde el synset OMW en inglés, el mapa curado EN/ES y la definición
  española; sin campos vacíos.
- Nivel CEFR desde `wordfreq` y, como respaldo, bandas de FrequencyWords.
- POS desde el synset OMW, FreeDict y lista de palabras funcionales.
- `approved` exige `level`, `pos` y `category` no vacíos.

### Ronda 6 — Auditoría

- 100 % de campos críticos validados.
- Muestreo del 20 % del pack gratuito (30 de 150) con 0 fallos.
- 100 % de las aprobadas con `back_translation` registrada.
- 0 errores críticos, 0 destinos mezclados, 0 duplicados normalizados,
  0 campos vacíos.
- `scripts/validate_pack.py` en verde.
- `python3 -m unittest discover -s tests` en verde.

### Ronda 7 — Sinónimos aceptados

- `accepted` se guarda separado de `translations`.
- La validación acepta `translations + accepted`; el índice inverso solo usa
  `translations`.
- Community: 53 entradas con alias revisados.
- Pro EN→ES: 337 entradas con alias revisados.
- No se aceptan alias inventados, con espacios, de otra lengua ni duplicados.

## Criterio de verde

- 150 entradas aprobadas en el pack gratuito.
- 100 % con `review_status: approved` en el pack publicado.
- 100 % con `source_ref`, `level`, `pos`, `category` y `back_translation`.
- 0 traducciones de otro destino.
- 0 duplicados normalizados.
- 0 errores críticos en la auditoría.
- Validador y tests en verde.

## Nota

Las traducciones se revisaron contra las fuentes abiertas indicadas. La edición
gratuita publica 150 entradas; el pack completo de 2.000 es de Vocappulary Pro.
