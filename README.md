# runik-start

La pantalla principal (GUI) de [Runik](https://github.com/nextsigner/runik), la aplicación de Android que abre apps
hechas en QML desde GitHub. Está separada para poder actualizarla sin instalar otra APK.

Para usarla alcanza con instalar Runik desde
[Runik Releases](https://github.com/nextsigner/runik/releases/latest): `..._arm64-v8a.apk` para celulares de 64 bits,
casi todos los actuales, o `..._armeabi-v7a.apk` para equipos de 32 bits. Desde la versión v1.12.24.2, Runik
muestra siempre esta pantalla: al encender la actualiza sola, y la que trae la APK queda de respaldo para cuando no hay
internet. Desde la v1.12.19.2, la abre si es más nueva que la de la APK.

- `main.qml` es una copia de `Main.qml` de Runik. `version` es el número de versión de Runik al que corresponde.
- `UsuarioRunik.qml` maneja el número de usuario y las instrucciones a distancia. Ver
  [INSTRUCCIONES.md](https://github.com/nextsigner/runik/blob/main/INSTRUCCIONES.md).
- No se edita acá: se cambia en Runik y se copia con `copiar_a_runik_start.sh`. Ver
  [ACTUALIZAR.md](https://github.com/nextsigner/runik/blob/main/ACTUALIZAR.md).
