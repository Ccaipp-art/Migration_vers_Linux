# 🖥️ Configuration système – MacBook Pro 13" (mi-2012)

*(Document anonyme et générique)*

Ce fichier décrit la **configuration matérielle et logicielle** du MacBook Pro migré vers **MX Linux XFCE**, sans inclure d’informations personnelles ou sensibles.

---

# 1. 🧩 Informations matérielles

### Modèle de la machine

* **MacBook Pro 13 pouces, mi-2012**

### CPU

```
Intel Core i5 3210M – 2,5 GHz – 2 cœurs / 4 threads
```

### GPU

* **Intel HD Graphics 4000** (pilotes libres du noyau Linux)

### RAM

```
4 Go DDR3
```

### Stockage

```
500 Go HDD (SATA II)
```

### Réseau

* Wi-Fi : **Broadcom BCM43xx** (pilote libre b43 ou firmware-installer)
* Ethernet : **Broadcom NetXtreme BCM57765** (support natif Linux)

### Batterie

Fonctionnelle
(durabilité normale pour un modèle 2012)

---

# 2. 💽 Configuration des partitions

*(Cas : remplacement complet du disque, pas de dual boot)*

```
/dev/sda
├─ /        ext4    ~ 470 Go
└─ swap     swap    ~ 4 Go (swapfile possible)
```

Partitionnement utilisé : **automatique (installateur MX Linux)**
Bootloader : **GRUB2 – mode EFI**

---

# 3. 🐧 Configuration système Linux

### Distribution installée

```
MX Linux 23.x (Libretto) – XFCE Edition
```

### Noyau

```
Linux kernel 6.x (version fournie par MX Linux stable)
```

### Environnement graphique

```
XFCE 4.18
```

### Display Manager

```
lightdm
```

---

# 4. 🌐 Réseau et Internet

### Interfaces détectées

```
wlan0 → Wifi Broadcom
eth0  → Ethernet Broadcom
```

### État du réseau après post-install

* Wi-Fi fonctionnel
* Hotspots détectés correctement
* Pas de paquet propriétaire supplémentaire nécessaire (selon firmware auto-installé)

---

# 5. 🔐 Sécurité & pare-feu

### UFW

Activé :

```
sudo ufw status verbose
```

Configuration par défaut :

```
deny incoming
allow outgoing
```

Aucun port ouvert manuellement.

---

# 6. 📦 Paquets essentiels installés

### Mises à jour & codecs

```
sudo apt update
sudo apt full-upgrade
sudo apt install mx-codecs
```

### Logiciels installés manuellement

```
LibreOffice
Chromium
VLC
GIMP
BleachBit
htop
neofetch
```

### Extensions navigateur recommandées

* uBlock Origin
* (optionnel) ClearURLs
* (optionnel) Cookie AutoDelete

---

# 7. 🔍 Informations de diagnostic

### Détection des périphériques (`lsblk`)

*(sans données personnelles)*

```
sda    500G  
├─sda1 ext4  (/)  
└─sda2 swap  
```

### Vérification S.M.A.R.T.

Commande :

```
sudo smartctl -a /dev/sda
```

État général :

* Pas d’erreurs critiques
* Quelques attributs normaux pour un HDD ancien
* Recommandation : futur passage au SSD

---

# 8. ⚙️ Services actifs (extrait anonymisé)

```
systemd-logind
NetworkManager
lightdm
cups (impression)
avahi-daemon (détection réseau locale)
```

Aucun service exposé vers Internet.

---

# 9. 🧼 Optimisations effectuées

* Nettoyage du système avec BleachBit
* Désactivation des services inutiles
* Configuration XFCE allégée
* Activation du firewall
* Mise à jour des paquets et du noyau

---

# 10. 📘 Notes finales

La machine fonctionne :

* silencieusement
* rapidement malgré le HDD
* avec gestion correcte du Wi-Fi, trackpad et clavier
* sans pilote propriétaire supplémentaire

💡 Une mise à niveau vers un **SSD** améliorerait considérablement les performances (boot ×5 à ×8 plus rapide).