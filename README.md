# Descargas de Control de Asistencia

Repositorio público que contiene **solo los instaladores y el archivo de actualizaciones** de la aplicación Control de Asistencia. El código fuente vive en el repositorio privado `rabialejandro62-ai/control-asistencia`.

## Última versión

Todas las versiones publicadas están en **[Releases](../../releases)**. La última release incluye:

- `ControlAsistencia-Android.apk`: aplicación para Android 7.0 o superior (APK universal).
- `ControlAsistencia-Setup-<versión>.exe`: instalador para Windows.
- `ControlAsistencia-Portable-<versión>.exe`: versión portable para Windows (no requiere instalación).
- `ControlAsistencia-iOS.mobileconfig`: perfil WebClip para iPhone/iPad que agrega el acceso directo a la **PWA instalable**. No es una app nativa firmada por Apple.
- `latest.json`: manifiesto que consultan las apps para comprobar si hay actualizaciones (incluye los bloques `android`, `desktop` e `ios`).

Enlaces directos:

- **PWA instalable (iPhone/iPad, Android y escritorio)**: <https://asistech.byethost11.com/app/>
- Perfil WebClip para iOS: <https://github.com/rabialejandro62-ai/control-asistencia-descargas/releases/latest/download/ControlAsistencia-iOS.mobileconfig>
- APK Android de la última versión: <https://github.com/rabialejandro62-ai/control-asistencia-descargas/releases/latest/download/ControlAsistencia-Android.apk>
- Manifiesto de actualizaciones: <https://github.com/rabialejandro62-ai/control-asistencia-descargas/releases/latest/download/latest.json>

## Cómo instalar o actualizar

### iPhone / iPad (iOS 15 o superior)

Apple no permite instalar en un iPhone una app genérica sin firma (un IPA sin firmar no se instala y iOS no deja que una app se actualice descargando otro IPA). Por eso en iPhone/iPad Control de Asistencia se usa como **app web instalable (PWA)**: se abre a pantalla completa con su icono, funciona sin conexión y se actualiza sola. No requiere cuenta de Apple, App Store ni firmar nada.

1. Abre <https://asistech.byethost11.com/app/> en **Safari**.
2. Toca **Compartir → Añadir a pantalla de inicio** y confirma. La app queda con su icono en la pantalla de inicio.
3. Alternativa: descarga `ControlAsistencia-iOS.mobileconfig` desde la última release, ábrelo en Safari y en **Ajustes → Perfil descargado** toca **Instalar**. El perfil no está firmado por Apple (es normal): solo crea el acceso directo web a la PWA, no instala software nativo.
4. La primera vez inicia sesión con internet en ese dispositivo para habilitar el inicio de sesión sin conexión.

Al abrir la PWA desde Safari aparece un aviso con los pasos de instalación (se puede ocultar y no vuelve a molestar durante 14 días). La app se actualiza sola con el service worker en cada publicación: no hay que reinstalar nada. Requiere iOS/iPadOS 15 o superior (iPhone 6s o posterior).

### Android

1. Descarga `ControlAsistencia-Android.apk` desde la última release.
2. Abre el archivo desde la app **Archivos** o **Descargas** del teléfono.
3. Si el sistema lo pide, permite **Instalar apps desconocidas** para la app con la que estás abriendo el APK o para Control de Asistencia.
4. Instala encima de la versión anterior: las actualizaciones conservan los datos locales y no hace falta desinstalar.

Si ya tienes instalada la versión 1.0.4 o superior, la propia app comprueba al abrirse si hay una versión nueva y muestra un aviso para actualizar automáticamente. Las versiones 1.0.2 y 1.0.3 no incluyen el actualizador: hay que instalar la 1.0.4 (o la última publicada) una vez de forma manual.

### Windows

1. Descarga `ControlAsistencia-Setup-<versión>.exe` desde la última release y ejecútalo.
2. Instala encima de la versión anterior: los datos locales (sesión, cambios pendientes de sincronizar) se conservan.
3. Si usas la versión portable, descarga `ControlAsistencia-Portable-<versión>.exe`.

Las apps de escritorio y Android comprueban automáticamente si hay una versión nueva al abrirse y cada 4 horas. La PWA se actualiza sola con el service worker.
