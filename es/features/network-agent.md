# Instalar un agente de red

::: info Próximamente
Los agentes de red todavía no están disponibles en ninguna instalación de Bella Baxter. Esta página describe cómo funcionarán cuando se activen.
:::

Un agente de red es un programa que ejecutas en una máquina dentro de tu red. Pide a Bella Baxter trabajos de los entornos que atiende, los ejecuta desde donde está y devuelve los resultados. Esta página explica qué necesita el host, cómo instalar e iniciar un agente de red y qué hacer si no se inicia. Los agentes de red se agregan y se activan en la consola; consulta [Gestionar agentes de red](/es/features/network-agents-manage).

Toda ruta del agente de red rechaza a una organización suspendida o archivada: el agente de red de esa organización no recibe trabajos y no puede inscribirse. Mientras la organización está suspendida, el agente de red espera y lo vuelve a intentar, y sigue solo cuando se reactiva la organización. Si la organización se archiva, se detiene.

## Qué hace

- **Solo llama hacia fuera.** El agente de red abre conexiones hacia Bella Baxter y no abre ningún puerto propio. No necesitas ninguna regla de cortafuegos de entrada ni un túnel.
- **Pide trabajos y mantiene la petición abierta.** El agente de red pide un trabajo a Bella y espera en esa petición hasta que hay uno listo o termina la espera; luego vuelve a pedir. La espera la fija Bella: como mínimo 20 segundos y como máximo 45.
- **Solo llama a Bella.** Llama a una dirección, la de la API de tu instalación, por HTTPS. No llama a ningún proveedor de identidad ni a otro host de Bella. No tiene credenciales de ninguna otra parte de Bella.
- **Firma cada petición.** Bella no guarda ningún secreto compartido con el agente de red ni le emite un token. Cada petición lleva una prueba firmada con la clave privada del propio agente de red, que nunca sale del host.
- **Informa de su estado con la misma petición.** La última conexión, la versión y el límite local viajan en la petición de trabajos; no hay una llamada de estado aparte.

## Antes de empezar

Necesitas:

- **Un host dentro de tu red** que pueda ejecutar el agente de red como contenedor.
- **Un agente de red agregado en la consola**, con su token de inscripción y su comando de inicio. Consulta [Agregar un agente de red](/es/features/network-agents-manage#add).
- **Un propietario o un administrador** de la organización para activarlo después.

### Red

El agente de red necesita HTTPS de salida hacia una sola dirección: la dirección de la API de tu instalación. La ventana **Token de inscripción** da esa dirección, para que escribas una regla exacta de cortafuegos o de proxy. No hace falta abrir nada más.

Si el agente de red sale por un proxy de reenvío:

- **Mantén abiertas las conexiones inactivas.** El proxy debe mantener abierta una conexión inactiva al menos los segundos que indica la ventana **Token de inscripción**. La cifra depende de tu instalación y siempre es mayor que la espera que fija Bella. Si el proxy corta la conexión antes, cada petición termina pronto, el agente de red se retira y espera, y no funciona a través de ese proxy. La salida del agente de red y la consola dicen por qué. Sube el tiempo de inactividad del proxy a la cifra que da la ventana, o exime de él la dirección de la API de tu instalación.
- **Indica el proxy.** Pasa el proxy al agente de red con la opción `--proxy`, una dirección `http://`. El agente de red no acepta credenciales de proxy.
- **Si el proxy inspecciona TLS con su propia autoridad.** Entrega al agente de red el archivo de esa autoridad, en formato PEM, con la opción `--added-authority-file`. La consola muestra que el agente de red se ejecuta con una autoridad adicional. El agente de red no ofrece ninguna forma de desactivar la comprobación del certificado ni del nombre de Bella.

Si el agente de red no puede llegar a Bella, al iniciarse dice por qué con una de estas razones: `proxy-refused`, `tls-validation-failed`, `name-resolution-failed`, `connect-failed`. La consola nunca lo muestra como **En línea**.

## Declarar el límite local

El agente de red no se inicia hasta que su host declara, por escrito, una de dos cosas: un límite local o «sin límite local». No hay valor predeterminado.

El host es dueño de esta declaración. Bella no puede fijarla, cambiarla ni leerla. El agente de red informa solo de cuál de las dos se aplica y de cuándo cambió por última vez la declaración, nunca de lo que dice.

- **Un límite local** enumera las direcciones, los rangos y los puertos a los que puede llegar el agente de red. Un destino fuera de la lista se rechaza y el agente de red no abre ninguna conexión hacia él. Solo con un límite local el host impide que Bella apunte el agente de red a otros sitios.
- **Sin límite local** no restringe adónde puede apuntar Bella el agente de red: puede ser cualquier dirección que alcance el host. Elígelo solo si es lo que quieres.

La declaración es un archivo YAML en el host. Las dos formas:

```yaml
version: 1
mode: no-local-limit
```

```yaml
version: 1
mode: limit
allow:
  - range: 10.20.0.0/16
    ports: [443, 8443]
  - address: 192.168.4.10
    ports: ["8000-8099"]
```

- `version` es `1`.
- `mode` es `limit` o `no-local-limit`, escrito tal cual.
- Con `limit`, `allow` es obligatorio y no puede estar vacío. Con `no-local-limit`, no pongas `allow`.
- Cada entrada de `allow` tiene exactamente una de `address` (una dirección IPv4 o IPv6) o `range` (un rango CIDR), y `ports`, que no puede estar vacío. Cada puerto es un número o un rango `"bajo-alto"`, de 1 a 65535.

Un miembro desconocido, un miembro repetido, un archivo ausente o un archivo que el agente de red no puede leer detiene el agente de red, y su salida dice qué declarar. Un cambio en el archivo se aplica en el siguiente inicio.

## Verificar e iniciar el agente de red

1. **Verifica la imagen.** Cuando se publique la primera versión, esta página dará la referencia de la imagen y cómo comprobar su firma antes de iniciarla.
2. **Guarda el token de inscripción** en un archivo del host, o tenlo a mano para pegarlo si usas la entrada estándar. Consulta [El token de inscripción](/es/features/network-agents-manage#enrolment-token). No lo pases nunca como argumento ni como variable de entorno: el agente de red no se inicia si encuentra el token en alguno de los dos.
3. **Escribe el archivo del límite local** de la sección anterior.
4. **Ejecuta el comando de inicio** exactamente como lo muestra la consola. La consola rellena la dirección de tu instalación y el id del agente de red. El comando nunca contiene el token.

El comando de inicio da al agente de red tres cosas del host:

| Qué | Cómo lo lee el agente de red |
| --- | --- |
| El token de inscripción | De un archivo que montaste de solo lectura, o de una línea por la entrada estándar. Solo el primer inicio lo necesita. Los inicios siguientes toman la identidad del volumen de datos e ignoran el token, así que puedes borrar el archivo. |
| El archivo del límite local | De un archivo que montaste de solo lectura. Es obligatorio en cada inicio. |
| Un volumen de datos | Un volumen en el que escribe el agente de red. Conserva la identidad y la clave del agente de red entre reinicios. |

El agente de red se ejecuta con un usuario sin privilegios y no abre ningún puerto.

## Leer la huella de la clave y activar

Al iniciarse, el agente de red imprime una línea por cada dato, y nunca un secreto. Una de ellas es la huella de su clave:

```text
bella-network-agent: key fingerprint <huella>
```

El agente de red la imprime cada vez que se inicia, antes de su primera llamada a Bella. Copia la huella completa y pégala en el paso de activación de la consola. Bella la compara con la clave que recibió y activa el agente de red solo si coinciden. Los pasos están en [Activar un agente de red](/es/features/network-agents-manage#activate).

Después, el agente de red imprime una línea por cada cambio de estado, no una por petición.

Si el reloj del host es incorrecto, Bella rechaza la inscripción. El agente de red imprime su reloj junto al de Bella y se detiene. Corrige el reloj y ejecuta el mismo comando: el token sigue sin usarse.

## Cuidar la clave {#key-custody}

De forma predeterminada, el agente de red guarda su clave privada en un archivo de su volumen de datos. Ese volumen es una credencial:

- **Quien tenga una copia del volumen puede actuar como este agente de red.** Una copia es un segundo agente de red.
- **Deja el volumen fuera de las copias de seguridad, las instantáneas y las imágenes de contenedor.**
- El agente de red no se inicia si el archivo de la clave o su carpeta dan algún permiso a grupo u otros, o pertenecen a otro usuario. No los aflojes.
- Si llegan dos peticiones de trabajos con la identidad de un mismo agente de red, Bella rechaza la segunda y avisa a los administradores de la organización.

El agente de red dice a Bella dónde guarda la clave y la consola lo muestra. Bella Baxter no lo comprueba. Consulta [Custodia de la clave](/es/features/network-agents-manage#key-custody).

Si pierdes el volumen, el token de inscripción ya está usado. Revoca el agente de red en la consola y agrega uno nuevo.

## Si no se inicia

El agente de red imprime la razón antes de detenerse. Se detiene con uno de estos códigos de salida:

| Código de salida | Significado | Qué hacer |
| --- | --- | --- |
| `2` | El comando es incorrecto: una opción desconocida, falta `--plane` o `--agent-id` en el primer inicio, o el token de inscripción dado como argumento o variable de entorno. | Copia de nuevo el comando de inicio desde la consola. Da el token en un archivo o por la entrada estándar. |
| `3` | El archivo del límite local falta o no es válido. | Declara un límite local o «sin límite local», como se describe arriba. |
| `4` | Bella rechazó la inscripción, o la huella de su respuesta difiere de la del propio agente de red. | Si la salida muestra dos relojes, corrige el reloj del host y ejecuta el mismo comando. Si no, revoca el agente de red y agrega uno nuevo. |
| `5` | Bella rechazó el agente de red de forma definitiva: se revocó, caducó o su organización se archivó. | Agrega un agente de red nuevo. |
| `6` | El volumen de datos no se puede usar: no es escribible, no se puede leer la clave, los permisos o el propietario son incorrectos, o la clave o el id no coinciden con el volumen. | Corrige el volumen. No copies el volumen de otro agente de red. |
| `7` | El archivo de la autoridad de certificación adicional no se puede leer o contiene algo que no son certificados. | Entrega un archivo PEM solo con certificados. |

Los rechazos temporales no detienen el agente de red. Espera, con pausas cada vez más largas, y lo intenta de nuevo.

Siguiente: [Gestionar agentes de red](/es/features/network-agents-manage)
