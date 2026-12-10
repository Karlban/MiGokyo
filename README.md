# MiGokyo

Cuaderno de judo para el móvil y el ordenador: diario de entrenamientos con calendario y grado de satisfacción, catálogo de técnicas enlazado a [judo-encyclopedia.com](https://www.judo-encyclopedia.com) y al canal del Kodokan, listas de estudio (por ejemplo, el programa de un cinturón) y glosario con tarjetas de repaso.

## Datos y sincronización
- Los datos se guardan en el propio navegador y, si lo activas en **Ajustes**, en un Gist privado de tu cuenta de GitHub (`migokyo.json`), que se sincroniza entre dispositivos.
- Para conectar cada dispositivo hace falta un token de GitHub con el permiso **gist**.
- En Ajustes puedes descargar una copia de seguridad o importar datos.

## Actualizar la app
1. Sube los archivos nuevos al repositorio.
2. Cambia el número de `version.json` y `APP_VERSION` en `index.html` (el mismo valor). La app avisará de que hay una versión nueva.
