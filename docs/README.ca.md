<p align="center"><a href="../README.md">English</a> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a> · <b>Català</b></p>

<p align="center">
  <img src="../logo.png" width="96" alt="Logotip de Workstation Tools">
</p>

<h1 align="center">Workstation Tools</h1>

<p align="center"><b>Diagnosi i reparació d'un equip Windows, amb estil Material Design 3</b><br>
Versió 2.10.2 «Maya» · 1.0 «Gernelle»: versió anterior (PowerShell)</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-F16E22?style=flat-square" alt="Windows 10 | 11">
  <img src="https://img.shields.io/badge/.NET-10-F16E22?style=flat-square" alt=".NET 10">
  <img src="https://img.shields.io/badge/WPF-Material%20Design%203-F16E22?style=flat-square" alt="WPF Material Design 3">
  <img src="https://img.shields.io/badge/idiomes-FR%20%7C%20ES%20%7C%20CA%20%7C%20EN-F16E22?style=flat-square" alt="Idiomes">
  <img src="https://img.shields.io/badge/drets-normals-5A4C42?style=flat-square" alt="Drets normals">
</p>

---

## 🟠 En resum

Workstation Tools reuneix en una sola finestra el que cal per diagnosticar i resoldre els problemes d'un equip Windows. El **Tauler** mostra l'estat de l'equip en mosaics de color: verd quan tot va bé, groc per vigilar, vermell si hi ha un problema, gris quan l'element està apagat. Cada mosaic obre la pestanya detallada corresponent.

| Mosaic | Què mostra |
|---|---|
| Equip · Processador · Memòria | Nom, versió de Windows, temps des de l'inici; càrrega del processador i de la memòria en directe |
| Disc del sistema · Targeta gràfica | Espai lliure, comprovació sol·licitada; targeta i versió del controlador |
| Xarxa · Internet · Windows · Llicència · Seguretat | Adaptador actiu, accés a Internet i latència; activació i darrera actualització; tallafoc, antivirus, BitLocker, TPM |
| Càrrega en directe | Processador, memòria, targeta gràfica, disc, bateria i temperatura, a triar; es redueix o se separa en una finestra petita |
| Processador · Targeta gràfica | Ventilador dins del seu anell de velocitat, temperatura, càrrega, nuclis o memòria de vídeo, corba; ventiladors de la caixa a sota (s'activa a Opcions › Tauler) |

Totes les lectures es fan en segon pla i es desen a la memòria: el canvi de pestanya és immediat.

## 🎨 Aparença

<p>
  <img src="https://img.shields.io/badge/Taronja-F16E22?style=for-the-badge" alt="Taronja">
  <img src="https://img.shields.io/badge/Verd-44841A?style=for-the-badge" alt="Verd">
  <img src="https://img.shields.io/badge/Gerd-E70052?style=for-the-badge" alt="Gerd">
  <img src="https://img.shields.io/badge/Blau-0B9CDA?style=for-the-badge" alt="Blau">
</p>

- Quatre colors principals, cadascun amb el seu logotip i la seva icona.
- Tres temes més amb el mòdul Temes: Blanc i negre, Alumini i Arc de Sant Martí (color que canvia a poc a poc, es pot desactivar).
- Tema clar, fosc o automàtic (el de Windows).
- Francès, espanyol, català i anglès.
- Icona al costat del rellotge: processador, memòria i mode gaming a l'indicador; inici amb Windows opcional, minimitzat a l'àrea de notificació.

## 🧰 Funcions

| Pestanya | Funció |
|---|---|
| **Tauler** | Mosaics d'estat i corbes en directe |
| **Usuaris** | Comptes locals (administrador, darrer ús), altres comptes amb perfil, grups locals identificats pel SID |
| **Llicències** | Llicències de Windows i Office, amb la clau completa quan Windows la conserva (se selecciona o es copia amb clic dret); sempre oculta a l'informe |
| **Dispositius** | Maquinari, dispositius amb error al principi de la llista |
| **Controladors** | Controladors instal·lats, proveïdor, versió i data; còpia i reinstal·lació |
| **Internet** | Adaptadors actius (IP, passarel·la, DNS, velocitat, MAC) i prova d'accés |
| **Wi-Fi** | Connexió actual i xarxes visibles (senyal, canal, banda, seguretat) |
| **Seguretat** | Tallafoc, Microsoft Defender o un altre antivirus, BitLocker, TPM, arrencada segura, UAC |
| **Vulnerabilitats** (mòdul) | Nota d'A a F només d'aquest equip: Windows, programes, controladors, comptes, proteccions, navegadors, signes d'intrusió, còpia de seguretat; correccions reversibles, referència de seguretat de Microsoft, exportació CSV |
| **Winget** | Aplicacions instal·lades en columnes, cerca, instal·lació, actualització, desinstal·lació, aturada |
| **Directives** | Valors de directiva aplicats (registre) |
| **Registres** | Esdeveniments crítics, errors i advertiments dels darrers 3 dies |
| **Revisió de salut** | Nota sobre 100, punts a corregir i pestanya que permet fer-ho |
| **Informes** | Informes desats, comparació de dos informes del mateix ordinador o de dos ordinadors |
| **Fitxa de maquinari** | Placa base, BIOS, processador, mòduls de memòria, targetes gràfiques, pantalles |
| **Temperatures i ventiladors** | Sensors del processador, de la targeta gràfica, dels discos i de la placa base; ventiladors dels ordinadors de joc ASUS, MSI, Lenovo, HP, Dell i Acer; diagnòstic per copiar |
| **Discos** | Salut, temperatura, desgast i detall SMART (SATA i NVMe), volums |
| **Bateria** | Capacitat original i actual, cicles, evolució |
| **Proves** | Velocitat del disc, de la memòria i del processador; pantalla, teclat, so, micròfon, càmera |
| **Estabilitat** | Pantalles blaves explicades, aturades brusques, errors, durada dels inicis |
| **Intune i domini** | Unió, inscripció, sincronització, aplicacions desplegades, errors, arxiu de diagnòstic |
| **Actualitzacions de Windows** | Pendents, historial, correccions, pausa i represa |
| **Certificats** | Els de l'ordinador i de l'usuari, primer els caducats |
| **Ports i recursos compartits** | Connexions i ports oberts amb el seu programa, carpetes compartides, ordinadors connectats |
| **Processos** | Càrrega, memòria, línia d'ordres, aturada; què bloqueja un fitxer |
| **Inici de Windows** | Tot el que s'obre amb Windows: desactivat i reactivat, mai suprimit |
| **Desinstal·lació** | Programa tret i les seves restes mogudes a una còpia que es pot reposar |
| **Reinstal·lació** | Aplicacions de Winget, unitats i impressores de xarxa desades en un ordinador i reposades en un altre |
| **Espai al disc · Duplicats** | Mapa visual, fitxers més grans, duplicats per contingut, paperera |
| **Reparacions ràpides** | Windows Update, xarxa, impressió, cerca, hora, Store, tallafoc, hosts, icones |
| **Privadesa** | Publicitat, telemetria, suggeriments, Recall, Copilot, aplicacions preinstal·lades; retorn als valors originals |

**Mode expert** (a les Opcions):

| Pestanya | Funció |
|---|---|
| **Rendiment** | Plans i mode d'energia, paràmetres ocults dels plans, efectes visuals, processos que més consumeixen, prioritat alta, **mode gaming** |
| **Registre** | Programes d'inici i programes instal·lats, duplicats i entrades òrfenes (serveis, camins d'aplicacions, DLL compartides); neteja després d'una còpia `.reg` |
| **Reparació** | Anàlisi del disc del sistema (reparació si hi ha errors), SFC, DISM, punt de restauració comprovat |
| **Eines** | Memòries cau de Windows (mida, neteja), memòria cau DNS, comparació de dos o tres fitxers (WinMerge si està instal·lat), buidatge dels registres d'esdeveniments després d'una còpia `.evtx`, icones de l'Escriptori (desar, restaurar) |

- **Drets d'administrador a petició**: l'eina s'obre amb drets normals. Les accions que en necessiten més porten un escut; amb la vostra aprovació, l'eina es torna a obrir com a administrador a la mateixa pestanya.
- **Accions de risc**: confirmació i després punt de restauració (ajustable).
- **Totes les taules**: copiar una cel·la, una fila o tota la taula (clic dret o Ctrl+C); ordenar per data, nombre o mida; moure i redimensionar les columnes.
- **Infografia**: què fa cada pestanya, en una pàgina amb els colors del tema, imprimible o en PDF (icona al costat d'Opcions).
- **Informe**: HTML amb els colors del tema, obert en acabar, i llibre d'Excel, a `C:\ProgramData\Workstation Tools\Rapports`.
- **Menú i cerca**: menú plegable a l'esquerra, amb les pestanyes ordenades per grups, o pestanyes a dalt en una sola línia, a triar a Opcions › Aparença. Ctrl + F cerca a les pestanyes, les Opcions i les taules ja llegides. La barra de títol de Windows es pot amagar o mostrar.
- **Alertes al costat del rellotge**: disc ple, desgastat o massa calent, memòria gairebé plena, pantalla blava recent (es poden desactivar).
- **Historial de versions**: pàgina amb els colors del tema, des de les Opcions.

### 🧩 Mòduls

Fitxers `.dll` posats a la carpeta `Modules`. Un mòdul absent no apareix enlloc. **Temperatures**, inclòs amb l'eina, llegeix les temperatures, els ventiladors i les tensions. Els sensors del processador i de la placa base necessiten el controlador gratuït [PawnIO](https://pawnio.eu), que l'eina proposa baixar i instal·lar. **Temes**, inclòs també amb l'eina, afegeix els temes Blanc i negre, Alumini i Arc de Sant Martí (Opcions › Aparença). Els mòduls s'actualitzen sense reinstal·lar l'eina (Opcions › Actualitzacions). **Vulnerabilitats**, també inclòs, dona una nota a la seguretat d'aquest equip. Cada mòdul es desinstal·la i es reinstal·la a Opcions › Mòduls.

### ⌨️ Línia d'ordres

Sense finestra ni icona: per a Intune, una tasca programada o un script.

```
Workstation-Tools.exe --rapport --dossier D:\Rapports --formats html,json
Workstation-Tools.exe --sante --seuil 70
Workstation-Tools.exe --comparer avant.json apres.json
```

Codis de sortida: 0 = bé, 1 = nota per sota del llindar o diferències, 2 = error. `--aide` mostra la llista de pestanyes.

La versió de Microsoft Store no inclou desinstal·lació, privadesa, reinstal·lació, reparacions, neteja del registre, mòduls ni instal·lació amb Winget.

## 📦 Obtenir l'eina

Les versions estables es publiquen a les **[Releases de Workstation-Tools-Releases](https://github.com/Yeroushalaim/Workstation-Tools-Releases/releases/latest)**:

- **`Workstation Tools_vX.Y.Z_Setup.exe`**: instal·la l'eina a `C:\Program Files\Workstation Tools`, amb una drecera al menú Inici i a l'escriptori. Executar el Setup d'una versió més recent l'actualitza i conserva els paràmetres. Desinstal·lació des de Configuració › Aplicacions.
- **`Workstation Tools_vX.Y.Z.zip`**: versió portable. Descomprimiu i executeu `Workstation-Tools.exe` (autònom, sense instal·lar .NET).

L'exe no està signat: en el primer inici, Windows pot mostrar «Windows ha protegit el PC»; feu clic a «Més informació» i després a «Executa igualment».

Els paràmetres, registres i informes són a `C:\ProgramData\Workstation Tools`, comuns a totes les versions (a `%LOCALAPPDATA%\Workstation Tools` si no s'hi pot escriure). Cada versió inclou les seves empremtes SHA-256. Privadesa: [PRIVACY.md](PRIVACY.md).


## 🐶 Maya

El nom de la versió ve de la Maya, la jack russell d'en Yerou: petita, viva i incansable, inspecciona cada racó de la casa i no deixa passar res. Just el que s'espera d'una eina de diagnosi.

## 📜 Llicència

Copyright © 2026-2036 Yerou. Tots els drets reservats. Ús gratuït per a ús personal o no comercial, incloses les associacions; còpia i redistribució permeses sense modificació; modificació, revenda i ús comercial prohibits sense acord escrit; mineria de textos i dades i entrenament d'IA reservats. Text complet: [LICENSE.ca.md](LICENSE.ca.md) (Llicència v1) · versió anglesa de referència: [LICENSE](../LICENSE) · biblioteques de tercers: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## ☕ Suport

<a href="https://buymeacoffee.com/Yerou"><img src="https://img.shields.io/badge/Buy%20me%20a%20coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=1A1A1A&labelColor=FFDD00&color=FFDD00" alt="Buy me a coffee"></a>
