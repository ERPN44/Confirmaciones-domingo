# Confirmaciones Domingo

Aplicación web beta para administrar convocatoria, asistencia, solicitudes de invitados, grupos manuales y publicación de la tarjeta de salidas.

## Estado actual
- Versión visible: **1.4 · Confirmación por WhatsApp**.
- Toda la información se guarda localmente en el navegador del dispositivo.
- No utiliza Firebase, base de datos, servidor ni sincronización entre teléfonos.

## Respaldo y restauración
Desde la pestaña **Publicar**:
1. Seleccionar **Descargar respaldo** para guardar un archivo JSON con jugadores, confirmaciones, invitados, grupos y datos de la convocatoria.
2. Para recuperar la información, seleccionar **Importar respaldo** y elegir el archivo JSON.
3. La importación reemplaza los datos locales actuales; la aplicación solicita confirmación antes de hacerlo.

Se recomienda descargar un respaldo después de cada jornada y guardarlo en un lugar seguro. La copia de respaldo no se genera automáticamente.

## Uso
Abrir `index.html` en un navegador moderno. Registrar jugadores solo por nombre, capturar asistencia, revisar invitados, asignar hándicap de 0 a 36 al armar cada grupo, armar grupos de 4 o 5, asignar a cada grupo su horario y lugar de salida (hoyo 1 o 10), y validar antes de generar el texto para WhatsApp.


## Confirmación de participantes · versión 1.4
- Comparte el enlace `https://erpn44.github.io/Confirmaciones-domingo/?confirmar=1` en el grupo de WhatsApp.
- El participante solo ve el formulario de nombre y las opciones Voy / No voy.
- Al enviar, se abre WhatsApp dirigido al organizador (México: +52 871 211 7110), con el texto de confirmación preparado.
- El participante debe pulsar Enviar en WhatsApp. La confirmación no se registra automáticamente en el panel: el organizador la revisa y captura manualmente.
- No requiere Firebase ni base de datos; el formulario solo prepara el mensaje de WhatsApp.
