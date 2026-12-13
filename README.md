# MiGokyo

> **Proyecto realizado íntegramente con Claude.**
> Todo el código, el diseño, los iconos y los textos de esta aplicación los ha creado [Claude](https://claude.ai), el asistente de IA de Anthropic, en conversación con el autor del repositorio, que definió las ideas, los requisitos y los cambios.

Cuaderno de judo para el móvil y el ordenador.

## Funciones
- **Diario de entrenamientos**: fecha, duración, tipo de trabajo, técnicas practicadas, notas y grado de satisfacción. Incluye un calendario mensual y un buscador.
- **Técnicas**: catálogo de nage-waza y katame-waza con enlace a la explicación de [judo-encyclopedia.com](https://www.judo-encyclopedia.com), a los vídeos del canal del Kodokan y a tus propias notas.
- **Listas**: listas de estudio (por ejemplo, el programa de un cinturón) con técnicas marcadas como dominadas y plantillas del Gokyo.
- **Glosario**: terminología del judo y vocabulario de los nombres de las técnicas, con tarjetas de repaso.
- **Cinturón**: el cinturón de la cabecera muestra tu grado y se puede cambiar.
- **Instalable**: se puede añadir a la pantalla de inicio y funciona sin conexión.

## Datos y sincronización
- Los datos se guardan en el propio navegador y, si lo activas en **Ajustes**, en un Gist privado de tu cuenta de GitHub (`migokyo.json`), que se sincroniza entre dispositivos.
- Para conectar cada dispositivo hace falta un token de GitHub con el permiso **gist**.
- En Ajustes puedes descargar una copia de seguridad o importar datos.

## Actualizar la app
1. Sube los archivos nuevos al repositorio.
2. Cambia el número de `version.json` y `APP_VERSION` en `index.html` (el mismo valor). La app avisará de que hay una versión nueva.

## Créditos
- Desarrollo: realizado íntegramente con Claude (Anthropic).
- Contenidos técnicos enlazados: judo-encyclopedia.com y el canal de YouTube del Kodokan, que pertenecen a sus autores. La app solo enlaza a ellos y no copia sus textos, imágenes ni vídeos.
