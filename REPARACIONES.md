# Revisión y correcciones de NOKNI Bóveda

Para el estado actual de Flutter y las comprobaciones de esta entrega, consulta REVISION_FLUTTER.md.

5 de noviembre de 2026. Versión del proyecto: 1.0.1+2.

## Errores corregidos

| Problema encontrado | Corrección |
|---|---|
| El registro activaba ayuda de IA por defecto, pero la política de la bóveda rechaza activarla: fallaba antes de crear la cuenta | Desactivada por defecto y forzada a false al guardar esta edición. Los controles de IA y nube quedan deshabilitados con una explicación |
| El formulario aceptaba 6 caracteres y el servicio exigía 12 | Validación compartida CredentialPolicy: 12–128 caracteres, usuario de 1–64 caracteres y correo válido. También admite dominios largos |
| Login recortaba espacios, aunque el registro conservaba la contraseña exacta | Login conserva el texto exacto de la contraseña. Solo normaliza el identificador |
| Las preferencias ofrecían activar nube, sincronización y conexiones que luego fallaban; el contacto de emergencia parecía activo aunque no podía enviar avisos | Controles incompatibles deshabilitados y sección de emergencia informativa. El bloqueo obligatorio no puede desactivarse desde el interruptor |
| Intentar desactivar el bloqueo podía pedir autenticación y desbloquear antes de rechazar el cambio | El proveedor rechaza la desactivación antes de autenticar o cambiar estado |
| Una carga tardía del proveedor podía establecer unlocked después de un bloqueo; faltaban defensas contra autenticaciones simultáneas o terminadas después de dispose | Inicialización inmediata de la política fija, control de concurrencia y descarte de resultados caducados. El permiso de apertura inicial es de un solo uso y se invalida al pasar a segundo plano |
| Al bloquear, cambiaba la estructura que contiene Navigator y formularios, con riesgo de perder el estado | Árbol estable con Offstage: se oculta el contenido y se retiran foco e interacción sin sustituir su estado |
| PopScope estaba fuera de las rutas del Navigator, donde no interceptaba el retroceso de esas rutas | Guardas dentro de las rutas principales. Se conserva la cobertura de privacidad para todo el Navigator |
| initialize() podía regresar sin esperar una apertura de base de datos ya en curso | Espera siempre a database |
| Consultas de autenticación ocultaban errores de SQLite y podían responder desde un respaldo desactualizado | La base cifrada es la fuente de autenticación. Los errores se propagan en lugar de usar esa alternativa |
| La interfaz podía aparentar cerrar sesión aunque el borrado de la sesión persistida hubiera fallado | Se elimina primero la sesión segura y después se limpia el estado; si falla, se informa y no se navega como si hubiera terminado |
| El diario deduplicaba filas por fecha y texto: dos registros distintos podían aparecer como uno | Conserva las filas y sus identificadores, aunque su contenido coincida |
| El guardado del diario accedía a context después de salir de la pantalla, podía borrar texto nuevo o reportar fallo por una preferencia secundaria | Comprobaciones mounted, protección ante guardado simultáneo y conservación del texto escrito durante la espera. Un fallo de personalización no invalida un guardado ya confirmado |
| La migración solo comprobaba integridad general | Añadida verificación de autenticación de páginas cifradas, versión del esquema y recuento de registros por tabla antes de renombrar la copia |
| Un permiso de red eliminado también en debug/profile impedía usar normalmente el VM Service y las pruebas Flutter en Android | Internet queda permitido únicamente para herramientas de desarrollo en debug/profile. Release lo elimina, y el bloqueo HTTP de la app permanece instalado |
| Firma incompleta podía romper la configuración de Gradle, y la comprobación por nombre de comando no cubría todas las tareas que construyen release | Configuración de firma solo si están los campos; validación durante preReleaseBuild y comprobación del archivo del almacén |
| Faltaba Podfile y el objetivo iOS estaba en 12.0 | Añadido Podfile convencional y alineado el proyecto a iOS 13.0 |
| El proveedor mesh podía consultar ubicación o crear preferencias aunque el servicio de transmisión estuviera bloqueado | Guardas antes de inicializar o solicitar ubicación en la edición bóveda |
| Dependencias SQLite de escritorio/web sin uso en esta edición | Retiradas sqflite_common_ffi y sqflite_common_ffi_web. Se conserva SQLCipher |
| La bienvenida prometía “100% Confidencial” | Sustituido por “Bóveda local cifrada” |

## Qué se verificó aquí

- Se ejecutó scripts/verify_sources.py sobre 97 archivos Dart: XML/plist, permisos declarados, importaciones relativas y paquetes, delimitadores y barreras de privacidad conocidas.
- Se validó pubspec.yaml con un lector YAML.
- Se comprobó la integridad del ZIP final.

Estas comprobaciones NO equivalen a compilar Dart ni ejecutar la aplicación. Flutter/Dart, Xcode, CocoaPods y un dispositivo Android/iOS no están disponibles en este entorno. Tampoco se ha comprobado el manifiesto Android fusionado ni la compatibilidad binaria final de las dependencias.

## Pruebas añadidas, pendientes de ejecutar

- credential_policy_test.dart: límites de contraseña y validación de correo/usuario.
- login_password_test.dart: conservar espacios en contraseña al pulsar Entrar.
- app_lock_provider_test.dart: estado de bloqueo, resultado después de pausa/dispose y desactivación rechazada sin autenticar.
- app_lock_gate_test.dart: ocultar el contenido y conservar el borrador después de desbloquear.
- secure_preferences_test.dart: escritura fallida sin alterar caché y cambios simultáneos serializados.
- vault_session_test.dart: permiso inicial de un solo uso e invalidación al pausar.

Se mantienen las pruebas de política sin red, memoria local y la integración de SQLCipher.

## Cómo comprobar en tu computadora

Dentro de nokni_app:

```sh
flutter --version
flutter pub get
flutter analyze
flutter test
flutter devices
flutter test integration_test/vault_database_test.dart -d ID_DEL_DISPOSITIVO
flutter run -d ID_DEL_DISPOSITIVO
```

Se requiere un Flutter compatible con Dart 3.7.2 o posterior y con las dependencias resueltas. Guardar pubspec.lock después de pub get. Usar un emulador o teléfono de pruebas para la integración. El APK release requiere completar android/key.properties con la firma privada correspondiente; no se añade una firma genérica.

Para repetir solo las comprobaciones estáticas:

```sh
python scripts/verify_sources.py
```

## Precauciones concretas al actualizar

No desinstalar una versión con datos para superar un error de firma o migración. Mantener applicationId y firma compatibles. Probar primero con una copia de datos de prueba: la migración retira los originales sin cifrar después de verificar la copia cifrada.

La bóveda sigue siendo local, para Android/iOS. Esta revisión no habilita Windows/web, IA de red, sincronización ni alertas a terceros. Los límites de seguridad y recuperación de claves se explican en CAJA_FUERTE.md. La compilación, la migración nativa y la ausencia de tráfico real deben verificarse antes de usarla con información sensible.
