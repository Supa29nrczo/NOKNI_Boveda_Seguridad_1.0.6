Estado actual: consulta **REVISION_SEGURIDAD_1.0.6.md** y los registros de validacion/. Lo siguiente conserva la documentación de revisiones anteriores.

# NOKNI Bóveda privada

Para el estado actual de Flutter y las comprobaciones de esta entrega, consulta REVISION_FLUTTER.md.

Edición del 5 de noviembre de 2026. Código fuente modificado; pendiente de compilación y pruebas en dispositivo. No es una certificación de seguridad ni una aplicación invulnerable.

La revisión de errores posterior está documentada en REPARACIONES.md.

## Qué cambia

| Área | Comportamiento de esta edición |
|---|---|
| Conversaciones, diario, notas y registros SQLite | Base cifrada con SQLCipher y clave aleatoria de 32 bytes guardada en el almacén seguro del sistema |
| Preferencias y memoria estructurada | Se migran desde preferencias ordinarias al almacén seguro; cambios serializados y errores visibles para quien los invoca |
| Apertura | Exige autenticación del dispositivo antes de cargar datos o proveedores |
| Segundo plano | Bloqueo de la interfaz al perder foco o pasar al segundo plano; una autenticación anterior no debe desbloquear tras una pausa |
| Servidor, respaldos remotos y sincronización | Bloqueados por política fija, incluso si las preferencias antiguas decían que estaban habilitados |
| IA/Ollama | No se envían mensajes ni solicitudes. El chat usa respuestas locales básicas; no contiene un modelo de IA ejecutándose dentro del teléfono |
| Red mesh y mensajes a otros dispositivos | Inicialización y envío bloqueados; acceso de otros usuarios retirado del chat |
| Mapas y ubicación | Pantalla sustituida por información de privacidad; no se carga el mapa desde la navegación habitual |
| Alertas externas | Deshabilitadas, incluidos contactos de emergencia automáticos. Esta edición no avisa a terceros |
| Exportación y portapapeles de la aplicación | Bloqueados para datos y diagnóstico |
| Teclado de chat y diario | Se solicita desactivar aprendizaje personalizado, sugerencias, autocorrección y selección interactiva |
| Android | Release sin permisos de Internet, Bluetooth, ubicación o llamadas; debug/profile permiten Internet para el VM Service de Flutter, con HTTP de la app bloqueado; conserva biometría. FLAG_SECURE, reglas de exclusión de respaldos y HTTP deshabilitado |
| iOS | Keychain accesible con dispositivo desbloqueado, ligado al dispositivo; exclusión de respaldo de directorios de datos y cobertura de la ventana al perder actividad |
| Cuentas | Una cuenta por dispositivo. Alta comprobada en transacción; migración de varias cuentas se detiene para no mezclar historiales |
| Registros de consola | Retiradas las llamadas a print/debugPrint de lib/ para reducir filtraciones accidentales |
| Distribución Android | Una compilación release exige configurar una firma propia; no utiliza automáticamente una clave de depuración |

La edición conserva el refuerzo anterior de contraseñas: PBKDF2-HMAC-SHA256 con 600000 iteraciones, sal aleatoria, actualización de hashes antiguos después de un login correcto y nuevos registros con contraseñas de 12–128 caracteres.

## Alcance de plataforma

Se permite abrir la bóveda en Android e iOS. Windows, Linux, macOS y web muestran una pantalla de incompatibilidad antes de inicializar datos. No hay una alternativa SQLite sin cifrar. Para una edición Windows se necesita integrar y probar un motor cifrado y un almacén de claves nativos equivalentes.

## Migración de una instalación existente

1. La app pide primero desbloqueo del dispositivo.
2. Conserva el archivo SQLite original durante la exportación a un archivo cifrado temporal con SQLCipher.
3. Comprueba disponibilidad de SQLCipher e integridad de la base, cierra y renombra la copia cifrada. Conserva user_version para actualizar el esquema de forma normal.
4. Abre y verifica el archivo cifrado antes de retirar el original y sus archivos auxiliares. Si falla antes de completar la exportación, el origen se conserva y la app no lo utiliza como alternativa sin cifrado.
5. Migra respaldos de usuarios y preferencias al almacén seguro antes de retirar sus copias ordinarias.

Si encuentra varias cuentas o un respaldo de cuenta sin su base de datos, detiene la apertura y exige recuperar/separar esos datos explícitamente. No elimina ese respaldo huérfano. No desinstales la app para resolver un fallo. Para actualizar una instalación es necesario conservar applicationId y una firma compatible; cambiar de certificado requiere planificar la migración antes de quitar la instalación anterior.

La migración no garantiza borrado forense de bloques antiguos en memoria flash, copias del sistema o respaldos realizados anteriormente. No borra datos que versiones anteriores ya enviaron a un servidor. Esas copias requieren una gestión separada con su propietario.

## Preparar y comprobar

Desde nokni_app, con Flutter instalado:

```sh
flutter pub get
flutter analyze
flutter test
flutter test integration_test/vault_database_test.dart -d ID_DEL_DISPOSITIVO
```

Usar un emulador/dispositivo de pruebas. La integración verifica exportación de SQLite a SQLCipher, persistencia, rechazo de una clave incorrecta, ausencia del marcador de prueba en el archivo y detención ante varias cuentas. Las pruebas unitarias verifican la política fija y que los servicios de chat/backend no intenten crear conexiones al invocarse directamente. La simulación de almacenamiento seguro en pruebas unitarias no demuestra seguridad de Keystore/Keychain reales.

Las antiguas pruebas basadas en SQLite de escritorio se conservan como referencia en docs/pruebas_anteriores y se sustituyen por pruebas de política e integración nativa. No se activa un modo sin cifrado para hacerlas pasar.

En este entorno no están instalados Flutter/Dart: no se han resuelto las nuevas dependencias, compilado el código ni ejecutado las pruebas Flutter. El lockfile anterior se retiró para resolver el nuevo grafo con pub get. Resolver, revisar y conservar el nuevo pubspec.lock antes de distribuir.

### Firma Android

Crear un almacén privado con keytool, guardar fuera del repositorio y copiar android/key.properties.example a android/key.properties con valores reales. No compartir claves ni contraseñas. Después:

```sh
flutter build apk --release
```

Para iOS: configurar firma de Xcode, ejecutar pub get y construir/probar en un dispositivo autorizado. Verificar soporte de SQLCipher, autenticación del sistema y permisos de Keychain en la configuración de firma utilizada.

## Pruebas manuales obligatorias

- Cancelar la autenticación inicial: no debe cargar datos ni permitir navegar detrás de la pantalla de bloqueo.
- Entrar al diario, cambiar de app, bloquear el teléfono y volver: debe pedir nueva autenticación. Probar pausa real durante una autenticación pendiente.
- Probar el botón Atrás, teclado físico y accesibilidad mientras está bloqueada.
- Crear diario/chat, cerrar y reabrir; comprobar el cifrado y rechazo de otra clave en un dispositivo de pruebas.
- Verificar actualizaciones con una cuenta real de prueba y reinicios durante la migración; conservar la instalación original si hay fallos.
- Inspeccionar el APK fusionado: una dependencia no debe haber vuelto a incorporar permisos de comunicación. Capturar tráfico durante chat, diario y navegación: no debe haber envíos de datos.
- Probar capturas y vista de apps recientes. Android restringe capturas con FLAG_SECURE; iOS no ofrece aquí una prohibición general de capturas mientras la app está visible.
- Confirmar en Android/iOS que las exclusiones de respaldo son respetadas por el dispositivo y sus herramientas de copia.
- Verificar que la pérdida del almacén de claves bloquea la apertura sin generar una nueva base vacía encima de los datos cifrados.

## Límites honestos

Nadie puede garantizar invulnerabilidad al hackeo. El diseño protege datos guardados y bloquea las rutas de comunicación conocidas del proyecto, pero no protege por completo frente a un sistema operativo comprometido, root/jailbreak, malware con acceso suficiente, ingeniería inversa, una persona que conozca el desbloqueo del dispositivo, cámaras externas o teclados de terceros que ignoren las opciones solicitadas.

El desbloqueo actual es una barrera de aplicación apoyada en el sistema. No se afirma que la clave esté ligada criptográficamente a cada autenticación biométrica. Mientras la app está abierta hay datos descifrados en memoria; no se garantiza borrado de memoria al bloquear. La clave no tiene una recuperación remota: perderla puede hacer irrecuperables los datos.

Antes de usar información sensible en producción: resolver dependencias, compilar, ejecutar las pruebas, medir el tráfico real y realizar una auditoría independiente de la versión que se va a distribuir.

## Referencias técnicas

- SQLCipher: https://www.zetetic.net/sqlcipher/sqlcipher-api/
- Migración desde SQLite: https://www.zetetic.net/sqlcipher/encrypting-plaintext-databases/
- Plugin SQLCipher: https://pub.dev/packages/sqflite_sqlcipher
- Android y respaldos: https://developer.android.com/guide/topics/manifest/application-element
- Keychain: https://developer.apple.com/documentation/security/ksecattraccessiblewhenunlockedthisdeviceonly
