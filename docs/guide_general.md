# 🧭 Guide général de migration vers Linux

Ce document décrit les **étapes universelles** à suivre pour migrer un système existant vers Linux.
Il sert de référence centrale pour toutes les migrations du dépôt.

---

# 1. 📌 Préparation de la migration

Avant d’installer Linux sur une machine, il est essentiel de :

## 1.1 Sauvegarder les données

Effectuer une sauvegarde complète de l'ancien système :

* Documents, images, vidéos
* Favoris de navigateur
* Paramètres importants
* Clés SSH, mots de passe, certificats si nécessaires

**Recommandation :**
Utiliser un disque externe ou un service cloud avant de commencer.

---

## 1.2 Identifier le matériel

Toujours noter :

* Modèle exact de la machine
* Année de fabrication
* CPU / RAM
* Type de stockage (HDD/SSD)
* GPU (Intel, AMD, Nvidia)
* Type de firmware (BIOS / UEFI)

Cela permet :

* de choisir la bonne distribution
* d’anticiper les pilotes nécessaires
* de vérifier la compatibilité matériel

---

# 2. 🎯 Choix de la distribution Linux

Voici les critères principaux à prendre en compte :

## 2.1 Puissance de la machine

* Machines anciennes (≤ 4 Go RAM) → MX Linux, Xubuntu, Linux Mint XFCE
* Machines modernes → Ubuntu, Fedora, Linux Mint Cinnamon, etc.

## 2.2 Usage

* Bureautique / web : toutes distributions conviennent
* Jeux : distributions avec pilotes GPU récents
* Serveurs : Debian, Ubuntu Server, Rocky Linux

## 2.3 Expérience de l’utilisateur

* Débutant : Linux Mint, Ubuntu
* Confirmé : Debian, Fedora
* Experts : Arch, Gentoo

---

# 3. 💾 Préparation du support d’installation

## 3.1 Télécharger l’ISO

Toujours utiliser les liens **officiels** des distributions.

Vérifier :

* la somme de contrôle (SHA256) si possible
* la version (LTS ou rolling)
* l’environnement de bureau (XFCE, KDE, Gnome, etc.)

## 3.2 Créer une clé USB bootable

Outils recommandés :

* **balenaEtcher** (Windows, macOS, Linux)
* **Rufus** (Windows)
* **dd** (Linux, avancé)

Méthode générale :

1. Choisir le fichier ISO
2. Sélectionner la clé USB
3. Flash
4. Éjecter proprement

---

# 4. 🚀 Installation de Linux

## 4.1 Démarrage sur la clé USB

Méthodes courantes :

* BIOS/UEFI → touche *F12*, *F2*, *Esc*, *Del*
* Mac → touche **ALT (Option)**

## 4.2 Tester le mode live (si disponible)

Permet de vérifier :

* Wi-Fi
* Son
* Touchpad / souris
* Carte graphique
* Résolution d'écran

## 4.3 Choisir le partitionnement

Trois options :

### 1️⃣ Effacer le disque entièrement (le plus simple)

→ Remplace totalement l'ancien OS

### 2️⃣ Dual boot

→ Conserver deux systèmes
(Réservé aux utilisateurs avertis)

### 3️⃣ Installation manuelle avancée

→ Partitionnement personnalisé (/, /home, swap)

## 4.4 Lancer l’installation

* Choisir langue, fuseau horaire
* Créer l'utilisateur
* Laisser l'installateur gérer le reste

---

# 5. 🛠️ Post-installation (étapes essentielles)

## 5.1 Mise à jour du système

```
sudo apt update
sudo apt full-upgrade
```

## 5.2 Installation des codecs (si nécessaire)

Ex. MX Linux :

```
sudo apt install mx-codecs
```

## 5.3 Installation du pare-feu UFW

```
sudo apt install ufw
sudo ufw enable
```

Règles standard :

```
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

## 5.4 Logiciels utiles

* LibreOffice
* Firefox / Chromium
* VLC
* GIMP
* Htop, neofetch

---

# 6. 🔍 Vérifications système

## 6.1 État du disque

```
sudo apt install smartmontools
sudo smartctl -a /dev/sda
```

## 6.2 Ressources système

```
free -h
htop
```

---

# 7. 🔐 Sécurisation minimale

* Activer UFW
* Installer un bloqueur de pubs (uBlock Origin)
* Garder le système à jour
* Éviter les dépôts externes non fiables

---

# 8. 📚 Documentation & suivi

Pour chaque migration :

* documenter les commandes utilisées
* noter les problèmes rencontrés
* consigner les solutions
* préciser la configuration finale

---

# 9. ✔️ Conclusion

Ce guide général fournit une base solide pour :

* planifier une migration
* éviter les erreurs classiques
* harmoniser la documentation entre plusieurs machines

Il sert de **référence maître** pour tous les autres documents du dépôt.
