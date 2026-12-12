# Auto-alojamiento (Self-Hosting)

Ejecuta tu propia instancia de Bella Baxter en tu infraestructura. Direcciónala
como funcione tu red — un nombre DNS con tu propio certificado, o (totalmente
soportado, sin prerequisitos) una IP o un nombre de `/etc/hosts`, sin DNS
público y sin salida a internet tras la descarga inicial de imágenes.

## El bundle self-hosted (recomendado)

El auto-alojamiento está disponible bajo petición: [contáctanos](mailto:enterprise@cosmic-chimps.io)
y lo configuramos contigo. Todavía no hay descarga pública.

El bundle contiene un `docker-compose.yaml` generado, una plantilla `.env.template`
y un único script `bella.sh`. Se genera directamente del modelo Aspire de la
plataforma, así que nunca puede divergir de la topología real.

### Requisitos

- Un host Linux con Docker Engine + el plugin `docker compose`
- Credenciales del registro de contenedores de Bella Baxter (te las damos al configurar tu instancia)
- [`cosign`](https://docs.sigstore.dev) versión 3. El bundle verifica la firma de cada imagen antes de arrancar nada, y se niega a arrancar una imagen que no ha podido verificar
- El registro es GitHub Container Registry (`ghcr.io`): `./bella.sh login` te pide el usuario y el token de solo lectura que te damos
- Tres puertos: `443` (aplicación), `8444` (plano de administración), `9443` (setup)

### Instalación

Cuando tengas el bundle:

```sh
tar -xzf bella-selfhosted-<version>.tar.gz
cd bella-selfhosted-<version>
./bella.sh up
```

Antes de arrancar nada, `up` verifica la firma de cada imagen y se niega a
arrancar si alguna no se verifica. Después arranca el plano de infraestructura
(PostgreSQL, Redis, dos vaults OpenBao, Keycloak y su proxy de salida) y el
**asistente de configuración**, e imprime la URL del asistente y el token de
configuración.

El token de configuración desbloquea la página del asistente. Sigue funcionando después de la
instalación, hasta que lo rotes, porque la misma página abre el vault tras cada reinicio.
Trátalo como un secreto, con el mismo cuidado que los kits de recuperación. Haz que la página
del asistente solo sea accesible desde la red de administración del host o una VPN de
administración, nunca desde internet. Si tienes que publicarla, ponla detrás de tu propio
control de acceso.

El asistente automatiza todo lo que antes era un runbook manual:

1. **TLS** — trae tu propio certificado (coloca `server.crt`/`server.key` en
   `bella-config/pki/`; el asistente lo verifica y lo usa tal cual), o deja
   que el asistente emita una CA interna y un certificado con tu IP/hostname
   en el SAN — instalas `ca.crt` una vez en cada máquina cliente.
2. **Inicialización de vaults** — inicializa el vault de sellado (Shamir) y el
   principal (auto-unseal por transit), mostrando cada kit de recuperación
   **exactamente una vez**. Consulta [Guardar los kits de recuperación](#recovery-kits).
3. **Aprovisionamiento** — políticas, AppRoles y credenciales de servicio,
   verificadas con login real antes de continuar.
4. **Identidad** — el realm de Keycloak, clientes, roles, TOTP y tu cuenta de
   operador inicial.

Al terminar el asistente:

```sh
./bella.sh apply     # arranca el plano de aplicación
```

y abre `https://<tu-ip>`.

### Guardar los kits de recuperación {#recovery-kits}

Un kit de recuperación es el conjunto de claves y el token root de un vault. El asistente muestra
dos kits, uno por vault, en una pantalla titulada **Recovery kit**. El kit del vault de sellado
contiene las tres claves de unseal, y necesitas dos de ellas tras cada reinicio del host. La
página del asistente está en inglés, así que los nombres de la pantalla aparecen aquí tal cual.

Quien tenga un kit de recuperación puede tomar el control total de ese vault. El kit del
vault de sellado reúne las tres claves de unseal y el token root en un solo archivo, así que
basta una copia. Dos de las tres claves abren el vault, así que puedes repartir la custodia:

- da cada clave de unseal a una persona distinta, o guárdala en un sitio distinto, de modo que
  ninguna persona ni ningún sitio tenga dos;
- guarda el token root aparte de las claves, y protégelo al menos igual de bien: el token root
  por sí solo da el control total del vault, por bien repartidas que estén las claves.

No lo repartas tanto que no puedas reunir dos claves tras un reinicio. Con tres claves y dos
necesarias, puedes perder una y seguir abriendo el vault.

En cada pantalla **Recovery kit**:

1. Elige **Download recovery kit**. El archivo se llama `bella-baxter-recovery-kit.json`.
2. Guarda el archivo sin conexión, lejos de este host. Si repartes la custodia, hazlo ahora,
   antes de continuar.
3. Marca **I stored this kit somewhere safe and offline**.
4. Elige **Continue**. El botón sigue desactivado hasta que marcas la casilla.

El asistente no vuelve a mostrar un kit después de continuar.

### Instalación aislada (air-gapped)

Un host sin acceso a un registro se instala desde archivos. Cada versión incluye sus imágenes
en un archivo firmado por plataforma: `bella-selfhosted-<version>-images-amd64.tar` para un
host x86-64 y `bella-selfhosted-<version>-images-arm64.tar` para un host ARM64. Lleva estos
archivos al host: el bundle (`bella-selfhosted-<version>.tar.gz` y su `.sigstore.json`), el
archivo de imágenes de la plataforma del host, su `.sha256` y los dos `.sigstore.json` que lo
acompañan, y la clave pública de Bella (`cosign.pub`). Después, desde la carpeta del bundle ya
descomprimido (`<platform>` es `amd64` o `arm64`):

```sh
./bella.sh load-images ../bella-selfhosted-<version>-images-<platform>.tar
./bella.sh up
```

`load-images` comprueba la firma del archivo y después la de cada imagen que contiene, sin
red. Carga las imágenes en Docker y apunta `.env` a ellas por su digest de contenido. Para
actualizar, carga el archivo de la versión siguiente de la misma forma.

Conviene saber que Bella funciona en linux/amd64 y linux/arm64, y que `load-images` rechaza un
archivo que no contiene la plataforma de tu máquina; que cada archivo pesa unos 1.7 GB; que el
bundle para ARM64 aún no se ha instalado de punta a punta en un servidor ARM64, así que
considera la primera instalación en ARM64 como un piloto; que aún no se pueden replicar las
imágenes en tu propio registro, porque las firmas no viajan con `cosign load`; y que el
almacén de imágenes containerd de Docker no está probado. Los comandos exactos y las
comprobaciones están en el `INSTALL.md` del bundle, sección "Air-gapped install".

La página del asistente tampoco necesita conexión a internet. El host sirve la página con sus
fuentes, y la página no carga nada de ningún otro sitio.

### Tras un reinicio del host

El vault de sellado se vuelve a sellar en cada reinicio, por diseño, así que una persona tiene
que abrirlo. Hasta entonces, **System health** en la página del asistente muestra
`seal-openbao` como `sealed — unseal below`.

1. Abre la URL del asistente.
2. Pega el token de configuración en **Setup token** y elige **Unlock**.
3. En **Unseal after reboot**, pega 2 de tus 3 claves de unseal y elige **Unseal**.
   La página vacía los dos campos de clave cuando eliges **Unseal**, sea cual sea la
   respuesta. Si responde `still sealed (1/2 shares)`, el vault ha aceptado una clave: pega
   solo una clave más, distinta. Si responde
   `unseal failed — could not reach the setup service`, pega las claves de nuevo y reintenta.

El vault principal se abre entonces solo vía transit y la plataforma se recupera automáticamente.

Si perdiste de vista la dirección o el token, el script imprime los dos. Al token lo llama
token de operaciones:

```sh
./bella.sh unseal
```

El token de configuración y el token de operaciones son el mismo token.

### Verificación de email en una instalación aislada (air-gapped)

El bundle no envía correo: no hay servidor de correo que puedan usar Keycloak o
Bella. Eso afecta a una sola cosa. Una invitación a una organización solo la
acepta una cuenta cuya dirección Keycloak tiene como **verificada** y que
coincide con la dirección invitada, para que nadie pueda usar un enlace de
invitación filtrado. En un plano alojado, la gente verifica su dirección con un
enlace que Keycloak le envía por correo. Aquí nadie puede, así que la consola le
dice al invitado que el **operador de la plataforma** (tú, no el administrador
de la organización, que no puede hacerlo) tiene que confirmar la dirección.

Tienes tres formas de hacerlo:

1. **Crear tú la cuenta.** Una cuenta creada con la API de operador
   (`POST /api/v1/admin/users`) se crea con la dirección ya verificada.
2. **Marcar como verificada la dirección de una cuenta existente.** En la consola
   de operador, abre **Users**, busca la cuenta y elige **Mark email as
   verified**. Ves la dirección por la que respondes, indicas un motivo y
   confirmas. Hazlo solo después de comprobar, fuera de Bella, que quien tiene la
   cuenta controla esa dirección: la cuenta podrá aceptar invitaciones a esa
   dirección en todas las organizaciones. El cambio queda en el registro de
   auditoría con tu motivo (nunca la dirección). Si la persona cambió su
   dirección entretanto, la solicitud se rechaza y vuelves a buscar.
3. **Usar un proveedor de identidad que operas tú.** Conecta tu propio
   directorio al realm de Keycloak como operador de la plataforma. Las
   direcciones que afirma se consideran de confianza. Las conexiones de inicio de
   sesión único que una organización agrega por su cuenta en la consola no lo son:
   dan fe solo dentro de esa organización.

Si alguien cambia después su dirección por sí mismo, Keycloak la vuelve a marcar
como no verificada y hay que confirmarla de nuevo.

Como no hay servidor de correo, el bundle **no** exige que las personas
verifiquen su dirección al registrarse: eso dejaría a todo el mundo fuera, porque
el correo de verificación nunca podría llegar. Si tu instalación tiene un relay
de correo funcional para Keycloak, define `KEYCLOAK_VERIFY_EMAIL=true` en el
`.env` del bundle antes de que el asistente ejecute su paso de Keycloak, y el
realm de clientes exigirá una dirección verificada al registrarse. Déjalo sin
definir en caso contrario. El valor por defecto es `false`, y cualquier valor
distinto de `true` o `false` detiene el asistente al arrancar.

## Opción 2: .NET Aspire (desarrollo/integración)

Consume el recurso Aspire `AddBellaBaxter` publicado para incrustar un stack
de Bella Baxter en tu propio AppHost (ver `apps/sdk/dotnet/samples/05-aspire-selfhosted`).

## Opción 3: Kubernetes

Hay un chart de Helm planificado. Háblanos si Kubernetes es un requisito duro.
