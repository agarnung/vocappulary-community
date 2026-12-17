# Avisos de terceros y atribuciones

**Última actualización:** 2026-12-17

Vocappulary Community incluye componentes de terceros y datos léxicos derivados de
fuentes abiertas. Este documento reúne la atribución, licencias, URLs, el alcance de
uso y las instrucciones de sustitución de las bibliotecas.

El binario y el código privado de Vocappulary no se distribuyen bajo estas licencias;
los componentes y datos derivados sí se rigen por sus propias licencias.

## Qt 6, PySide6 y shiboken6

- Componentes: Qt 6 Core, Gui, Widgets, Network, Svg, OpenGL, DBus, Qml, Quick,
  Wayland, Xcb y plugins de plataforma, imágenes e iconos.
- Versión de referencia: PySide6 6.12.0 (Qt 6.12).
- Licencia: **LGPLv3**. Texto completo en
  [`LICENSES/LGPL-3.0.txt`](LICENSES/LGPL-3.0.txt) y
  [`LICENSES/GPL-3.0.txt`](LICENSES/GPL-3.0.txt).
- Código fuente de Qt: <https://code.qt.io/cgit/qt/>
- Código fuente de PySide6: <https://code.qt.io/cgit/pyside/pyside-setup.git/>
- Tarballs oficiales: <https://download.qt.io/official_releases/qt/> y
  <https://download.qt.io/official_releases/QtForPython/>
- Licencias de Qt: <https://doc.qt.io/qt-6/licensing.html>
- Licencias de terceros incluidas en Qt:
  <https://code.qt.io/cgit/qt/qtbase.git/tree/LICENSES>

Las bibliotecas Qt/PySide6 se enlazan dinámicamente y se incluyen como archivos
separados en la distribución (`_internal/PySide6/Qt/lib` en la versión onedir). No se
modifican. Puedes sustituirlas por versiones compatibles:

1. Descarga una versión compatible de Qt/PySide6 desde los enlaces oficiales.
2. Sustituye los archivos `.so`/`.dll`/`.dylib` correspondientes en
   `_internal/PySide6/Qt/lib` y `_internal/PySide6`.
3. Conserva el resto de archivos y ejecuta la app.

Este EULA no restringe los derechos que la LGPLv3 te concede sobre esas
bibliotecas.

## Nuitka

- Uso: compilación y empaquetado del binario onedir.
- Licencia: Apache-2.0. Texto en [`LICENSES/Apache-2.0.txt`](LICENSES/Apache-2.0.txt).
- Código fuente: <https://github.com/Nuitka/Nuitka>
- Licencia: <https://github.com/Nuitka/Nuitka/blob/develop/LICENSE.txt>

## Python

- Uso: intérprete embebido en el binario.
- Licencia: PSF License v2. Texto en [`LICENSES/PSF-2.0.txt`](LICENSES/PSF-2.0.txt).
- Código fuente: <https://github.com/python/cpython>
- Licencia: <https://docs.python.org/3/license.html>

## ICU

- Uso: internacionalización y datos Unicode incluidos con Qt.
- Licencia: MIT. Texto en [`LICENSES/ICU.txt`](LICENSES/ICU.txt).
- Código fuente: <https://github.com/unicode-org/icu>

## OpenSSL

- Uso: criptografía y TLS incluidos con Qt/Python.
- Licencia: Apache-2.0. Texto en [`LICENSES/Apache-2.0.txt`](LICENSES/Apache-2.0.txt).
- Código fuente: <https://github.com/openssl/openssl>

## zlib, libpng, libjpeg-turbo, libtiff, FreeType, HarfBuzz y otras

- Uso: códecs, imágenes, fuentes y soporte gráfico incluidos con Qt.
- Licencias: zlib, libpng, IJG, libtiff, FreeType, MIT y otras.
- Textos y avisos: <https://code.qt.io/cgit/qt/qtbase.git/tree/LICENSES>
- Código fuente de Qt: <https://code.qt.io/cgit/qt/>

## Open Multilingual WordNet (OMW)

- URL: <https://github.com/omwn/omw-data>
- Uso: synsets, POS y enlaces de traducción EN→ES.
- Componentes:
  - MCR español: `wns/mcr/wn-data-spa.tab`, CC BY 3.0.
  - Princeton WordNet inglés: `wns/eng/wn-data-eng.tab`, WordNet license.
- Se copian synsets y lemas en el pack; la atribución se conserva en
  `source_ref` y en este aviso.
- Licencia CC BY 3.0: <https://creativecommons.org/licenses/by/3.0/>
- WordNet license: [`LICENSES/WordNet.txt`](LICENSES/WordNet.txt)

## Princeton WordNet 3.0

- URL: <https://wordnetcode.princeton.edu/3.0/WordNet-3.0.tar.gz>
- Uso: `index.sense` para la frecuencia de sentido y elegir la acepción
  principal; no se copian glosas ni definiciones completas.
- Licencia: WordNet license. Texto en [`LICENSES/WordNet.txt`](LICENSES/WordNet.txt).

## FreeDict

- URL: <https://freedict.org/>
- Uso: verificación independiente de traducciones y POS.
- Diccionario usado como verificación: eng-spa (CC BY-SA 3.0 US).
- **No se copian traducciones de FreeDict en el pack publicado.**
- Licencia CC BY-SA 3.0 US: <https://creativecommons.org/licenses/by-sa/3.0/us/>

## FrequencyWords

- URL: <https://github.com/hermitdave/FrequencyWords>
- Uso: candidatos, ranking y bandas de nivel para EN y ES.
- Licencia: CC BY-SA 4.0. Texto y atribución:
  <https://creativecommons.org/licenses/by-sa/4.0/>
- Se usan las listas de 2018 (`en_50k.txt`, `es_50k.txt`).

## wordfreq

- URL: <https://github.com/rspeer/wordfreq/>
- Uso: bandas CEFR finas para el nivel de la palabra origen.
- Licencia: Apache-2.0. Texto en [`LICENSES/Apache-2.0.txt`](LICENSES/Apache-2.0.txt).
- Es opcional: sin `wordfreq`, el pipeline usa bandas de ranking de
  FrequencyWords.

## Qué no se copió

- PCIC, English Vocabulary Profile, Oxford 3000/5000, NGSL, Français
  fondamental, Vocabolario di base, IATE/UNTERM, Tatoeba y Kaikki/Wiktionary:
  consultadas o evaluadas, pero no copiadas por licencia, cobertura o porque no
  son un léxico bilingüe curado.

## Revisión y limitaciones

- Traducciones revisadas contra las fuentes abiertas indicadas. Fecha:
  2026-12-12.
- 100 % de las entradas aprobadas tienen `source_ref`, `level`, `pos`,
  `back_translation` y metadatos de auditoría.
- No se inventan traducciones ni se duplican palabras.
- La edición gratuita publica **150** entradas; el pack completo de **2.000** es de
  Vocappulary Pro.
- Las marcas, nombres y URLs de terceros pertenecen a sus titulares. Se usan solo
  para atribución e identificación de la fuente.

## Textos completos

- [`LICENSES/`](LICENSES/) contiene los textos completos o enlaces oficiales de
  las licencias anteriores.
- [`docs/FUENTES.md`](docs/FUENTES.md), [`docs/REVISION.md`](docs/REVISION.md) y
  [`docs/CORRECCIONES.md`](docs/CORRECCIONES.md) documentan fuentes, revisión y
  correcciones.
