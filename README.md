# Vocappulary Community — descargas
<!-- GitHub topics: vocabulary, language-learning, spaced-repetition, english, spanish, flashcards, desktop-app, pyside6 -->

Binarios gratis de **Vocappulary Community**: app de escritorio para practicar vocabulario **inglés → español** con repetición espaciada. 150 palabras de uso frecuente revisadas, sin cuenta, sin anuncios y sin conexión: el progreso se guarda en tu equipo.

<p align="center">
  <a href="https://github.com/agarnung/vocappulary-community/releases/latest"><img src="https://img.shields.io/badge/Descargar-gratis-8B5CF6?style=for-the-badge&logo=github&logoColor=white" alt="Descargar gratis" height="32"></a>
  &nbsp;
  <a href="https://vocappulary.agarnung.com/?ref=vocappulary-community"><img src="https://img.shields.io/badge/Web-vocappulary.agarnung.com-22D3EE?style=for-the-badge&logoColor=black" alt="Web de Vocappulary" height="32"></a>
</p>

<p align="center"><img src="assets/app.png" alt="Vocappulary Community: pantalla de inicio" width="760"></p>

Este repositorio **solo contiene binarios, sumas de comprobación y textos legales**. No hay código fuente.

## Descarga

Última versión: [Releases](https://github.com/agarnung/vocappulary-community/releases/latest).

| Sistema | Paquete |
|---|---|
| Windows 10 u 11 de 64 bits | [`VocappularyCommunity-windows.zip`](https://github.com/agarnung/vocappulary-community/releases/latest/download/VocappularyCommunity-windows.zip) |
| Linux x86-64 con glibc 2.39 o posterior (Ubuntu 24.04, Debian 13…) | [`VocappularyCommunity-linux.tar.gz`](https://github.com/agarnung/vocappulary-community/releases/latest/download/VocappularyCommunity-linux.tar.gz) |
| macOS 12 o posterior (sin notarizar) | [`VocappularyCommunity-macos.tar.gz`](https://github.com/agarnung/vocappulary-community/releases/latest/download/VocappularyCommunity-macos.tar.gz) |

No necesitas Python ni instalar nada más. Interfaz en español, inglés y francés.

## Instalar

- **Windows:** clic derecho en el zip → **Extraer todo** y abre `VocappularyCommunity.exe` dentro de la carpeta (no desde el zip). El binario no está firmado: si sale «Windows protegió su PC», **Más información → Ejecutar de todas formas**.
- **Linux:** `tar -xzf VocappularyCommunity-linux.tar.gz` y ejecuta `VocappularyCommunity/VocappularyCommunity`. Si faltan bibliotecas: `sudo apt install libegl1 libxkbcommon-x11-0 libxcb-cursor0`.
- **macOS:** descomprime el `.tar.gz` y abre `VocappularyCommunity.app`. Si macOS la bloquea, **Ajustes del Sistema → Privacidad y seguridad → Abrir igualmente**.

## Comprobar la descarga

Cada release trae [`SHA256SUMS.txt`](https://github.com/agarnung/vocappulary-community/releases/latest/download/SHA256SUMS.txt):

```bash
sha256sum -c --ignore-missing SHA256SUMS.txt          # Linux
shasum -a 256 -c --ignore-missing SHA256SUMS.txt      # macOS
```

```powershell
Get-FileHash .\VocappularyCommunity-windows.zip -Algorithm SHA256   # Windows: compara con SHA256SUMS.txt
```

## Qué incluye

<p align="center">
  <img src="assets/game.png" alt="Vocappulary Community: sesión de práctica" width="370">
  <img src="assets/results.png" alt="Vocappulary Community: resultados de la sesión" width="370">
</p>

- **Inglés → español** con 150 palabras de uso frecuente.
- **Repetición espaciada** tipo Leitner: las palabras difíciles vuelven antes y las aprendidas descansan.
- **Resultados de sesión**, con opción de repetir solo las falladas, y **estadísticas básicas** (respuestas, precisión y racha).
- **Validación exacta**: ignora mayúsculas y espacios, pero no tildes, plurales, artículos ni erratas. Valen las alternativas separadas por `/`.
- **Atajos de teclado**: `Enter` comprobar o continuar, `Esc` volver, `Ctrl+H` pista.
- Copia de seguridad en JSON desde Ajustes.

<p align="center">
  <img src="assets/stats.png" alt="Vocappulary Community: estadísticas" width="370">
  <img src="assets/settings.png" alt="Vocappulary Community: ajustes" width="370">
</p>

## Tus datos

Ajustes, estadísticas y repetición espaciada se guardan **solo en tu equipo** y no se envían a ningún servidor:

| Sistema | Carpeta |
|---|---|
| Windows | `%APPDATA%\Vocappulary` |
| macOS | `~/Library/Application Support/Vocappulary` |
| Linux | `~/.local/share/vocappulary` |

Más detalle en [`PRIVACY.md`](PRIVACY.md).

## ¿Quieres más idiomas y palabras?

Eso es **Vocappulary Pro**: inglés, francés e italiano → español, 16.000 entradas en 21 temas, todos los modos (aprender, repasar y rápida), tema oscuro, estadísticas completas y validación tolerante. **9,99 € con IVA incluido, pago único.**

👉 [vocappulary.agarnung.com](https://vocappulary.agarnung.com/?ref=vocappulary-community)

## ¿Te resulta útil?

Vocappulary Community es gratis. Si te sirve, puedes invitarme a un café:

<a href="https://www.buymeacoffee.com/agarnung"><img src="https://img.shields.io/badge/Buy%20me%20a%20coffee-agarnung-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black" alt="Buy me a coffee" height="28"></a>

## Soporte

- Correo: vocappulary@agarnung.com
- Seguridad: [`SECURITY.md`](SECURITY.md) · Correcciones de traducción: [`docs/CORRECCIONES.md`](docs/CORRECCIONES.md) · Cambios: [`CHANGELOG.md`](CHANGELOG.md)

## Legal

- Licencia de uso gratuita: [`LICENSE`](LICENSE) y [`EULA.md`](EULA.md) · Términos: [`TERMS.md`](TERMS.md) · Privacidad: [`PRIVACY.md`](PRIVACY.md).
- Avisos de terceros (Qt/PySide6, Nuitka, Python, ICU, OpenSSL y fuentes de datos): [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) y [`LICENSES/`](LICENSES/).
- Titular: Alejandro Garnung Menéndez ([aviso legal](https://vocappulary.agarnung.com/legal/aviso-legal.html)).
