# 📝 Journal de migration — MacBook Pro 13" (mi-2012) → MX Linux

*(Document anonymisé – retrace toutes les étapes réelles de la migration)*

Ce journal documente chaque étape de la migration d’un **MacBook Pro 13 pouces mi-2012** depuis macOS vers **MX Linux XFCE**.
L’objectif est de conserver une trace technique claire, reproductible et indépendante de toute donnée personnelle.

---

# 1. 🎯 Contexte de la migration

Le MacBook Pro 13" (2012) était limité par :

* un OS obsolète (macOS El Capitan),
* des performances réduites,
* impossibilité d’installer des logiciels récents.

Objectifs :

* redonner vie à la machine,
* installer une distribution légère mais moderne,
* obtenir un environnement stable pour :

  * navigation web
  * vidéos
  * bureautique
  * RP, Tumblr, GIFs, etc.

La personne à l'origine de la migration est **à l’aise avec Linux**, ce qui a permis de choisir librement une distribution non débutant-exclusive.

---

# 2. 🧩 Analyse du matériel avant migration

Depuis macOS → **À propos de ce Mac** :

* Modèle : MacBook Pro 13" mi-2012
* CPU : Intel Core i5 (2,5 GHz)
* GPU : Intel HD Graphics 4000
* RAM : 4 Go
* Stockage : 500 Go HDD
* Wi-Fi : Broadcom BCM43xx
* OS installé : macOS El Capitan

Conclusion :
✔ Matériel **100 % compatible** avec Linux
✔ MX Linux (XFCE) est parfaitement adapté
✔ Aucun pilote propriétaire critique nécessaire
✔ Machine idéale pour une migration

---

# 3. 🐧 Choix de la distribution

Plusieurs distributions ont été étudiées : MX Linux, Linux Mint XFCE, Xubuntu.

Le choix final :

## → **MX Linux 23.x XFCE (64-bit)**

Pour les raisons suivantes :

* légère, très rapide même avec 4 Go RAM
* environnement XFCE moderne et réactif
* base Debian stable
* outils “MX Tools” très utiles
* support matériel excellent pour les vieux Macs

---

# 4. 💾 Téléchargement de l’ISO

Depuis un PC Windows, téléchargement via SourceForge :

```
MX-23.6_x64.iso
```

Lien officiel utilisé.

---

# 5. 🔧 Création de la clé USB bootable

Outil utilisé sur Windows : **balenaEtcher**.

Étapes :

1. Sélection ISO MX Linux
2. Sélection clé USB (≥ 8 Go)
3. Flash
4. Éjection propre

Résultat : clé prête pour l’installation.

---

# 6. 🚀 Installation de MX Linux

## 6.1 Démarrage sur la clé USB

Sur MacBook Pro 2012 :

* Redémarrage
* Maintien de la touche **ALT (Option)**
* Choix : **EFI Boot**

## 6.2 Mode Live

Matériel testé :

* Wi-Fi : OK
* Son : OK
* Trackpad : OK
* Graphisme : parfaitement fluide
* Navigateur / affichage GIF : OK

Score compatibilité Linux : **excellent**

## 6.3 Installation

Paramètres choisis :

* Partitionnement automatique
* Remplacement total de macOS
* Création d’un nouvel utilisateur sans données personnelles
* Installation du bootloader GRUB en mode EFI
* Fuseau horaire correct
* Langue : FR

Installation réussie sans erreur.

---

# 7. 🛠️ Post-installation

Voir fichier dédié `post_installation.md` pour le détail complet.

Principales actions :

* mises à jour du système
* installation des codecs multimédia
* activation du pare-feu UFW
* installation des logiciels essentiels
* nettoyage et optimisation
* vérification du disque SMART
* durcissement du navigateur

Le système devient pleinement fonctionnel après moins de 30 minutes.

---

# 8. 🔍 Vérifications techniques

* Wi-Fi Broadcom → fonctionnel automatiquement
* Carte graphique Intel → entièrement gérée
* Trackpad → précis, clic physique OK
* Batterie → autonomie correcte
* Son → parfaitement géré
* Disque → état satisfaisant mais ancien (HDD recommandé à remplacer par SSD)

Temps de boot approximatif : modéré (lié au HDD).

---

# 9. ⚠️ Problèmes rencontrés

Aucun problème majeur rencontré lors de :

* la création de la clé USB
* le boot EFI
* l'installation
* la configuration post-install
* la prise en charge du matériel

Note :
Le seul point notable est la lenteur liée au disque mécanique (normal pour ce modèle).

---

# 10. ✔️ Résultat final

La migration est un **succès complet**.

Le MacBook Pro 2012 bénéficie :

* d’un environnement moderne
* de performances améliorées
* d’une navigation fluide
* d'une excellente compatibilité matérielle
* d’un système stable et sécurisé
* d’un support logiciel à long terme

La machine est parfaitement adaptée à un usage quotidien.

---

# 11. 📘 Actions futures possibles

* Remplacement du HDD par un SSD
* Passage à 8 Go ou 16 Go de RAM
* Création d’un script automatisé pour répliquer la post-installation
* Ajouter de la documentation sur d'autres migrations

---

# 12. 🏁 Conclusion

Cette migration démontre que les **anciens Mac** peuvent retrouver une seconde vie avec Linux, et particulièrement avec **MX Linux XFCE**, qui s’est révélé :

* stable
* léger
* performant
* respectueux du matériel
* très simple à installer

La machine est prête à servir encore plusieurs années.

