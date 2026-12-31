# Descargas de Control de Asistencia

Repositorio público que contiene **solo los instaladores y el archivo de actualizaciones** de la aplicación Control de Asistencia. El código fuente vive en el repositorio privado `rabialejandro62-ai/control-asistencia`.

## Última versión

Todas las versiones publicadas están en **[Releases](../../releases)**. La última release incluye:

- `ControlAsistencia-Android.apk`: aplicación para Android 7.0 o superior (APK universal).
- `ControlAsistencia-Setup-<versión>.exe`: instalador para Windows.
- `ControlAsistencia-Portable-<versión>.exe`: versión portable para Windows (no requiere instalación).
- `latest.json`: manifiesto que consultan las apps para comprobar si hay actualizaciones.

Enlace directo al APK de la última versión:
<https://github.com/rabialejandro62-ai/control-asistencia-descargas/releases/latest/download/ControlAsistencia-Android.apk>

Manifiesto de actualizaciones:
<https://github.com/rabialejandro62-ai/control-asistencia-descargas/releases/latest/download/latest.json>

## Cómo instalar o actualizar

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

Las apps de escritorio y Android comprueban automáticamente si hay una versión nueva al abrirse y cada 4 horas.
