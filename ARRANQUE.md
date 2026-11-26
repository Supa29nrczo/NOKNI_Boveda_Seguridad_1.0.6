# Arranque de NOKNI 1.0.3+4

Se revisó lib/main.dart y la navegación que sigue al desbloqueo con Flutter 3.47.9 y Dart 3.13.7.

| Falla reproducida en la versión anterior | Corrección |
| --- | --- |
| Una ruta inicial del sistema como /diario podía montar el diario antes de restaurar la sesión de NOKNI | El navegador de la aplicación siempre empieza en SplashScreen y comprueba la sesión antes de navegar |
| La pantalla de bloqueo o incompatibilidad intentaba resolver una ruta externa y emitía un error de Flutter | Esta pantalla se construye sin navegador |
| En una ventana de 320 × 240 puntos lógicos se desbordaban la pantalla de arranque y la insignia de bienvenida | El arranque se puede desplazar y el texto de bienvenida se ajusta al ancho |

Las cinco pruebas dirigidas cubren la apertura de main(), el aviso en un sistema no compatible con ruta externa, la falta simulada de bloqueo en Android, la ventana pequeña y el arranque sin sesión con ruta / o /diario.

Se usaron dos extracciones independientes sin caché de compilación del proyecto. En la primera, flutter analyze terminó sin hallazgos y pasaron las 29 pruebas. En la segunda, volvieron a pasar las cinco pruebas de arranque. Se reutilizó únicamente la caché de paquetes fijados por pubspec.lock.

Son pruebas de widgets ejecutadas en el motor de Flutter, con respuestas de plataforma simuladas. Esta revisión queda pendiente de probar en un teléfono o emulador para verificar la autenticación nativa y la apertura de SQLCipher. La compilación APK documentada en REVISION_FLUTTER.md corresponde a la versión anterior.

## Repetir desde una extracción nueva

Dentro de nokni_app:

```powershell
flutter pub get --enforce-lockfile
flutter analyze
flutter test
flutter test test/main_startup_test.dart
```

Para probar el punto de entrada con un dispositivo conectado:

```powershell
flutter devices
flutter run -t lib/main.dart -d ID_DEL_DISPOSITIVO
```
