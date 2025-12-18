## 📁 journal_migration.md

### Étape 1 – Préparation

**Objectif :** sécuriser les données et limiter les risques avant intervention.

* Sauvegarde complète des données personnelles via **OneDrive** :

  * Documents
  * Images
  * Téléchargements
* Absence de disque dur externe → choix assumé d’une sauvegarde cloud
* Vérification post-sauvegarde de l’accessibilité des données
* Inventaire des usages et logiciels existants :

  * Navigation Internet
  * Gestion de collection vidéo (Filmotech)
* Tests comparatifs de distributions Linux via **distrosea.com**
* Critères de sélection de la distribution :

  * ergonomie proche de Windows
  * stabilité long terme
  * compatibilité matérielle
* Choix final de **Zorin OS**

---

### Étape 2 – Création du média d’installation

**Objectif :** garantir un support d’installation fiable et reproductible.

* Téléchargement de l’ISO officielle Zorin OS 18
* Vérification de la source et de l’intégrité
* Utilisation de **Balena Etcher** pour la création de la clé USB
* Utilisation d’une clé USB neuve (32 Go)
* Préparation du firmware UEFI :

  * accès BIOS
  * activation du menu de boot (F12)

---

### Étape 3 – Installation du système

**Objectif :** déployer Zorin OS proprement.

* Démarrage sur la clé USB
* Lancement de l’installateur graphique
* Sélection langue et clavier (FR – AZERTY)
* Connexion réseau pendant l’installation
* Choix d’installation : *Effacer le disque et installer Zorin OS*
* Erreur initiale : sélection du **HDD 1 To** comme disque système
* Constat post-installation : performances non optimales
* Décision immédiate de correction
* Relance complète de l’installation
* Sélection correcte du **SSD 250 Go**
* Suppression totale des partitions Windows
* Installation réussie

---

### Étape 4 – Secure Boot et gestion du MOK

**Objectif :** conserver un démarrage UEFI sécurisé tout en permettant l’installation des pilotes tiers.

* Secure Boot activé par défaut dans l’UEFI Acer

* Lors de la **première installation** :

  * Demande d’enregistrement d’une clé **MOK (Machine Owner Key)**
  * Mot de passe MOK oublié lors du redémarrage
  * Décision de ne pas finaliser l’enregistrement à ce stade

* Lors de la **seconde installation (installation définitive sur le SSD 250 Go)** :

  * Secure Boot conservé **activé**
  * Nouveau mot de passe MOK défini pendant l’installation
  * Validation de la clé MOK au redémarrage via l’interface MOK Manager
  * Enregistrement réussi de la clé

* Résultat final :

  * Secure Boot **actif**
  * Pilotes tiers chargés correctement
  * Démarrage sécurisé et fonctionnel

---

### Étape 5 – Premier démarrage et validation

**Objectif :** vérifier la conformité du système.

* Accès au menu GRUB
* Sélection du noyau par défaut
* Démarrage correct de Zorin OS
* Accès à l’écran de connexion
* Connexion réussie
* Vérifications :

  * affichage
  * clavier
  * réseau

---

