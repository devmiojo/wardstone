# Cómo instalar Wardstone

[English](../en/setup.md) · [Português (Brasil)](../pt-BR/instalacao.md) · Español

Necesitas un servidor de ArcaneMP que funcione en Windows x64 o Linux x64. Wardstone es un único ejecutable nativo (unos 9 MB en Windows, 7 MB en Linux) con la interfaz web y el puente integrados. Desde la 0.5.0 no hace falta Node.js. En Linux necesita glibc 2.28 o posterior. Usa la misma cuenta del sistema que ejecuta el juego, sin privilegios de administrador.

## 1. Verificar la descarga

1. Descarga el ZIP oficial `miojo-wardstone-<version>-win-x64.zip` o `miojo-wardstone-<version>-linux-x64.zip` desde <https://miojo.dev.br/wardstone/>.
2. Abre una terminal en la carpeta de una **copia de Wardstone que hayas verificado por otro medio**. Sustituye `<zip>` por la ruta completa de la descarga, entre comillas si contiene espacios.

   | Sistema | Comando |
   |---|---|
   | Windows (Símbolo del sistema) | `Wardstone.exe verify <zip>` |
   | Linux | `./wardstone verify <zip>` |

3. Comprueba que aparezca `OK` y que el código de salida sea 0. Wardstone verifica la firma Ed25519 de `SHA256SUMS.sig` y los hashes SHA-256 de `SHA256SUMS`. El ZIP también contiene el ejecutable, el README, estas guías, `VERSION` y la licencia con los avisos de terceros. Si la verificación falla, detente. El ejecutable del mismo ZIP no puede demostrar la autenticidad de la descarga.

SmartScreen puede mostrar una advertencia porque el EXE carece de firma Authenticode. Solo después de verificar la descarga oficial, elige **Más información → Ejecutar de todas formas** si Windows ofrece esa opción. Mantén SmartScreen activado.

**Antivirus.** Cada versión pasa por VirusTotal (0.6.0: 0/68 en `Wardstone.exe`, 0/64 en el binario de Linux, 0/66 y 0/67 en los ZIP). Los informes están enlazados en la página de descarga. Las versiones 0.4, que integraban Node.js, recibieron un falso positivo de Gridinsoft; el ejecutable nativo de la 0.5.0 no. Un análisis limpio no sustituye la comprobación con `verify` de arriba.

## 2. Iniciar el servidor

1. Detén ArcaneMP. Extrae el ejecutable verificado en la carpeta que contiene `server.json`.
2. En Windows, coloca `Wardstone.exe` junto a `ArcaneMPServer.exe` y haz doble clic en Wardstone. En Linux, coloca `wardstone` junto a `ArcaneMPServer`, ejecuta `chmod +x wardstone` y luego `./wardstone`.
3. Deja abierta la ventana de Wardstone. El programa crea la carpeta privada `data/miojo-wardstone/`, instala o repara `resources/miojo-wardstone/` e inicia ArcaneMP como proceso hijo. Ctrl+C detiene el juego antes de cerrar el panel.

Si haces doble clic en una carpeta que no es un servidor ArcaneMP ni está vacía, Wardstone no la toca: la ventana muestra la ruta y el primer elemento que no pertenece a ella, y el panel se abre en la página **Instalar**, en el paso 1, **Carpeta del servidor**, para elegir la correcta (ver abajo).

### Empezar desde una carpeta vacía (todavía sin ArcaneMP)

Desde la 0.6.0 Wardstone instala ArcaneMP por ti.

1. Coloca el `Wardstone.exe` (o `wardstone`) verificado en una carpeta vacía, por ejemplo `C:\ArcaneMP` o `/opt/arcanemp` de un usuario normal. La carpeta también puede tener el resto del ZIP de Wardstone (`README.md`, `LICENSE`, `docs/`, `VERSION`, `SHA256SUMS*`) y una estructura de ArcaneMP que ya hayas preparado (`server.json`, `resources/`, `data/`, `logs/`). Wardstone nunca llena una carpeta que no reconoce: si hay otra cosa en ella, pide la carpeta del servidor en el paso 1.
2. Haz doble clic (Linux: `chmod +x wardstone` y `./wardstone`). La ventana indica que está en **modo de instalación** y de dónde vendrá ArcaneMP; el juego no se inicia.
3. Crea la cuenta de grado 3 con el código de primer acceso (sección 3 más abajo). El panel abre **Instalar ArcaneMP**, en tres pasos; cada uno aparece cuando el anterior está hecho.
4. **Paso 1, Carpeta del servidor.** Por defecto es la carpeta del propio Wardstone. Wardstone también busca `ArcaneMPServer.exe` (Linux `ArcaneMPServer`) en su carpeta y hasta tres niveles de subcarpetas (por ejemplo el ZIP oficial extraído como `ArcaneMP-1.18.2/server/`) y lista lo que encuentra, con el primero ya seleccionado; también puedes escribir otra ruta completa. Una carpeta con un servidor ArcaneMP se adopta tal cual (sin instalación; el servidor arranca como siempre), una carpeta vacía o nueva (creada en el momento) recibe la instalación, y una carpeta con cualquier otra cosa se rechaza con el nombre del primer elemento que no pertenece a ella. Solo rutas locales completas: nada de carpetas de red (`\\servidor\recurso`), rutas `\\?\` o de dispositivo, URLs ni enlaces (symlinks, uniones). Elegir la carpeta la guarda como `server.path` en `data/miojo-wardstone/config.json` y **Wardstone se reinicia solo** para usarla: la página se recarga cuando vuelve y inicias sesión de nuevo. Los datos del propio Wardstone (`data/miojo-wardstone/`) siguen junto a `Wardstone.exe`.
5. **Paso 2, Token del servidor (obligatorio).** Abre <https://mafiahub.dev/dashboard/servers/new>, acepta los términos de alojamiento del mod, rellena el nombre del servidor, región, idioma, logo, enlaces (Discord, web), IP pública y puerto, copia la clave que genera, pégala y pulsa **Guardar token**. Nombre, región, idioma, logo y Discord se guardan en el panel de MafiaHub, no en `server.json`. El token va a `server.json` (`server-token`; si todavía no existe, se crea un `server.json` mínimo) y nunca se vuelve a mostrar: la página solo indica que está definido, con **Cambiar token**. Pone el servidor en la lista pública y da a los paquetes de resources una clave propia. Sin él la instalación se rechaza.
6. **Paso 3, Instalar.** Revisa la **versión encontrada** y el **origen**. Wardstone descarga la versión más reciente de ArcaneMP directamente de la API oficial (`api.mafiahub.dev`, canal stable) en el momento de la instalación. Wardstone no aloja, no incluye ni redistribuye ArcaneMP. Solo se descargan los tres archivos de servidor de tu plataforma; el cliente del juego nunca se descarga ni se guarda.
7. Rellena los ajustes básicos. Se escriben en `server.json` antes del primer arranque, con todas las claves que exige el juego (`host`, `port`, `map`, `maxplayers`, `server-token`, `password`, `mod.curseforge.mods`): puerto del juego (27015 por defecto, UDP y TCP), máximo de jugadores (1–128, el valor del juego es 32), contraseña (opcional, hasta 64 caracteres ASCII), mods obligatorios de CurseForge (IDs de proyecto, opcional).
8. Abre los puertos que muestra la página (Wardstone nunca abre el firewall por sí solo y no debe ejecutarse como administrador): UDP y TCP del puerto del juego, TCP 27017 solo si algún resource sirve la API del launcher, TCP 40130 para el panel y TCP 80 para el certificado. La página da los comandos `netsh advfirewall` ligados a `ArcaneMPServer.exe` y `Wardstone.exe` (Windows) o los comandos `ufw` (Linux).
9. Pulsa **Instalar**. Wardstone descarga en una carpeta de preparación dentro de `data/miojo-wardstone/`, escribe `server.json` (conservando el token) y coloca los archivos, con `ArcaneMPServer.exe` al final. Si algo falla, lo que se colocó se elimina, `server.json` vuelve a como estaba y la carpeta de preparación se borra.
10. Pulsa **Iniciar servidor**. A partir de ahí Wardstone funciona como en la sección 2, y las versiones nuevas de ArcaneMP llegan por **Actualizaciones**.

En Linux el servidor ArcaneMP necesita glibc 2.38 o más reciente (Ubuntu 24.04, Debian 13 o más reciente); la página avisa cuando la máquina tiene menos.

### Cambiar la carpeta del servidor

En **Configuración**, **Carpeta del servidor** (grado 3 con `server.update` y `config.edit`, solo con Wardstone iniciado por sí mismo, no por el resource) muestra la carpeta actual y, con el servidor del juego detenido, el mismo selector del paso 1. Wardstone guarda la elección y se reinicia solo; después todo usa la carpeta nueva (`server.json`, `resources/miojo-wardstone`, `.database`, HMP Foundations, actualizaciones, logs, lectura de disco). Elegir de nuevo la carpeta del propio Wardstone vacía `server.path`. El Wardstone reiniciado se ejecuta en segundo plano, como después de una actualización de Wardstone. La configuración de la base de datos que ejecuta Wardstone (`data/miojo-wardstone/database.json`) es de Wardstone, no de la carpeta: al alternar entre dos servidores que tienen cada uno su `.database`, revisa la base de datos después del cambio.

### HMP Foundations y la base de datos

HMP Foundations es el paquete oficial de recursos `hmp-*` (cuentas, personajes, inventario, administración y más) y necesita una base de datos MySQL/MariaDB. En la página Instalar, la casilla **Instalar también HMP Foundations + base de datos** viene marcada y se ejecuta justo después de ArcaneMP. En un servidor ya instalado sin ningún recurso `hmp-*`, el Resumen muestra un enlace y la página **Instalar** ofrece **Instalar HMP Foundations + base de datos** (grado 3 con `server.update` y `config.edit`, servidor detenido, una operación a la vez).

- **De dónde viene.** Wardstone descarga la versión más reciente de HMP Foundations directamente de su página oficial en GitHub (<https://github.com/arcane-mp/foundations/releases>) en el momento de la instalación, y solo una cuyo `COMPATIBILITY.md` soporte el ArcaneMP instalado (misma línea principal y no más antiguo que la versión de host que indica; si no, prueba versiones anteriores). En Windows la base de datos es MariaDB: el ZIP sin instalador (winx64) de la serie LTS estable más reciente, descargado en el momento de la instalación del sitio oficial de la MariaDB Foundation (<https://downloads.mariadb.org/rest-api/mariadb/>) y verificado con el SHA-256 que publica ese sitio antes de extraer nada (el archivo puede venir de un espejo que elige la MariaDB Foundation). Wardstone no aloja, no incluye ni redistribuye HMP Foundations ni MariaDB.
- **Qué hace.** Pasos que muestra la página: descargar HMP Foundations, descargar MariaDB, inicializar la base de datos, crear la base de datos y su usuario, escribir la configuración. Solo los `resources/hmp-*` que lista el paquete van a `resources/`; los ejemplos de `examples/config/data` que falten van a `data/` (los que ya existen se mantienen); `data/hmp-mysql.json` se escribe con la contraseña generada y queda legible solo para la cuenta que ejecuta Wardstone. Los gamemodes (`hmp-gamemodes-*.zip`) no se instalan. Se rechaza un servidor que ya tenga un recurso `hmp-*`, un `data/hmp-mysql.json` o una carpeta `.database`. Si algo falla, se quita lo que creó esta ejecución (recursos, archivos de configuración, la carpeta `.database`, variables); los datos de una base de datos que ya existía nunca se tocan.
- **Dónde vive la base de datos (Windows).** `<servidor>\.database\mariadb` (programas), `<servidor>\.database\data` (datos) y `<servidor>\.database\my.ini`. Escucha solo en `127.0.0.1`, en el puerto 3307 o el siguiente libre. Base de datos `hogwartsmp`, usuario `hogwartsmp` (en `localhost` y `127.0.0.1`). Wardstone la inicia antes del juego y espera a que responda, la detiene con `mariadb-admin shutdown` cuando el juego se detiene y al cerrar el panel, y reutiliza la que siga en marcha si el panel se cerró a la fuerza. El Resumen muestra si está en marcha.
- **Contraseñas.** La contraseña de root es aleatoria, se guarda cifrada en `data/miojo-wardstone/database.json` (con `master.key`) y nunca se muestra. La del usuario del juego está en `data/hmp-mysql.json`, que lee el juego. Las contraseñas llegan a los programas de MariaDB por un archivo de opciones privado o por la entrada estándar, nunca por la línea de comandos.
- **Primer administrador.** Wardstone guarda un `HMP_ADMIN_BOOTSTRAP_SECRET` aleatorio como variable secreta del servidor (**Configuración › Entorno**), además de los valores seguros del paquete `HMP_ADMIN_REQUIRE_VERIFIED=true` y `HMP_ADMIN_UNSAFE_ASSERTED_BANS=false` cuando aún no existen. La página muestra el secreto una vez: en el juego, escribe `/admin` y pégalo en el campo oculto; da permisos de administrador solo para esa sesión. Da a tu equipo grupos de administración reales y luego quita la variable.
- **Copia de seguridad.** Con el servidor detenido, copia toda la carpeta `.database`. Con él en marcha: `.database\mariadb\bin\mariadb-dump.exe --host=127.0.0.1 --port=3307 --user=hogwartsmp --password --single-transaction --result-file=hogwartsmp-backup.sql hogwartsmp` (la contraseña está en `data/hmp-mysql.json`; usa el puerto que muestra el Resumen). Guarda también los `data/hmp-*.json`. Wardstone no hace copias de la base de datos por sí mismo.
- **Apagarla.** Detén el servidor: la base de datos se detiene con él. Para dejar de usar la base gestionada, cierra Wardstone, borra `data/miojo-wardstone/database.json` y apunta `data/hmp-mysql.json` a otro MySQL/MariaDB; tras una copia de seguridad, la carpeta `.database` puede borrarse.
- **Linux.** Wardstone no descarga base de datos. Después de colocar los recursos y escribir `data/hmp-mysql.json` (puerto 3306), muestra los programas MariaDB/MySQL que encontró y los comandos a ejecutar (`apt install mariadb-server` y el SQL que crea la base de datos y el usuario con la contraseña generada). Ejecútalos y pulsa **Listo, continuar**; Wardstone prueba entonces el usuario con el cliente `mariadb`/`mysql` del sistema, si lo hay. El servicio del sistema inicia y detiene la base de datos.
- **Las versiones nuevas de HMP Foundations** no se instalan solas: aquí solo se hace la primera instalación.

## 3. Crear la primera cuenta

1. Busca la **URL y el código de configuración** en el recuadro grande de la ventana de Wardstone. El código es de un solo uso y dura 60 minutos. Mientras no haya cuentas, Wardstone reemplaza los códigos vencidos. El código vigente también está en `data/miojo-wardstone/setup-code.txt`.
   Al hacer doble clic en el ejecutable, Wardstone abre el navegador con el código ya rellenado (`MIOJO_WARDSTONE_OPEN_BROWSER=0` lo desactiva). En un PC sin IP pública la URL es `http://127.0.0.1:40130`, sin advertencia de certificado.
2. Abre la URL indicada. Para acceder a distancia, espera a que haya un certificado de confianza: el provisional, que hace que el navegador avise, solo dura los primeros minutos mientras Let's Encrypt emite el definitivo (más, si el puerto 80 está bloqueado).
3. Introduce el código y crea la cuenta de grado 3. Elige una contraseña de 12 a 128 caracteres, con al menos seis caracteres distintos y sin el nombre de usuario. Por defecto, tendrás que agregar Wardstone a una aplicación de autenticación e introducir los seis dígitos que genera.

El código de configuración nunca aparece en `logs/hogwarts-mp.log` ni en `panel.log`. Restringe el acceso a la terminal y a las copias de su salida, incluidos los registros del servicio.

## 4. Configurar HTTPS y el firewall

| Puerto TCP | Quién necesita acceso |
|---|---|
| `40130` | El equipo de administración, desde el navegador por HTTPS. Si es posible, restringe el acceso a sus direcciones IP. |
| `80` | Todo internet, para la emisión y renovación automáticas. Wardstone solo atiende el desafío HTTP-01 de Let's Encrypt en este puerto y redirige las demás solicitudes normales a HTTPS. |
| `40131` | El puente local en `127.0.0.1`. Nunca reenvíes este puerto. |

Revisa el firewall del sistema, el panel del proveedor y el router. Si usas NAT, reenvía el puerto TCP 80 público y el puerto del panel al servidor. Cambia `https.httpPort` solo si el puerto externo 80 apunta a otro puerto local. En Linux, ejecuta `sudo setcap cap_net_bind_service=+ep ./wardstone` en la carpeta del servidor para que Wardstone pueda usar el puerto 80 con una cuenta normal. El permiso queda en el propio archivo `wardstone` (nunca en `node`, que la 0.5.0 no usa), así que vuelve a aplicarlo tras cada actualización o reemplazo del archivo.

Edita `data/miojo-wardstone/config.json` y reinicia Wardstone. Por defecto, el ejecutable detecta una IP pública y solicita un certificado para ella. Dura unos seis días y se renueva automáticamente. Ajusta estos campos según tu red.

- **No se detecta una IP pública.** Con la configuración predeterminada, Wardstone avisa que solo hay acceso local y atiende por HTTP simple en `http://127.0.0.1:40130`, accesible solo desde la propia máquina; los navegadores consideran seguro `127.0.0.1`, así que no hay advertencia de certificado. Para acceder a distancia detrás de NAT (con los puertos reenviados) o si la detección elige otra dirección, escribe la IP pública en `https.publicIp`, deja `https.domain` vacío y reinicia: Wardstone solicita entonces un certificado a Let's Encrypt.
- **Dominio.** Apunta el registro DNS al servidor. En `https.domain` escribe solo el nombre del host. El dominio tiene prioridad sobre la IP. El campo opcional `https.email` indica la dirección de contacto para Let's Encrypt.

El ejemplo usa un dominio y programa un reinicio diario a las 06:00, hora local. Sustituye el dominio y el correo, actualiza los campos correspondientes de tu archivo y conserva los demás. Si `allowedIps` está vacío, se acepta cualquier dirección.

```json
{
  "port": 40130,
  "https": {
    "mode": "auto",
    "domain": "panel.example.com",
    "publicIp": "",
    "email": "admin@example.com"
  },
  "security": { "require2faMinGrade": 3, "allowedIps": [] },
  "schedule": { "restartTimes": ["06:00"], "warnMinutes": [15, 5, 1] }
}
```

### Si el navegador muestra una advertencia

Solo con HTTPS (IP pública o dominio): mientras se espera el certificado o si falla la emisión, Wardstone usa un certificado provisional autofirmado sin HSTS. Normalmente dura solo los primeros minutos; se mantiene mientras el puerto 80 esté bloqueado. La conexión está cifrada, pero el navegador no puede verificar la identidad del servidor. Con una cuenta de grado 3, consulta el estado del certificado en **Resumen** y lee `data/miojo-wardstone/panel.log`. Comprueba el DNS, el reenvío de puertos y si otro programa ocupa el puerto 80. Wardstone vuelve a intentarlo y aplica el nuevo certificado sin reiniciar.

Let's Encrypt restringe las solicitudes repetidas para una misma IP o nombre. Wardstone reutiliza el certificado guardado mientras siga vigente. Para pruebas, configura `https.acmeDirectory` con `https://acme-staging-v02.api.letsencrypt.org/directory`. Los navegadores no confían en los certificados de prueba. Para volver a producción, restaura `https://acme-v02.api.letsencrypt.org/directory` y reinicia. Si necesitas empezar de cero, detén Wardstone, haz una copia de los datos privados y borra **solo** `data/miojo-wardstone/https/` antes de reiniciar. Esto descarta la cuenta ACME y los certificados guardados.

### Certificado propio o proxy inverso

- **Archivos PEM.** En `tls.cert` y `tls.key` indica las rutas de la cadena de certificados y la clave privada. Usa rutas absolutas o relativas a la carpeta de configuración. Wardstone selecciona automáticamente el modo `"manual"` de `https.mode` y vuelve a cargar los archivos cuando cambian.
- **Proxy inverso HTTPS local.** Vacía ambas rutas TLS. Configura `bind` con `"127.0.0.1"`, `https.mode` con `"off"` y `trustProxy` con `true`. Reenvía las solicitudes a `http://127.0.0.1:40130`, conserva el `Host` original y envía `https` en `X-Forwarded-Proto` y la IP del cliente en `X-Forwarded-For`. El panel rechaza el inicio con HTTP sin cifrar en una dirección pública.

**Activa `trustProxy` solo en una máquina donde ningún otro usuario pueda ejecutar programas.** Cualquier programa local podría atribuirse otra dirección y eludir `security.allowedIps` o los bloqueos por IP.

## Otras formas de iniciar

Con el puente instalado, puedes abrir ArcaneMP directamente. El resource inicia Wardstone en segundo plano o vuelve a conectarse al panel abierto. En Windows, el panel controla la ventana del servidor. En Linux, empieza en modo de observación. **Tomar el control** reinicia el juego y desconecta a los jugadores. Consulta los [modos de control y la seguridad](como-funciona.md).

Para el inicio automático, usa una cuenta normal dedicada. Si se ejecuta como Administrador, SYSTEM o root, Wardstone registra una advertencia y avisa a las cuentas de grado 3.

- **Programador de tareas de Windows.** Crea una tarea que se ejecute al arrancar el sistema. Indica la ruta completa de `Wardstone.exe` y la carpeta del servidor en **Iniciar en**. Deja desactivada la opción de ejecutar con los privilegios más altos.
- **Servicio de Windows (NSSM).** `nssm install Wardstone "C:\ruta\del\servidor\Wardstone.exe"`, luego `nssm set Wardstone AppDirectory "C:\ruta\del\servidor"` y `nssm set Wardstone ObjectName .\<cuenta> <contraseña>` para la cuenta normal. Apunta NSSM al propio `Wardstone.exe`, nunca a `node.exe` (la 0.5.0 no tiene Node). Configura `AppStopMethodConsole` por encima de `server.stopTimeoutSeconds` para que el juego se detenga de forma limpia. La actualización automática reemplaza el archivo en el mismo lugar y el servicio sigue funcionando.
- **systemd en Linux.** Usa `User=` para la cuenta del servidor, `WorkingDirectory=` para su carpeta y `ExecStart=` para la ruta absoluta de `wardstone`. Configura `Restart=on-failure` y un valor de `TimeoutStopSec=` superior a `server.stopTimeoutSeconds` (30 segundos por defecto). Para el puerto 80 puedes usar `AmbientCapabilities=CAP_NET_BIND_SERVICE` como alternativa a `setcap`.

## Jugadores y moderación

El historial de jugadores, los baneos y el inventario (consulta la [guía de uso](guia-de-uso.md#jugadores)) requieren el puente 0.3.0 o posterior. Al actualizar Wardstone se instala el puente nuevo; reinicia el servidor del juego (o usa `ensure miojo-wardstone`) para cargarlo. Los valores por defecto están en la sección `players` de `config.json`, que se lee al iniciar el panel:

```json
"players": {
  "retentionDays": 90,
  "limits": { "maxItemAmount": 1000, "maxMoney": 100000, "confirmAbove": 1000 },
  "bans": { "matchReportedIds": true }
}
```

Indica en la política de privacidad del servidor qué guarda el panel y durante cuánto tiempo (`retentionDays`).

## Actualizaciones y copias de seguridad

1. Verifica el ZIP nuevo, avisa a los jugadores y detén el juego y Wardstone. Consulta los [comandos y las opciones de recuperación](guia-de-uso.md).
2. Guarda una copia privada de toda la carpeta `data/miojo-wardstone/`. Restaura `accounts.json` y `master.key` juntos para conservar el 2FA.
3. Reemplaza el ejecutable, vuelve a aplicar `setcap` si lo usas e inicia Wardstone. El programa restaura los archivos del puente que falten o hayan cambiado a partir de la copia integrada.

### Desde la 0.4.x y de vuelta a ella

La 0.5.0 lee y escribe los mismos archivos de datos que la 0.4.x: cuentas, 2FA, navegadores recordados, webhooks y variables cifrados, historial de jugadores, baneos y certificados pasan sin cambios. Todos vuelven a iniciar sesión (como tras cualquier reinicio).

- **Actualización automática.** Con `updates.panelMode` en `notify` o `auto`, la 0.4.x instala la 0.5.0 por sí sola cuando el feed de actualización la anuncie. También puedes reemplazar el ejecutable a mano (ver arriba). El ejecutable anterior queda como `Wardstone.old.exe` (`wardstone.old` en Linux) hasta el segundo arranque correcto del nuevo, o durante 7 días.
- **Volver a la 0.4.x.** Detén Wardstone (`Wardstone.exe stop`), borra `Wardstone.exe`, renombra `Wardstone.old.exe` a `Wardstone.exe` e inícialo. Sin el `.old`, extrae `Wardstone.exe` del ZIP oficial de la 0.4.x (verifícalo antes). En Linux, vuelve a aplicar `setcap`. La carpeta de datos no necesita nada, con una excepción: si añadiste `stats.view` a `permissions` en `config.json` (el archivo predeterminado no lo trae), quítalo antes, porque la 0.4.x rechaza permisos desconocidos. La sección `stats` y la carpeta `stats/` las ignora la 0.4.x.
- **Ejecutar desde el código fuente** (`node dist/painel.js`, `start.cmd`/`start.sh`, un servicio que apunta a `node.exe`) termina con la 0.5.0: usa el ejecutable de la release. Mueve la antigua carpeta `data/` del código fuente a `data/miojo-wardstone/` junto al ejecutable (o apunta `MIOJO_WARDSTONE_DATA` a ella), apunta el servicio a `Wardstone.exe`/`wardstone` y pasa `setcap` de `node` a `wardstone`. Quien desarrolla compila con `cargo build --release` en `rust/` (consulta `rust/README.md`); el antiguo código del servidor en Node, en `panel/src/server`, está congelado.
