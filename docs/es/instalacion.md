# Cómo instalar Wardstone

[English](../en/setup.md) · [Português (Brasil)](../pt-BR/instalacao.md) · Español

Necesitas un servidor de ArcaneMP que funcione en Windows x64 o Linux x64. Wardstone incluye Node.js 22, la interfaz web y el puente. Usa la misma cuenta del sistema que ejecuta el juego, sin privilegios de administrador.

## 1. Verificar la descarga

1. Descarga el ZIP oficial `miojo-wardstone-<version>-win-x64.zip` o `miojo-wardstone-<version>-linux-x64.zip` desde <https://miojo.dev.br/wardstone/>.
2. Abre una terminal en la carpeta de una **copia de Wardstone que hayas verificado por otro medio**. Sustituye `<zip>` por la ruta completa de la descarga, entre comillas si contiene espacios.

   | Sistema | Comando |
   |---|---|
   | Windows (Símbolo del sistema) | `Wardstone.exe verify <zip>` |
   | Linux | `./wardstone verify <zip>` |

3. Comprueba que aparezca `OK` y que el código de salida sea 0. Wardstone verifica la firma Ed25519 de `SHA256SUMS.sig` y los hashes SHA-256 de `SHA256SUMS`. El ZIP también contiene el ejecutable, el README y la licencia con los avisos de terceros. Si la verificación falla, detente. El ejecutable del mismo ZIP no puede demostrar la autenticidad de la descarga.

SmartScreen puede mostrar una advertencia porque el EXE carece de firma Authenticode. Solo después de verificar la descarga oficial, elige **Más información → Ejecutar de todas formas** si Windows ofrece esa opción. Mantén SmartScreen activado.

## 2. Iniciar el servidor

1. Detén ArcaneMP. Extrae el ejecutable verificado en la carpeta que contiene `server.json`.
2. En Windows, coloca `Wardstone.exe` junto a `ArcaneMPServer.exe` y haz doble clic en Wardstone. En Linux, coloca `wardstone` junto a `ArcaneMPServer`, ejecuta `chmod +x wardstone` y luego `./wardstone`.
3. Deja abierta la ventana de Wardstone. El programa crea la carpeta privada `data/miojo-wardstone/`, instala o repara `resources/miojo-wardstone/` e inicia ArcaneMP como proceso hijo. Ctrl+C detiene el juego antes de cerrar el panel.

Si haces doble clic en la carpeta equivocada, la ventana muestra la ruta y el mensaje “No se encontró ArcaneMPServer.exe. Coloca Wardstone en la carpeta del servidor. Pulsa Enter para salir.” Pulsa Enter, mueve el archivo y vuelve a intentarlo.

## 3. Crear la primera cuenta

1. Busca la **URL y el código de configuración** en el recuadro grande de la ventana de Wardstone. El código es de un solo uso y dura 60 minutos. Mientras no haya cuentas, Wardstone reemplaza los códigos vencidos. El código vigente también está en `data/miojo-wardstone/setup-code.txt`.
2. Abre la URL indicada. Para acceder a distancia, espera a que haya un certificado de confianza. Si solo hay acceso local, abre `https://127.0.0.1:40130` en el propio servidor y comprueba la dirección antes de aceptar el certificado local.
3. Introduce el código y crea la cuenta de grado 3. Elige una contraseña de 12 a 128 caracteres, con al menos seis caracteres distintos y sin el nombre de usuario. Por defecto, tendrás que agregar Wardstone a una aplicación de autenticación e introducir los seis dígitos que genera.

El código de configuración nunca aparece en `logs/hogwarts-mp.log` ni en `panel.log`. Restringe el acceso a la terminal y a las copias de su salida, incluidos los registros del servicio.

## 4. Configurar HTTPS y el firewall

| Puerto TCP | Quién necesita acceso |
|---|---|
| `40130` | El equipo de administración, desde el navegador por HTTPS. Si es posible, restringe el acceso a sus direcciones IP. |
| `80` | Todo internet, para la emisión y renovación automáticas. Wardstone solo atiende el desafío HTTP-01 de Let's Encrypt en este puerto y redirige las demás solicitudes normales a HTTPS. |
| `40131` | El puente local en `127.0.0.1`. Nunca reenvíes este puerto. |

Revisa el firewall del sistema, el panel del proveedor y el router. Si usas NAT, reenvía el puerto TCP 80 público y el puerto del panel al servidor. Cambia `https.httpPort` solo si el puerto externo 80 apunta a otro puerto local. En Linux, ejecuta `sudo setcap cap_net_bind_service=+ep ./wardstone` en la carpeta del servidor para que Wardstone pueda usar el puerto 80 con una cuenta normal.

Edita `data/miojo-wardstone/config.json` y reinicia Wardstone. Por defecto, el ejecutable detecta una IP pública y solicita un certificado para ella. Dura unos seis días y se renueva automáticamente. Ajusta estos campos según tu red.

- **No se detecta una IP pública.** Con la configuración predeterminada, Wardstone avisa que solo hay acceso local y escucha en `127.0.0.1` por HTTPS. Si usas NAT o la detección elige otra dirección, escribe la IP pública en `https.publicIp` y deja `https.domain` vacío.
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

Mientras se espera el certificado o si falla la emisión, Wardstone usa un certificado provisional autofirmado sin HSTS. La conexión está cifrada, pero el navegador no puede verificar la identidad del servidor. Con una cuenta de grado 3, consulta el estado del certificado en **Resumen** y lee `data/miojo-wardstone/panel.log`. Comprueba el DNS, el reenvío de puertos y si otro programa ocupa el puerto 80. Wardstone vuelve a intentarlo y aplica el nuevo certificado sin reiniciar.

Let's Encrypt restringe las solicitudes repetidas para una misma IP o nombre. Wardstone reutiliza el certificado guardado mientras siga vigente. Para pruebas, configura `https.acmeDirectory` con `https://acme-staging-v02.api.letsencrypt.org/directory`. Los navegadores no confían en los certificados de prueba. Para volver a producción, restaura `https://acme-v02.api.letsencrypt.org/directory` y reinicia. Si necesitas empezar de cero, detén Wardstone, haz una copia de los datos privados y borra **solo** `data/miojo-wardstone/https/` antes de reiniciar. Esto descarta la cuenta ACME y los certificados guardados.

### Certificado propio o proxy inverso

- **Archivos PEM.** En `tls.cert` y `tls.key` indica las rutas de la cadena de certificados y la clave privada. Usa rutas absolutas o relativas a la carpeta de configuración. Wardstone selecciona automáticamente el modo `"manual"` de `https.mode` y vuelve a cargar los archivos cuando cambian.
- **Proxy inverso HTTPS local.** Vacía ambas rutas TLS. Configura `bind` con `"127.0.0.1"`, `https.mode` con `"off"` y `trustProxy` con `true`. Reenvía las solicitudes a `http://127.0.0.1:40130`, conserva el `Host` original y envía `https` en `X-Forwarded-Proto` y la IP del cliente en `X-Forwarded-For`. El panel rechaza el inicio con HTTP sin cifrar en una dirección pública.

**Activa `trustProxy` solo en una máquina donde ningún otro usuario pueda ejecutar programas.** Cualquier programa local podría atribuirse otra dirección y eludir `security.allowedIps` o los bloqueos por IP.

## Otras formas de iniciar

Con el puente instalado, puedes abrir ArcaneMP directamente. El resource inicia Wardstone en segundo plano o vuelve a conectarse al panel abierto. En Windows, el panel controla la ventana del servidor. En Linux, empieza en modo de observación. **Tomar el control** reinicia el juego y desconecta a los jugadores. Consulta los [modos de control y la seguridad](como-funciona.md).

Para el inicio automático, usa una cuenta normal dedicada. Si se ejecuta como Administrador, SYSTEM o root, Wardstone registra una advertencia y avisa a las cuentas de grado 3.

- **Programador de tareas de Windows.** Crea una tarea que se ejecute al arrancar el sistema. Indica la ruta completa de `Wardstone.exe` y la carpeta del servidor en **Iniciar en**. Deja desactivada la opción de ejecutar con los privilegios más altos.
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
