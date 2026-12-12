# Rotació de certificats

La rotació de certificats posa un certificat nou als hosts que el serveixen. Aquesta pàgina explica com llegir a la consola el resultat d'una rotació per a cada host.

La secció **Certificats** d'un entorn apareix només quan la rotació de certificats està disponible per a la teva organització. Consulta [Funcionalitats per pla](/ca/open-source/enterprise-features) per saber on està disponible.

## Termes

- **Objectiu de certificat:** un certificat que Bella rota, juntament amb els hosts que el reben.
- **Host:** un servidor o un appliance d'un objectiu.
- **Comprovació prèvia:** la comprovació que Bella fa a cada host d'un objectiu abans d'obtenir el certificat nou. Un host que no supera la comprovació prèvia s'omet: la rotació continua amb els altres hosts, i el host omès conserva el seu certificat actual.

Un objectiu massiu d'appliance no té llista de hosts, de manera que no té taula de hosts.

## On veure el resultat de cada host

Obre l'entorn i selecciona **Certificats**.

- **La taula de hosts d'un objectiu.** A la pestanya **Registre**, obre el menú d'accions de l'objectiu i selecciona **Mostra els hosts**. La columna **Estat** mostra l'estat de cada host i, a sota, el motiu d'una fallada.
- **L'historial de rotacions.** A la pestanya **Rotacions**, tria l'objectiu a **Selecciona un objectiu** i obre una rotació. Cada host té una fila amb les columnes **Estat** i **Detall**.

## Estats d'un host

L'estat d'un host es mostra com una paraula en l'idioma de la consola.

| Estat | Significat | Es mostra com |
|-------|------------|---------------|
| **Pendent** | El host encara no té resultat | Informació |
| **Comprovació superada** | El host ha superat la comprovació prèvia | Informació |
| **Omès** | El host no ha superat la comprovació prèvia, i la rotació l'ha deixat fora | Avís |
| **Desplegat** | El host ha rebut el certificat nou | Correcte |
| **Verificat** | Bella ha confirmat que el host serveix el certificat nou | Correcte |
| **Fallit** | Ha fallat el desplegament al host, o ha fallat la comprovació posterior | Error |
| **Revertit** | Una reversió ha tornat a posar el certificat anterior al host | Avís |
| **Reversió fallida** | La reversió del host ha fallat | Error |

Un estat que la consola no coneix es mostra tal com l'ha enviat l'API, i la pàgina el marca com a anglès.

El motiu d'un host té el color del seu estat. El motiu d'un host omès a la comprovació prèvia es mostra com a avís. El motiu d'un host fallit es mostra com a error.

## Un host rebutjat per la configuració del seu proveïdor {#provider-settings-refused}

Un host d'appliance Gigamon pren la configuració de connexió d'un proveïdor Gigamon FM. A la comprovació prèvia, Bella revisa aquesta configuració sense cridar l'appliance. Bella la rebutja en aquests casos:

- falta el mode de confiança TLS, o no es reconeix;
- el paquet de CA o l'empremta fixada no són vàlids;
- l'objectiu no anomena cap proveïdor, o falta una de les credencials del proveïdor;
- el mode de confiança TLS és **Accepta qualsevol certificat (només desenvolupament)** i la instal·lació no està en mode de desenvolupament.

Avui és l'únic motiu d'un host que la consola redacta en el teu idioma.

Aleshores el host queda **Omès**, i la seva fila mostra una frase en l'idioma de la consola:

> Bella ha rebutjat la configuració del proveïdor Gigamon FM. A Proveïdors, revisa'n la confiança TLS i les credencials.

La paraula **Proveïdors** d'aquesta frase és un enllaç a la pàgina **Proveïdors**.

El pas de desplegament torna a revisar la mateixa configuració, també sense cridar l'appliance. Un host rebutjat allà queda **Fallit** i mostra la mateixa frase.

Per corregir-ho:

1. Obre **Proveïdors** i obre el proveïdor Gigamon FM que fa servir l'objectiu.
2. Corregeix la configuració de confiança TLS i les credencials. Consulta [Proveïdors](/features/providers) (en anglès).
3. Inicia una rotació nova de l'objectiu amb **Rota ara**.

## Què mostra la consola davant d'una fallada

- La consola tria la frase a partir d'un codi de motiu que l'API envia amb el host. Avui l'únic codi és `provider-settings-refused`.
- La consola no mostra mai el codi de motiu.
- La consola redacta un codi de motiu només quan el codi és a la llista tancada que l'API declara al seu document OpenAPI. L'API envia només codis d'aquesta llista.
- Una fallada sense codi de motiu, o amb un codi que no és en aquesta llista, mostra el text que ha registrat el servidor. Aquest text no es tradueix: és el mateix en tots els idiomes de la consola, i la pàgina el marca com a anglès.

## Quan s'ha rebutjat la rotació sencera

La rotació porta el motiu quan tots els hosts que han fallat han estat rebutjats per la configuració del seu proveïdor:

- **A la comprovació prèvia.** Cap host l'ha superat, i tots han estat rebutjats per la configuració del seu proveïdor. La rotació falla abans que Bella contacti amb l'autoritat de certificació, de manera que no s'emet ni es desa cap certificat.
- **Al desplegament.** Cap host ha tingut èxit, i tots els hosts que han fallat al desplegament han estat rebutjats per la configuració del seu proveïdor.

Aleshores l'historial de rotacions mostra una frase més llarga damunt de les files dels hosts, en l'idioma de la consola:

> Bella ha rebutjat la configuració del proveïdor Gigamon FM abans de connectar-s'hi. A Proveïdors, revisa'n la confiança TLS i les credencials. «Accepta qualsevol certificat» es rebutja fora del mode de desenvolupament: fixa el certificat de l'appliance o fes servir un paquet de CA personalitzat.

Quan els hosts han fallat per causes diferents, la rotació no porta codi de motiu. Aleshores l'historial mostra el text que ha registrat el servidor, que no es tradueix.

## A l'API

El mateix codi de motiu és en dues respostes. Els dos camps són opcionals: no hi són quan la fallada no té codi de motiu.

| Ruta | Camp | On |
|------|------|----|
| `GET /api/v1/projects/{projectRef}/environments/{envSlug}/certificates/{targetId}` | `lastErrorReason` | A cada host, al costat de `lastError` |
| `GET /api/v1/projects/{projectRef}/environments/{envSlug}/certificates/{id}/rotations` | `errorReason` | A cada host d'una rotació, al costat de `error`, i a la mateixa rotació |

`lastError` i `error` conserven el text que ha registrat el servidor.
