# Recovery Connect Clean

Portal de descargas y actualizaciones para Windows x64.

Desde **1.0.5**, los usuarios pueden ver y copiar los correos electrónicos completos en chats, campos, tooltips y notificaciones. Actualiza desde **Buscar actualizaciones** y reinicia la aplicación para aplicar el cambio.

Variante independiente de Recovery Connect para Lawyers Legal: oculta las tarjetas «Anuncio de Facebook» y «Anuncio de Instagram», su miniatura y el acceso a sus detalles. El saludo y los mensajes del chat se conservan.

La versión **1.0.2** amplía la detección de tarjetas con títulos divididos, texto adicional o etiquetas de accesibilidad. Actualiza desde **Buscar actualizaciones** y reinicia la aplicación para aplicar el cambio.

Desde **1.0.1**, esta versión es de atención manual: se retiraron el modo IA, su botón y panel, las claves API, las respuestas automáticas, la transcripción y el envío automático al CRM. No requiere configurar Gemini ni OpenAI.

## Descargar

| Archivo | Uso |
| --- | --- |
| **[Instalador para Windows x64](https://github.com/indignatesilentdark/recovery-connect-clean-updates/releases/latest/download/Recovery-Connect-Clean-Windows-x64-Setup.exe)** | Instala la aplicación y crea accesos en Inicio y el escritorio. |
| [Versión portable ZIP](https://github.com/indignatesilentdark/recovery-connect-clean-updates/releases/latest/download/Recovery-Connect-Clean-Windows-x64.zip) | Extrae los archivos en una carpeta y abre `Recovery Connect Clean.exe`. |
| [Ejecutable portable](https://github.com/indignatesilentdark/recovery-connect-clean-updates/releases/latest/download/Recovery-Connect-Clean.exe) | Descarga directa del ejecutable. |
| [SHA256SUMS](https://github.com/indignatesilentdark/recovery-connect-clean-updates/releases/latest/download/SHA256SUMS) | Sumas de comprobación de los archivos de la versión. |

[Ver la última versión y sus novedades](https://github.com/indignatesilentdark/recovery-connect-clean-updates/releases/latest) · [Historial de versiones](https://github.com/indignatesilentdark/recovery-connect-clean-updates/releases)

## Primer inicio

1. Instala y abre **Recovery Connect Clean**.
2. Vincula tu WhatsApp mediante el código QR.
3. Atiende los chats manualmente desde la aplicación.

La instalación utiliza `%LOCALAPPDATA%\Programs\Recovery Connect Clean`. La sesión y los ajustes se guardan en `%APPDATA%\RecoveryConnectClean`. Es independiente de Recovery Connect; requiere su propia vinculación y configuración inicial.

## Próximas actualizaciones

La aplicación comprueba este canal al iniciar y periódicamente mientras permanece abierta. Descarga y verifica las nuevas versiones con SHA256; se aplican al volver a abrir la aplicación o al pulsar **Reiniciar y actualizar**. Conserva la sesión y los ajustes, sin volver a ejecutar el instalador. El botón **Buscar actualizaciones** permite consultar manualmente.

## Alcance y privacidad

La ocultación del origen publicitario es local y visual: no borra mensajes ni los datos que conserva WhatsApp, y no cambia lo que aparece en otros dispositivos. Las reglas pueden necesitar mantenimiento si WhatsApp cambia su interfaz.

Este repositorio contiene documentación pública y archivos de distribución. No incluye sesiones de WhatsApp, conversaciones, fichas de clientes ni claves API. El código de la aplicación se mantiene en un repositorio privado independiente.

Proyecto independiente basado en [WhatsApp Desk](https://github.com/vianziro/Whatsapp-Dekstop), con licencia MIT y avisos de terceros incluidos en el ZIP y el instalador. No es una aplicación oficial de WhatsApp o Meta.
