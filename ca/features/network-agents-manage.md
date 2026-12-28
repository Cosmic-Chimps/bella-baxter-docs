# Gestiona els agents de xarxa

::: info Properament
Els agents de xarxa encara no estan disponibles en cap instal·lació de Bella Baxter. Aquesta pàgina descriu com funcionaran quan s'activin.
:::

Un agent de xarxa és un programa que executes en una màquina dins de la teva xarxa privada. Bella Baxter li lliura tasques dels entorns que atén. Aquesta pàgina explica les pàgines de la consola on afegeixes un agent de xarxa, l'actives i en tens cura.

## Abans de començar

- **La instal·lació ha d'oferir agents de xarxa.** Quan s'activin, una instal·lació que els ofereix mostra l'entrada **Agents de xarxa** al menú de la consola; sense aquesta entrada, la instal·lació no els ofereix. En una instal·lació autoallotjada, l'operador els activa amb el paràmetre `NetworkAgent:Offered`.
- **Els propietaris i administradors fan cada canvi.** Només un propietari o un administrador de l'organització pot afegir, activar, canviar el nom, canviar els entorns o revocar un agent de xarxa, i només ells poden emetre un token d'inscripció.
- **Els altres membres poden mirar.** Un membre que no és propietari ni administrador veu un agent de xarxa només quan pot veure tots els entorns que atén. No veu l'adreça d'origen que ha observat Bella i no pot canviar res.
- **Les pàgines són per a persones.** Una API key no pot llegir ni canviar agents de xarxa.

## Troba els agents de xarxa

Al menú de la consola, tria **Agents de xarxa**. L'entrada és després de **Proveïdors**.

La llista mostra, per a cada agent de xarxa:

| Columna | Què mostra |
| --- | --- |
| **Nom** | El nom que li vas donar. |
| **Estat** | En quin punt de la seva vida és. Consulta [Estats](#states). |
| **Última connexió** | Quan va contactar amb Bella per última vegada, o **Mai**. |
| **Versió** | La versió que va informar. |
| **Entorns** | Els dos primers entorns que atén, com a `projecte / entorn`, i després `+N` per a la resta. Passa el punter per sobre de `+N` per veure'ls tots. |
| **Límit local** | El que va declarar el seu host: **Amb límit local** o **Sense límit local**. |

Els agents de xarxa revocats i caducats estan amagats. Activa **Mostra els revocats i caducats** per veure'ls també.

Tria una fila per obrir la pàgina d'aquell agent de xarxa.

## Afegeix un agent de xarxa {#add}

1. A la llista, tria **Afegeix un agent de xarxa**.
2. Escriu un **Nom**. Fes servir alguna cosa que reconeguis a la llista, com el nom de la màquina. Un nom té com a màxim 64 caràcters, i cap altre agent de xarxa de l'organització que no estigui revocat ni caducat pot tenir el mateix nom.
3. A **Entorns que atén**, tria els entorns. Cadascun es llegeix `projecte / entorn`. L'agent de xarxa només rep tasques d'aquests entorns. Tria'n almenys un i com a màxim 50.
4. Tria **Afegeix un agent de xarxa**.

Si no es poden llegir els entorns d'un projecte, el selector mostra aquell projecte amb un avís i no en pots triar res. Mai no el mostra com un projecte sense entorns.

Després Bella mostra el token d'inscripció. Quan tanques aquella finestra, s'obre la pàgina del nou agent de xarxa.

## El token d'inscripció {#enrolment-token}

Un token d'inscripció és un secret d'un sol ús amb què l'agent de xarxa es presenta a Bella la primera vegada que s'inicia. La finestra **Token d'inscripció** el mostra una vegada.

- **Copia el token ara.** Bella només desa un hash del token i no el pot mostrar de nou. Si el perds, emet-ne un de nou des de la pàgina de l'agent de xarxa.
- **Només serveix una vegada i caduca.** La finestra mostra quan caduca. Un token d'inscripció dura com a màxim una hora.
- **L'ordre d'inici.** Dues pestanyes donen l'ordre que inicia l'agent de xarxa al seu host:
  - **Token en un fitxer**: desa el token en un fitxer del host, i l'ordre el llegeix d'allà.
  - **Token per l'entrada estàndard**: l'agent de xarxa demana el token i tu l'enganxes.

  Copia l'ordre exactament com la mostra Bella. L'ordre no conté el token. No passis el token com a argument ni com a variable d'entorn.
- **Cal un límit local.** L'agent de xarxa no s'inicia fins que el seu host declara un límit local o «sense límit local». La [guia d'instal·lació de l'agent de xarxa](/ca/features/network-agent) explica com instal·lar-lo i declarar el límit local.
- **Xarxa.** La finestra indica l'única adreça a què crida l'agent de xarxa, per a la teva regla de tallafoc. Si l'agent de xarxa surt per un proxy, aquest ha de mantenir obertes les connexions inactives almenys els segons que indica la finestra.
- **L'empremta de la clau.** Quan l'agent de xarxa s'inicia, imprimeix l'empremta de la seva clau. L'empremta de la clau és un text curt que identifica la clau de l'agent de xarxa. La necessites per activar-lo.

Tria **Ja he copiat el token** per tancar la finestra.

## Activa un agent de xarxa {#activate}

Un agent de xarxa nou no pot rebre tasques fins que un propietari o un administrador l'activa. L'activació comprova que la clau que ha rebut Bella és la de l'agent de xarxa que has iniciat.

1. Inicia l'agent de xarxa al seu host amb l'ordre d'inici.
2. A la sortida de l'agent de xarxa, busca la línia `key fingerprint` i copia l'empremta completa.
3. Obre la pàgina de l'agent de xarxa. Mentre l'agent de xarxa està pendent, la pàgina s'actualitza sola cada 15 segons. Quan el seu estat és **Pendent d'activació**, apareix a dalt la targeta **Activació**.
4. Llegeix la targeta. Diu com acaba l'empremta de la clau inscrita i mostra la custòdia de la clau, les dades del host, l'adreça d'origen que ha observat Bella i els entorns que atén l'agent de xarxa.
5. Enganxa l'empremta completa a **Empremta de la clau** i tria **Activa l'agent de xarxa**.

La pàgina només mostra com acaba l'empremta. Enganxar el valor complet és la comprovació: Bella el compara amb la clau inscrita als seus servidors i activa l'agent de xarxa només si coincideixen. Si no coincideixen, el camp diu que les empremtes no coincideixen i que no s'ha activat res. El camp conserva el que has enganxat, perquè el puguis comparar amb la sortida del host.

Si l'empremta que ha imprès el teu agent de xarxa no acaba com diu la targeta, o no reconeixes el host o l'adreça d'origen, no l'activis. Revoca'l.

La targeta diu fins quan es pot activar l'agent de xarxa. Per defecte són 24 hores des que l'agent de xarxa va fer servir el seu token d'inscripció; l'operador de la instal·lació ho pot ampliar fins a 7 dies. Després, l'agent de xarxa caduca.

Un membre que no és propietari ni administrador veu la targeta sense el camp. La targeta li diu que només un propietari o un administrador de l'organització pot activar-lo.

**Si l'agent de xarxa no pot fer servir la seva inscripció.** Si l'agent de xarxa s'ha aturat dient que la seva inscripció ha estat rebutjada, o has perdut el seu volum de dades, el seu token d'inscripció ja s'ha fet servir i no torna a servir. Revoca l'agent de xarxa i afegeix-ne un de nou.

## La pàgina de l'agent de xarxa {#page}

La pàgina mostra a dalt el nom i l'estat, amb **Canvia el nom** i **Revoca l'agent de xarxa** quan els pots fer servir. A sota hi ha aquestes seccions:

- **Estat**: l'estat, **Última connexió**, **Versió** i **Límit local**, amb la data en què es va declarar el límit local. Si el host executa l'agent de xarxa amb una autoritat de certificació addicional, una frase ho indica.
- **Identitat**:
  - **Empremta de la clau**. Quan l'agent de xarxa està activat, l'empremta completa, amb un botó per copiar-la. Abans, només com acaba.
  - **Custòdia de la clau**: on desa el host la clau privada de l'agent de xarxa, tal com ho ha declarat l'agent de xarxa. Consulta [Custòdia de la clau](#key-custody).
  - **Claus registrades**: les claus de l'agent de xarxa, amb el seu `kid`, `alg` i `use`.
  - **Dades del host**: el nom, el sistema operatiu i l'arquitectura del host. Les declara l'agent de xarxa i Bella no les verifica.
  - **Adreça d'origen observada per Bella Baxter**: l'adreça de xarxa des de la qual Bella ha vist connectar-se l'agent de xarxa. Només la veu un propietari o un administrador.
- **Entorns que atén**, amb **Canvia els entorns**.
- **Avisos**: apareix només quan algú ha presentat un token d'inscripció d'aquest agent de xarxa que ja no es podia fer servir: ja utilitzat, caducat, substituït per un de més nou o presentat després de revocar l'agent de xarxa. Bella l'ha rebutjat. Pren-t'ho com a senyal que aquest token pot haver sortit d'on havia de ser. La secció indica quan va passar i enllaça al registre d'auditoria.
- **Historial**: qui va crear l'agent de xarxa i quan, i qui el va activar o revocar i quan.
- **El que queda al host**: apareix per a un agent de xarxa revocat o caducat, i per a un que encara no està actiu quan se li ha emès abans un altre token d'inscripció. Consulta [El que queda al host](#left-on-host).

Mentre es mostra la targeta **Activació**, conté l'empremta, la custòdia de la clau, les dades del host i els entorns. La secció **Identitat** conserva llavors només **Claus registrades**, i **Entorns que atén** queda amagada.

### Custòdia de la clau {#key-custody}

| Etiqueta | Significat |
| --- | --- |
| **Fitxer al volum de dades** | La clau privada és en un fitxer del volum de dades de l'agent de xarxa. |
| **Magatzem de claus del sistema operatiu** | El sistema operatiu del host desa la clau. |
| **Magatzem de claus de maquinari** | Un magatzem de claus de maquinari desa la clau. |
| **Mòdul indicat pel host** | Un mòdul que ha indicat el host desa la clau. |

Amb **Fitxer al volum de dades**, la pàgina afegeix un advertiment: qui tingui una còpia d'aquell volum pot actuar com aquest agent de xarxa. Deixa el volum fora de les còpies de seguretat, les instantànies i les imatges de contenidor. La pàgina no mostra aquest advertiment per a un agent de xarxa **Revocat** o **Caducat**, ni per a un que espera un token d'inscripció nou (**Esperant l'agent de xarxa** o **Token d'inscripció caducat**).

Sigui quin sigui el valor, la pàgina indica a sota que l'ha declarat l'agent de xarxa i que Bella Baxter no ho comprova.

Si l'agent de xarxa declara un valor que no és en aquesta llista, la pàgina el mostra tal com l'ha rebut, després de **Valor declarat per l'agent de xarxa:**.

## Estats {#states}

| Estat | Significat | Què pots fer |
| --- | --- | --- |
| **Esperant l'agent de xarxa** | L'agent de xarxa s'ha afegit i el seu token d'inscripció encara no s'ha fet servir. | Inicia l'agent de xarxa. Pots emetre un token d'inscripció nou; això deixa sense efecte l'anterior. |
| **Pendent d'activació** | L'agent de xarxa ha fet servir el seu token d'inscripció i té una clau. | Activa'l o revoca'l. |
| **Token d'inscripció caducat** | El token d'inscripció ha caducat abans de fer-se servir. | Emet un token d'inscripció nou. |
| **En línia** | L'agent de xarxa és actiu i en contacte amb Bella. | Canvia'n el nom o els entorns, o revoca'l. |
| **Sense connexió** | L'agent de xarxa és actiu però no és en contacte amb Bella. | Canvia'n el nom o els entorns, o revoca'l. |
| **Caducat** | No s'ha activat a temps. | Emet un token d'inscripció nou, o revoca'l. |
| **Revocat** | S'ha revocat. | Res. Per substituir-lo, afegeix un agent de xarxa nou. |

Si la consola rep un estat que no coneix, l'etiqueta diu **Estat desconegut**.

## Emet un token d'inscripció nou {#new-token}

A la pàgina de l'agent de xarxa, tria **Nou token d'inscripció**. S'obre la finestra **Token d'inscripció**, com quan vas afegir l'agent de xarxa.

- **Esperant l'agent de xarxa**: emetre un token nou deixa sense efecte l'anterior.
- **Token d'inscripció caducat**: el token nou substitueix el caducat.
- **Caducat**: amb un token nou, l'agent de xarxa obté una clau i una empremta noves.

No pots emetre un token nou mentre l'agent de xarxa està **Pendent d'activació**, perquè ja té una clau. Activa'l, o revoca'l i afegeix-ne un de nou.

Una organització només pot tenir un nombre limitat de tokens d'inscripció emesos i encara sense fer servir, i només pot afegir un nombre limitat d'agents de xarxa per hora. Per defecte, cada límit és 10. Quan n'arribes a un, la consola ho diu i n'indica el nombre.

## Canvia el nom o els entorns d'un agent de xarxa {#edit}

Només pots canviar el nom o els entorns d'un agent de xarxa mentre és actiu: **En línia** o **Sense connexió**.

- **Canvia el nom**: escriu el nou **Nom** i tria **Desa**. S'apliquen les mateixes regles que quan afegeixes un agent de xarxa.
- **Canvia els entorns**: a **Entorns que atén**, tria els entorns i tria **Desa**. Tria'n almenys un i com a màxim 50. El canvi s'aplica al lliurament de tasques següent.

## Revoca un agent de xarxa {#revoke}

Pots revocar un agent de xarxa en qualsevol estat excepte **Revocat**.

1. A la pàgina de l'agent de xarxa, tria **Revoca l'agent de xarxa**.
2. Confirma amb **Revoca**.

Des de la seva petició següent, l'agent de xarxa no rep tasques i Bella no n'accepta els resultats. Les tasques que tenia queden com a no completades i els seus tokens d'inscripció deixen de servir. Revocar no es pot desfer. Per substituir un agent de xarxa revocat, afegeix-ne un de nou.

### El que queda al host {#left-on-host}

Revocar no elimina res al host de l'agent de xarxa. Si s'hi ha iniciat, el seu contenidor i el seu volum de dades hi continuen, i el volum encara conté la seva clau, que ja no funciona.

Quan l'agent de xarxa està revocat, la seva pàgina mostra una secció, **El que queda al host**. Dona el començament dels noms del contenidor i del volum, `bella-agent-<primers 8 caràcters de l'id de l'agent>-`, i dos passos per a una shell al host, cadascun amb el seu propi botó de copiar. Cada pas funciona enganxat per separat:

1. **Llista el que s'eliminarà.** Aquest pas no elimina res. Si en aquest host no hi ha contenidors ni volums amb un nom que comenci així, l'ordre ho diu en una línia i el pas 2 no cal.
2. **Elimina els contenidors i els volums.** Si la llista és la que esperes, executa aquest pas. Elimina primer els contenidors, perquè Docker no deixa eliminar un volum que és en ús.

Si no es pot llegir Docker, el pas s'atura amb un codi de sortida diferent de 0 i no elimina res. Una eliminació que falla també surt amb un codi diferent de 0. Si vas iniciar l'agent de xarxa amb `sudo`, executa els passos també amb `sudo`, davant de cada `docker`. Bella no veu el host: si no l'administres, envia aquests passos a qui ho faci.

Per a un agent de xarxa **caducat**, la secció diu què cal eliminar, però no dona ordres. Per a un que **encara no està actiu**, et diu que eliminis el que va deixar una ordre d'inici anterior i anomena el que fa servir l'ordre actual, que no has d'eliminar.

**El registre de trucades se'n va amb el volum.** El volum de dades també pot contenir el [registre local de trucades](/ca/features/network-agent#call-record) de l'agent de xarxa, i en eliminar el volum s'elimina. Per conservar-lo, copia només la carpeta `/var/lib/bella-network-agent/calls` abans del pas 2: la resta del volum conté la clau, que ningú no ha de copiar, ni tan sols quan ja no funciona. El registre anomena les teves tasques, així que mantén privada la còpia.

La consola mostra aquesta nota al pas 2 només per a un agent de xarxa revocat que ha arribat a activar-se, perquè només un agent de xarxa activat rep tasques. Diu que el volum pot contenir el registre, perquè un agent de xarxa activat pot no haver rebut mai una tasca.

## Quan Bella no pot confirmar un canvi {#unconfirmed}

De vegades Bella no pot confirmar si un canvi s'ha desat. Llavors la pàgina diu que el canvi pot haver-se desat o no, i torna a llegir l'agent de xarxa. Comprova'n l'estat abans de repetir l'acció.

Si passa quan afegeixes un agent de xarxa, mira la llista. Si l'agent de xarxa hi és, obre'l i emet un token d'inscripció nou. Si no hi és, torna'l a afegir.
