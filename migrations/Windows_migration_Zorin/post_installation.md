## 📁 post_installation.md

### 1. Mises à jour système

```bash
sudo apt update && sudo apt upgrade -y
```

---

### 2. Sécurité système

* Activation du pare-feu UFW

```bash
sudo ufw enable
```

* Vérification état : `active`
* AppArmor actif par défaut
* Activation des mises à jour automatiques (unattended-upgrades)

---

### 3. Sécurité navigateur (anti-arnaque)

* Navigateur par défaut : Firefox
* Extension : uBlock Origin
* Protection anti-phishing activée
* Blocage des notifications abusives
* Téléchargements contrôlés

---

### 4. Migration applicative

* Logiciel Windows remplacé : Filmotech
* Alternative Linux choisie : Tellico
* Raisons du choix :

  * logiciel natif Linux
  * gratuit
  * récupération automatique des métadonnées
* Source métadonnées : TMDb
* Sauvegarde de la collection : fichier `.tc`

---

### 5. Ergonomie et accompagnement utilisateur

* Applications essentielles épinglées au dock
* Favoris Firefox configurés (banque, mail, services publics)
* Zoom navigateur augmenté
* Règles simples communiquées à l’utilisatrice :

  * ne jamais appeler un numéro vu sur Internet
  * fermer toute page alarmiste
  * demander conseil en cas de doute
