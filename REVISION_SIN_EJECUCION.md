# NOKNI 1.0.5+6

Revisión de código del ZIP nokni_app(2).zip.

## Correcciones

- ThemeProvider descarta lecturas finalizadas después de dispose. Solo cambia el modo oscuro tras confirmar su guardado. Una lectura inicial atrasada no sustituye una elección más reciente.
- ChatProvider marca el envío como pendiente antes de iniciar las tareas asíncronas. Rechaza envíos simultáneos y descarta respuestas que llegan después de borrar la conversación o cerrar el proveedor.
- La carga inicial de estilo del chat conserva valores predeterminados si falla el almacenamiento.
- El chat pasaba siempre señales de riesgo al monitor. Ahora transmite la señal de crisis cuando el agente la detecta y permite al monitor evaluar el contenido.
- DailyCheckinCard captura los fallos de lectura y guardado, vuelve a habilitar sus controles y muestra un mensaje para reintentar.

## Comprobaciones

Se ejecutó scripts/verify_sources.py sobre 98 archivos Dart. Pasaron sus controles de archivos XML, plist, permisos declarados, importaciones, paquetes y delimitadores. También se validaron pubspec.yaml, pubspec.lock y la integridad del ZIP.

Esta revisión se realizó sin instalar ni ejecutar Flutter. La compilación y las pruebas de esta versión quedan pendientes. Los resultados de ejecución de informes anteriores corresponden a las versiones indicadas en esos informes.

Se añadieron pruebas de regresión en chat_lifecycle_test.dart y theme_lifecycle_test.dart. Cubren respuestas pendientes al borrar o cerrar el chat, rechazo de envíos simultáneos y carga de tema después de dispose. Quedan pendientes de ejecución junto con las pruebas existentes.

## Previsualización

previsualizacion/NOKNI_vista_estatica.png representa seis pantallas a partir de los widgets, colores y textos del código. Usa ejemplos ficticios. Las dimensiones, los iconos y el desplazamiento se han aproximado para presentar la interfaz en una lámina. No es una captura de una app ejecutada.

## Archivos generados del equipo

El ZIP de entrega excluye .dart_tool, las cachés de compilación y las rutas locales de Windows. Esos archivos se regeneran al resolver las dependencias del proyecto en el equipo donde se vaya a compilar.
