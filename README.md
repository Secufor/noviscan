# Noviscan

**Alerte de nouveaux visages, 100 % locale.** Édité par [Secufor](https://secufor.net).

---

## À quoi sert ce dépôt

Ce dépôt **public** héberge uniquement les **binaires signés** de Noviscan et le
**manifeste de mise à jour** que l'application vérifie. Il ne contient **aucun
code source** : le développement se fait dans un dépôt privé distinct.

- **Installeurs** de l'application de bureau (Windows, puis Linux/macOS), publiés
  comme *releases* GitHub.
- **`latest.json`** — manifeste de mise à jour **signé Ed25519**, servi à une URL
  stable, que l'application interroge pour se mettre à jour.

## Télécharger

La façon recommandée d'obtenir Noviscan est le site officiel :
**[noviscan.app](https://noviscan.app)**. Les *releases* de ce dépôt sont la
source technique de ces téléchargements.

## Sécurité & authenticité

- Les installeurs Windows sont **signés (Authenticode)** au nom de *Secufor SAS*,
  avec **horodatage RFC 3161** : la signature reste vérifiable dans le temps.
- Le manifeste `latest.json` est **signé cryptographiquement** ; l'application
  refuse toute mise à jour dont la signature ne correspond pas à la clé qu'elle
  embarque. La vérification est **hors ligne** — elle ne dépend d'aucun serveur.

Une **vulnérabilité** à signaler ? Voir [secufor.net/security](https://secufor.net/security).

## Confidentialité

Noviscan traite les images et les gabarits faciaux **localement, sur votre
matériel**. Secufor n'y a pas accès. Voir la
[politique de confidentialité](https://secufor.net/privacy).

---

© Secufor SAS — Noviscan. Le code source n'est pas public.
