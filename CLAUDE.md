# tareas-casa

Tareas semanales de casa con puntos y avisos. Uso y comandos en `README.md`; decisiones en `docs/DISENO.md`, léelo antes de proponer cambios.

## Probar
El host no tiene Node: `npm test` se ejecuta dentro de la imagen de la app, sobre una copia del código y nunca con los datos reales (skill `app-casa`, `scripts/pruebas.sh`).
De principio a fin: `test/e2e_app.py` (Playwright, dos móviles). Servidor de pruebas: `TAREAS_PRUEBAS=1`, y `TAREAS_HOY=AAAA-MM-DD` para fijar el día.
La prueba «te han devuelto una tarea» espera solo 20 ms y puede fallar con el equipo cargado: repítela sola antes de buscar un fallo.

## Desplegar
**Un push a `main` publica:** GitHub Actions prueba, sube la imagen a ghcr y el portátil la instala solo esa noche. No hagas push sin permiso expreso. Para no esperar, con la CI en verde: `podman pull` de esa imagen y `systemctl --user restart tareas-casa`.
Repositorio público: antes del commit, `bash deploy/comprobar_limpio.sh`.

## Volver atrás
- **Código:** `git revert` y publicar. Cada versión queda también en ghcr con la etiqueta `versión-commit`.
- **Datos:** `~/.local/share/tareas-casa/tareas.db`, copias diarias en `copias/`. Se restaura con `src/cli.js restaurar` y el servicio parado; orden exacta en el README.

Puertos: 8789 en local, 10000 en Tailscale.

## Reglas
- Se despliega en un portátil como contenedor de Podman del usuario normal (nunca root) y solo es accesible por la tailnet.
- Sin coste, determinista (ningún LLM como pieza central), en español y pensada para el móvil. Preact y htm van en `web/vendor`, sin compilación.
- Toca solo esta app. Nunca `podman system prune`, `podman image prune` ni `podman auto-update` general.
- Nada de datos personales, claves ni el archivo `entorno` en Git.
- Copia de la base antes de desplegar, y prueba para cada cambio.
