# 🔐 Bonnes pratiques de sécurité sous Linux

Ce document regroupe les **recommandations essentielles** pour sécuriser un système Linux après installation.
Il s’applique à toutes les distributions et sert de checklist simple à suivre pour chaque migration.

---

# 1. 🧱 Pare-feu (UFW)

## 1.1 Installer UFW

Sur Debian/MX/Ubuntu :

```
sudo apt install ufw
```

## 1.2 Activer UFW

```
sudo ufw enable
```

## 1.3 Règles par défaut recommandées

Bloquer tout ce qui entre et autoriser tout ce qui sort :

```
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

## 1.4 Vérification

```
sudo ufw status verbose
```

---

# 2. 🔄 Mises à jour régulières (la clé de la sécurité)

### Mettre le système à jour :

```
sudo apt update && sudo apt full-upgrade
```

### Activer les mises à jour automatiques (optionnel mais conseillé) :

```
sudo apt install unattended-upgrades
sudo dpkg-reconfigure --priority=low unattended-upgrades
```

Les mises à jour corrigent :

* failles de sécurité
* bugs
* pilotes
* bibliothèques partagées

---

# 3. 🧹 Nettoyage régulier du système

## 3.1 Nettoyage des paquets

```
sudo apt autoremove
sudo apt autoclean
```

## 3.2 BleachBit (usage simple)

Supprimer :

* cache
* temporaires
* miniatures
* journaux obsolètes

⚠️ Ne jamais supprimer les fichiers systèmes avancés si vous n’êtes pas sûr.

---

# 4. 🔎 Navigateur web sécurisé

## 4.1 Choisir un navigateur fiable

* Firefox
* Chromium
* Brave (optionnel)

## 4.2 Extensions de sécurité indispensables

* **uBlock Origin** (anti-pub + anti-malware)
* **HTTPS Everywhere** (intégré par défaut dans Firefox maintenant)
* **ClearURL** (supprime le tracking dans les liens) – optionnel
* **Cookie AutoDelete** – pour limiter la collecte de données

## 4.3 Bonnes pratiques

* Ne jamais installer d’extensions inconnues
* Désactiver les pop-ups
* Désactiver WebRTC si utilisation d’un VPN

---

# 5. 🔐 Comptes & mots de passe

## 5.1 Ne pas utiliser `root` pour les tâches quotidiennes

Utiliser `sudo` uniquement quand nécessaire.

## 5.2 Vérifier les comptes existants

```
cat /etc/passwd
```

## 5.3 Changer un mot de passe utilisateur

```
passwd nom_utilisateur
```

## 5.4 Utiliser un gestionnaire de mots de passe

Exemples :

* KeePassXC
* Bitwarden

---

# 6. 📂 Gestion des permissions

## 6.1 Vérifier les fichiers sensibles

```
ls -l /etc/shadow
ls -l /etc/passwd
```

## 6.2 Rendre un script exécutable

```
chmod +x script.sh
```

## 6.3 Ne jamais exécuter un script non vérifié

Toujours lire le contenu avant :

```
cat script.sh
```

---

# 7. 📡 Services réseau & ports

## 7.1 Voir les services actifs

```
sudo ss -tulnp
```

## 7.2 Désactiver SSH si inutile

```
sudo systemctl disable ssh
sudo systemctl stop ssh
```

## 7.3 Si SSH est nécessaire :

* changer le port par défaut
* interdire root
* utiliser des clés plutôt qu’un mot de passe

---

# 8. 🛡️ Antivirus : utile ou pas ?

Pour un poste Linux personnel :

* **inutile** si usage standard (web, bureautique, vidéo)
* utile si :

  * échanges de fichiers Windows réguliers
  * scan préventif sur serveur

Antivirus possible : **ClamAV**

---

# 9. 💽 Vérifications S.M.A.R.T. du disque

```
sudo apt install smartmontools
sudo smartctl -a /dev/sda
```

Surveiller :

* secteurs réalloués
* erreurs de lecture
* températures

---

# 10. 📦 Sources logicielles sûres

Toujours privilégier :

* dépôts officiels
* Flatpak
* paquets signés

Éviter :

* scripts bash téléchargés au hasard
* dépôts PPA non maintenus
* paquets tiers sans signature

---

# 11. 🔒 Sauvegardes

## 11.1 Toujours avoir une sauvegarde récente

Exemples :

* Timeshift
* rsync
* BorgBackup

## 11.2 Rythme conseillé

* Hebdomadaire pour un ordinateur personnel
* Quotidien pour machine de travail

---

# 12. 🧠 Résumé des bonnes pratiques

✔ Activer et configurer UFW
✔ Mettre le système à jour régulièrement
✔ Navigateur sécurisé + bloqueur de pubs
✔ Ne jamais utiliser root au quotidien
✔ Nettoyer les fichiers inutiles
✔ Vérifier les services actifs
✔ Sauvegarder régulièrement
✔ N’installer que des logiciels fiables

---

# 13. 📘 Conclusion

Ces bonnes pratiques suffisent pour maintenir un système Linux :

* stable
* sécurisé
* à jour
* propre
* fiable sur le long terme

Elles constituent un socle idéal pour toute migration documentée dans ce dépôt.
