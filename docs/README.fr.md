<p align="center"><a href="../README.md">English</a> · <b>Français</b> · <a href="README.es.md">Español</a> · <a href="README.ca.md">Català</a></p>

<p align="center">
  <img src="../logo.png" width="96" alt="Logo de Workstation Tools">
</p>

<h1 align="center">Workstation Tools</h1>

<p align="center"><b>Diagnostic et dépannage d'un poste Windows, au style Material Design 3</b><br>
Version 2.10.1 « Maya » · 1.0 « Gernelle » : version précédente (PowerShell)</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-F16E22?style=flat-square" alt="Windows 10 | 11">
  <img src="https://img.shields.io/badge/.NET-10-F16E22?style=flat-square" alt=".NET 10">
  <img src="https://img.shields.io/badge/WPF-Material%20Design%203-F16E22?style=flat-square" alt="WPF Material Design 3">
  <img src="https://img.shields.io/badge/langues-FR%20%7C%20ES%20%7C%20CA%20%7C%20EN-F16E22?style=flat-square" alt="Langues">
  <img src="https://img.shields.io/badge/droits-normaux-5A4C42?style=flat-square" alt="Droits normaux">
</p>

---

## 🟠 En bref

Workstation Tools rassemble dans une seule fenêtre ce qu'il faut pour diagnostiquer et dépanner un ordinateur Windows. Le **Tableau de bord** montre l'état du poste en tuiles de couleur : vert quand tout va bien, jaune à surveiller, rouge en cas de problème, gris quand l'élément est éteint. Chaque tuile ouvre l'onglet détaillé correspondant.

| Tuile | Ce qu'elle montre |
|---|---|
| Ordinateur · Processeur · Mémoire | Nom, version de Windows, durée depuis le démarrage ; charge du processeur et de la mémoire en direct |
| Disque système · Carte graphique | Espace libre, vérification demandée ; carte et version du pilote |
| Réseau · Internet · Windows · Licence · Sécurité | Carte active, accès à Internet et latence ; activation et dernière mise à jour ; pare-feu, antivirus, BitLocker, TPM |
| Charge en direct | Processeur, mémoire, carte graphique, disque, batterie et température, au choix ; se réduit ou se détache dans une petite fenêtre |
| Processeur · Carte graphique | Ventilateur dans son anneau de vitesse, température, charge, cœurs ou mémoire vidéo, courbe ; ventilateurs du boîtier dessous (à activer dans Options › Tableau de bord) |

Toutes les lectures se font en arrière-plan et restent en mémoire : le changement d'onglet est immédiat.

## 🎨 Apparence

<p>
  <img src="https://img.shields.io/badge/Orange-F16E22?style=for-the-badge" alt="Orange">
  <img src="https://img.shields.io/badge/Vert-44841A?style=for-the-badge" alt="Vert">
  <img src="https://img.shields.io/badge/Framboise-E70052?style=for-the-badge" alt="Framboise">
  <img src="https://img.shields.io/badge/Bleu-0B9CDA?style=for-the-badge" alt="Bleu">
</p>

- Quatre couleurs dominantes, chacune avec son logo et son icône.
- Trois thèmes de plus avec le module Thèmes : Noir et blanc, Aluminium et Arc-en-ciel (couleur qui change lentement, désactivable).
- Thème clair, sombre ou automatique (celui de Windows).
- Français, espagnol, catalan et anglais.
- Icône près de l'horloge : processeur, mémoire et mode gaming dans l'info-bulle ; démarrage avec Windows possible, réduit dans la zone de notification.

## 🧰 Fonctions

| Onglet | Rôle |
|---|---|
| **Tableau de bord** | Tuiles d'état et courbes en direct |
| **Utilisateurs** | Comptes locaux (administrateur, dernière utilisation), autres comptes avec un profil, groupes locaux désignés par leur SID |
| **Licences** | Licences Windows et Office, avec la clé complète quand Windows la garde (à sélectionner ou à copier par clic droit) ; toujours masquée dans le rapport |
| **Périphériques** | Matériel, périphériques en erreur en tête de liste |
| **Pilotes** | Pilotes installés, fournisseur, version et date ; sauvegarde et réinstallation |
| **Internet** | Cartes actives (IP, passerelle, DNS, vitesse, MAC) et test d'accès |
| **Wi-Fi** | Connexion actuelle et réseaux visibles (signal, canal, bande, sécurité) |
| **Sécurité** | Pare-feu, Microsoft Defender ou autre antivirus, BitLocker, TPM, démarrage sécurisé, UAC |
| **Vulnérabilités** (module) | Note de A à F de ce poste seulement : Windows, logiciels, pilotes, comptes, protections, navigateurs, signes de compromission, sauvegarde ; corrections réversibles, référence de sécurité de Microsoft, export CSV |
| **Winget** | Applications installées en colonnes, recherche, installation, mise à jour, désinstallation, arrêt |
| **Stratégies** | Valeurs de stratégie appliquées (registre) |
| **Journaux** | Événements critiques, erreurs et avertissements des 3 derniers jours |
| **Bilan de santé** | Note sur 100, points à corriger et onglet qui permet de le faire |
| **Rapports** | Rapports enregistrés, comparaison de deux rapports du même ordinateur ou de deux ordinateurs |
| **Fiche matérielle** | Carte mère, BIOS, processeur, barrettes de mémoire, cartes graphiques, écrans |
| **Températures et ventilateurs** | Capteurs du processeur, de la carte graphique, des disques et de la carte mère ; ventilateurs des ordinateurs de jeu ASUS, MSI, Lenovo, HP, Dell et Acer ; diagnostic à copier |
| **Disques** | Santé, température, usure et détail SMART (SATA et NVMe), volumes |
| **Batterie** | Capacité d'origine et actuelle, cycles, évolution |
| **Tests** | Vitesse du disque, de la mémoire et du processeur ; écran, clavier, son, micro, caméra |
| **Stabilité** | Écrans bleus expliqués, arrêts brutaux, plantages, durée des démarrages |
| **Intune et domaine** | Jonction, inscription, synchronisation, applications déployées, erreurs, archive de diagnostic |
| **Mises à jour Windows** | Attente, historique, correctifs, suspension et reprise |
| **Certificats** | Ceux de l'ordinateur et de l'utilisateur, les expirés d'abord |
| **Ports et partages** | Connexions et ports ouverts avec leur programme, dossiers partagés, ordinateurs connectés |
| **Processus** | Charge, mémoire, ligne de commande, arrêt ; ce qui verrouille un fichier |
| **Démarrage** | Tout ce qui se lance avec Windows : désactivé et réactivé, jamais supprimé |
| **Désinstallation** | Programme retiré, puis ses restes déplacés dans une sauvegarde qui peut être remise |
| **Réinstallation** | Applications Winget, lecteurs et imprimantes réseau enregistrés sur un ordinateur, remis sur un autre |
| **Espace disque · Doublons** | Carte visuelle, plus gros fichiers, doublons par contenu, corbeille |
| **Réparations rapides** | Windows Update, réseau, impression, recherche, heure, Store, pare-feu, hosts, icônes |
| **Confidentialité** | Publicité, télémétrie, suggestions, Recall, Copilot, applications préinstallées ; retour aux valeurs d'origine |

**Mode expert** (dans les Options) :

| Onglet | Rôle |
|---|---|
| **Performances** | Plans et mode d'alimentation, réglages masqués des plans, effets visuels, processus les plus gourmands, priorité haute, **mode gaming** |
| **Registre** | Programmes au démarrage et programmes installés, doublons et entrées orphelines (services, chemins d'application, DLL partagées) ; nettoyage après une sauvegarde `.reg` |
| **Réparation** | Analyse du disque système (réparation si des erreurs sont trouvées), SFC, DISM, point de restauration vérifié |
| **Outils** | Caches de Windows (taille, nettoyage), cache DNS, comparaison de deux ou trois fichiers (WinMerge s'il est installé), vidage des journaux après une sauvegarde `.evtx`, icônes du Bureau (sauvegarder, restaurer) |

- **Droits administrateur à la demande** : l'outil s'ouvre avec les droits normaux. Les actions qui en demandent plus portent un bouclier ; après votre accord, l'outil se rouvre en administrateur sur le même onglet.
- **Actions à risque** : confirmation, puis point de restauration (réglable).
- **Tous les tableaux** : copier une cellule, une ligne ou tout le tableau (clic droit ou Ctrl+C) ; trier par date, nombre ou taille ; déplacer et redimensionner les colonnes.
- **Infographie** : ce que fait chaque onglet, sur une page aux couleurs du thème, imprimable ou en PDF (icône à côté d'Options).
- **Rapport** : HTML aux couleurs du thème, ouvert à la fin, et classeur Excel, dans `C:\ProgramData\Workstation Tools\Rapports`.
- **Menu et recherche** : menu à gauche repliable, où les onglets sont rangés par groupes, ou onglets en haut sur une seule ligne, au choix dans Options › Apparence. Ctrl + F cherche dans les onglets, les Options et les tableaux déjà lus. La barre de titre Windows peut être masquée ou affichée.
- **Alertes près de l'horloge** : disque plein, fatigué ou trop chaud, mémoire presque pleine, écran bleu récent (désactivables).
- **Historique des versions** : page aux couleurs du thème, depuis les Options.

### 🧩 Modules

Fichiers `.dll` déposés dans le dossier `Modules`. Un module absent n'apparaît nulle part. **Températures**, livré avec l'outil, lit les températures, ventilateurs et tensions. Les capteurs du processeur et de la carte mère demandent le pilote gratuit [PawnIO](https://pawnio.eu), que l'outil propose de télécharger et d'installer. **Thèmes**, livré lui aussi avec l'outil, ajoute les thèmes Noir et blanc, Aluminium et Arc-en-ciel (Options › Apparence). Les modules se mettent à jour sans réinstaller l'outil (Options › Mises à jour). **Vulnérabilités**, livré aussi, note la sécurité de ce poste. Chaque module se désinstalle et se réinstalle dans Options › Modules.

### ⌨️ Ligne de commande

Ni fenêtre, ni icône : pour Intune, une tâche planifiée ou un script.

```
Workstation-Tools.exe --rapport --dossier D:\Rapports --formats html,json
Workstation-Tools.exe --sante --seuil 70
Workstation-Tools.exe --comparer avant.json apres.json
```

Codes de sortie : 0 = bien, 1 = note sous le seuil ou différences, 2 = erreur. `--aide` donne la liste des onglets.

La version du Microsoft Store n'a ni désinstallation, ni confidentialité, ni réinstallation, ni réparations, ni nettoyage du registre, ni modules, ni installation Winget.

## 📦 Obtenir l'outil

Les versions stables sont publiées dans les **[Releases de Workstation-Tools-Releases](https://github.com/Yeroushalaim/Workstation-Tools-Releases/releases/latest)** :

- **`Workstation Tools_vX.Y.Z_Setup.exe`** : installe l'outil dans `C:\Program Files\Workstation Tools`, avec un raccourci dans le menu Démarrer et sur le Bureau. Lancer le Setup d'une version plus récente met à jour et garde les réglages. Désinstallation depuis Paramètres › Applications.
- **`Workstation Tools_vX.Y.Z.zip`** : version portable. Décompresser puis lancer `Workstation-Tools.exe` (autonome, sans installation de .NET).

L'exe n'est pas signé : au premier lancement, Windows peut afficher « Windows a protégé votre ordinateur » ; cliquer sur « Informations complémentaires » puis « Exécuter quand même ».

Les réglages, journaux et rapports sont dans `C:\ProgramData\Workstation Tools`, communs à toutes les versions (dans `%LOCALAPPDATA%\Workstation Tools` si ce dossier n'est pas accessible en écriture). Chaque version est accompagnée de ses empreintes SHA-256. Confidentialité : [PRIVACY.md](PRIVACY.md).


## 🐶 Maya

Le nom de la version vient de Maya, la jack russell de Yerou : petite, vive et infatigable, elle inspecte chaque recoin de la maison et ne laisse rien passer. Exactement ce qu'on attend d'un outil de dépannage.

## 📜 Licence

Copyright © 2026-2036 Yerou. Tous droits réservés. Usage gratuit pour un usage personnel ou non commercial, y compris par une association ; copie et redistribution autorisées sans modification ; modification, revente et usage commercial interdits sans accord écrit ; fouille de textes et de données et entraînement d'IA réservés. Texte complet : [LICENSE.fr.md](LICENSE.fr.md) (Licence v1) · version anglaise de référence : [LICENSE](../LICENSE) · bibliothèques tierces : [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## ☕ Soutien

<a href="https://buymeacoffee.com/Yerou"><img src="https://img.shields.io/badge/Buy%20me%20a%20coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=1A1A1A&labelColor=FFDD00&color=FFDD00" alt="Buy me a coffee"></a>
