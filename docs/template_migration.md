# 📝 Template de migration Linux

*(à copier pour chaque nouvelle machine)*

---

# 1. 📌 Informations sur la machine

| Élément      | Description |
| ------------ | ----------- |
| Modèle       |             |
| Année        |             |
| CPU          |             |
| GPU          |             |
| RAM          |             |
| Stockage     |             |
| OS d’origine |             |
| OS cible     |             |

---

# 2. 🎯 Contexte & objectifs de la migration

* Pourquoi migrer cette machine ?
* Problèmes rencontrés avec l'ancien OS ?
* Objectifs recherchés (performance, sécurité, usage spécifique...)

---

# 3. 💾 Sauvegarde et préparation

## 3.1 Sauvegardes effectuées

* Documents
* Images
* Paramètres
* Mots de passe
* Etc.

## 3.2 Vérification du matériel

* Compatibilité CPU/GPU
* Support du Wi-Fi
* Gestion du firmware (BIOS/UEFI)
* État du disque (optionnel)

---

# 4. 🐧 Choix de la distribution Linux

| Distribution envisagée | Raisons |
| ---------------------- | ------- |
|                        |         |
|                        |         |

**Distribution finale choisie :**

**Environnement de bureau :**

---

# 5. 💽 Téléchargement de l’ISO

* Nom du fichier ISO :
* URL officielle :
* Vérification SHA256 : oui / non

---

# 6. 🔧 Création du support d’installation

## 6.1 Méthode utilisée

* balenaEtcher
* Rufus
* dd
* Autre :

## 6.2 Étapes effectuées

1.
2.
3.

---

# 7. 🚀 Installation de la distribution

## 7.1 Démarrage sur la clé USB

Indiquer les touches utilisées :

* F12, F2, DEL, ESC, ALT (Mac), etc.

## 7.2 Tests en mode Live (si applicable)

* Wi-Fi fonctionnel : oui / non
* Son : oui / non
* Trackpad / souris :
* Résolution d'écran :
* Autres remarques :

## 7.3 Partitionnement choisi

* Effacement complet du disque
* Dual boot
* Partitionnement manuel
* Autre :

## 7.4 Étapes clés de l’installation

* Choix langue
* Création utilisateur
* Installation du bootloader
* Finalisation

---

# 8. 🛠️ Post-installation immédiate

## 8.1 Mises à jour

```
sudo apt update
sudo apt full-upgrade
```

## 8.2 Installation des codecs

```
sudo apt install mx-codecs
```

*(ou autre selon distribution)*

## 8.3 Pare-feu UFW

```
sudo ufw enable
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw status verbose
```

## 8.4 Logiciels installés

* Navigateur :
* LibreOffice :
* VLC :
* GIMP :
* Autres :

---

# 9. 🔍 Vérifications système

## 9.1 État du disque (S.M.A.R.T.)

```
sudo smartctl -a /dev/sda
```

Notes :

## 9.2 Utilisation RAM / CPU

```
free -h
htop
```

Notes :

---

# 10. 🔐 Sécurisation

* Extensions navigateur (uBlock Origin, etc.)
* Mises à jour automatiques activées : oui / non
* Suppression des services inutiles
* Gestion des comptes utilisateurs

---

# 11. ⚠️ Problèmes rencontrés et solutions

### Problème 1

**Symptôme :**
**Cause probable :**
**Solution :**

### Problème 2

**Symptôme :**
**Cause probable :**
**Solution :**

*(répéter selon besoin)*

---

# 12. 🎉 Conclusion de la migration

* Machine fonctionnelle : oui / non
* Performances perçues :
* Améliorations futures envisagées :

  * Ajouter RAM
  * Remplacer HDD par SSD
  * Scripts automatisés
  * Autres :

