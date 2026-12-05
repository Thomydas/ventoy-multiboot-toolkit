
# Créer une clé USB multiboot avec Ventoy
![Ventoy](https://img.shields.io/badge/Ventoy-Multiboot-blue)  
![OS](https://img.shields.io/badge/OS-Linux-yellow)  
![Shell](https://img.shields.io/badge/Shell-Bash-green)  
![Language](https://img.shields.io/badge/Language-French-blue)
![Project](https://img.shields.io/badge/Project-Personal-purple)  
![Status](https://img.shields.io/badge/Status-In_development-orange)  

## Objectif et prérequis

Créer un support USB multiboot permettant de démarrer plusieurs systèmes d'exploitation et outils de dépannage, tout en conservant des documentations, des pilotes et scripts d'installation.  

**Environnement utilisé** : Ubuntu Desktop 24.04 LTS, shell Bash.  

| Caractéristique | Recommandation |  
| --- | --- |  
| Capacité | 256 Go |  
| Interface | USB 3.2 Gen 1 minimum |  
| Connectique | USB-A (USB-C en complément si possible) |  
| Débit de lecture | 150 Mo/s ou plus, idéalement |  

Le débit recommandé est un objectif de confort, et non une condition de fonctionnement de Ventoy.  

# 1. Comprendre Ventoy

Contrairement à Rufus ou à Balena Etcher dans leur usage classique, Ventoy ne nécessite pas de réécrire le support à chaque ajout d'une image ISO. Une fois installé, il suffit de copier, supprimer ou mettre à jour les images sur la partition de données.  

## 1.1. Partitionnement de Ventoy

- **Ventoy** : partition principale destinée aux ISO et aux autres fichiers.  
- **VTOYEFI** : partition technique contenant les composants de démarrage. Ne pas la modifier manuellement.  

<p align="center"><img src="./ventoy-partitions.png"></p>

Conserver le format exFAT de la partition principale : il permet notamment de stocker des fichiers ISO de plus de 4 Gio, contrairement à FAT32.  

# 2. Installer les outils nécessaires

```bash
sudo apt update
sudo apt install -y \
    curl wget rsync tree jq vim \
    coreutils util-linux exfatprogs \
    gnupg parted
```

# 3. Télécharger et installer Ventoy

## 3.1. Télécharger Ventoy depuis le dépôt officiel

Créer un répertoire de travail :  
```bash
mkdir -p ~/Downloads/ventoy && cd ~/Downloads/ventoy
```

Récupérer la dernière version stable disponible :  
```bash
VERSION=$(curl -fsSL \
    https://api.github.com/repos/ventoy/Ventoy/releases/latest \
    | jq -er '.tag_name | ltrimstr("v")')

echo "Version de Ventoy : $VERSION"
``` 

Ne pas poursuivre si la récupération échoue ou si la version est vide.  

Télécharger l'archive Linux :  
```bash
wget "https://github.com/ventoy/Ventoy/releases/download/v${VERSION}/ventoy-${VERSION}-linux.tar.gz"
```   

## 3.2. Vérifier l'intégrité de l'archive

Calculer son empreinte SHA-256 :  
```bash
sha256sum "ventoy-${VERSION}-linux.tar.gz"
```

Comparer les 64 caractères de l'empreinte obtenue à ceux publiés pour cette archive sur la [page officielle de téléchargement](https://www.ventoy.net/en/download.html) ou sur les [GitHub Releases](https://github.com/ventoy/Ventoy/releases)


Pour effectuer la comparaison automatiquement, saisir l'empreinte officielle : 
```bash
read -r -p "SHA-256 officiel : " EXPECTED
printf '%s  %s\n' "$EXPECTED" "ventoy-${VERSION}-linux.tar.gz" | sha256sum --check --strict -
```  

**Résultat attendu** : `OK` (ou `Réussi`, selon la langue du système). Ne pas exécuter l'installateur si la vérification échoue.  

## 3.3. Décompresser l'archive

```bash
tar -xzf "ventoy-${VERSION}-linux.tar.gz" && cd "ventoy-${VERSION}" && ls -lh
``` 

## 3.4. Identifier la clé USB

Brancher la clé et afficher les périphériques de stockage :  
```bash
lsblk -o NAME,PATH,SIZE,MODEL,SERIAL,TRAN,RM,FSTYPE,MOUNTPOINTS
```   
Identifier le périphérique à partir de son modèle, de sa capacité (environ 238 Gio pour 256 Go) et de sa connexion USB.  

> **AVERTISSEMENT - opération destructive**
> L'installation de Ventoy efface les données du périphérique sélectionné. Sauvegarder les données utiles et vérifier impérativement le disque cible. `/dev/sda` n'est qu'un exemple et peut désigner le disque système.  


Définir les variables après identification du périphérique (adapter les deux chemins) :
```bash
USB=/dev/sda
PART=/dev/sda1
lsblk -o NAME,PATH,SIZE,MODEL,TRAN,MOUNTPOINTS "$USB"
```  

`USB` désigne le disque entier ; `PART` désigne sa première partition. Conserver ces variables dans la même session Bash et revérifier leur valeur après tout rebranchement.  

## 3.5. Démonter les partitions

```bash
lsblk "$USB"
```

Si la première partition est montée :  
```bash
sudo umount "$PART"
```  

Démonter individuellement les autres partitions montées de la clé, si nécessaire, puis contrôler :  
```bash
lsblk -o NAME,PATH,MOUNTPOINTS "$USB"
```  
Aucun point de montage ne doit subsister sur les partitions du périphérique cible.  

## 3.6. Choisir entre MBR et GPT

| Caractéristique | MBR | GPT |  
|---|---|---|  
| BIOS Legacy | Très bonne compatibilité | Possible, selon firmware |  
| UEFI | Compatible | Compatible |  
| Secure Boot | Possible | Possible |  
| Disques de plus de 2 Tio | Limité | Compatible |  
| Matériel ancien | À privilégier | Variable |  
| Matériel moderne | Compatible | À privilégier |  

Pour une boîte à outils portable de 256 Go destinée à des machines diverses, MBR constitue un choix raisonnable. GPT reste adapté aux machines modernes. Aucun des deux ne garantit une compatibilité universelle.  

## 3.7. Installer Ventoy

Depuis le répertoire contenant `Ventoy2Disk.sh`, vérifier une dernière fois le disque cible : 
```bash
lsblk -o NAME,PATH,SIZE,MODEL,TRAN,MOUNTPOINTS "$USB"
```  

Installation en MBR avec prise en charge du Secure Boot :  
```bash
sudo sh Ventoy2Disk.sh -i -s "$USB"
```

Ou avec GPT :
```bash
sudo sh Ventoy2Disk.sh -i -s -g "$USB"
```  
Exécuter **une seule** des deux commandes et confirmer l'effacement uniquement si le périphérique affiché est correct. La prise en charge du Secure Boot peut nécessiter une étape de validation supplémentaire au démarrage.  

## 3.8. Vérifier l'installation

```bash
sudo sh Ventoy2Disk.sh -l "$USB"
lsblk -o NAME,SIZE,FSTYPE,LABEL,MOUNTPOINTS "$USB"
```  

Vérifier la présence de la partition principale `Ventoy` (exFAT) et de la partition `VTOYEFI` (FAT). Confirmer que `PART` correspond toujours à la partition principale avant de poursuivre.  

# 4. Construire l'arborescence de la clé

## 4.1. Monter la partition principale

Si l'environnement graphique ne l'a pas déjà montée automatiquement :
```bash
udisksctl mount -b "$PART"
```  

Récupérer son point de montage :  
```bash
DEST=$(findmnt -n -o TARGET --source "$PART") && echo "$DEST"
printf 'Point de montage : %s\n' "$DEST"
```  

Vérifier le montage et l'espace disponible :  
```bash
mountpoint "$DEST" && df -h "$DEST"
``` 

Ne pas poursuivre si une commande échoue ou si le point de montage ne correspond pas à la clé Ventoy.  

## 4.2. Créer l'arborescence

```bash
if [[ -n "$DEST" ]] && mountpoint -q -- "$DEST"; then
    mkdir -p "$DEST/checksums/official"
    mkdir -p "$DEST"/documentation/{bsd,cyber,linux,recovery,virtualisation,windows}
    mkdir -p "$DEST"/drivers/{linux,windows}
    mkdir -p "$DEST"/iso-images/{bsd,cyber,linux,recovery,virtualisation,windows,tools}
    mkdir -p "$DEST"/scripts/{bash,powershell,python,unattended,verification}
    mkdir -p "$DEST/ventoy"
    touch "$DEST/README.md"
else
    echo "Erreur : partition Ventoy non montée." >&2
fi
```   

| Répertoire | Fonction |  
| --- | --- |  
| `checksums/` | Empreintes de référence et fichiers de contrôle |  
| `documentation/` | Documentation technique hors ligne |  
| `drivers/` | Pilotes matériels |  
| `iso-images/` | Images ISO classées par catégories |  
| `scripts/` | Scripts et configurations d'installation |  
| `ventoy/` | Configuration de Ventoy |  
| `README.md` | Présentation du contenu de la clé |  


## 4.3. Vérifier l'arborescence
```bash
tree "$DEST"
```  

# 5. Configurer le menu multiboot

Par défaut, Ventoy recherche récursivement les images bootables sur sa partition principale. Limiter la recherche à `iso-images/` permet d'éviter l'affichage d'images présentes dans d'autres répertoires.  

## 5.1. Créer le fichier de configuration
```bash
vim "$DEST/ventoy/ventoy.json"
```

Insérer la configuration suivante :  
```text
{
    "control": [
        {
            "VTOY_DEFAULT_SEARCH_ROOT": "/iso-images"
        },
        {
            "VTOY_DEFAULT_MENU_MODE": "1"
        },
        {
            "VTOY_DEFAULT_KBD_LAYOUT": "AZERTY"
        },
        {
            "VTOY_TREE_VIEW_MENU_STYLE": "1"
        }
    ]
}
``` 

| Paramètre | Fonction |  
| --- | --- |  
| VTOY_DEFAULT_SEARCH_ROOT | Limite la recherche aux ISO |  
| VTOY_DEFAULT_MENU_MODE | Active la vue par arborescence |  
| VTOY_DEFAULT_KBD_LAYOUT | Configure le clavier AZERTY |  
| VTOY_TREE_VIEW_MENU_STYLE | Simplifie l'affichage |  

## 5.2. Vérifier la configuration

```bash
jq empty "$DEST/ventoy/ventoy.json"
```  

L'absence de sortie et un code de retour nul indiquent que la syntaxe JSON est valide. Cela ne garantit pas que toutes les options sont reconnues par la version de Ventoy installée.  

Consulter la [documentation du plugin Global Control](https://www.ventoy.net/en/plugin_control.html) et vérifier le comportement du menu au démarrage.  

# 6. Perspectives d'évolution

À ce stade, la clé USB multiboot est installée, structurée et configurée. Les évolutions suivantes, non réalisées actuellement, permettront d'améliorer la sécurité, l'automatisation et la maintenabilité du support.  

- **Intégrité et authenticité** : centraliser les empreintes SHA-256 officielles des images ISO, automatiser leur calcul et leur comparaison, et vérifier les signatures cryptographiques lorsqu'elles sont disponibles.  
- **Automatisation des installations** : développer des scripts de post-installation pour configurer les systèmes, installer les logiciels nécessaires et appliquer les paramètres de sécurité.  
- **Administration et maintenance** : constituer une bibliothèque de scripts Bash, PowerShell et Python destinés à l'administration système, au diagnostic et au dépannage.  
- **Documentation et pilotes** : centraliser les ressources techniques, les procédures d'installation et les pilotes matériels nécessaires.  
- **Gestion du cycle de vie** : automatiser la sauvegarde, la synchronisation, la mise à jour des images ISO et la vérification périodique de leur intégrité.  
- **Validation** : tester et documenter la compatibilité des images ISO avec les différentes configurations matérielles et les modes de démarrage BIOS Legacy, UEFI et Secure Boot.  

L'objectif à terme est de disposer d'une boîte à outils informatique portable, autonome, modulaire et évolutive, permettant de standardiser et d'automatiser les opérations d'installation, de configuration, d'administration et de maintenance des systèmes informatiques.  

# Annexes
[FreeBSD 15.1 RELEASE](https://download.freebsd.org/releases/amd64/amd64/ISO-IMAGES/15.1/FreeBSD-15.1-RELEASE-amd64-disc1.iso)  
[Ubuntu Server 24.04.5 LTS](https://releases.ubuntu.com/24.04/ubuntu-24.04.5-live-server-amd64.iso)  
[Ubuntu Server 26.04.1 LTS](https://releases.ubuntu.com/26.04/ubuntu-26.04.1-live-server-amd64.iso)  
[Ubuntu Desktop 24.04.5.1 LTS](https://releases.ubuntu.com/24.04/ubuntu-24.04.5.1-desktop-amd64.iso)  
[Ubuntu Desktop 26.04.1 LTS](https://releases.ubuntu.com/26.04/ubuntu-26.04.1-desktop-amd64.iso)  
[Debian 13.8 Netinstall](https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-13.8.0-amd64-netinst.iso)  
[Linux Mint 22.3 Cinnamon LTS](https://pub.linuxmint.io/stable/22.3/linuxmint-22.3-cinnamon-64bit.iso)  
[Alpine Linux Standard 3.24.4](https://dl-cdn.alpinelinux.org/alpine/v3.24/releases/x86_64/alpine-standard-3.24.4-x86_64.iso)  
[Arch Linux 2026.12.01](https://geo.mirror.pkgbuild.com/iso/2026.12.01/archlinux-2026.12.01-x86_64.iso)  
[Fedora Server 45](https://download.fedoraproject.org/pub/fedora/linux/releases/45/Server/x86_64/iso/Fedora-Server-dvd-x86_64-45-1.4.isom)  
[Windows 11 25H2](https://www.microsoft.com/fr-fr/software-download/windows11)  
[Proxmox VE 9.3-1](https://download.proxmox.com/iso/proxmox-ve_9.3-1.iso)  
[Kali Linux 2026.3 Installer](https://cdimage.kali.org/current/kali-linux-2026.3-installer-amd64.iso)  
[Parrot OS 7.4 Security](https://deb.parrot.sh/parrot/iso/7.4/Parrot-security-7.4_amd64.iso)  
[Tails 7.18](https://iso-history.tails.net/tails-amd64-7.18/tails-amd64-7.18.iso)  
[SystemRescue 13.03](https://fastly-cdn.system-rescue.org/releases/13.03/systemrescue-13.03-amd64.iso)  
[GParted Live 1.8.1-6](https://downloads.sourceforge.net/gparted/gparted-live-1.8.1-6-amd64.iso)  
[Clonezilla Live 3.3.5-3](https://downloads.sourceforge.net/project/clonezilla/clonezilla_live_stable/3.3.5-3/clonezilla-live-3.3.5-3-amd64.iso)  
[Memtester86+ GRUB 9.10](https://www.memtest.org/download/v9.00/mt86plus_9.00_x86_64.iso.zip)  
[OPNsense 26.7 DVD](https://pkg.opnsense.org/releases/mirror/OPNsense-26.7-dvd-amd64.iso.bz2)  
[Netboot.xyz Rolling](https://boot.netboot.xyz/ipxe/netboot.xyz.iso)  

# À propos du projet

Ce dépôt constitue un projet personnel destiné à documenter et à présenter mes travaux en administration système, en automatisation et en informatique.  

La documentation est librement consultable et téléchargeable à des fins personnelles. Le projet est maintenu exclusivement par son auteur et n'est pas ouvert aux contribution externes.  
