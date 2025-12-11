# 🛠️ Post-installation – MacBook Pro 13" (mi-2012) sous MX Linux

*(Document anonymisé)*

Ce document décrit les étapes réalisées **après l’installation** de MX Linux afin d’optimiser, sécuriser et préparer le système pour une utilisation quotidienne.

---

# 1. 🔄 Mise à jour initiale du système

Commandes exécutées juste après l’installation :

```
sudo apt update
sudo apt full-upgrade
sudo reboot
```

Objectif : appliquer toutes les mises à jour importantes (noyau, paquets, bibliothèques).

---

# 2. 🎬 Installation des codecs multimédias

Pour permettre la lecture de vidéos, MP4, streaming, etc. :

```
sudo apt install mx-codecs
```

Les formats courants fonctionnent ensuite sans problème.

---

# 3. 🧱 Activation et configuration du pare-feu UFW

Installation (si non présent) :

```
sudo apt install ufw
```

Activation :

```
sudo ufw enable
```

Politique par défaut :

```
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

Vérification :

```
sudo ufw status verbose
```

Résultat attendu : **active**, aucun port ouvert.

---

# 4. 🧹 Nettoyage du système

Installation de BleachBit :

```
sudo apt install bleachbit
```

Utilisation recommandée :

* cache système
* fichiers temporaires
* miniatures
* logs obsolètes

Éviter les actions avancées qui modifient des fichiers système sensibles.

---

# 5. 🌐 Installation et durcissement du navigateur

Navigateur installé :

```
sudo apt install chromium
```

Extensions recommandées :

* **uBlock Origin**
* ClearURLs (optionnel)
* Cookie AutoDelete (optionnel)

Objectif : améliorer la sécurité, réduire le tracking, éviter les pop-ups et scripts malveillants.

---

# 6. 🧩 Logiciels utilitaires ajoutés

### Bureautique

```
sudo apt install libreoffice
```

### Multimédia

```
sudo apt install vlc
```

### Image

```
sudo apt install gimp
```

### Outils système

```
sudo apt install htop neofetch
```

---

# 7. 🔍 Vérification de l’état du disque

Installation de l’outil :

```
sudo apt install smartmontools
```

Analyse du disque :

```
sudo smartctl -a /dev/sda
```

Notes :

* Disque fonctionnel mais ancien (HDD)
* Recommandation : envisager un passage au **SSD** pour de meilleures performances

---

# 8. 🔧 Vérifications matérielles

## Trackpad

Fonctionnel via pilote générique Linux.

## Wi-Fi

Fonctionnel via firmware Broadcom (chargé automatiquement).

## Graphisme

Intel HD 4000 → parfaitement supporté via les pilotes libres du noyau.

## Son

Fonctionnel sans configuration supplémentaire.

---

# 9. 💻 Optimisations système

* Allègement de l’environnement XFCE (animations et effets réduits)
* Activation des mises à jour automatiques (optionnel) :

```
sudo apt install unattended-upgrades
sudo dpkg-reconfigure --priority=low unattended-upgrades
```

* Nettoyage des paquets inutiles :

```
sudo apt autoremove
sudo apt autoclean
```

---

# 10. 🔐 Sécurité générale

* Utilisation quotidienne sous **compte utilisateur normal**
* Utilisation de **sudo** uniquement pour l'administration
* Aucune installation de PPA ou dépôts externes
* Aucun service réseau exposé (SSH désactivé)

---

# 11. ✔️ État final du système après post-installation

* Système entièrement à jour
* Pare-feu actif et configuré
* Lecture vidéo et multimédia complète
* Navigateur sécurisé
* Machine fluide malgré le HDD (XFCE léger)
* Aucune donnée personnelle intégrée dans la configuration
* Environnement stable et adapté à un usage quotidien (web, bureautique, RP, vidéos)

---

# 12. 📌 Améliorations possibles

* Remplacement du HDD par un **SSD**
* Augmentation de la RAM à **8 ou 16 Go** (optionnel)
* Création d’un script de post-installation automatisé
* Synchronisation cloud (Nextcloud, Syncthing) si besoin
* Personnalisation XFCE (thèmes, icônes, dock)
