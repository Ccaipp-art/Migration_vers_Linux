## 📁 configuration_systeme.md

### 1. Contexte général

La fin progressive du support de **Windows 10**, combinée à des performances dégradées sur du matériel ancien, a motivé la décision de migrer le poste vers une distribution Linux.

Le poste concerné est utilisé dans un **contexte familial**, par une utilisatrice **non technique**, nécessitant :

* une interface simple et rassurante
* une forte stabilité système
* une sécurité renforcée contre les arnaques en ligne
* un minimum de maintenance

---

### 2. Objectifs de la migration

* Remplacer Windows 10 par un système pérenne
* Garantir la continuité d’usage pour l’utilisatrice
* Améliorer les performances générales
* Réduire la surface d’attaque (malwares, arnaques)
* Mettre en place de bonnes pratiques de sécurité
* Documenter intégralement la démarche

---

### 3. Inventaire matériel

* **Modèle :** Acer Aspire A315-53
* **Processeur :** Intel Core i3-7020U (2 cœurs / 4 threads)
* **Mémoire vive :** 4 Go DDR4
* **Carte graphique :** Intel HD Graphics 620
* **Stockage :**

  * SSD SATA 250 Go → système
  * HDD SATA 1 To → stockage secondaire
* **Firmware :** UEFI

---

### 4. Système cible

* **Distribution :** Zorin OS 18 (basée sur Ubuntu LTS)
* **Environnement de bureau :** GNOME personnalisé Zorin
* **Type d’installation :** installation propre (clean install)
* **Partitionnement :** automatique
* **Disque système :** SSD 250 Go
* **Secure Boot :** désactivé après incident MOK

---

### 5. Comptes et accès

* Compte utilisateur local unique
* Mot de passe conservé identique à Windows (continuité UX)
* Pas de compte administrateur séparé (usage familial)
* Comptes en ligne conservés :

  * Microsoft (OneDrive via navigateur)