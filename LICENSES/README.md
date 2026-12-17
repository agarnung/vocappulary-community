# Textos de licencias

Este directorio reúne los textos completos o los enlaces oficiales de las
licencias de los componentes incluidos en el binario de Vocappulary Community.

| Componente | Licencia | Archivo |
|---|---|---|
| Qt 6 / PySide6 / shiboken6 | LGPL-3.0 | `LGPL-3.0.txt`, `GPL-3.0.txt` |
| Nuitka | Apache-2.0 | `Apache-2.0.txt` |
| Python | PSF-2.0 | `PSF-2.0.txt` |
| ICU | MIT | `ICU.txt` |
| OpenSSL | Apache-2.0 | `Apache-2.0.txt` |
| zlib, libpng, libtiff, FreeType, HarfBuzz | varias | `BSD-3-Clause.txt` y avisos de Qt |
| Princeton WordNet | WordNet license | `WordNet.txt` |
| Open Multilingual WordNet (MCR) | CC BY 3.0 | `CC-BY-3.0.txt` |
| FrequencyWords | CC BY-SA 4.0 | `CC-BY-SA-4.0.txt` |
| WOLF francés (OMW) | CeCILL-C | `CeCILL-C.txt` |

Los textos de LGPL/GPL/Apache/BSD/PSF se copian de las licencias estándar.
Los textos de Creative Commons, CeCILL-C y WordNet se enlazan desde este
directorio; cuando el texto completo no está incluido, el enlace oficial forma
parte del aviso de licencia.

## Sustitución de Qt/PySide6

La distribución onedir incluye las bibliotecas Qt/PySide6 en
`_internal/PySide6/Qt/lib` y `_internal/PySide6`. Puedes sustituirlas por
versiones compatibles descargadas de los enlaces oficiales de Qt/PySide6. Consulta
[`THIRD_PARTY_NOTICES.md`](../THIRD_PARTY_NOTICES.md) para el procedimiento y
los enlaces al código fuente.

## Nota

Este directorio no contiene código fuente de Vocappulary. El código fuente de la
app no se distribuye.
