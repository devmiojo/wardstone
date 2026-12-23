# Cómo funciona Wardstone

[English](../en/how-it-works.md) · [Português (Brasil)](../pt-BR/como-funciona.md) · Español

Wardstone se ejecuta en la misma máquina que el servidor de [ArcaneMP](https://docs.arcane.mp). El equipo de administración accede desde el navegador por HTTPS, normalmente en el puerto `40130`. Los jugadores no necesitan una cuenta del panel ni una descarga adicional. Consulta la [instalación](instalacion.md) y la [guía de uso](guia-de-uso.md).

## ¿Quién inicia el juego?

**Abre Wardstone primero** para tener el control total. El programa usa su propia carpeta, el ejecutable de ArcaneMP para tu sistema y el inicio automático. Estas opciones tienen prioridad sobre `server.path`, `server.executable` y `server.autoStart`. El panel respeta `server.args` y las opciones de reinicio. Antes de abrir el juego, compara los archivos instalados del puente con las copias integradas.

| Modo en Resumen | Cómo funciona |
|---|---|
| Proceso hijo | Wardstone inicia ArcaneMP, lee su salida y envía comandos por la entrada estándar. Cerrar el panel con Ctrl+C o `Wardstone.exe stop` también detiene el proceso hijo. |
| Conectado a la ventana (Windows) | Si abres ArcaneMP, Wardstone escribe los comandos en la ventana del servidor. La pestaña Consola sigue el registro. El reinicio abre otra ventana con el mismo ejecutable, argumentos y carpeta. Usa **Detener** o escribe `quit`. Cerrar la ventana puede contar como una caída. |
| Observación (Linux) | Si abres ArcaneMP, puedes consultar jugadores, registros y gráficos, enviar mensajes y expulsar jugadores. Para usar comandos, controlar resources, detener o reiniciar, elige **Tomar el control**. Wardstone intenta avisar a los jugadores, envía SIGTERM y, si se agota el plazo, SIGKILL. Luego inicia el juego como proceso hijo con los mismos argumentos y carpeta. Los jugadores se desconectan. |

Para abrir ArcaneMP directamente, el puente `resources/miojo-wardstone/` debe estar instalado. El puente inicia Wardstone en segundo plano o vuelve a conectarse al panel abierto. Hasta que se crea la primera cuenta, el recuadro de acceso se repite cada cinco minutos. Sin terminal interactiva, el puente muestra la ruta del archivo privado y mantiene el código fuera del registro del juego. Protege `panel-output.log`, que recoge la salida del panel en segundo plano.

Si detienes Wardstone, el juego que iniciaste por tu cuenta sigue en marcha. Si detienes el juego, el panel sigue disponible. Tras una caída, `server.autoRestart` hace por defecto hasta tres intentos por hora, con una espera de cinco segundos. En Linux, la recuperación tras una caída en modo de observación inicia un proceso hijo.

## De dónde salen los datos

- **Resources y registros.** Wardstone lee el `package.json` de cada resource y consulta `logs/hogwarts-mp.log` (`server.logFile`) para detectar cambios de estado y errores. Controla los resources mediante la consola del juego.
- **Rendimiento de resources.** Solo si el servidor tiene el comando `resmon`, leído de su consola (mira la [guía de uso](guia-de-uso.md#rendimiento-de-resources)).
- **Jugadores y mundo.** El puente se ejecuta solo en el servidor. Proporciona la lista de jugadores, el chat, las expulsiones, la hora, el clima y el retraso de los scripts. Desde la 0.3.0 también lleva un diario de entradas y salidas, aplica los baneos y la whitelist en `playerConnecting` y, si HMP Foundations está en ejecución, consulta personajes, inventarios y cuentas bancarias. Sin el puente, estas funciones y los avisos de reinicio quedan fuera de servicio. El panel aún puede medir la memoria y la CPU del proceso.
- **Conexiones locales.** El puente escucha en `127.0.0.1:40131` por defecto. El proceso hijo recibe la clave mediante una variable de entorno. El servidor que inicias directamente usa `bridge.key` de la carpeta privada. Cada solicitud lleva una firma HMAC-SHA256 y solo se acepta una vez en 30 segundos. La respuesta incluye una prueba firmada. La clave compartida nunca viaja por HTTP. El puerto local de control del panel usa las mismas comprobaciones.

## Datos privados

Cada servidor necesita sus propios puertos y su carpeta `data/miojo-wardstone/`. Puedes cambiar la ubicación con `MIOJO_WARDSTONE_DATA`. En cada inicio, Wardstone aplica el modo `0700` en Linux o restringe la lista de control de acceso (ACL) de Windows al usuario actual, Administradores y SYSTEM. Si no puede hacer privada la carpeta, el panel se niega a iniciar.

| Archivo o carpeta | Contenido |
|---|---|
| `config.json` | Configuración que se lee al iniciar |
| `setup-code.txt` | Código de un solo uso para la primera cuenta, válido por 60 minutos |
| `accounts.json`, `master.key` | Cuentas y clave que protege los secretos de 2FA y las claves privadas de HTTPS |
| `bridge.key`, `panel.lock` | Clave compartida de firma e información del panel en ejecución |
| `https/` | Cuenta ACME, certificados y claves cifradas |
| `notifications.json` | Webhooks del equipo y de estado (direcciones cifradas), reglas de alerta, id del mensaje de estado |
| `players.json` | Historial de jugadores (nombres, identificadores, IP, sesiones), notas, baneos, whitelist y el token del bot de Discord (cifrado), borrados según `players.retentionDays` |
| `bridge-moderation.json` | Copia de los baneos y la whitelist que usa el puente incluso con el panel apagado |
| `audit.jsonl`, `samples/` | Historial de acciones y muestras de los gráficos |
| `stats/` | `daily.jsonl`: una línea de totales por día para la página Estadísticas (sin nombres, IP ni identificadores), guardada durante `stats.days` días |
| `environment.json`, `config-backups/`, `resource-backups/`, `versions/` | Variables del servidor (valores secretos cifrados), las últimas copias de los archivos editados en Configuración, resources reemplazados y las versiones guardadas por las actualizaciones de ArcaneMP |
| `panel.log`, `server-console.log` | Diagnóstico del panel y registro de la consola del juego |

## ¿Quién puede entrar?

- **Contraseñas.** Wardstone guarda hashes scrypt con un valor aleatorio por contraseña. Usa entre 12 y 128 caracteres, al menos seis distintos, sin incluir el nombre de usuario aunque cambies las mayúsculas. Las contraseñas temporales vencen a las 48 horas.
- **2FA.** La aplicación de autenticación es obligatoria a partir de `security.require2faMinGrade` (por defecto 3). Usa `0` para desactivar la regla por grado. Con `security.require2fa: true`, todos necesitan 2FA. Wardstone cifra los secretos con AES-256-GCM.
- **Intentos fallidos.** Por defecto, cinco fallos en 15 minutos generan un bloqueo de 15 minutos. El recuento es independiente por IP y por usuario (`login.attempts`, `login.windowMinutes`, `login.lockMinutes`).
- **Navegador conocido.** Tras un inicio de sesión completo, el navegador recibe una cookie firmada y puede intentar acceder a esa cuenta aunque haya un bloqueo por usuario. Siguen vigentes el bloqueo por IP, la contraseña y el 2FA. Restablecer la contraseña invalida la cookie.
- **Sesiones.** Por defecto, la sesión termina tras 30 minutos de inactividad o 12 horas en total. Las actualizaciones en vivo no cuentan como actividad. Reiniciar el panel cierra todas las sesiones.
- **Reglas de acceso.** `security.allowedIps` acepta IPv4, IPv6 y rangos CIDR. Una lista vacía acepta cualquier IP. `allowedHosts` restringe los nombres de host aceptados. Para realizar cambios, el origen del navegador debe coincidir con el host. `permissions` establece el grado mínimo por acción. Solo un grado superior con `accounts.manage` puede administrar una cuenta existente. Entre grados iguales, usa la [CLI local](guia-de-uso.md).

## Tokens de API y automatización

En **Mi cuenta → Tokens de API**, elige un nombre, los permisos mínimos y una fecha de caducidad opcional. La creación requiere `tokens.manage` (grado 3 por defecto). Cada cuenta admite hasta 20 tokens. Si dejas las IP en blanco, solo se admiten `127.0.0.1` y `::1`. Para el acceso remoto, indica IP o rangos CIDR y usa HTTPS. Se siguen aplicando las reglas globales de IP y Host.

Copia el token al crearlo y guárdalo en un archivo privado. Con el permiso `console`, ejecuta `Wardstone.exe console "ensure test-res" --token-file token.txt` en la máquina del panel o define `MIOJO_WARDSTONE_TOKEN` y omite la opción de archivo. Nunca pases el secreto como argumento. En Linux usa `./wardstone`. Los scripts también pueden enviar el JSON `{"command":"ensure test-res"}` mediante `POST /api/console` con `Authorization: Bearer <token>`.

El token funciona sin sesión de navegador ni 2FA y queda limitado a los permisos actuales de su creador. El panel solo guarda el hash del secreto en `tokens.json`. Revoca tus tokens en la misma pantalla. El grado 3 puede revocar los de cualquier cuenta.

## Qué sale de esta máquina

Wardstone solo hace estas conexiones de salida, todas por HTTPS y solo cuando la función está en uso:

- **Webhooks de Discord** (`discord.com`, `ptb.`/`canary.` y `discordapp.com`), solo después de que añadas uno en **Notificaciones**: los mensajes de eventos para el equipo y el mensaje público de estado. Llevan el evento, el nombre del servidor que elegiste, conteos de jugadores y algunos detalles como la versión, el nombre de un resource o la letra de un disco (`C:` o `/`). Nunca llevan `config.json`, claves, sesiones ni direcciones de webhook, IP o identificadores de jugadores, chat ni salida de la consola. Los eventos de moderación llevan el nombre del jugador, quién actuó y el motivo. Los botones de enlace vienen solo de lo que escribiste. La dirección del webhook se guarda cifrada y solo se envía a Discord.
- **API de Discord** (`discord.com/api/v10/users/<id>` y `cdn.discordapp.com`), solo si guardas un token de bot en **Moderación**: al abrir la ficha de un jugador con ID de Discord, para mostrar el nombre y el avatar. Solo lleva ese ID y el token.
- **API de releases de MafiaHub** y su almacenamiento de descargas, para comprobar y aplicar actualizaciones de ArcaneMP y para la primera instalación en una carpeta vacía (solo los archivos de servidor).
- **GitHub** (`api.github.com`, `github.com` y sus hosts de descarga `release-assets.githubusercontent.com` / `objects.githubusercontent.com`), solo cuando instalas HMP Foundations: la lista de releases y el ZIP del paquete.
- **MariaDB Foundation** (`downloads.mariadb.org` y el espejo https al que redirige la descarga), solo cuando instalas HMP Foundations en Windows: la lista de versiones y el ZIP de MariaDB, verificado con el SHA-256 que publica la API.
- **Feed de actualización de Wardstone** (`updates.panelFeed`, `miojo.dev.br` por defecto) y la dirección de descarga que anuncia, para comprobar y descargar un Wardstone nuevo. Desactívalo con `updates.panelMode: "off"`.
- **Let's Encrypt**, para el certificado (`https.mode: "auto"`).

Leer el rendimiento de resources envía los comandos `help` y `resmon` a la consola del servidor del juego (canal local, nada sale de la máquina) y solo cuando el propio Wardstone inició ese servidor.

## Integridad y alcance

El aviso **Versión no oficial / modificada** (“Unofficial / modified build”) aparece si la firma de la release integrada en el ejecutable falta o no coincide con el archivo. La firma cubre el ejecutable completo, incluidas la interfaz web y el puente, así que una compilación hecha por ti no la tiene. La consola y la auditoría también registran el aviso. Esta comprobación de seguridad nunca bloquea el uso ni funciona como DRM. Un verificador alterado podría ocultar el aviso. Antes de introducir credenciales, verifica el ZIP con una copia de confianza obtenida por separado.

Wardstone administra un servidor por instancia. Salvo la primera instalación de ArcaneMP, de HMP Foundations y de su base de datos (e iniciar y detener esa base de datos), no actualiza mods, edita archivos del juego (salvo `server.json`, `data/*.json`, las variables del servidor y las carpetas de resources en las páginas de configuración), administra la base de datos ni bloquea el regreso de jugadores expulsados.

## Licencia

© 2026 miojo.dev.br. Todos los derechos reservados. La [licencia](../../LICENSE) autoriza el uso gratuito en servidores propios, incluidos los comerciales. Mantén visibles e intactos los avisos de derechos de autor y **Wardstone by miojo.dev.br**. Solo puedes compartir versiones oficiales completas y sin cambios, gratis y con un enlace a [miojo.dev.br](https://miojo.dev.br/). Se prohíben la modificación, el cambio de marca, la reventa y cualquier otra redistribución.

Wardstone es independiente y no tiene afiliación ni cuenta con el respaldo de ArcaneMP, MafiaHub, Hogwarts Legacy o Warner Bros. (WB).
