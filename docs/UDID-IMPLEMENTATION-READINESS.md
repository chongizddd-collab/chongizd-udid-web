# CHONGIZD UDID — estado y preparación

Este repositorio contiene la interfaz estática del portal CHONGIZD UDID.

## Estado actual

- La interfaz se publica con GitHub Pages.
- La página no genera ni obtiene por sí sola el UDID.
- GitHub Pages no ejecuta funciones de servidor.
- El estado de inscripción debe permanecer pendiente hasta que un backend verifique una respuesta legítima del servicio de Apple.
- No se debe confiar en un UDID enviado desde el navegador, parámetros de URL ni respuestas de una página de terceros.
- No se debe mostrar “dispositivo autorizado” sin una verificación real del servidor.

## Arquitectura pendiente

1. Mantener esta web como interfaz pública.
2. Desplegar el backend en un servicio HTTPS que ejecute funciones de servidor.
3. Implementar el flujo de inscripción Apple que corresponda y verificar compatibilidad con las versiones de iOS admitidas.
4. Validar criptográficamente la respuesta firmada por Apple y vincularla a una transacción temporal iniciada por el usuario.
5. Entregar al frontend únicamente el resultado mínimo necesario y el UDID después de la validación.
6. Añadir límites de solicitudes, protección contra repetición, registros sin identificadores sin procesar y controles de acceso para cualquier panel administrativo.

## Requisitos antes de habilitar el registro

- Una organización/persona adulta responsable y autorizada para administrar el servicio.
- Dominio HTTPS estable.
- Identidad/certificado de firma compatible con el flujo Apple aplicable, obtenido legítimamente.
- Backend y secretos almacenados como variables seguras del proveedor; nunca en este repositorio.
- Aviso claro de finalidad, consentimiento explícito, plazo de conservación y mecanismo de eliminación.
- Pruebas en dispositivos físicos compatibles: respuesta válida, firma inválida, certificado no confiable, transacción vencida y repetición.
- Revisión de privacidad y autorización antes de recopilar identificadores persistentes de dispositivos.

## Seguridad y privacidad

El UDID es un identificador persistente del dispositivo. Solicitarlo solo cuando sea necesario, explicar para qué se usará y evitar compartirlo públicamente. No recopilar IMEI, número de serie u otros identificadores adicionales si no son imprescindibles. No almacenar UDID sin procesar si basta con un identificador derivado protegido.

No subir aquí archivos .p12, claves privadas, contraseñas, tokens ni perfiles que contengan secretos.

## No habilitar todavía

Hasta que se cumplan y prueben todos los requisitos anteriores, el backend debe responder como no disponible y la interfaz debe mostrar “Registro pendiente”. Esta limitación es intencional y evita afirmar falsamente que un dispositivo está autorizado.
