# Revisión de ejecución y seguridad — NOKNI 1.0.6+7

## Resultado y alcance

Se revisó el ZIP 1.0.5 adjunto. Esta entrega corrige fallos reproducibles y refuerza el control de acceso local. No es una certificación de seguridad, ni garantiza ausencia total de errores o ataques. El código y las pruebas nativas están preparados para Android/iOS; no se habilitó una alternativa sin cifrado en escritorio o web.

## Correcciones

- **Sesiones y concurrencia:** inicio, restauración, alta, cierre y eliminación de cuenta se ordenan en el servicio local. El proveedor invalida respuestas de operaciones anteriores; cerrar sesión no puede ser revertido por una restauración o un login tardío. Las mutaciones posteriores a dispose se descartan.
- **Rutas privadas:** home, chat, diario, ejercicios, mapa deshabilitado, configuración, bienestar y bienvenida de cuenta exigen sesión. La comprobación se mantiene después del arranque y oculta la ruta privada cuando termina la sesión. El bloqueo del dispositivo sigue siendo obligatorio.
- **Intentos de contraseña:** contador único por bóveda guardado en almacenamiento seguro. Cinco fallos generan 30 segundos de espera; fallos posteriores aumentan la espera hasta 15 minutos. Un acierto reinicia el contador. Cambiar de usuario o reiniciar la app no reinicia el contador. Lecturas/escrituras fallidas detienen el inicio de sesión. Este control usa la hora del dispositivo; no ofrece resistencia a manipulación del SO o del reloj por un atacante con control suficiente.
- **Registro:** una consulta fallida de cuenta deja una pantalla de reintento, sin asumir que se puede crear otra cuenta. Se evitan envíos duplicados y se sustituyen excepciones internas por un mensaje genérico para no mostrar detalles de SQL o credenciales.
- **Pantallas de bloqueo:** contenido desplazable y área segura para ventanas bajas, orientación horizontal y texto ampliado.
- **Recuperación de contraseña:** el servicio local deja de simular un restablecimiento por correo que no existe en esta edición desconectada. Rechaza explícitamente esa operación.
- **SQLCipher:** se activa y comprueba cipher_memory_security en la apertura y migración. Amplía el saneamiento de las asignaciones del motor; no borra cadenas de Dart ni elimina los datos que la interfaz necesita tener en memoria.
- **Integración:** inicialización mediante IntegrationTestWidgetsFlutterBinding. Se añade un caso de creación de bóveda nueva y rechazo de páginas alteradas; se conservan los casos de migración, clave incorrecta, clave ausente y varias cuentas. Las claves y archivos de prueba son independientes de la base de producción.

Se conservan SQLCipher, claves aleatorias guardadas por el sistema, PBKDF2 con sal aleatoria, bloqueo obligatorio, rechazo de copias sin cifrar, restricciones de red/exportación y medidas nativas de privacidad de la edición anterior.

## Verificación realizada

- Flutter 3.47.9 y Dart 3.13.7; resolución de dependencias con --enforce-lockfile, sin actualizar versiones mayores.
- flutter analyze --no-pub: sin hallazgos, incluyendo lib, test e integration_test.
- flutter test --no-pub --reporter expanded --test-randomize-ordering-seed=9471: 45 pruebas aprobadas.
- Tres regresiones se reprodujeron contra el código original del ZIP: restauración tardía tras logout, notificación tras dispose y desbordamiento del bloqueo con texto ampliado. Las pruebas correspondientes pasan con los cambios.
- Comprobación auxiliar con SQLCipher 4.12.0 community en Linux: exportación, versión de esquema, integridad, memoria saneada, cabecera cifrada, rechazo de otra clave y rechazo de contenido alterado. El script utiliza datos ficticios y archivos temporales. **No sustituye la ejecución del plugin móvil**, cuya dependencia Android fijada es SQLCipher 4.10.0.
- Segunda verificación desde una extracción limpia del paquete: flutter clean, pub get --offline --enforce-lockfile, analyze sin hallazgos y las 45 pruebas aprobadas con semilla distinta (26011). Se registra en validacion/limpia.log.

Los registros de las comprobaciones están en validacion/. El registro de regresiones contiene fallos esperados del código anterior; sqlcipher_engine.log contiene mensajes HMAC esperados de las pruebas negativas. No son fallos de las pruebas actuales.

## Límites y trabajo nativo pendiente

Esta revisión no ejecutó la app ni compiló un APK/IPA de esta versión. No hay teléfono/emulador Android ni Xcode/iOS disponibles para verificar biometría, Keystore/Keychain, migración y protección de pantalla reales. Las pruebas unitarias usan simulaciones de los complementos nativos.

El desbloqueo actual es una barrera de aplicación. La clave de cifrado **no está ligada criptográficamente a cada autenticación del dispositivo** mediante una operación nativa con clave de acceso restringido. Implementar y probar esa vinculación es un refuerzo prioritario antes de considerar la app una bóveda de alta seguridad. El control booleano de local_auth no demuestra esa propiedad.

La base y las preferencias permanecen accesibles al proceso después de abrirse; bloquear la interfaz no garantiza vaciado de toda la memoria. Root/jailbreak, instrumentación del proceso, un SO comprometido o el conocimiento del código de desbloqueo pueden superar las protecciones locales. Se requiere una auditoría independiente de la compilación de distribución y pruebas de tráfico real. La eliminación de archivos antiguos no garantiza borrado forense de memoria flash.

No desinstales ni borres los datos para resolver una migración fallida. Conserva la firma Android existente al actualizar. Las pruebas de integración deben ejecutarse en una instalación de pruebas; no requieren borrar datos de producción.

## Repetir las pruebas

Desde nokni_app en una computadora con Flutter compatible:

```powershell
flutter pub get --enforce-lockfile
flutter analyze --no-pub
flutter test --no-pub --test-randomize-ordering-seed=9471
flutter devices
flutter test integration_test/vault_database_test.dart -d ID_DEL_DISPOSITIVO
```

## Referencias primarias

- https://mas.owasp.org/MASWE/MASVS-AUTH/MASWE-0020/
- https://www.zetetic.net/sqlcipher/sqlcipher-api/#cipher_memory_security
- https://docs.flutter.dev/testing/integration-tests
