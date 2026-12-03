---
title: Time Bomb Mobile – Règles de confidentialité
lang: fr
---

# Time Bomb Mobile – Règles de confidentialité

Dernière mise à jour : 3 décembre 2026

Time Bomb Mobile est un projet pédagogique réalisé par des étudiants d'Epitech
(organisation GitHub [Time-Bomb-Org](https://github.com/Time-Bomb-Org)). Il est non
commercial : aucune publicité, aucun achat intégré, aucun traceur. Cette page explique
quelles données l'application utilise et ce que vous pouvez en faire.

## En bref

- L'application fonctionne **sans compte** : les parties se jouent en local (Wi-Fi ou
  Bluetooth) entre appareils proches.
- Votre profil et vos statistiques restent **sur votre appareil**.
- Un compte Google ou Apple est **facultatif** et ne sert qu'à synchroniser vos résultats
  avec notre serveur.
- Nous n'utilisons **aucun outil d'analyse, de publicité ni de suivi**, et nous ne vendons
  ni ne partageons vos données.

## Données stockées sur votre appareil

Sans compte, l'application enregistre uniquement dans le stockage local de l'appareil :

- votre pseudo et l'avatar choisi ;
- vos statistiques de jeu (parties jouées et gagnées, par camp) ;
- votre progression dans le tutoriel et vos préférences.

Ces données ne quittent pas l'appareil. Elles sont supprimées en désinstallant
l'application ou en effaçant ses données dans les réglages du système.

## Parties entre appareils proches

Pour jouer ensemble, l'application échange avec les autres joueurs, **sur le réseau local
ou en Bluetooth**, votre pseudo, votre avatar et les actions de jeu. Ces échanges ne
passent par aucun serveur. Les permissions Wi-Fi, réseau local et Bluetooth servent
uniquement à trouver et rejoindre une table ; la localisation n'est pas utilisée (sous
Android 11 et moins, le système exige une permission de localisation pour le Bluetooth,
mais l'application ne lit pas votre position).

## Compte et serveur (facultatif)

Si vous vous connectez avec Google ou Apple, notre serveur reçoit et conserve :

- l'identifiant fourni par Google ou Apple et, le cas échéant, l'**adresse e-mail** du
  compte ;
- votre **nom d'affichage** (32 caractères maximum, repris de votre compte ou généré) et
  l'**adresse de la photo de profil** si le fournisseur en donne une ;
- vos **résultats de parties** : camp joué, camp vainqueur, motif de victoire, nombre de
  manches, nombre de joueurs, durée et date de fin ;
- des **jetons de session** (conservés sous forme d'empreinte, valables 30 jours au plus)
  pour vous garder connecté.

Ces données servent à vous identifier, à afficher votre historique et le classement. Elles
sont hébergées sur une infrastructure Kubernetes chez OVHcloud, en Europe, et ne sont
transmises à aucun tiers. Google et Apple traitent la connexion selon leurs propres règles
de confidentialité.

Les joueurs sans compte n'ont aucune donnée sur le serveur.

## Conservation et suppression

- Vos données serveur sont conservées tant que votre compte existe.
- Pour **supprimer votre compte** et les données associées (identité, résultats, sessions),
  ou pour **accéder à vos données ou les corriger**, ouvrez une demande sur
  [github.com/Time-Bomb-Org/.github/issues](https://github.com/Time-Bomb-Org/.github/issues)
  en indiquant le nom d'affichage du compte, sans y publier d'information sensible. Nous
  répondons dans un délai raisonnable.
- Conformément au RGPD, vous disposez des droits d'accès, de rectification, d'effacement,
  d'opposition et de limitation, et vous pouvez saisir la CNIL ([cnil.fr](https://www.cnil.fr)).

## Enfants

L'application ne s'adresse pas spécifiquement aux enfants et ne cherche pas à collecter
leurs données.

## Modifications

Toute modification de ces règles sera publiée sur cette page, avec une nouvelle date de
mise à jour.

## Contact

Time Bomb Org – [github.com/Time-Bomb-Org/.github/issues](https://github.com/Time-Bomb-Org/.github/issues)
