---
permalink: /fr/docs/caracteristiques-techniques/architecture/
title: Architecture alwaysdata
eleventyNavigation:
  key: Architecture
  parent: Caractéristiques techniques
  order: 2
---

## Architecture matérielle

Nos serveurs sont hébergés en France, en région parisienne.

Nous nous appuyons sur l'expertise d'[Equinix](https://www.equinix.com/) pour nos datacenters principaux. Ils nous
certifient un niveau de disponibilité de plus de 99.99999% ([Certifications
Equinix](https://www.equinix.com/fr/fr/data-centers/design/standards-compliance)).

Nos datacenters secondaires (serveurs de sauvegardes, serveurs de redondance...) sont, eux, hébergés par [Digital
Realty](https://www.digitalrealty.com/fr/data-centers/emea/paris).

alwaysdata est propriétaire de son infrastructure - serveurs, baies de stockage, équipement réseau et tout ce qui permet
de soutenir notre plateforme.

Nous opérons notre propre *réseau indépendant* : [AS60362](http://as60362.net/).

Tous nos équipements réseau, switches, routeurs opèrent par paire (deux fabricants différents) et quatre opérateurs
réseaux indépendants assurent la redondance et la neutralité de notre réseau.

Toutes nos machines sont dotées de SSD configurés en *RAID* (dupliqués en temps réel) et *échangeables à chaud*. Leurs
alimentations sont *redondées* via deux chaînes électriques indépendantes et du matériel de rechange est disponible sur
nos sites de production pour remplacer tout élément défectueux.

Nous supportons nativement le protocole *IPv6* pour l'ensemble de nos services.

Pour aller plus loin :

- [Réseau](/fr/docs/caracteristiques-techniques/reseau/)
- [Plages d'IP](/fr/docs/caracteristiques-techniques/plages-dip)
- [Plan de continuité d'activité](/fr/docs/caracteristiques-techniques/pca)

## Stockage

- Toutes les données clients (fichiers, emails, bases de données, sauvegardes) sont stockées sur des disques chiffrés au
  repos (AES-256, via [LUKS](https://fr.wikipedia.org/wiki/LUKS)).
- Le système de fichiers est [XFS](https://fr.wikipedia.org/wiki/XFS), sauf pour les sauvegardes.
- Le stockage est local pour les serveurs HTTP et email. Les autres serveurs (SSH, services, tâches planifiées) y
  accèdent à distance via [NFS](https://fr.wikipedia.org/wiki/Network_File_System).

## Architecture logicielle

Nous utilisons autant que possible des solutions open source et nos serveurs tournent sous [Linux Debian
x64](https://www.debian.org/). Tous nos services sont accessibles à distance et une [API
REST](/fr/docs/developpement/api/) est disponible pour les opérations de configuration sur notre interface
d'administration.

Chaque compte est isolé des autres via une conteneurisation basée sur [Cgroups](https://fr.wikipedia.org/wiki/Cgroups).
Il exécute ainsi ses propres programmes, ses propres serveurs HTTP pour offrir une sécurisation et une personnalisation
poussée.

Notre système distribue automatiquement les ressources disponibles, équitablement entre tous les comptes d'un serveur.
Lorsqu'un compte rencontre un pic de consommation, la plateforme redistribue ses ressources, en prélevant les comptes
peu ou pas actifs, pour les réaffecter temporairement.

- [Stack HTTP](/fr/docs/hebergement-web/sites/stack-http/)
- [Mises à jour de sécurité](/fr/docs/caracteristiques-techniques/mises-a-jour-de-securite/)
- [Environnement d'exécution](/fr/docs/caracteristiques-techniques/environnement-execution/)

---

- [Bug Bounty](/fr/docs/caracteristiques-techniques/bug-bounty)
