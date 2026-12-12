# Rotación de certificados

La rotación de certificados pone un certificado nuevo en los hosts que lo sirven. Esta página explica cómo leer en la consola el resultado de una rotación para cada host.

La sección **Certificados** de un entorno aparece solo cuando la rotación de certificados está disponible para tu organización. Consulta [Funcionalidades por plan](/es/open-source/enterprise-features) para saber dónde está disponible.

## Términos

- **Objetivo de certificado:** un certificado que Bella rota, junto con los hosts que lo reciben.
- **Host:** un servidor o un appliance de un objetivo.
- **Comprobación previa:** la comprobación que Bella hace en cada host de un objetivo antes de obtener el certificado nuevo. Un host que no supera la comprobación previa se omite: la rotación sigue con los demás hosts, y el host omitido conserva su certificado actual.

Un objetivo masivo de appliance no tiene lista de hosts, así que no tiene tabla de hosts.

## Dónde ver el resultado de cada host

Abre el entorno y selecciona **Certificados**.

- **La tabla de hosts de un objetivo.** En la pestaña **Registro**, abre el menú de acciones del objetivo y selecciona **Ver hosts**. La columna **Estado** muestra el estado de cada host y, debajo, el motivo de un fallo.
- **El historial de rotaciones.** En la pestaña **Rotaciones**, elige el objetivo en **Selecciona un objetivo** y abre una rotación. Cada host tiene una fila con las columnas **Estado** y **Detalle**.

## Estados de un host

El estado de un host se muestra como una palabra en el idioma de la consola.

| Estado | Significado | Se muestra como |
|--------|-------------|-----------------|
| **Pendiente** | El host todavía no tiene resultado | Información |
| **Comprobación superada** | El host superó la comprobación previa | Información |
| **Omitido** | El host no superó la comprobación previa, y la rotación lo dejó fuera | Advertencia |
| **Desplegado** | El host recibió el certificado nuevo | Correcto |
| **Verificado** | Bella confirmó que el host sirve el certificado nuevo | Correcto |
| **Fallido** | Falló el despliegue en el host, o falló la comprobación posterior | Error |
| **Revertido** | Una vuelta atrás puso de nuevo el certificado anterior en el host | Advertencia |
| **Vuelta atrás fallida** | La vuelta atrás del host falló | Error |

Un estado que la consola no conoce se muestra tal como lo envió la API, y la página lo marca como inglés.

El motivo de un host tiene el color de su estado. El motivo de un host omitido en la comprobación previa se muestra como advertencia. El motivo de un host fallido se muestra como error.

## Un host rechazado por la configuración de su proveedor {#provider-settings-refused}

Un host de appliance Gigamon toma su configuración de conexión de un proveedor Gigamon FM. En la comprobación previa, Bella revisa esa configuración sin llamar al appliance. Bella la rechaza en estos casos:

- falta el modo de confianza TLS, o no se reconoce;
- el paquete de CA o la huella fijada no son válidos;
- el objetivo no nombra ningún proveedor, o falta una de las credenciales del proveedor;
- el modo de confianza TLS es **Aceptar cualquier certificado (solo desarrollo)** y la instalación no está en modo desarrollo.

Hoy es el único motivo de un host que la consola redacta en tu idioma.

El host queda entonces **Omitido**, y su fila muestra una frase en el idioma de la consola:

> Bella rechazó la configuración del proveedor Gigamon FM. En Proveedores, revisa su confianza TLS y sus credenciales.

La palabra **Proveedores** de esa frase es un enlace a la página **Proveedores**.

El paso de despliegue revisa de nuevo la misma configuración, también sin llamar al appliance. Un host rechazado ahí queda **Fallido** y muestra la misma frase.

Para corregirlo:

1. Abre **Proveedores** y abre el proveedor Gigamon FM que usa el objetivo.
2. Corrige su configuración de confianza TLS y sus credenciales. Consulta [Proveedores](/es/features/providers).
3. Inicia una rotación nueva del objetivo con **Rotar ahora**.

## Qué muestra la consola ante un fallo

- La consola elige la frase a partir de un código de motivo que la API envía con el host. Hoy el único código es `provider-settings-refused`.
- La consola nunca muestra el código de motivo.
- La consola redacta un código de motivo solo cuando el código está en la lista cerrada que la API declara en su documento OpenAPI. La API envía solo códigos de esa lista.
- Un fallo sin código de motivo, o con un código que no está en esa lista, muestra el texto que registró el servidor. Ese texto no se traduce: es el mismo en todos los idiomas de la consola, y la página lo marca como inglés.

## Cuando se rechazó la rotación entera

La rotación lleva el motivo cuando todos los hosts que fallaron fueron rechazados por la configuración de su proveedor:

- **En la comprobación previa.** Ningún host la superó, y todos fueron rechazados por la configuración de su proveedor. La rotación falla antes de que Bella contacte con la autoridad de certificación, así que no se emite ni se guarda ningún certificado.
- **En el despliegue.** Ningún host tuvo éxito, y todos los hosts que fallaron en el despliegue fueron rechazados por la configuración de su proveedor.

El historial de rotaciones muestra entonces una frase más larga encima de las filas de los hosts, en el idioma de la consola:

> Bella rechazó la configuración del proveedor Gigamon FM antes de conectarse. Revisa en Proveedores su confianza TLS y sus credenciales. «Aceptar cualquier certificado» se rechaza fuera del modo desarrollo: fija el certificado del appliance o usa un paquete de CA personalizado.

Cuando los hosts fallaron por causas distintas, la rotación no lleva código de motivo. El historial muestra entonces el texto que registró el servidor, que no se traduce.

## En la API

El mismo código de motivo está en dos respuestas. Los dos campos son opcionales: no aparecen cuando el fallo no tiene código de motivo.

| Ruta | Campo | Dónde |
|------|-------|-------|
| `GET /api/v1/projects/{projectRef}/environments/{envSlug}/certificates/{targetId}` | `lastErrorReason` | En cada host, junto a `lastError` |
| `GET /api/v1/projects/{projectRef}/environments/{envSlug}/certificates/{id}/rotations` | `errorReason` | En cada host de una rotación, junto a `error`, y en la propia rotación |

`lastError` y `error` conservan el texto que registró el servidor.
