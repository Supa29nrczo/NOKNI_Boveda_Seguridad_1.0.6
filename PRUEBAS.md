Estado actual: consulta **REVISION_SEGURIDAD_1.0.6.md** y los registros de validacion/. Lo siguiente conserva la documentación de revisiones anteriores.

# Verificación de NOKNI 1.0.4+5

## Cambios comprobados

- El proveedor de sesión descarta los resultados que llegan después de cerrarse y evita inicios de sesión simultáneos.
- La bóveda rechaza claves vacías o incompletas antes de abrir SQLite. Comprueba la cabecera del archivo además de la integridad de SQLCipher, antes de retirar la base antigua.
- Las pruebas de integración usan el directorio temporal de la app y una clave independiente por caso. Cierran las conexiones incluso si falla una comprobación. La prueba de clave incorrecta intenta leer el esquema con esa clave.

## Resultados

En la versión anterior se reprodujeron tres fallos de regresión. Uno se produjo al completar el inicio de sesión tras destruir AuthProvider. Los otros dos alcanzaron el complemento de SQLite con una clave inválida.

En una extracción limpia de esta versión, Flutter 3.47.9 con Dart 3.13.7 ejecutó flutter analyze sin hallazgos y aprobó las 32 pruebas de test/ con orden aleatorio. El análisis incluyó integration_test/.

En Linux se verificaron las operaciones SQL de exportación, reapertura y rechazo de otra clave con el motor SQLCipher 4.12.0. La ejecución de las pruebas de integración de Flutter queda pendiente en Android o iOS. La detección de dispositivos encontró únicamente Linux.

## Ejecutar las comprobaciones en Windows

Abre una terminal en la carpeta nokni_app, donde está pubspec.yaml.

```powershell
flutter --version
flutter pub get --enforce-lockfile
flutter analyze
flutter test test
```

Inicia un emulador Android o conecta un teléfono Android. Usa el identificador que muestra flutter devices.

```powershell
flutter devices
flutter test integration_test/vault_database_test.dart -d ID_DEL_DISPOSITIVO
```

La misma prueba puede ejecutarse en iOS desde un entorno con Xcode. Los casos nativos se omiten cuando el entorno de ejecución no es Android o iOS. Las instrucciones de Android SDK y JDK están en REVISION_FLUTTER.md.
