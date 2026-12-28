# Gestionar agentes de red

::: info Próximamente
Los agentes de red todavía no están disponibles en ninguna instalación de Bella Baxter. Esta página describe cómo funcionarán cuando se activen.
:::

Un agente de red es un programa que ejecutas en una máquina dentro de tu red privada. Bella Baxter le entrega trabajos de los entornos que atiende. Esta página explica las páginas de la consola donde agregas un agente de red, lo activas y lo gestionas.

## Antes de empezar

- **La instalación debe ofrecer agentes de red.** Cuando se activen, una instalación que los ofrece muestra la entrada **Agentes de red** en el menú de la consola; sin esa entrada, la instalación no los ofrece. En una instalación autoalojada, el operador los activa con el ajuste `NetworkAgent:Offered`.
- **Los propietarios y administradores hacen cada cambio.** Solo un propietario o un administrador de la organización puede agregar, activar, cambiar el nombre, cambiar los entornos o revocar un agente de red, y solo ellos pueden emitir un token de inscripción.
- **Los demás miembros pueden mirar.** Un miembro que no es propietario ni administrador ve un agente de red solo cuando puede ver todos los entornos que atiende. No ve la dirección de origen que observó Bella y no puede cambiar nada.
- **Las páginas son para personas.** Una API key no puede leer ni cambiar agentes de red.

## Encontrar los agentes de red

En el menú de la consola, elige **Agentes de red**. La entrada está después de **Proveedores**.

La lista muestra, para cada agente de red:

| Columna | Qué muestra |
| --- | --- |
| **Nombre** | El nombre que le diste. |
| **Estado** | En qué punto de su vida está. Consulta [Estados](#states). |
| **Última conexión** | Cuándo contactó con Bella por última vez, o **Nunca**. |
| **Versión** | La versión que informó. |
| **Entornos** | Los dos primeros entornos que atiende, como `proyecto / entorno`, y luego `+N` para el resto. Pasa el puntero sobre `+N` para verlos todos. |
| **Límite local** | Lo que declaró su host: **Con límite local** o **Sin límite local**. |

Los agentes de red revocados y caducados están ocultos. Activa **Mostrar revocados y caducados** para verlos también.

Elige una fila para abrir la página de ese agente de red.

## Agregar un agente de red {#add}

1. En la lista, elige **Agregar agente de red**.
2. Escribe un **Nombre**. Usa algo que reconozcas en la lista, como el nombre de la máquina. Un nombre tiene como máximo 64 caracteres, y ningún otro agente de red de la organización que no esté revocado ni caducado puede tener el mismo nombre.
3. En **Entornos que atiende**, elige los entornos. Cada uno se lee `proyecto / entorno`. El agente de red recibe trabajos solo de estos entornos. Elige al menos uno y como máximo 50.
4. Elige **Agregar agente de red**.

Si no se pueden leer los entornos de un proyecto, el selector muestra ese proyecto con un aviso y no puedes elegir de él. Nunca lo muestra como un proyecto sin entornos.

Después Bella muestra el token de inscripción. Cuando cierras esa ventana, se abre la página del nuevo agente de red.

## El token de inscripción {#enrolment-token}

Un token de inscripción es un secreto de un solo uso con el que el agente de red se presenta a Bella la primera vez que se inicia. La ventana **Token de inscripción** lo muestra una vez.

- **Copia el token ahora.** Bella guarda solo un hash del token y no puede mostrarlo de nuevo. Si lo pierdes, emite uno nuevo desde la página del agente de red.
- **Solo sirve una vez y caduca.** La ventana muestra cuándo caduca. Un token de inscripción dura como máximo una hora.
- **El comando de inicio.** Dos pestañas dan el comando que inicia el agente de red en su host:
  - **Token en un archivo**: guarda el token en un archivo del host, y el comando lo lee de ahí.
  - **Token por la entrada estándar**: el agente de red pide el token y tú lo pegas.

  Copia el comando exactamente como lo muestra Bella. El comando no contiene el token. No pases el token como argumento ni como variable de entorno.
- **Hace falta un límite local.** El agente de red no se inicia hasta que su host declara un límite local o «sin límite local». La [guía de instalación del agente de red](/es/features/network-agent) explica cómo instalarlo y declarar el límite local.
- **Red.** La ventana indica la única dirección a la que llama el agente de red, para tu regla de cortafuegos. Si el agente de red sale por un proxy, este debe mantener abiertas las conexiones inactivas al menos los segundos que indica la ventana.
- **La huella de la clave.** Cuando el agente de red se inicia, imprime la huella de su clave. La huella de la clave es un texto corto que identifica la clave del agente de red. La necesitas para activarlo.

Elige **Ya copié el token** para cerrar la ventana.

## Activar un agente de red {#activate}

Un agente de red nuevo no puede recibir trabajos hasta que un propietario o un administrador lo activa. La activación comprueba que la clave que recibió Bella es la del agente de red que iniciaste.

1. Inicia el agente de red en su host con el comando de inicio.
2. En la salida del agente de red, busca la línea `key fingerprint` y copia la huella completa.
3. Abre la página del agente de red. Mientras el agente de red está pendiente, la página se actualiza sola cada 15 segundos. Cuando su estado es **Pendiente de activación**, aparece arriba la tarjeta **Activación**.
4. Lee la tarjeta. Dice cómo termina la huella de la clave inscrita y muestra la custodia de la clave, los datos del host, la dirección de origen que observó Bella y los entornos que atiende el agente de red.
5. Pega la huella completa en **Huella de la clave** y elige **Activar agente de red**.

La página muestra solo cómo termina la huella. Pegar el valor completo es la comprobación: Bella lo compara con la clave inscrita en sus servidores y activa el agente de red solo si coinciden. Si no coinciden, el campo dice que las huellas no coinciden y que no se activó nada. El campo conserva lo que pegaste, para que puedas compararlo con la salida del host.

Si la huella que imprimió tu agente de red no termina como dice la tarjeta, o no reconoces el host o la dirección de origen, no lo actives. Revócalo.

La tarjeta dice hasta cuándo se puede activar el agente de red. De forma predeterminada son 24 horas desde que el agente de red usó su token de inscripción; el operador de la instalación puede ampliarlo hasta 7 días. Después, el agente de red caduca.

Un miembro que no es propietario ni administrador ve la tarjeta sin el campo. La tarjeta le dice que solo un propietario o un administrador de la organización puede activarlo.

**Si el agente de red no puede usar su inscripción.** Si el agente de red se detuvo diciendo que su inscripción fue rechazada, o perdiste su volumen de datos, su token de inscripción ya está usado y no sirve de nuevo. Revoca el agente de red y agrega uno nuevo.

## La página del agente de red {#page}

La página muestra arriba el nombre y el estado, con **Cambiar nombre** y **Revocar agente de red** cuando puedes usarlos. Debajo están estas secciones:

- **Estado**: el estado, **Última conexión**, **Versión** y **Límite local**, con la fecha en que se declaró el límite local. Si el host ejecuta el agente de red con una autoridad de certificación adicional, una frase lo indica.
- **Identidad**:
  - **Huella de la clave**. Cuando el agente de red está activado, la huella completa, con un botón para copiarla. Antes, solo cómo termina.
  - **Custodia de la clave**: dónde guarda el host la clave privada del agente de red, según lo declaró el agente de red. Consulta [Custodia de la clave](#key-custody).
  - **Claves registradas**: las claves del agente de red, con su `kid`, `alg` y `use`.
  - **Datos del host**: el nombre, el sistema operativo y la arquitectura del host. Los declara el agente de red y Bella no los verifica.
  - **Dirección de origen observada por Bella Baxter**: la dirección de red desde la que Bella vio conectarse al agente de red. Solo la ve un propietario o un administrador.
- **Entornos que atiende**, con **Cambiar entornos**.
- **Avisos**: aparece solo cuando alguien presentó un token de inscripción de este agente de red que ya no se podía usar: ya usado, caducado, sustituido por uno más nuevo o presentado después de revocar el agente de red. Bella lo rechazó. Tómalo como señal de que ese token puede haber salido de donde debía. La sección indica cuándo ocurrió y enlaza al registro de auditoría.
- **Historial**: quién creó el agente de red y cuándo, y quién lo activó o lo revocó y cuándo.
- **Lo que queda en el host**: aparece para un agente de red revocado o caducado, y para uno que aún no está activo cuando se le emitió antes otro token de inscripción. Consulta [Lo que queda en el host](#left-on-host).

Mientras se muestra la tarjeta **Activación**, ella contiene la huella, la custodia de la clave, los datos del host y los entornos. La sección **Identidad** conserva entonces solo **Claves registradas**, y **Entornos que atiende** queda oculta.

### Custodia de la clave {#key-custody}

| Etiqueta | Significado |
| --- | --- |
| **Archivo en el volumen de datos** | La clave privada está en un archivo del volumen de datos del agente de red. |
| **Almacén de claves del sistema operativo** | El sistema operativo del host guarda la clave. |
| **Almacén de claves de hardware** | Un almacén de claves de hardware guarda la clave. |
| **Módulo indicado por el host** | Un módulo que indicó el host guarda la clave. |

Con **Archivo en el volumen de datos**, la página agrega una advertencia: quien tenga una copia de ese volumen puede actuar como este agente de red. Deja el volumen fuera de las copias de seguridad, las instantáneas y las imágenes de contenedor. La página no muestra esta advertencia para un agente de red **Revocado** o **Caducado**, ni para uno que espera un token de inscripción nuevo (**Esperando al agente de red** o **Token de inscripción caducado**).

Sea cual sea el valor, la página indica debajo que lo declaró el agente de red y que Bella Baxter no lo comprueba.

Si el agente de red declara un valor que no está en esta lista, la página lo muestra tal como lo recibió, después de **Valor declarado por el agente de red:**.

## Estados {#states}

| Estado | Significado | Qué puedes hacer |
| --- | --- | --- |
| **Esperando al agente de red** | El agente de red se agregó y su token de inscripción aún no se ha usado. | Inicia el agente de red. Puedes emitir un token de inscripción nuevo; eso deja sin efecto el anterior. |
| **Pendiente de activación** | El agente de red usó su token de inscripción y tiene una clave. | Actívalo o revócalo. |
| **Token de inscripción caducado** | El token de inscripción caducó antes de usarse. | Emite un token de inscripción nuevo. |
| **En línea** | El agente de red está activo y en contacto con Bella. | Cambia su nombre o sus entornos, o revócalo. |
| **Sin conexión** | El agente de red está activo pero no está en contacto con Bella. | Cambia su nombre o sus entornos, o revócalo. |
| **Caducado** | No se activó a tiempo. | Emite un token de inscripción nuevo, o revócalo. |
| **Revocado** | Se revocó. | Nada. Para sustituirlo, agrega un agente de red nuevo. |

Si la consola recibe un estado que no conoce, la etiqueta dice **Estado desconocido**.

## Emitir un token de inscripción nuevo {#new-token}

En la página del agente de red, elige **Nuevo token de inscripción**. Se abre la ventana **Token de inscripción**, como cuando agregaste el agente de red.

- **Esperando al agente de red**: emitir un token nuevo deja sin efecto el anterior.
- **Token de inscripción caducado**: el token nuevo sustituye al caducado.
- **Caducado**: con un token nuevo, el agente de red obtiene una clave y una huella nuevas.

No puedes emitir un token nuevo mientras el agente de red está **Pendiente de activación**, porque ya tiene una clave. Actívalo, o revócalo y agrega uno nuevo.

Una organización solo puede tener un número limitado de tokens de inscripción emitidos y aún sin usar, y solo puede agregar un número limitado de agentes de red por hora. De forma predeterminada, cada límite es 10. Cuando llegas a uno, la consola lo dice e indica el número.

## Cambiar el nombre o los entornos de un agente de red {#edit}

Solo puedes cambiar el nombre o los entornos de un agente de red mientras está activo: **En línea** o **Sin conexión**.

- **Cambiar nombre**: escribe el nuevo **Nombre** y elige **Guardar**. Se aplican las mismas reglas que al agregar un agente de red.
- **Cambiar entornos**: en **Entornos que atiende**, elige los entornos y elige **Guardar**. Elige al menos uno y como máximo 50. El cambio se aplica en la siguiente entrega de trabajos.

## Revocar un agente de red {#revoke}

Puedes revocar un agente de red en cualquier estado excepto **Revocado**.

1. En la página del agente de red, elige **Revocar agente de red**.
2. Confirma con **Revocar**.

Desde su siguiente petición, el agente de red no recibe trabajos y Bella no acepta sus resultados. Los trabajos que tenía quedan como no completados y sus tokens de inscripción dejan de servir. Revocar no se puede deshacer. Para sustituir un agente de red revocado, agrega uno nuevo.

### Lo que queda en el host {#left-on-host}

Revocar no elimina nada en el host del agente de red. Si se inició allí, su contenedor y su volumen de datos siguen ahí, y el volumen todavía contiene su clave, que ya no funciona.

Cuando el agente de red está revocado, su página muestra una sección, **Lo que queda en el host**. Da el comienzo de los nombres del contenedor y del volumen, `bella-agent-<primeros 8 caracteres del id del agente>-`, y dos pasos para una shell en el host, cada uno con su propio botón de copiar. Cada paso funciona pegado por separado:

1. **Lista lo que se va a eliminar.** Este paso no elimina nada. Si en ese host no hay contenedores ni volúmenes cuyo nombre empiece así, el comando lo dice en una línea y el paso 2 no hace falta.
2. **Elimina los contenedores y los volúmenes.** Si la lista es la que esperas, ejecuta este paso. Elimina primero los contenedores, porque Docker no deja eliminar un volumen que está en uso.

Si no se puede leer Docker, el paso se detiene con un código de salida distinto de 0 y no elimina nada. Una eliminación que falla también sale con un código distinto de 0. Si iniciaste el agente de red con `sudo`, ejecuta los pasos también con `sudo`, delante de cada `docker`. Bella no ve el host: si no lo administras, envía estos pasos a quien lo haga.

Para un agente de red **caducado**, la sección dice qué eliminar, pero no da comandos. Para uno que **aún no está activo**, te dice que elimines lo que dejó un comando de inicio anterior y nombra lo que usa el comando actual, que no debes eliminar.

**El registro de llamadas se va con el volumen.** El volumen de datos puede guardar también el [registro local de llamadas](/es/features/network-agent#call-record) del agente de red, y al eliminar el volumen se elimina. Para conservarlo, copia solo la carpeta `/var/lib/bella-network-agent/calls` antes del paso 2: el resto del volumen contiene la clave, que nadie debe copiar, ni siquiera cuando ya no funciona. El registro nombra tus trabajos, así que mantén privada la copia.

La consola muestra esta nota en el paso 2 solo para un agente de red revocado que llegó a activarse, porque solo un agente de red activado recibe trabajos. Dice que el volumen puede contener el registro, porque un agente de red activado puede no haber recibido nunca un trabajo.

## Cuando Bella no puede confirmar un cambio {#unconfirmed}

A veces Bella no puede confirmar si un cambio se guardó. La página dice entonces que el cambio puede haberse guardado o no, y vuelve a leer el agente de red. Comprueba su estado antes de repetir la acción.

Si ocurre al agregar un agente de red, mira la lista. Si el agente de red está, ábrelo y emite un token de inscripción nuevo. Si no está, agrégalo de nuevo.
