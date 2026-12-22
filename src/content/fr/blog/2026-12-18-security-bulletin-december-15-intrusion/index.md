---
title: Bulletin de sécurité — Intrusion du 15 décembre 2026
description: Chronologie, données concernées et actions recommandées
date: 2026-12-18
authors: ["Nicolas Ferrari"]
---

> [!IMPORTANT] Mises à jour
> **Mise à jour du 22/12/2026 (16h11 UTC+1) :** ajout du numéro et de l'heure de dépôt de la notification à la CNIL et au
> CERT-FR, effectuée le 18 décembre 2026 à 8h (n° FR2612180900008).
>
> **Mise à jour du 22/12/2026 : changez le mot de passe de vos boîtes e-mail.** Nous avons constaté des
> connexions illégitimes réussies, survenues pendant la période d'intrusion, à des boîtes e-mail qui avaient une session
> ouverte sur notre webmail (Roundcube). Ce point complète notre mise à jour du 19/12 : même si les mots de passe des
> boîtes e-mail sont stockés sous forme hachée, ils doivent être considérés comme compromis. Toutes les sessions ouvertes
> sur le webmail ont été fermées.
>
> **Mise à jour du 19/12/2026 (11h05 UTC+1) :** précisions sur les secrets à renouveler en priorité. Les mots de passe gérés
> par alwaysdata (compte, accès SSH/FTP/WebDAV, boîtes e-mail, etc..) sont stockés sous
> forme hachée dans notre base de données : ils n'ont pas été accessibles en clair. Les secrets les plus exposés sont ceux
> écrits en clair dans les fichiers de vos applications (fichiers de configuration, variables d'environnement, clés de
> services tiers, identifiants de connexion aux bases de données), les clés SSH, etc. Ce sont eux qu'il faut renouveler
> en priorité.
>
> **Mise à jour du 18 décembre 2026 :** dans ce bulletin, l'expression « de façon ciblée » désigne le type de
> données que l'attaquant recherchait, à savoir les secrets (par exemple mots de passe, clés d'API, jetons, etc.). Elle
> ne signifie pas que certains clients ou certains profils ont été visés plus que d'autres.

## Résumé

Le 15 décembre 2026 au matin, un attaquant s'est introduit sur l'infrastructure d'alwaysdata. Entre sa première action,
à 6h55, et sa neutralisation, le 16 décembre vers 13h30, il a pu accéder à l'ensemble des données de notre
infrastructure, y compris celles de nos clients.

L'attaquant a consulté les données clients à la recherche de secrets, qu'il a extraits de façon ciblée. Nous n'avons
cependant observé aucune récupération de fichiers ou de bases de données clients. Nous avons en revanche constaté des
connexions illégitimes réussies à des boîtes e-mail qui avaient une session ouverte sur notre webmail (Roundcube).

**Vous devez donc renouveler sans attendre tous vos secrets (par exemple identifiants, mots de passe, jetons, clés
d'API, etc.).**

Notre monitoring a détecté l'intrusion le 15 décembre à 9h55. Nos équipes ont ensuite tout mis en œuvre pour contenir
l'attaque, en suspendant par précaution certains services, et en corrigeant ce qui avait permis cette intrusion. Tous
les services sont rétablis depuis le 17 décembre.

Ce bulletin décrit la chronologie, les données concernées, et les actions que nous vous recommandons. Il complète la
[page de statut de l'incident](https://status.alwaysdata.com/operation/496/detail/), tenue à jour pendant l'urgence.

## Chronologie des événements

L'attaquant a été actif environ 30h35, de sa première trace (15/12, 6h55) à sa neutralisation (16/12, vers 13h30).
Heures de Paris (UTC+1).

| Date et heure | Événement |
| --- | --- |
| 15/12 · 6h55 | Première trace d'activité de l'attaquant, identifiée a posteriori lors de l'investigation. |
| 15/12 · 9h55 | Détection de l'intrusion par notre monitoring. Début de l'investigation. |
| 15/12 – 16/12 | Actions menées en vue d'une neutralisation : identifier et analyser les traces de l'attaquant ; résoudre la faille initiale ayant permis l'intrusion ; éteindre certains services et serveurs afin de restreindre l'attaquant ; changer l'ensemble de nos secrets. |
| 16/12 · 11h18 | Ouverture de l'incident sur la page de statut et première communication publique : intrusion détectée, investigations en cours, interruptions de service possibles. |
| 16/12 · ~13h30 | Neutralisation vraisemblable de l'attaquant. Plus aucune activité malveillante observée depuis. |
| 17/12 · 12h55 | Renouvellement automatique de tous les jetons d'API clients ; chaque client concerné a été informé par e-mail. |
| 17/12 · 14h36 | Attaque déclarée neutralisée ; tous les services suspendus sont rétablis et l'incident sur la page de statut est clos. |
| 18/12 · 8h00 | Notification de la violation de données personnelles à la CNIL et au CERT-FR (n° FR2612180900008). |
| 18/12 | Publication de ce bulletin. |

## Données et services concernés

Pendant la période d'intrusion, l'attaquant a eu accès à toutes les données hébergées sur l'infrastructure. Il a
analysé automatiquement les fichiers présents sur les serveurs afin d'y détecter la présence de secrets (comme des mots
de passe, clés d'API, jetons d'accès) et les extraire de façon ciblée. Nous n'avons observé aucune récupération de
fichiers ou de bases de données clients. En revanche, l'attaquant s'est connecté avec succès à des boîtes e-mail qui
avaient une session ouverte sur notre webmail (Roundcube). Toutes les sessions du webmail ont été fermées.

**Données personnelles :** les informations de profil de votre compte (nom, adresse e-mail, adresse postale,
téléphone) ont été accessibles.

**Données bancaires :** seuls les IBAN sont stockés chez nous, et ont donc été accessibles. Les numéros de carte
bancaire ne le sont pas : les paiements par carte passent par un prestataire de paiement certifié PCI-DSS.

### Données hébergées

| Catégorie | Accessible | Récupération observée |
| --- | --- | --- |
| Fichiers des sites et applications | Oui | Non |
| Bases de données clients | Oui | Non |
| E-mails hébergés | Oui | Connexions illégitimes réussies à des boîtes ayant une session webmail ouverte |
| Données de compte (identité, coordonnées, facturation) | Oui | Non |
| Identifiants et secrets (mots de passe, clés SSH, jetons d'API) | Oui | Oui — extraction ciblée |

## Actions recommandées

L'attaquant a ciblé les secrets : considérez comme compromis tous les secrets présents sur nos serveurs, qu'ils servent
à accéder à alwaysdata ou à des services tiers. Vous devez tous les renouveler : mots de passe, clés et jetons, y
compris ceux de services externes utilisés par vos applications.

* Changer le mot de passe de votre compte alwaysdata et activer la double authentification
* Renouveler les mots de passe des bases de données, comptes SSH/FTP et boîtes e-mail
* Remplacer vos clés SSH
* Changer les secrets présents dans vos applications (fichiers de configuration, variables d'environnement, clés de
  services tiers)
* Vérifier l'intégrité de vos fichiers et bases de données sur la période du 15/12 6h55 au 16/12 13h30
* Évaluer vos propres obligations envers vos utilisateurs si vous traitez leurs données personnelles

Vos jetons d'API n'ont pas besoin d'être renouvelés : nous l'avons fait automatiquement pour tous les clients le 17
décembre à 12h55, et vous en avez été informés par e-mail. Pensez à mettre à jour vos applications qui les utilisent.

## Notifications et obligations réglementaires

Cet incident constitue une violation de données personnelles au sens du RGPD dans le cadre duquel les actions suivantes
sont menées en parallèle :

* **CNIL et CERT-FR :** violation notifiée le 18 décembre 2026 à 8h (notification n° FR2612180900008).
* **Clients :** informés par ce bulletin et par un email personnel ce jour.
* **Dépôt de plainte :** en cours.

Enfin, nous tenons à préciser à tous nos utilisateurs que cet incident majeur et sans précédent dans notre histoire
(alwaysdata a 20 ans cette année) est pris extrêmement au sérieux par notre équipe. Nous allons tout mettre en œuvre
pour renforcer encore plus la sécurité de vos données et attachons une importance primordiale dans la confiance qui
caractérise notre collaboration.

Nous vous présentons nos sincères excuses pour cet incident et pour la gêne occasionnée.
