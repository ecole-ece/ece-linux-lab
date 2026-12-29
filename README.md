# ECE-OS-Linux-S6

Environnement Linux standardisé du cours **Operating Systems: Linux** — troisième année ingénieur (S6), ECE.

## Téléchargement

Les machines virtuelles certifiées sont distribuées dans les [Releases](https://github.com/ecole-ece/ece-linux-lab/releases) de ce dépôt. Si aucune version n'apparaît, la mise à disposition est encore en préparation.

| Ordinateur hôte | Hyperviseur | Fichier v1.0.0 |
| --- | --- | --- |
| PC Windows/Linux Intel ou AMD ; Mac Intel | VirtualBox | ECE-OS-Linux-S6-AMD64-v1.0.0.ova |
| Mac Apple Silicon | UTM | ECE-OS-Linux-S6-ARM64-v1.0.0.utm.zip |
| Mac Apple Silicon | VirtualBox compatible ARM64 | ECE-OS-Linux-S6-ARM64-v1.0.0.ova |

Chaque image est accompagnée d'un fichier SHA-256. Téléchargez uniquement la variante compatible avec votre ordinateur.

## Configuration commune

- Ubuntu Server 24.04 LTS, sans interface graphique.
- 2 vCPU, 4 Go de RAM, disque virtuel de 25 Go.
- Réseau NAT, clavier français, fuseau Europe/Paris.
- Bash, Python 3, Git, SSH, Docker et Docker Compose v2.
- Répertoires de travail : ~/labs/s1 à ~/labs/s14, ~/project, ~/resources et ~/sandbox.

## Vérification de l'intégrité

Comparez l'empreinte calculée avec celle du fichier .sha256 correspondant avant toute importation.

- Linux : sha256sum -c NOM_DU_FICHIER.sha256
- macOS : shasum -a 256 NOM_DU_FICHIER
- Windows PowerShell : Get-FileHash .\NOM_DU_FICHIER -Algorithm SHA256

En cas de différence, ne démarrez pas la VM et recommencez le téléchargement.

## Installation

**VirtualBox :** dans VirtualBox, choisissez Fichier → Importer un appareil virtuel, sélectionnez l'OVA adaptée à votre architecture et démarrez la machine.

**UTM :** décompressez l'archive .utm.zip, ouvrez le bundle .utm obtenu avec UTM, puis démarrez la machine.

## Première connexion

Compte pédagogique : student ; mot de passe initial : student. Ces identifiants sont communs aux VM pédagogiques et ne doivent pas être réutilisés pour des services personnels.

Connexion SSH locale depuis l'hôte :

    ssh -p 2222 student@127.0.0.1

Ne lancez pas plusieurs VM avec la même redirection du port 2222 simultanément. Conservez l'accès SSH limité à l'hôte local et n'exposez pas ces VM sur un réseau public.

Commandes utiles :

    ece-info
    ece-help
    docker compose version

## Assistance

Pour les questions relatives au cours, à l'importation des images ou aux travaux pratiques, contactez l'équipe pédagogique ECE. Indiquez la version de la VM, l'architecture de votre ordinateur et l'hyperviseur utilisé.

Ce dépôt est dédié à la distribution des appliances pédagogiques. Les machines virtuelles ne sont pas construites à partir de ce dépôt.
