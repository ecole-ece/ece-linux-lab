# ECE-OS-Linux-S6

**Operating Systems: Linux — troisième année ingénieur (S6), ECE**

Ce dépôt met à disposition un environnement Linux pédagogique standardisé, prêt à l’emploi, pour les travaux pratiques du cours. Les trois machines virtuelles proposent le même environnement logiciel, adapté à deux architectures matérielles et à différents hyperviseurs. Vous n’avez besoin de télécharger qu’une seule variante.

## Sommaire

1. [Choisir et télécharger sa VM](#1-choisir-et-télécharger-sa-vm)
2. [Configuration et prérequis](#2-configuration-et-prérequis)
3. [Vérifier l’intégrité du téléchargement](#3-vérifier-lintégrité-du-téléchargement)
4. [VM 1 — VirtualBox AMD64](#4-vm-1--virtualbox-amd64)
5. [VM 2 — UTM ARM64](#5-vm-2--utm-arm64)
6. [VM 3 — VirtualBox ARM64](#6-vm-3--virtualbox-arm64)
7. [Première connexion](#7-première-connexion)
8. [Connexion SSH depuis l’hôte](#8-connexion-ssh-depuis-lhôte)
9. [Organisation de l’espace de travail](#9-organisation-de-lespace-de-travail)
10. [Outils disponibles](#10-outils-disponibles)
11. [Aide et identification de la VM](#11-aide-et-identification-de-la-vm)
12. [Dépannage](#12-dépannage)
13. [Bonnes pratiques et assistance](#13-bonnes-pratiques-et-assistance)

## 1. Choisir et télécharger sa VM

**Version de référence : [v1.0.0](https://github.com/ecole-ece/ece-linux-lab/releases/tag/v1.0.0).** Consultez les [Releases](https://github.com/ecole-ece/ece-linux-lab/releases) pour les versions disponibles.

| Variante | Ordinateur hôte | Hyperviseur | Image | Empreinte SHA-256 |
| --- | --- | --- | --- | --- |
| VM 1 — AMD64 | PC Windows/Linux Intel ou AMD ; Mac Intel | VirtualBox | [OVA](https://github.com/ecole-ece/ece-linux-lab/releases/download/v1.0.0/ECE-OS-Linux-S6-AMD64-v1.0.0.ova) | [SHA-256](https://github.com/ecole-ece/ece-linux-lab/releases/download/v1.0.0/ECE-OS-Linux-S6-AMD64-v1.0.0.ova.sha256) |
| VM 2 — ARM64 | Mac Apple Silicon (M1, M2, M3, M4 et suivants) | UTM | [ZIP](https://github.com/ecole-ece/ece-linux-lab/releases/download/v1.0.0/ECE-OS-Linux-S6-ARM64-v1.0.0.utm.zip) | [SHA-256](https://github.com/ecole-ece/ece-linux-lab/releases/download/v1.0.0/ECE-OS-Linux-S6-ARM64-v1.0.0.utm.zip.sha256) |
| VM 3 — ARM64 | Mac Apple Silicon | VirtualBox compatible ARM64 | [OVA](https://github.com/ecole-ece/ece-linux-lab/releases/download/v1.0.0/ECE-OS-Linux-S6-ARM64-v1.0.0.ova) | [SHA-256](https://github.com/ecole-ece/ece-linux-lab/releases/download/v1.0.0/ECE-OS-Linux-S6-ARM64-v1.0.0.ova.sha256) |

- **AMD64 (x86-64)** désigne les processeurs 64 bits Intel et AMD.
- **ARM64 (AArch64)** désigne notamment les Mac Apple Silicon.
- Sur un Mac, ouvrez le menu Apple → À propos de ce Mac pour identifier la puce ou le processeur.
- Sous Linux ou macOS, la commande `uname -m` affiche généralement `x86_64` pour AMD64 et `aarch64` ou `arm64` pour ARM64.
- Les fichiers Source code (zip/tar.gz), générés automatiquement par GitHub, ne sont pas des images de VM. Téléchargez l’image OVA ou ZIP indiquée dans le tableau et son fichier SHA-256.

## 2. Configuration et prérequis

| Paramètre | Configuration commune |
| --- | --- |
| Système invité | Ubuntu Server 24.04 LTS |
| Interface | Terminal, sans environnement graphique |
| Processeur virtuel | 2 vCPU |
| Mémoire vive | 4 Go |
| Disque virtuel | 25 Go |
| Réseau | NAT |
| Clavier | Français |
| Fuseau horaire | Europe/Paris |
| Nom d’hôte | ece-os |
| Compte pédagogique | student |
| Accès SSH local | 127.0.0.1:2222 → port 22 de la VM |

Prévoyez suffisamment d’espace disque pour le téléchargement, la décompression éventuelle et le disque de la VM, ainsi que de la mémoire disponible pour le système hôte.

Installez un hyperviseur adapté à votre machine :

- [Oracle VirtualBox](https://www.virtualbox.org/wiki/Downloads) pour les variantes OVA ; vérifiez la compatibilité avec votre système hôte et son architecture.
- [UTM](https://mac.getutm.app/) pour la variante UTM sur Apple Silicon.

Sur PC, vérifiez que la virtualisation matérielle est activée si VirtualBox le demande. N’installez pas un hyperviseur ou une image provenant d’une source inconnue.

## 3. Vérifier l'intégrité du téléchargement

Téléchargez l’image et le fichier `.sha256` qui lui correspond dans le même dossier. L’empreinte SHA-256 permet de détecter un téléchargement incomplet ou modifié. Réalisez la vérification **avant** l’importation ou la décompression.

### Linux

Exemple pour la variante AMD64 :

~~~bash
cd ~/Downloads
sha256sum -c ECE-OS-Linux-S6-AMD64-v1.0.0.ova.sha256
~~~

Le résultat doit indiquer que le fichier est valide (OK). Adaptez le nom du fichier à votre variante.

### macOS

Exemple pour la variante UTM :

~~~bash
cd ~/Downloads
shasum -a 256 ECE-OS-Linux-S6-ARM64-v1.0.0.utm.zip
cat ECE-OS-Linux-S6-ARM64-v1.0.0.utm.zip.sha256
~~~

Comparez les deux empreintes : les 64 caractères hexadécimaux doivent être identiques.

### Windows (PowerShell)

~~~powershell
Get-FileHash .\ECE-OS-Linux-S6-AMD64-v1.0.0.ova -Algorithm SHA256
Get-Content .\ECE-OS-Linux-S6-AMD64-v1.0.0.ova.sha256
~~~

Comparez les empreintes, indépendamment de la casse des lettres. Si elles diffèrent, supprimez le téléchargement défectueux et recommencez. Ne démarrez jamais une image dont l’intégrité n’a pas été vérifiée.

## 4. VM 1 — VirtualBox AMD64

Pour PC Windows/Linux x86-64 et Mac Intel.

1. Téléchargez et vérifiez le fichier `ECE-OS-Linux-S6-AMD64-v1.0.0.ova`.
2. Ouvrez VirtualBox.
3. Choisissez **Fichier → Importer un appareil virtuel** (File → Import Appliance).
4. Sélectionnez le fichier OVA téléchargé et vérifiez les paramètres de l’appliance.
5. Conservez la configuration réseau NAT. Vérifiez la redirection SSH vers le port 2222 de l’hôte.
6. Lancez l’importation, puis démarrez la machine virtuelle.
7. Attendez l’écran de connexion Ubuntu et identifiez-vous avec le compte pédagogique.

## 5. VM 2 — UTM ARM64

Pour les Mac Apple Silicon.

1. Téléchargez et vérifiez `ECE-OS-Linux-S6-ARM64-v1.0.0.utm.zip`.
2. Décompressez l’archive ZIP. Le résultat est un bundle de machine virtuelle portant l’extension `.utm`.
3. Ouvrez ce bundle avec UTM (double-clic ou ouverture depuis l’application).
4. Vérifiez la configuration de la VM, puis démarrez-la.
5. Attendez l’invite de connexion Ubuntu.

Le bundle UTM comprend la configuration de la machine (`config.plist`) ainsi que son disque virtuel QCOW2 dans le dossier Data. Gardez cet ensemble intact : ne créez pas une nouvelle machine à partir du seul fichier QCOW2 et ne renommez pas les fichiers internes.

## 6. VM 3 — VirtualBox ARM64

Alternative UTM pour les Mac Apple Silicon équipés d’une version de VirtualBox compatible ARM64.

1. Téléchargez et vérifiez `ECE-OS-Linux-S6-ARM64-v1.0.0.ova`.
2. Dans VirtualBox, choisissez **Fichier → Importer un appareil virtuel**.
3. Sélectionnez l’OVA ARM64 et procédez à l’importation.
4. Vérifiez le réseau NAT et l’accès SSH ; l’adresse IP de l’invité est attribuée par DHCP.
5. Démarrez la machine virtuelle.

Cette variante a été testée sur Mac mini Apple Silicon. Si l’affichage pose problème, vérifiez la configuration vidéo (16 Mo de mémoire vidéo dans la configuration de référence). N’importez pas l’OVA AMD64 sur un hôte ARM64 en supposant qu’elle sera compatible.

## 7. Première connexion

| Identifiant | Valeur initiale |
| --- | --- |
| Utilisateur | `student` |
| Mot de passe | `student` |

Le mot de passe n’apparaît pas pendant la saisie dans le terminal Linux : c’est normal.

Une fois connecté, quelques commandes permettent de vérifier l’environnement :

~~~bash
whoami
hostname
pwd
uname -m
cat /etc/os-release
~~~

Vous devez retrouver l’utilisateur student, le système Ubuntu Server 24.04 LTS et l’architecture adaptée à la variante installée.

Ces identifiants sont propres à l’environnement pédagogique et ne doivent pas être réutilisés pour des comptes personnels. Conservez la VM isolée derrière son réseau NAT.

## 8. Connexion SSH depuis l'hôte

Vous pouvez utiliser la console de l’hyperviseur ou le terminal de votre propre ordinateur. Pour accéder à Linux depuis l’hôte, la VM doit être démarrée.

~~~bash
ssh -p 2222 student@127.0.0.1
~~~

| Élément | Valeur |
| --- | --- |
| Adresse de l’hôte | 127.0.0.1 (boucle locale) |
| Port de l’hôte | 2222 |
| Port SSH de l’invité | 22 |
| Utilisateur | student |

Lors de la première connexion, vérifiez l’empreinte de la clé SSH de votre VM avant de l’accepter. La commande suivante, exécutée dans la console de la VM, permet de vérifier son empreinte ED25519 :

~~~bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
~~~

Pour quitter la session distante :

~~~bash
exit
~~~

Ne lancez pas plusieurs VM utilisant simultanément le même port hôte 2222. Conservez la redirection SSH limitée à 127.0.0.1 et n’exposez jamais la VM directement sur Internet.

## 9. Organisation de l'espace de travail

Votre répertoire personnel est `/home/student` (abrégé `~`). Il comporte des espaces destinés aux activités du cours :

~~~text
/home/student/
├── labs/
│   ├── s1/
│   ├── s2/
│   ├── ...
│   └── s14/
├── project/
├── resources/
└── sandbox/
~~~

| Répertoire | Utilisation |
| --- | --- |
| labs/s1 à labs/s14 | Travaux pratiques des séances |
| project | Projet du cours |
| resources | Ressources pédagogiques |
| sandbox | Essais et expérimentations |

Les fichiers README.txt présents dans les espaces de travail donnent des indications sur leur utilisation.

Exemple de démarrage d’une séance :

~~~bash
cd ~/labs/s1
pwd
ls -la
~~~

Conservez votre travail dans les répertoires prévus et sauvegardez régulièrement vos fichiers importants en dehors de la VM.

## 10. Outils disponibles

L’environnement est préparé pour le travail en ligne de commande et les activités pédagogiques Linux. Il inclut notamment Bash, Python 3, Git, SSH, Docker et Docker Compose v2.

~~~bash
bash --version
python3 --version
git --version
ssh -V
docker --version
docker compose version
~~~

Docker Compose v2 s’utilise avec la commande `docker compose` (avec une espace). Vérifiez le fonctionnement de Docker depuis votre session :

~~~bash
docker info
~~~

Pour l’état des conteneurs locaux :

~~~bash
docker ps -a
~~~

## 11. Aide et identification de la VM

Des commandes propres à l’environnement pédagogique permettent de retrouver les informations essentielles :

~~~bash
ece-info
ece-help
cat /etc/ece-os-release
~~~

Le message affiché lors de la connexion (MOTD) fournit également des informations utiles. Consultez ces éléments lorsque vous signalez un problème afin d’identifier la version de votre machine.

## 12. Dépannage

### VirtualBox refuse de démarrer la VM

- Vérifiez que vous avez choisi l’image correspondant à l’architecture de l’hôte.
- Sur PC, vérifiez la virtualisation matérielle et la compatibilité de VirtualBox avec votre système.
- Vérifiez la mémoire et l’espace disque disponibles.
- Si l’importation échoue, vérifiez de nouveau le SHA-256 du fichier téléchargé.

### UTM n’ouvre pas la machine

- Vérifiez que l’archive ZIP a été entièrement décompressée.
- Ouvrez le bundle .utm complet, pas le fichier QCOW2 seul.
- Vérifiez que vous utilisez la variante ARM64 sur Apple Silicon.

### SSH : connexion refusée ou délai dépassé

- Assurez-vous que la VM est démarrée et que vous pouvez vous connecter dans sa console.
- Vérifiez le réseau NAT et la redirection du port 2222 vers le port 22.
- Depuis la console de la VM, vérifiez le service SSH :

~~~bash
systemctl status ssh
ip -br addr
~~~

- Si le port 2222 est déjà utilisé, arrêtez l’autre VM qui l’occupe avant de réessayer.

### SSH : avertissement de changement de clé d’hôte

Ce message peut survenir après le remplacement ou la réimportation d’une VM. Ne l’ignorez pas : vérifiez d’abord que vous vous connectez bien à votre nouvelle VM locale, puis comparez son empreinte avec celle affichée dans sa console (voir section 8). Une fois cette vérification effectuée, vous pouvez retirer l’ancienne entrée locale si elle correspond bien à la VM remplacée :

~~~bash
ssh-keygen -R '[127.0.0.1]:2222'
ssh -p 2222 student@127.0.0.1
~~~

### Docker : permission denied

Vérifiez votre appartenance aux groupes Linux avec `id` et reconnectez-vous à votre session si des droits de groupe ont récemment été modifiés. Vérifiez également le service Docker :

~~~bash
id
systemctl status docker
~~~

Si le problème persiste, contactez l’équipe pédagogique. N’élargissez pas arbitrairement les permissions du socket Docker.

### Mot de passe ou clavier incorrect

Vérifiez la disposition du clavier et la touche de verrouillage des majuscules. Le terminal ne montre aucun caractère lors de la saisie du mot de passe.

## 13. Bonnes pratiques et assistance

- Utilisez la version indiquée par l’équipe pédagogique et vérifiez systématiquement son empreinte avant installation.
- Sauvegardez vos travaux régulièrement ; un instantané de VM ne remplace pas une sauvegarde externe.
- Arrêtez proprement Linux avant de fermer ou déplacer la machine virtuelle :

~~~bash
sudo poweroff
~~~

- Respectez les instructions du cours avant toute modification majeure des paquets ou de la configuration système.
- N’exposez pas les services de la VM sur un réseau public.

Pour toute question, contactez l’équipe pédagogique ECE. Précisez la version de la VM (voir ece-info), votre système hôte, son architecture, l’hyperviseur et sa version, ainsi que le message d’erreur exact. Évitez de communiquer des mots de passe ou d’autres informations confidentielles.

---

**ECE — École d’ingénieurs** · Operating Systems: Linux · S6

Ce dépôt est dédié à la distribution des appliances pédagogiques. Les machines virtuelles ne sont pas construites à partir de ce dépôt.
