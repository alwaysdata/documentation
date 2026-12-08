---
permalink: /fr/docs/emails/listes-de-diffusion/divers/
title: Questions diverses
eleventyNavigation:
  key: Listes de diffusion - Questions diverses
  parent: Listes de diffusion
  order: 90
---

## Listes de diffusion et authentification DMARC

Lorsque Mailman redistribue un message, il le modifie. De plus, le message est réémis par le serveur de la liste alors
que l'expéditeur affiché (From) reste une adresse personnelle. Pour ces deux raisons,
l'[authentification DMARC](/fr/docs/emails/emails-sortants/configurer-spf-dkim-dmarc/) peut échouer.

Pour corriger cela, activez la réécriture de l'expéditeur dans les paramètres de la liste sur Postorius : dans
**Paramètres > Atténuations DMARC**, choisissez l'action « Remplacer From: par l'adresse de la liste » et activez
« Atténuer inconditionnellement ».

Les messages apparaissent alors comme envoyés par `Nom via nom-de-la-liste <liste@domaine.tld>`. L'adresse de
l'expéditeur est placée en Reply-To pour que les réponses lui parviennent. Les messages sont signés DKIM pour le domaine
de la liste et passent les contrôles DMARC.
