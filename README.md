# Vocappulary Community

Edición gratuita de Vocappulary: app de escritorio para practicar vocabulario
inglés ↔ español con repetición espaciada y una interfaz moderna.

**150 términos** en inglés, una palabra y una traducción por entrada. Sin cuenta,
sin anuncios y sin conexión: el progreso se guarda en tu equipo.

<p align="center">
  <img src="assets/app.png" alt="Vocappulary Community" width="760">
</p>

<p align="center">
  <img src="assets/game.png" alt="Sesión Community" width="370">
  <img src="assets/results.png" alt="Resultados Community" width="370">
</p>

<p align="center">
  <img src="assets/stats.png" alt="Estadísticas Community" width="370">
  <img src="assets/settings.png" alt="Ajustes Community" width="370">
</p>

## Descarga

Descarga el paquete de tu sistema desde
[Releases](https://github.com/agarnung/vocappulary-community/releases/latest).

Cada release incluye:

- `VocappularyCommunity-windows.zip`
- `VocappularyCommunity-macos.tar.gz`
- `VocappularyCommunity-linux.tar.gz`
- `SHA256SUMS.txt`
- `LICENSE`, `EULA.md`, `PRIVACY.md`, `TERMS.md`,
  `THIRD_PARTY_NOTICES.md` y `LICENSES/`

No se distribuye código fuente. El binario se rige por el
[`EULA.md`](EULA.md).

## Requisitos por sistema

### Windows

- Windows 10 u 11 de 64 bits.
- No necesitas Python ni instalar dependencias.
- Descomprime el ZIP y ejecuta `VocappularyCommunity.exe`.

### macOS

- macOS 12 o superior.
- No necesitas Python ni instalar dependencias.
- Descomprime el `.tar.gz` y abre `VocappularyCommunity.app` o el binario
  incluido, según el paquete.
- Si macOS bloquea la app por no estar notarizada, abre Ajustes del Sistema →
  Privacidad y seguridad y permite la ejecución.

### Linux

- Linux x86_64 con glibc 2.35 o superior (Ubuntu 22.04 o equivalente).
- No necesitas Python.
- Descomprime el `.tar.gz` y ejecuta `VocappularyCommunity`.
- Si faltan bibliotecas del sistema:
  `sudo apt install libegl1 libxkbcommon-x11-0 libxcb-cursor0`.

## Verificación SHA256

Descarga también `SHA256SUMS.txt` y comprueba el paquete antes de ejecutarlo.

Linux:

```bash
sha256sum -c SHA256SUMS.txt
```

macOS:

```bash
shasum -a 256 -c SHA256SUMS.txt
```

Windows PowerShell:

```powershell
Get-FileHash .\VocappularyCommunity-windows.zip -Algorithm SHA256
```

Compara el valor con la línea correspondiente de `SHA256SUMS.txt`.

## Qué incluye

- **Inglés → Español** con 150 palabras de uso frecuente revisadas.
- **Validación exacta**: mayúsculas y espacios; sin tildes, plurales, artículos ni
  erratas. Las alternativas separadas por `/` siguen valiendo si coinciden
  exactamente.
- **Repetición espaciada** tipo Leitner: las palabras difíciles vuelven antes; las
  aprendidas descansan.
- **Modo de práctica**: aprender.
- **Estadísticas básicas**: respuestas, precisión y racha actual.
- **Resultados de sesión** con opción de repetir solo las falladas.
- **Tema claro**; interfaz en español, inglés y francés.
- **Atajos de teclado**: `Enter` comprobar/continuar, `Esc` volver, `Ctrl+H` pista.
- **Datos guardados** en la carpeta de usuario, no en la carpeta de la app.

## Datos y privacidad

La app guarda los ajustes, estadísticas y el estado de repetición espaciada **solo
en tu equipo**, en la carpeta de datos de la aplicación:

- **Windows**: `%APPDATA%\Vocappulary`
- **macOS**: `~/Library/Application Support/Vocappulary`
- **Linux**: `~/.local/share/vocappulary`

No se envían esos datos a ningún servidor. Puedes exportar e importar una copia
JSON desde Ajustes. Consulta [`PRIVACY.md`](PRIVACY.md) y [`TERMS.md`](TERMS.md).

## Vocappulary Pro

Vocappulary Community es la edición gratuita. **Vocappulary Pro** añade:

- **EN/FR/IT ↔ ES** y **16.000 entradas** (8 packs de 2.000).
- Todos los modos: aprender, repasar y rápida.
- Sesiones de 10/20/50/todas las palabras.
- Tema oscuro, estadísticas completas y validación tolerante.
- Sin anuncios.

**Más información y compra:** <https://vocappulary.agarnung.com>

Pro cuesta 9,99 € con IVA incluido, pago único. Cuando se abra la venta, la venderá y cobrará Polar como vendedor registrado (*Merchant of Record*); las condiciones están en <https://vocappulary.agarnung.com/legal/condiciones.html>.

## Soporte

- Email: <mailto:soporte.agarnung+vocappulary@gmail.com>
- Seguridad: consulta [`SECURITY.md`](SECURITY.md).
- Correcciones de traducción: [`docs/CORRECCIONES.md`](docs/CORRECCIONES.md).

## Legal

- [`LICENSE`](LICENSE): licencia de uso propietaria y gratuita.
- [`EULA.md`](EULA.md): acuerdo completo de uso.
- [`PRIVACY.md`](PRIVACY.md): privacidad y datos locales.
- [`TERMS.md`](TERMS.md): términos de uso.
- [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md): Qt/PySide6, Nuitka,
  Python, ICU, OpenSSL y fuentes de datos.
- [`LICENSES/`](LICENSES/): textos completos o enlaces oficiales de licencias.

## Código fuente

Este repositorio es **solo de distribución**: binarios, documentación y avisos
legales. **No contiene código fuente.** El código de Vocappulary es privado y no se
distribuye. Las bibliotecas de terceros incluidas se rigen por sus propias
licencias; consulta [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
