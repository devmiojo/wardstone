# Cómo usar Wardstone

[English](../en/usage.md) · [Português (Brasil)](../pt-BR/guia-de-uso.md) · Español

En **Idioma**, elige el idioma del panel: English, Português (Brasil), Español, Deutsch, Nederlands, Français, Italiano, Magyar, Polski, ไทย, Türkçe, Norsk. Consulta la [instalación](instalacion.md) para el primer acceso y [cómo funciona](como-funciona.md) para los modos de control y la seguridad.

## Grados y permisos

El campo `permissions` de `data/miojo-wardstone/config.json` define el grado mínimo de cada acción. Todos pueden abrir **Resumen** y **Mi cuenta**. Cada grado incluye los permisos del anterior.

| Grado | Acceso predeterminado |
|---|---|
| 1 | Ver jugadores (con los identificadores informados por el cliente) y su ficha, resources, el rendimiento de resources y las estadísticas (sin nombres de jugadores) y enviar un mensaje a un jugador |
| 2 | Advertir y expulsar, hacer anuncios, leer registros, ver el historial de jugadores (y los nombres del ranking de estadísticas), escribir notas, banear y retirar baneos, gestionar la whitelist y ver inventarios y Galeones |
| 3 | Usar la consola, controlar el servidor y los resources, ver IP, dar y quitar objetos y Galeones, consultar la auditoría, gestionar las notificaciones y administrar grados inferiores. **Atención:** `config.view`, `config.edit`, `resources.upload` y `panel.update` son de grado 3 y, en la práctica, permiten ejecutar código en la máquina (consulta Configuración y Actualización de Wardstone) |

## Resumen

Revisa primero el modo de control y el estado del servidor. **Sin respuesta** indica que el proceso sigue activo, pero no hubo actividad en el registro, la salida de la consola ni el puente durante `server.unresponsiveSeconds` (90 segundos por defecto).

- Consulta los jugadores en línea, la CPU como porcentaje de un núcleo, la memoria, el retraso de los scripts, los resources en ejecución, los errores y las advertencias desde el arranque.
- Elige 6 horas, 24 horas o 7 días en los gráficos de jugadores, memoria, CPU y retraso. Usa **Ver tabla** para consultar los valores. Por defecto, el panel guarda una por minuto y conserva 14 días de historial (`samples.intervalSeconds` y `samples.days`).
- Revisa el próximo reinicio, la recuperación automática y las caídas recientes. El puente aporta la hora y el clima del mundo. Leer los errores recientes requiere `logs.view`. El grado 3 ve el estado de HTTPS y las advertencias de privilegios elevados.

Los controles requieren `server.control`. En el modo de observación de Linux, **Tomar el control** desconecta a los jugadores y reinicia el juego como proceso hijo de Wardstone.

| Botón | Qué hace |
|---|---|
| **Iniciar** | Inicia el servidor |
| **Reiniciar ahora** | Envía `quit` e inicia el servidor de nuevo. Los jugadores se desconectan sin aviso |
| **Programar reinicio** | Reinicia dentro de 1 a 1440 minutos. Puedes añadir un motivo. Los jugadores reciben avisos antes (ver abajo) |
| **Cancelar reinicio programado** | Cancela la próxima ejecución. La programación diaria se reanuda a la siguiente hora prevista. |
| **Detener** | Envía `quit` y mantiene abierto el panel. Tras `server.stopTimeoutSeconds` (30 segundos por defecto), Wardstone puede terminar un proceso bloqueado. |
| **Cancelar reinicio automático** | Cancela la recuperación pendiente tras una caída. |
| **Forzar detención** | Termina el proceso de inmediato. Puede perderse el progreso sin guardar. |

### Reinicios programados y avisos

1. Para reinicios diarios, usa horarios como `["06:00", "18:00"]` en `schedule.restartTimes`. Se usa la hora local de la máquina del panel. Reinicia Wardstone para aplicar los cambios.
2. Para un único reinicio, elige **Programar reinicio**. Una nueva solicitud reemplaza la anterior. Reiniciar el panel borra esa solicitud y restablece la programación diaria.
3. El puente envía avisos (notificación en pantalla si el servidor tiene `hmp-ui`, si no por chat; consulta [Avisos en pantalla](#jugadores)) según `schedule.warnMinutes` (por defecto 15, 5 y 1 minuto). En `schedule.message`, `{minutes}` representa el tiempo restante. El motivo opcional aparece entre paréntesis. Si se acumulan varios avisos, solo se envía uno.

Un reinicio programado no enciende un servidor detenido. El panel necesita el control del servidor para ejecutar los reinicios. Sin el puente, el reinicio se hace sin avisar a los jugadores. Consulta el resultado en la auditoría y en el registro del panel.

## Instalar ArcaneMP (modo de instalación)

Solo aparece cuando el Wardstone gestionado se abrió en una carpeta vacía (ver Instalación, “Empezar desde una carpeta vacía”). Verla requiere `server.update`; instalar requiere grado 3 con `server.update` y `config.edit`. Una instalación a la vez; la página se niega cuando `ArcaneMPServer.exe` ya existe (usa Actualizaciones); una carpeta con otros archivos se rechaza con el nombre del elemento encontrado, y eliges otra en el paso 1.

- Wardstone descarga la versión más reciente de ArcaneMP directamente de la API oficial (`api.mafiahub.dev`, canal stable) en el momento de la instalación. Wardstone no aloja, no incluye ni redistribuye ArcaneMP. La página muestra la versión encontrada y la dirección de origen antes de pulsar **Instalar**; si sale una versión más nueva entretanto, la instalación se rechaza y vuelves a comprobar.
- Wardstone valida los ajustes antes de escribir nada: puerto 1–65535 como número (sin los puertos del propio panel), máximo de jugadores 1–128, contraseña de hasta 64 caracteres ASCII sin espacios en los extremos, mods como IDs numéricos de proyecto de CurseForge. El token es de solo escritura: nunca aparece en la auditoría, el registro ni en respuestas de la API (solo si está definido).
- La auditoría registra `install.check`, `install.install`, `install.download`, `install.copy`, `install.success` o `install.failed`, con la versión, el puerto, el límite de jugadores, la cantidad de mods y si se definieron contraseña y token.
- Tras la instalación, **Iniciar servidor** sale del modo de instalación. La línea de comandos no tiene `install`: usa la página.

## HMP Foundations + base de datos

Aparece mientras el servidor no tiene ningún recurso `hmp-*`, durante la instalación y hasta que se guarda el secreto de administrador (mostrado una vez) (ver Instalación, “HMP Foundations y la base de datos”); el Resumen enlaza a ella y muestra la base de datos gestionada (en marcha o detenida, versión, puerto). Instalar requiere grado 3 con `server.update` y `config.edit`, el servidor detenido y la versión de ArcaneMP conocida (tras una instalación manual, inicia el servidor una vez). La página dice de dónde vienen HMP Foundations (sus releases en GitHub) y MariaDB (la MariaDB Foundation), muestra los pasos mientras se ejecuta y, al final, el secreto de administrador una vez (solo para grado 3 con `config.edit`). En Linux muestra los comandos a ejecutar y **Listo, continuar**. La auditoría registra `foundations.foundations`, `foundations.mariadb`, `foundations.database`, `foundations.user`, `foundations.config`, `foundations.success` o `foundations.failed`, `foundations.dismiss`, nunca una contraseña ni el secreto.

## Actualizaciones

Requiere `server.update` (grado 3). Solo funciona cuando Wardstone controla el juego como proceso hijo (ejecutable `ArcaneMPServer` estándar); en modo adjunto o de observación lo rechaza.

- Wardstone busca una versión nueva de ArcaneMP cada `updates.checkHours` horas (por defecto 6, 0 lo desactiva). **Comprobar ahora** comprueba al instante. Un aviso aparece cuando hay una versión nueva.
- **Actualizar** descarga solo los archivos del servidor de tu plataforma, detiene el servidor con calma, guarda el runtime actual, `server.json` y `data/` en `data/miojo-wardstone/versions/<versión>-<hora>/`, copia los archivos nuevos e inicia el servidor. Si no confirma el arranque a tiempo, o la copia falla, se restaura la versión guardada y se inicia de nuevo. Wardstone, `resources/` y `data/miojo-wardstone` nunca se tocan.
- `updates.mode`: `manual`, `next-restart` (en el próximo reinicio programado) o `when-empty` (sin jugadores en dos lecturas separadas por 1 minuto; un servidor detenido se actualiza al instante; tras `schedule.waitEmptyMaxHours` se aplica igualmente). Una actualización automática fallida no repite la misma versión.
- **Cambiar a** una versión guardada (la que sale también se guarda). `server.json` y `data/` solo vuelven si marcas la opción. Se conservan `updates.keepVersions` versiones (2 a 10, por defecto 5).
- La API de versiones (`updates.apiBase`) solo usa HTTPS; la dirección firmada de la descarga nunca se registra.

## Ajustes de reinicio

Requiere `server.control`. **Reinicios** edita `schedule.restartTimes` (con días de la semana, si quieres), los avisos, **Omitir si inició hace menos de** horas, **Esperar a que el servidor se vacíe** con su límite (1 a 12 horas, por defecto 2) y el límite de caídas seguidas (`server.crashLoop`: 5 caídas en 15 minutos detienen el reinicio automático; el motivo aparece en Resumen e **Iniciar** lo limpia). Los cambios se aplican al instante y se guardan en `config.json` y en la auditoría. Mientras espera el vaciado, Resumen ofrece **Aplicar ahora** y **Dejar de esperar**. El reinicio se omite si el servidor inició dentro de las horas configuradas.

## Diagnóstico

Requiere `diagnostics.view` (grado 3). Muestra la versión de Wardstone, el sistema, el tiempo encendido, el disco libre, el estado de las tareas de fondo, los puertos del juego y del panel (libres con el servidor detenido, respondiendo con él en marcha), si `server-token` está rellenado (nunca su valor), la conexión del bridge, conflictos de puertos y comandos de firewall para Windows, `ufw` y `firewalld`. **Copiar para soporte** no contiene rutas, usuarios, IPs, tokens ni secretos.

## Notificaciones

Requiere `notifications.manage` (grado 3). Todo se guarda en `data/miojo-wardstone/notifications.json`; los cambios se auditan (nunca con la dirección de un webhook). No se envía nada hasta que añadas un webhook.

**Webhooks del equipo.** Pega la dirección de un webhook de Discord (`https://discord.com/api/webhooks/<id>/<token>`, también las formas `ptb.`, `canary.` y `discordapp.com`; cualquier otra dirección se rechaza), elige un nombre, el idioma de los mensajes (los mismos 12 idiomas del panel) y los eventos: caída del servidor, caídas seguidas, reinicio (con el motivo: agenda diaria, puntual, servidor vacío, plazo de espera o manual), servidor detenido, servidor en línea, actualización de ArcaneMP disponible, aplicada, fallida o revertida, récord de jugadores (como máximo 1 mensaje cada 30 minutos), alerta disparada, alerta de vuelta a la normalidad e inicio de sesión bloqueado tras fallos. **Probar** envía un mensaje de ejemplo. Hasta 10 webhooks. La dirección se guarda cifrada (AES-256-GCM con `master.key`) y después solo se muestra enmascarada (host y últimos 4 caracteres); deja el campo vacío al editar para conservarla. El mensaje trae el evento, el nombre del servidor (**Nombre del servidor en los mensajes**, vacío = "ArcaneMP") y algunos detalles. Nunca trae ajustes, claves, IP de jugadores ni salida de la consola. El botón **Abrir en el panel** solo aparece si `https.domain` o `https.publicIp` está definido en `config.json`. Los envíos esperan en una cola, respetan los límites de Discord (`retry_after`) y reintentan con esperas crecientes; un webhook que falla nunca afecta al servidor del juego ni al panel, y el último resultado aparece junto a él.

**Reglas de alerta.** Cada regla tiene un interruptor, un límite, los minutos que la condición debe durar y el intervalo mínimo en minutos entre dos avisos de la misma regla (por defecto 30). La regla se dispara una vez y avisa que "volvió a la normalidad" cuando la condición desaparece durante 1 minuto. Las reglas usan las muestras que Wardstone ya recoge (cada `samples.intervalSeconds`) y su estado vive solo en memoria.

| Regla | Predeterminado | Notas |
|---|---|---|
| CPU del servidor por encima del X % de un núcleo | 90 % durante 5 min | proceso del servidor del juego |
| Memoria del servidor por encima de X GB | 8 GB durante 5 min | |
| Tiempo de script por tick por encima de X ms | 30 ms durante 3 min | necesita el [rendimiento de resources](#rendimiento-de-resources); el mensaje nombra el resource, y varios resources por encima del límite salen en un solo mensaje con los 3 peores |
| Memoria de la máquina en uso por encima del X % | 90 % durante 5 min | en Linux cuenta `MemAvailable` |
| Espacio libre en disco por debajo de X GB | 5 GB durante 1 min | nombra solo el disco (`C:` o `/`), nunca una carpeta |

**Mensaje público de estado.** Elige un webhook *distinto*, el texto de cómo entrar (hasta 300 caracteres), la dirección que usan los jugadores, hasta 3 botones de enlace (solo `https://`) y si se muestra el número de jugadores. Wardstone publica un mensaje y lo **edita** cuando el servidor sube, cae o cambia el número de jugadores (como máximo 1 vez por minuto y al menos cada 5 minutos). Muestra **Fuera de línea** cuando el panel se apaga con normalidad; si el panel se termina a la fuerza, el mensaje queda en su último estado. Solo muestra lo que elegiste, nunca la dirección del panel. **Publicar de nuevo abajo** borra el mensaje y publica otro; **Quitar mensaje de estado** lo borra y olvida el webhook. Si alguien borra el mensaje en Discord, se publica uno nuevo.

## Rendimiento de resources

Requiere `performance.view` (grado 1). Muestra cuánto tiempo de script gasta cada resource por tick del juego, con una tabla de la última lectura y gráficos de los resources más pesados (1 o 6 horas; el historial se guarda en memoria durante 6 horas).

Los datos vienen del comando de consola `resmon` del propio servidor, **si el servidor lo tiene**. Wardstone no lo presupone: una vez por inicio del servidor envía `help` en silencio y busca `resmon` en la respuesta; solo entonces envía `resmon` aproximadamente una vez por minuto y lee la tabla (hacen falta una columna de resource y una de ms por tick; la memoria y los ticks lentos se usan si existen; las demás columnas se ignoran). Las respuestas quedan fuera de la pestaña Consola y de `server-console.log`; cualquier otra línea que el servidor haya escrito mientras tanto se devuelve. La función queda **no disponible**, con el motivo, cuando: el servidor se inició fuera de Wardstone (modo anexado o de observación: el panel no puede leer su consola), el servidor no tiene el comando `resmon`, la respuesta de `help` o `resmon` no se reconoce (3 intentos fallidos la apagan hasta el próximo inicio del servidor) o el servidor está detenido. Escribir en la pestaña Consola pausa una lectura un instante, y una lectura espera mientras escribes.

## Estadísticas

**Solo en Wardstone 0.5 y posteriores** (el panel 0.4 no tiene esta pestaña). Requiere `stats.view` (grado 1); el ranking de tiempo jugado, que muestra nombres de jugadores, también requiere `players.history` (grado 2). `stats.view` no viene en el `permissions` predeterminado: añádelo solo para cambiar su grado y quítalo antes de volver a la 0.4.x. Elige 7 días, 30 días, 90 días o 1 año. La página muestra:

- **récord en línea**: la mayor cantidad de jugadores registrada en las muestras, con fecha y hora;
- **jugadores únicos** hoy, en los últimos 7 días y en los últimos 30 días;
- **sesión media** (sesiones que empezaron en el periodo y ya terminaron) y **retención D1/D7/D30**: de los jugadores vistos por primera vez un día, cuántos volvieron a jugar 1, 7 y 30 días después (el grupo solo cuenta cuando ese día ya terminó);
- **semana actual × anterior**: los últimos 7 días (con hoy hasta ahora) frente a los 7 días anteriores: jugadores únicos, pico, tiempo jugado, sesiones y jugadores nuevos;
- **jugadores por día de la semana y hora**: un mapa de calor de la media o del pico de jugadores, en la hora local del panel;
- **jugadores nuevos × recurrentes** por día, y gráficos de únicos, pico, tiempo jugado y nuevos por día;
- **ranking de tiempo jugado**: los 10 jugadores con más tiempo en el periodo.

De dónde salen los números: la cantidad de jugadores sale de las muestras de los gráficos (`samples/`, una cada `samples.intervalSeconds`); sesiones, únicos y retención salen del historial de jugadores (`players.json`). Cada día que termina se guarda como una línea en `data/miojo-wardstone/stats/daily.jsonl` **solo con totales**: pico, media y máximo por hora, únicos, nuevos, sesiones y minutos jugados. Ese archivo nunca guarda nombres, IP, ID de cuenta ni otros identificadores, así que las estadísticas duran más que `samples.days` y `players.retentionDays` sin conservar datos personales. Guarda `stats.days` días (365 por defecto, de 1 a 3650; para cambiarlo, añade `"stats": { "days": 365 }` a `config.json`). La primera vez que arranca la 0.5, los días que las muestras y el historial todavía tienen se rellenan de una vez. Los últimos 32 días se recuentan cada hora; un recuento nunca reduce un día ya guardado. El ranking solo usa jugadores que siguen dentro de `players.retentionDays`: quien fue borrado por la retención, o solo sigue guardado por un baneo o la whitelist, no aparece.

El día sigue la hora local del panel, también con horario de verano (un día puede tener 23 o 25 horas). Un jugador borrado por la retención que vuelve cuenta como nuevo otra vez. Para tener la D30, mantén `players.retentionDays` en 31 o más.

## Jugadores

Necesita el puente. Muestra cada jugador con ID de red, nombre, ping y tiempo en línea, y el conteo "N en línea de M". Busca por nombre, identificador o `#id`. Haz clic en el nombre para abrir la **ficha del jugador**.

| Acción | Grado mínimo (por defecto) | Notas |
|---|---|---|
| Mensaje | 1 (`players.message`) | Mensaje a un jugador (hasta 300 caracteres), en pantalla o por chat |
| Advertir | 2 (`players.kick`) | Aviso en rojo con el motivo (obligatorio), registrado en la ficha, en pantalla o por chat. Con el puente 0.2.0 se envía como mensaje normal |
| Expulsar | 2 (`players.kick`) | Desconecta al jugador. Puedes escribir el motivo que verá el jugador. Puede volver a entrar. Queda registrado en la ficha |
| Anuncio | 2 | Mensaje a todos (hasta 300 caracteres), en pantalla o por chat |
| IP | 3 (`players.ip`) | Las demás cuentas no ven la IP, ni en la lista ni en las IP anteriores de la ficha |

**Avisos en pantalla.** Con el puente 0.4.0 y el resource `hmp-ui` (HMP Foundations) en marcha, el mensaje a un jugador (título "Mensaje del equipo"), la advertencia ("Advertencia"), el anuncio ("Anuncio") y los avisos de reinicio, programados o manuales ("Reinicio del servidor"), aparecen como notificación en pantalla de cada jugador conectado. Sin `hmp-ui`, o si rechaza la notificación, el texto va al chat como antes. La clave `players.inGameNotices` de `config.json` (se lee al iniciar el panel) elige el modo: `"auto"` (por defecto: en pantalla si es posible, si no chat), `"chat"` (solo chat) o `"both"` (pantalla y chat). Un valor no válido vuelve a `"auto"` con un aviso en el log. La clave no está en el archivo generado; añádela dentro de `players` para cambiarla. Un puente anterior a la 0.4.0 siempre usa el chat.

Solo el `accountId` de ArcaneMP lo comprueba el juego. Los identificadores de Steam, Discord, Epic y de hardware los **informa el cliente** y no demuestran la identidad; la ficha los marca así.

### Ficha del jugador

Nombre, `accountId`, identificadores informados por el cliente, ping e IP (si está en línea), personaje activo (con Foundations), primer y último acceso, tiempo total, sesiones, nombres e IP anteriores, entradas rechazadas, sanciones, baneos y notas. El historial, las sanciones y las notas requieren `players.history` y `players.notes` (grado 2).

**Discord.** Con un ID de Discord, la ficha muestra el enlace al perfil y la fecha de creación de la cuenta (calculada a partir del ID). Para ver también el nombre y el avatar, guarda un token de bot de Discord en **Moderación → Consulta a Discord y límites** (grado 3, `config.edit`). El token se guarda cifrado en `players.json`, nunca se vuelve a mostrar ni va a la auditoría. Las consultas se guardan en caché 24 horas y salen como máximo una por segundo.

**Puente antiguo.** Si el resource `miojo-wardstone` es anterior a 0.3.0, la lista y la ficha avisan **actualiza el resource**. La lista, los mensajes y las expulsiones siguen funcionando; el historial pasa a guardarse por nombre. Wardstone instala el puente nuevo al iniciarse; se usa cuando el servidor del juego se reinicia (o con `ensure miojo-wardstone`).

### Historial y moderación

La página **Moderación** (grado 2, `players.history`) busca jugadores por nombre actual o anterior, `accountId`, ID de Discord o de Steam, también fuera de línea, y lista los baneos y la whitelist.

El historial viene del diario del puente (entradas, salidas y entradas rechazadas) y de la lista de jugadores leída cada 2 segundos. El puente guarda hasta 2000 eventos en memoria: si el panel está detenido y el resource se reinicia mientras tanto, se pierden las sesiones de ese periodo.

**Notas** (grado 2, `players.notes`): hasta 1000 caracteres, 100 por jugador, visibles solo para el equipo y registradas en la auditoría.

**Baneos** (grado 2, `players.ban`):

- El motivo es obligatorio (hasta 300 caracteres). Elige la duración en horas (1 a 87600) o permanente. Retirar un baneo también pide motivo.
- El panel envía la lista al puente, que guarda una copia en `data/miojo-wardstone/bridge-moderation.json` y rechaza la entrada en `playerConnecting`, **incluso con el panel apagado**. Un jugador baneado en línea se desconecta al momento. La página muestra si el puente ya tiene la lista actual.
- Coincidencia: el `accountId` siempre cuenta. Los ID de Steam y Discord cuentan si `players.bans.matchReportedIds` es `true` (por defecto); como los informa el cliente, usa `false` para banear solo por `accountId`. Los ID de hardware y Epic solo cuentan en baneos sin ninguno de los otros. La IP nunca se usa.
- Con el puente 0.2.0 no hay lista en el puente: banear solo desconecta al jugador ahora, y puede volver hasta que se actualice el puente.
- **Por qué no `hmp-admin`:** su API de baneo exige un administrador dentro del juego como autor, y el panel no es un jugador. Los baneos de `hmp-admin` siguen valiendo por su cuenta; los de Wardstone no aparecen en el `/admin` del juego, ni al revés.

**Whitelist** (grado 2, `players.ban`): actívala o desactívala en **Moderación**. Añade un jugador del historial o un `accountId`, ID de Steam o de Discord. Mientras está activa, quien no está en la lista es rechazado al entrar, y quien está en línea fuera de ella es desconectado.

### Inventario y Galeones

| Acción | Grado mínimo (por defecto) |
|---|---|
| Ver inventario, bolsa y banco | 2 (`players.inventory.view`) |
| Dar y quitar objetos | 3 (`players.inventory.edit`) |
| Dar y quitar Galeones (bolsa o banco) | 3 (`players.money`) |

El puente detecta lo que se ejecuta en el servidor:

| Modo | Cuándo | Qué se puede hacer |
|---|---|---|
| Foundations | `hmp-core` y `hmp-inventory` en ejecución | Objetos persistentes de `hmp-inventory` por personaje, también fuera de línea (solo los objetos propios del pack: los objetos del juego y los Galeones de la bolsa requieren el personaje en línea). Con `hmp-banking`: saldo, extracto, crédito y débito en la cuenta personal del personaje (creada si no existe) |
| Nativo | sin `hmp-inventory` | Inventario propio de ArcaneMP, **solo con el jugador en línea**. Pertenece a la conexión y se borra cuando el jugador sale; el panel lo avisa. Para guardar objetos, instala HMP Foundations |
| No disponible | `hmp-inventory` sin `hmp-core` | Nada: el modo nativo nunca toca un inventario que controla `hmp-inventory` |

- El puente comprueba el nombre del objeto (catálogo de `hmp-inventory` o del juego); el campo sugiere objetos mientras escribes.
- El motivo es obligatorio. Los límites por operación son `players.limits.maxItemAmount` (por defecto 1000) y `players.limits.maxMoney` (por defecto 100000); por encima de `players.limits.confirmAbove` (por defecto 1000) el panel pide confirmación.
- Cada operación lleva una referencia única `wardstone:<uuid>`. Reenviar la misma operación (por ejemplo, tras un fallo de red) no la aplica dos veces.
- Todo va a la auditoría. En **Notificaciones**, los eventos `ban`, `unban`, `money` e `item` avisan al equipo en Discord con el nombre del jugador, quién actuó y el motivo (nunca IP ni identificadores).

### Limitaciones

- Los ID de Steam, Discord, Epic y hardware vienen del cliente y se pueden falsificar.
- Sin `hmp-ui` la advertencia es un mensaje de chat: ArcaneMP no tiene avisos en pantalla desde el servidor.
- Inventario fuera de línea solo en modo Foundations y solo para objetos de `hmp-inventory`.
- No hay teletransporte, curación ni congelación desde el panel.

### Retención (privacidad)

`players.retentionDays` (por defecto 90, de 1 a 3650) define cuánto tiempo se guarda el historial. Los jugadores no vistos en ese plazo se borran, salvo que tengan un baneo activo o estén en la whitelist; en los demás, se borran las sesiones e IP más antiguas. También los baneos terminados hace más tiempo. La limpieza se ejecuta al iniciar el panel y de forma continua mientras funciona. Informa en la política de privacidad del servidor que el panel guarda nombres, identificadores, IP y horas de acceso, y durante cuánto tiempo (LGPD en Brasil, RGPD en Europa). Las estadísticas guardan solo totales diarios en `stats/daily.jsonl` (sin nombres, IP ni identificadores) durante `stats.days` días (365 por defecto), por lo que `retentionDays` no se aplica a ellas.

## Resources

Busca por nombre o selecciona **Con problemas**. Cada entrada muestra la versión, las dependencias y los dependientes. Según el registro desde el arranque, el resource puede estar en ejecución, detenido, con un fallo al iniciar, con una caída en ejecución o sin cargar. Abre los detalles para consultar los registros relacionados. El último error requiere `logs.view`.

1. Para detectar carpetas nuevas, usa **Buscar nuevos (refresh)**. Las acciones requieren `resources.control` y un servidor en ejecución bajo el control del panel.
2. Revisa qué dependientes también se reiniciarán. Después de editar `package.json`, usa `ensure`. El comando `restart` no vuelve a leer el manifiesto. También puedes usar `stop` y `start` en un resource.
3. Espera hasta 25 segundos para recibir la confirmación. Las acciones quedan en la auditoría. Solo las cuentas con `console` ven la salida del comando.

## Gestión de resources

Además de `ensure`/`restart`/`stop`/`start`, el grado 3 puede **apagar un resource** y subir uno nuevo.

- **Apagar** (`resources.control`) mueve `resources/<nombre>` a `resources-disabled/<nombre>`, junto a `resources/`; **Encender** lo devuelve. El panel avisa de los resources que dependen de él. `miojo-wardstone` (el puente) no se puede apagar. Si Wardstone controla el juego y está en ejecución, apagar envía antes `stop <nombre>`, y encender solo mueve la carpeta: usa el botón **Cargar** (`ensure`) cuando quieras. En otro caso el cambio se aplica en el próximo reinicio. Los resources apagados aparecen en la lista de la página.
- **Subir un zip** (`resources.upload`, hasta 50 MB, 200 MB descomprimido, 5000 archivos). El zip debe tener una carpeta (o `package.json` en la raíz) cuyo `package.json` tenga un `name` de hasta 64 caracteres `[a-z0-9_-]` igual al de la carpeta. Se rechazan rutas absolutas, `..`, barras invertidas, enlaces, dispositivos, nombres de stream (`:`), nombres reservados de Windows y nombres repetidos, y se comprueban el CRC y los tamaños. No se carga nada solo. Reemplazar un resource existente exige confirmación explícita y guarda la carpeta anterior en `data/miojo-wardstone/resource-backups/` (las 5 últimas). `miojo-wardstone` no se puede reemplazar. El tiempo límite de la petición en Wardstone es de 60 segundos, así que subir 50 MB requiere unos 7 Mbit/s.

Un resource es código que se ejecuta en tu servidor de juego: concede `resources.upload` solo a quien tenga tu confianza para acceder a la máquina.

## Configuración

Requiere `config.view` para ver y `config.edit` para cambiar (ambos de grado 3). **Los dos pueden ejecutar código en esta máquina** (un resource, un archivo de datos o una variable de entorno cambian lo que ejecuta el servidor de juego): mantenlos en grado 3.

- **Carpeta del servidor** (Wardstone iniciado por sí mismo, grado 3 con `server.update` y `config.edit`): dónde está el servidor ArcaneMP. Con el servidor del juego detenido, elige un servidor encontrado junto a Wardstone o escribe una ruta local completa; una carpeta vacía o nueva pasa a la página Instalar. Wardstone se reinicia solo para usarla ([guía de instalación](instalacion.md#cambiar-la-carpeta-del-servidor)).
- **server.json** se edita como JSON y se valida antes de escribirlo: `port` debe ser un número de 1 a 65535 (un texto se rechaza), `maxplayers` de 1 a 128, y una `password` de más de 64 caracteres ASCII genera una advertencia. El `"server-token"` **nunca** se muestra: la página solo indica si está definido, y **Definir token** / **Quitar token** son acciones separadas, solo de escritura (un token escrito dentro del texto se rechaza). La escritura es atómica y las 5 últimas versiones quedan en `data/miojo-wardstone/config-backups/`. **Los cambios se aplican en el próximo reinicio del servidor.**
- **data/*.json** en la raíz del servidor: un nivel de carpeta, nombres `[a-z0-9_.-]+.json`, hasta 1 MB, sin enlaces. No se abren el `data/miojo-wardstone` del propio panel ni nada fuera de `data/`. Los archivos con `mysql` en el nombre y los valores bajo claves que coinciden con `password`, `secret`, `token` o `key` se muestran enmascarados; guardar sin tocar la máscara conserva el valor original.
- **Variables del servidor**: nombre, valor y una marca opcional de *secreto*, que se pasan al servidor de juego la próxima vez que Wardstone lo inicie. Los valores secretos se cifran en la carpeta de datos y no se vuelven a mostrar (solo se reemplazan o se quitan). Los nombres siguen `[A-Z_][A-Z0-9_]{0,63}`; se rechazan `MIOJO_WARDSTONE_*`, `NODE_*`, `LD_*`, `DYLD_*`, `PATH`, `SYSTEMROOT` y similares.

La auditoría registra qué archivo o variable cambió, nunca su contenido.

## Actualización de Wardstone

Requiere `panel.update` (grado 3). Wardstone consulta un feed cada `updates.checkHours` horas (0 = nunca; **Comprobar ahora** siempre funciona) y muestra un aviso cuando hay una versión más nueva. Si el feed no está publicado o no es accesible, solo aparece "feed no disponible".

- `updates.panelFeed` (por defecto `https://miojo.dev.br/wardstone/latest.json`; solo HTTPS, HTTP simple únicamente en esta máquina, para pruebas) responde `{"version","zip":{"win-x64","linux-x64"},"urgent","notes"}`. El feed no es de confianza: solo lo es el zip, porque su `SHA256SUMS` lleva una firma Ed25519 comprobada con la clave integrada en Wardstone (la misma comprobación de `Wardstone.exe verify`) y el archivo `VERSION` firmado debe ser la versión anunciada y más nueva que la que se ejecuta. Se rechazan las regresiones y la misma versión.
- `updates.panelMode`: `off`, `notify` (por defecto: avisa y espera el botón) o `auto` (se aplica solo con el servidor de juego detenido, o en el próximo reinicio programado).
- Se aplica **solo con el servidor de juego detenido, o en el reinicio programado** (`auto`). Pasos: descargar, verificar, escribir el nuevo ejecutable junto al actual, renombrar el actual a `Wardstone.old.exe` (`wardstone.old` en Linux), poner el nuevo en su lugar, iniciarlo desacoplado con los mismos argumentos y carpeta, y terminar el proceso antiguo (antes se detiene el servidor de juego de forma limpia). El nuevo proceso espera a que termine el antiguo y mantiene detenido un servidor que detuviste a propósito. Conserva el `.old` para volver atrás hasta su segundo arranque correcto, o durante 7 días, y después lo borra. Todas las sesiones se cierran. En Windows, un Wardstone abierto en una ventana de consola (doble clic) se reabre en una ventana nueva; iniciado sin ventana (servicio, tarea programada) corre desacoplado y sin ventana: usa `Wardstone.exe stop` para detenerlo.
- Un fallo antes del cambio no modifica nada. Para volver atrás (el nuevo Wardstone no arranca, o prefieres la versión anterior), detén Wardstone, borra `Wardstone.exe`, renombra `Wardstone.old.exe` de vuelta a `Wardstone.exe` e inícialo. La 0.4.x y la 0.5.x usan los mismos archivos de datos (la única excepción, `stats.view` en `permissions`, se describe en la [guía de instalación](instalacion.md)).
- Solo el ejecutable oficial iniciado por sí mismo (no por el resource) puede actualizarse. Una compilación desde el código fuente muestra "actualiza manualmente".
- CLI: `Wardstone.exe self-update --check` solo consulta; `Wardstone.exe self-update` cambia los archivos con Wardstone detenido.

## Registros

Requiere `logs.view` (grado 2). Muestra el archivo de registro del servidor (`server.logFile`). Un registro muy grande se lee en partes de hasta 4 MB cada 500 ms, por lo que el estado de los resources puede tardar unos segundos en aparecer después de abrir el panel. Las líneas de más de 16 KB se cortan.

- Filtra por texto, resource, categoría y nivel (trace, debug, info, warning, error, critical).
- **En vivo** sigue las líneas nuevas a medida que llegan. **Cargar líneas anteriores** retrocede en el archivo.
- Si la pestaña está vacía, comprueba que `server.logFile` apunte al archivo correcto.

## Consola

Con `console` puedes enviar comandos del juego al proceso hijo o a la ventana conectada en Windows. En modo de observación solo puedes leer la salida.

1. Escribe un comando, por ejemplo `status`, `ensure mi-resource` o `refresh`.
2. Haz clic en **Ejecutar**. El panel muestra la respuesta del servidor cuando la salida se calma (hasta unos 2,5 segundos).

- Las palabras `quit`, `exit`, `stop` y `shutdown` se rechazan. Para detener o reiniciar, usa los botones del Resumen.
- Usa hasta 500 caracteres por comando. Cada cuenta dispone de 30 solicitudes por minuto compartidas entre comandos de consola, acciones de resources y control del servidor.
- La auditoría registra los comandos con tu cuenta. Nunca pegues secretos.

## Auditoría

Requiere `audit.view` (grado 3). Una tabla de eventos de `data/miojo-wardstone/audit.jsonl`, del más nuevo al más antiguo, con fecha, cuenta, acción, objetivo, detalle y resultado. Filtra por cuenta, acción u objetivo.

Consulta la configuración inicial, los inicios y cierres de sesión, bloqueos, comandos, caídas, reinicios, acciones de resources, mensajes a jugadores, expulsiones, anuncios y cambios de cuentas. Los cambios por CLI aparecen como `cli:<usuario del sistema>`. La auditoría guarda el texto de los comandos y mensajes.

## Cuentas

Requiere `accounts.manage` (grado 3). Lista las cuentas con grado, estado, 2FA, si la contraseña es temporal y último inicio de sesión.

| Acción | Resultado |
|---|---|
| **Nueva cuenta** | Elige el usuario, el nombre visible y el grado. Envía la contraseña temporal por un canal privado. Se muestra una vez, vence a las 48 horas y hay que cambiarla al entrar por primera vez. |
| **Grado** | Cambia el grado. Las sesiones de la cuenta terminan |
| **Nueva contraseña** | Genera una nueva contraseña temporal (48 horas) y cierra las sesiones de la cuenta |
| **Restablecer 2FA** | Quita el 2FA de la cuenta. La persona puede configurarlo de nuevo |
| **Desactivar / Activar** | Una cuenta desactivada no puede entrar y sus sesiones terminan |
| **Eliminar** | Borra la cuenta. La auditoría conserva sus acciones pasadas |

El usuario debe tener entre 3 y 32 caracteres. Empieza con una letra minúscula o un número y usa `a-z`, `0-9`, `.`, `_` o `-`. Puedes crear o ascender cuentas hasta tu grado. Solo puedes administrar cuentas **por debajo** de tu grado. Cuando alguien alcance tu grado, usa la CLI local para hacer más cambios. Para tu propia cuenta, usa **Mi cuenta**.

## Mi cuenta

Todas las cuentas tienen esta página. Muestra tu grado, tus permisos y la conexión (HTTPS o no).

- **Cambiar contraseña.** Pide la contraseña actual. Cierra tus otras sesiones.
- **2FA.** Ver abajo.
- **Cerrar sesión.**

## Verificación en dos pasos (2FA)

La aplicación de autenticación es obligatoria a partir de `security.require2faMinGrade` (por defecto 3) o para todos con `security.require2fa` activado.

1. Sigue las instrucciones al entrar o abre **Mi cuenta → Configurar 2FA**.
2. Agrega la clave que aparece en pantalla a tu aplicación de autenticación como una cuenta basada en tiempo. En el teléfono, el enlace abre la aplicación.
3. Introduce los seis dígitos y selecciona **Activar**. Esto cierra tus otras sesiones. Si el panel rechaza el código, ajusta el reloj del teléfono y prueba con el siguiente.

Cuando es opcional, **Desactivar 2FA** requiere tu contraseña actual. Si pierdes el teléfono, una persona de grado superior con acceso a las cuentas puede usar **Cuentas → Restablecer 2FA**. Si eres de grado 3 o nadie puede ayudarte, ejecuta `Wardstone.exe account 2fa-reset <user>` en el servidor, inicia sesión y configura de nuevo la aplicación.

## Línea de comandos (CLI)

Abre el Símbolo del sistema en la carpeta del servidor, junto al ejecutable. En PowerShell usa `.\Wardstone.exe`. En Linux sustituye `Wardstone.exe` por `./wardstone`. Usa la misma cuenta del sistema y la misma carpeta de datos del panel. Los comandos de cuentas funcionan con el panel abierto. Sustituye los campos entre signos de menor y mayor por tus valores. El nombre entre corchetes es opcional.

| Comando | Efecto |
|---|---|
| `Wardstone.exe account create <user> <grade 1-3> [name]` | Crea la cuenta y muestra la contraseña temporal de 48 horas |
| `Wardstone.exe account list` | Lista grados, estado, 2FA y último acceso |
| `Wardstone.exe account password <user>` | Genera otra contraseña temporal y cierra las sesiones |
| `Wardstone.exe account 2fa-reset <user>` | Quita el 2FA para volver a configurarlo |
| `Wardstone.exe account grade <user> <grade>` | Asigna el grado 1, 2 o 3 |
| `Wardstone.exe account disable <user>` | Bloquea el acceso y cierra las sesiones |
| `Wardstone.exe account enable <user>` | Restablece el acceso |
| `Wardstone.exe account remove <user>` | Elimina la cuenta |
| `Wardstone.exe account help` | Muestra la ayuda |
| `Wardstone.exe stop` | Detiene este panel y su proceso hijo. Un juego iniciado por separado sigue en ejecución. |
| `Wardstone.exe verify <zip or folder>` | Verifica la firma y los hashes de la versión. Usa el ZIP o una carpeta que solo contenga los archivos extraídos. |
| `Wardstone.exe self-update [--check]` | Busca una actualización de Wardstone (`--check`) o la aplica, con el panel detenido |
| `Wardstone.exe --version` | Muestra la versión |

Por ejemplo, `Wardstone.exe account create maria 2 Maria Silva` crea una cuenta de grado 2. En Linux, `./wardstone account list` muestra el resultado.

## Solución de problemas

Los archivos del panel que se mencionan a continuación están en `data/miojo-wardstone/`.

| Problema | Qué revisar |
|---|---|
| Perdí la contraseña o el código inicial | Ejecuta `Wardstone.exe account password <user>`. Si aún no hay cuentas, consulta el código vigente en `setup-code.txt`. |
| Acceso rechazado | Espera `login.lockMinutes` (15 minutos por defecto). Un navegador conocido puede seguir intentando entrar durante un bloqueo de la cuenta. El bloqueo por IP sigue vigente. Restablecer la contraseña invalida el reconocimiento del navegador. |
| La sesión terminó | Revisa `session.idleMinutes` y `session.maxHours`. Las actualizaciones en segundo plano no cuentan como actividad. Reiniciar el panel cierra todas las sesiones. |
| `accounts_busy` | Otra actualización está usando el archivo de cuentas. Espera unos segundos y vuelve a intentarlo. |
| `cannot listen` o advertencia de certificado | Comprueba que el puerto `40130` esté libre. Para HTTPS, revisa el puerto TCP 80, la dirección y la [guía de instalación](instalacion.md). |
| `Unknown host` o `Request origin not recognised` | Revisa `allowedHosts` y el host, el puerto y el protocolo originales que reenvía el proxy. |
| `cannot start: config` | Corrige el campo indicado en `panel.log`. Revisa el JSON, la IP de `bind`, ambas rutas TLS, `https`, `security` y los grados enteros de 1 a 3 en `permissions`. Reinicia el panel tras editar. |
| No se puede hacer privada la carpeta | Usa una carpeta en NTFS o ext4 que pertenezca a la cuenta del servicio. Comprueba los permisos. |
| El juego no arranca | Revisa el ejecutable junto a Wardstone, luego `panel.log` y `server-console.log`. Tras `server.autoRestartMaxPerHour` intentos, usa **Iniciar**. |
| Jugadores no disponibles | Comprueba que el juego y `miojo-wardstone` estén en ejecución. Revisa el registro del juego y que ambos usen el mismo `bridge.port` (por defecto 40131). Reinicia ambos si cambias el puerto. |
| Consola bloqueada en Windows | Pulsa Esc en la ventana del juego para salir de la selección de texto. |
| Gráficos vacíos o reinicio ausente | Espera las primeras muestras. Reiniciar el panel borra los reinicios únicos. |
