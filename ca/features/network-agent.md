# Instal·la un agent de xarxa

::: info Properament
Els agents de xarxa encara no estan disponibles en cap instal·lació de Bella Baxter. Aquesta pàgina descriu com funcionaran quan s'activin.
:::

Un agent de xarxa és un programa que executes en una màquina dins de la teva xarxa. Demana a Bella Baxter tasques dels entorns que atén, les executa des d'on és i torna els resultats. Aquesta pàgina explica què necessita el host, com instal·lar i iniciar un agent de xarxa i què fer si no s'inicia. Els agents de xarxa s'afegeixen i s'activen a la consola; consulta [Gestiona els agents de xarxa](/ca/features/network-agents-manage).

Tota ruta de l'agent de xarxa rebutja una organització suspesa o arxivada: l'agent de xarxa d'aquella organització no rep tasques i no es pot inscriure. Mentre l'organització està suspesa, l'agent de xarxa espera i ho torna a provar, i continua tot sol quan es reactiva l'organització. Si l'organització s'arxiva, s'atura.

## Què fa

- **Només crida cap enfora.** L'agent de xarxa obre connexions cap a Bella Baxter i no obre cap port propi. No necessites cap regla de tallafoc d'entrada ni cap túnel.
- **Demana tasques i manté la petició oberta.** L'agent de xarxa demana una tasca a Bella i espera en aquella petició fins que n'hi ha una de llesta o acaba l'espera; després torna a demanar. L'espera la fixa Bella: com a mínim 20 segons i com a màxim 45.
- **Només crida Bella.** Crida una adreça, la de l'API de la teva instal·lació, per HTTPS. No crida cap proveïdor d'identitat ni cap altre host de Bella. No té credencials de cap altra part de Bella.
- **Signa cada petició.** Bella no desa cap secret compartit amb l'agent de xarxa ni li emet cap token. Cada petició porta una prova signada amb la clau privada de l'agent de xarxa mateix, que no surt mai del host.
- **Informa del seu estat amb la mateixa petició.** L'última connexió, la versió i el límit local viatgen en la petició de tasques; no hi ha una crida d'estat a part.

## Abans de començar

Necessites:

- **Un host dins de la teva xarxa** que pugui executar l'agent de xarxa com a contenidor.
- **Un agent de xarxa afegit a la consola**, amb el seu token d'inscripció i la seva ordre d'inici. Consulta [Afegeix un agent de xarxa](/ca/features/network-agents-manage#add).
- **Un propietari o un administrador** de l'organització per activar-lo després.

### Xarxa

L'agent de xarxa necessita HTTPS de sortida cap a una sola adreça: l'adreça de l'API de la teva instal·lació. La finestra **Token d'inscripció** dona aquesta adreça, perquè escriguis una regla exacta de tallafoc o de proxy. No cal obrir res més.

Si l'agent de xarxa surt per un proxy de reenviament:

- **Mantén obertes les connexions inactives.** El proxy ha de mantenir oberta una connexió inactiva almenys els segons que indica la finestra **Token d'inscripció**. La xifra depèn de la teva instal·lació i sempre és més gran que l'espera que fixa Bella. Si el proxy talla la connexió abans, cada petició acaba aviat, l'agent de xarxa es retira i espera, i no funciona a través d'aquell proxy. La sortida de l'agent de xarxa i la consola diuen per què. Puja el temps d'inactivitat del proxy a la xifra que dona la finestra, o n'eximeix l'adreça de l'API de la teva instal·lació.
- **Indica el proxy.** Passa el proxy a l'agent de xarxa amb l'opció `--proxy`, una adreça `http://`. L'agent de xarxa no accepta credencials de proxy.
- **Si el proxy inspecciona TLS amb la seva pròpia autoritat.** Dona a l'agent de xarxa el fitxer d'aquella autoritat, en format PEM, amb l'opció `--added-authority-file`. La consola mostra que l'agent de xarxa s'executa amb una autoritat addicional. L'agent de xarxa no ofereix cap manera de desactivar la comprovació del certificat ni del nom de Bella.

Si l'agent de xarxa no pot arribar a Bella, en iniciar-se diu per què amb una d'aquestes raons: `proxy-refused`, `tls-validation-failed`, `name-resolution-failed`, `connect-failed`. La consola mai no el mostra com a **En línia**.

## Declara el límit local

L'agent de xarxa no s'inicia fins que el seu host declara, per escrit, una de dues coses: un límit local o «sense límit local». No hi ha cap valor per defecte.

El host és amo d'aquesta declaració. Bella no la pot fixar, canviar ni llegir. L'agent de xarxa només informa de quina de les dues s'aplica i de quan va canviar per última vegada la declaració, mai del que diu.

- **Un límit local** enumera les adreces, els rangs i els ports als quals pot arribar l'agent de xarxa. Una destinació fora de la llista es rebutja i l'agent de xarxa no hi obre cap connexió. Només amb un límit local el host impedeix que Bella apunti l'agent de xarxa a altres llocs.
- **Sense límit local** no restringeix on pot apuntar Bella l'agent de xarxa: pot ser qualsevol adreça que el host pugui assolir. Tria'l només si és el que vols.

La declaració és un fitxer YAML al host. Les dues formes:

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

- `version` és `1`.
- `mode` és `limit` o `no-local-limit`, escrit tal qual.
- Amb `limit`, `allow` és obligatori i no pot ser buit. Amb `no-local-limit`, no hi posis `allow`.
- Cada entrada d'`allow` té exactament una d'`address` (una adreça IPv4 o IPv6) o `range` (un rang CIDR), i `ports`, que no pot ser buit. Cada port és un número o un rang `"baix-alt"`, d'1 a 65535.

Un membre desconegut, un membre repetit, un fitxer absent o un fitxer que l'agent de xarxa no pot llegir atura l'agent de xarxa, i la seva sortida diu què declarar. Un canvi al fitxer s'aplica a l'inici següent.

## Verifica i inicia l'agent de xarxa

1. **Verifica la imatge.** Quan es publiqui la primera versió, aquesta pàgina donarà la referència de la imatge i com comprovar-ne la signatura abans d'iniciar-la.
2. **Desa el token d'inscripció** en un fitxer del host, o tingues-lo a mà per enganxar-lo si fas servir l'entrada estàndard. Consulta [El token d'inscripció](/ca/features/network-agents-manage#enrolment-token). No el passis mai com a argument ni com a variable d'entorn: l'agent de xarxa no s'inicia si hi troba el token.
3. **Escriu el fitxer del límit local** de la secció anterior.
4. **Executa l'ordre d'inici** exactament com la mostra la consola. La consola omple l'adreça de la teva instal·lació i l'id de l'agent de xarxa. L'ordre mai no conté el token.

L'ordre d'inici dona a l'agent de xarxa tres coses del host:

| Què | Com ho llegeix l'agent de xarxa |
| --- | --- |
| El token d'inscripció | D'un fitxer que has muntat de només lectura, o d'una línia per l'entrada estàndard. Només el primer inici el necessita. Els inicis següents prenen la identitat del volum de dades i ignoren el token, així que pots esborrar el fitxer. |
| El fitxer del límit local | D'un fitxer que has muntat de només lectura. És obligatori a cada inici. |
| Un volum de dades | Un volum on escriu l'agent de xarxa. Conserva la identitat i la clau de l'agent de xarxa entre reinicis. |

L'agent de xarxa s'executa amb un usuari sense privilegis i no obre cap port.

## Llegeix l'empremta de la clau i activa

En iniciar-se, l'agent de xarxa imprimeix una línia per a cada dada, i mai un secret. Una d'elles és l'empremta de la seva clau:

```text
bella-network-agent: key fingerprint <empremta>
```

L'agent de xarxa la imprimeix cada vegada que s'inicia, abans de la seva primera crida a Bella. Copia l'empremta completa i enganxa-la al pas d'activació de la consola. Bella la compara amb la clau que ha rebut i activa l'agent de xarxa només si coincideixen. Els passos són a [Activa un agent de xarxa](/ca/features/network-agents-manage#activate).

Després, l'agent de xarxa imprimeix una línia per a cada canvi d'estat, no una per petició.

Si el rellotge del host és incorrecte, Bella rebutja la inscripció. L'agent de xarxa imprimeix el seu rellotge al costat del de Bella i s'atura. Corregeix el rellotge i executa la mateixa ordre: el token continua sense fer servir.

## Cuida la clau {#key-custody}

Per defecte, l'agent de xarxa desa la seva clau privada en un fitxer del seu volum de dades. Aquest volum és una credencial:

- **Qui tingui una còpia del volum pot actuar com aquest agent de xarxa.** Una còpia és un segon agent de xarxa.
- **Deixa el volum fora de les còpies de seguretat, les instantànies i les imatges de contenidor.**
- L'agent de xarxa no s'inicia si el fitxer de la clau o la seva carpeta donen algun permís a grup o altres, o pertanyen a un altre usuari. No els afluixis.
- Si arriben dues peticions de tasques amb la identitat d'un mateix agent de xarxa, Bella rebutja la segona i avisa els administradors de l'organització.

L'agent de xarxa diu a Bella on desa la clau i la consola ho mostra. Bella Baxter no ho comprova. Consulta [Custòdia de la clau](/ca/features/network-agents-manage#key-custody).

Si perds el volum, el token d'inscripció ja s'ha fet servir. Revoca l'agent de xarxa a la consola i afegeix-ne un de nou.

## Si no s'inicia

L'agent de xarxa imprimeix la raó abans d'aturar-se. S'atura amb un d'aquests codis de sortida:

| Codi de sortida | Significat | Què fer |
| --- | --- | --- |
| `2` | L'ordre és incorrecta: una opció desconeguda, falta `--plane` o `--agent-id` al primer inici, o el token d'inscripció donat com a argument o variable d'entorn. | Copia de nou l'ordre d'inici des de la consola. Dona el token en un fitxer o per l'entrada estàndard. |
| `3` | El fitxer del límit local falta o no és vàlid. | Declara un límit local o «sense límit local», com es descriu més amunt. |
| `4` | Bella ha rebutjat la inscripció, o l'empremta de la seva resposta difereix de la de l'agent de xarxa mateix. | Si la sortida mostra dos rellotges, corregeix el rellotge del host i executa la mateixa ordre. Si no, revoca l'agent de xarxa i afegeix-ne un de nou. |
| `5` | Bella ha rebutjat l'agent de xarxa de manera definitiva: s'ha revocat, ha caducat o la seva organització s'ha arxivat. | Afegeix un agent de xarxa nou. |
| `6` | El volum de dades no es pot fer servir: no és escrivible, no es pot llegir la clau, els permisos o el propietari són incorrectes, o la clau o l'id no coincideixen amb el volum. | Corregeix el volum. No copiïs el volum d'un altre agent de xarxa. |
| `7` | El fitxer de l'autoritat de certificació addicional no es pot llegir o conté alguna cosa que no són certificats. | Dona un fitxer PEM només amb certificats. |

Els rebuigs temporals no aturen l'agent de xarxa. Espera, amb pauses cada vegada més llargues, i ho torna a provar.

Següent: [Gestiona els agents de xarxa](/ca/features/network-agents-manage)
