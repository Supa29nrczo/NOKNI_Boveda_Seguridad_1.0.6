Estado actual: consulta **REVISION_SEGURIDAD_1.0.6.md** y los registros de validacion/. Lo siguiente conserva la documentación de revisiones anteriores.

# Revisión de NOKNI Bóveda

7 de noviembre de 2026. Proyecto 1.0.2+3.

El ZIP recibido conservaba una resolución de dependencias de Flutter 3.47.9 y Dart 3.13.7. La configuración de Android todavía usaba Gradle 8.10.2, AGP 8.7.0 y Kotlin 1.8.22, inferiores a los mínimos que verifica ese SDK. Además, el complemento de conexiones cercanas carecía de namespace Android y contenía código para `PluginRegistry.Registrar`. La pantalla de privacidad de la bóveda ya había sustituido a las funciones de mapa y conexiones cercanas.

| Área | Configuración revisada |
| --- | --- |
| Flutter y Dart | Validación con Flutter 3.47.9 y Dart 3.13.7. El mínimo declarado coincide con la familia que requiere el lockfile |
| Android | Gradle 9.3.1, AGP 9.1.0, Kotlin integrado con versión 2.4.0 fijada, JDK 17 y SDK 36. Android 7.0 (API 24) como mínimo |
| Complementos | Retirados mapas, ubicación y conexiones cercanas, desactivados en esta edición. Se conserva SQLCipher y el almacenamiento de claves |
| Autenticación Android | Temas AppCompat en modo claro y oscuro para el diálogo del sistema |
| iOS | iOS 15 como mínimo según el proyecto de referencia de Flutter. Registro de plugins y cubierta de privacidad adaptados a UIScene |
| Reproducibilidad | `pubspec.lock` regenerado y SHA-256 de Gradle verificado contra el archivo publicado. El ZIP excluye JDK, cachés, rutas locales y material de firma |

Flutter 3.47.9 todavía espera el DSL anterior de AGP en este proyecto. Por eso queda fijado android.newDsl=false. Kotlin utiliza la integración de AGP, con la versión 2.4.0 declarada sin aplicar el plugin externo al módulo app. La versión de Kotlin incluida por defecto en AGP 9.1.0 queda por debajo del mínimo que comprueba este Flutter.

## Pruebas realizadas

Se resolvieron las dependencias con Flutter 3.47.9, el analizador terminó con **No issues found** y pasaron **24 pruebas de Flutter**. El comando `flutter build apk --debug --no-pub --target-platform android-arm64` generó el APK con JDK 17.0.21. Se comprobó en el APK el SDK mínimo 24, el objetivo 36 y la biblioteca nativa arm64 de SQLCipher. También se revisaron las declaraciones de permisos y los archivos XML y plist. Las pruebas en dispositivo de SQLCipher, biometría y migración de datos requieren Android o iOS. La compilación y las transiciones de iOS requieren Xcode.

## Comprobar en Windows con Android Studio

Extrae la carpeta `nokni_app` y abre una terminal en ella. Usa un JDK 17 para repetir la configuración verificada. En `flutter doctor -v` puedes comprobar la ruta de Java seleccionada. Si apunta a otro JDK y necesitas fijar el de esta revisión, usa `flutter config --jdk-dir "C:/ruta/al/jdk-17"`. Esa opción afecta a la instalación local de Flutter.

```powershell
flutter --version
flutter doctor -v
flutter pub get
flutter analyze
flutter test
flutter build apk --debug
```

Android Studio puede instalar SDK 36, los componentes adicionales que pidan los plugins, NDK 28.2.13676358 y CMake. La compilación release utiliza tu firma privada configurada en `android/key.properties`. Si actualizas una instalación que ya tiene datos, conserva la firma y el identificador de aplicación.

Para revisar otro SDK, conserva la versión de Flutter y el lockfile con los que comprobaste el proyecto. Repite la resolución de dependencias, el análisis, las pruebas y la compilación. `flutter pub outdated` muestra qué paquetes se pueden actualizar y cuáles requieren cambiar sus restricciones. Comprueba las migraciones de almacenamiento y autenticación antes de actualizar esos paquetes a otra versión principal.

Los informes `REPARACIONES.md` y `CAJA_FUERTE.md` describen revisiones anteriores y el diseño de privacidad. Este archivo registra el estado de las herramientas y las verificaciones de esta entrega.
