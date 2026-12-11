# Installation multimédia de la nuit

## 1. Présentation du projet

**Installation multimédia de la nuit** est une installation interactive audiovisuelle réalisée dans le Grand Studio.

Le projet vise à représenter une ambiance nocturne à travers une combinaison de visuels numériques générés en temps réel et d'une composition sonore interactive.

L'installation regroupe plusieurs dispositifs et logiciels multimédias afin de créer une expérience immersive dans laquelle le public peut intervenir directement sur le contenu sonore et visuel.

L'intention artistique est de faire ressentir une ambiance nocturne grâce à des effets visuels, une ambiance sonore principale et plusieurs sons secondaires déclenchés par les interactions du public.

## 2. Équipe et répartition des responsabilités

Le projet a été réalisé en équipe. Chaque membre a participé à l'installation, au développement logiciel ou à la mise en fonctionnement du dispositif multimédia.

| Membre de l'équipe | Rôle et responsabilités |
|---|---|
| Zackary Warren | Installation et lancement des différents logiciels nécessaires au bon fonctionnement de l'installation. |
| Delphine Gagnon | Participation à l'installation physique du dispositif multimédia. |
| Jérémy Thériault | Installation et soutien technique et logiciel. |
| Vasile Dominique Sulici | Création et développement des visuels interactifs avec TouchDesigner. |
| Yasser El Fantroussi | Développement visuel avec TouchDesigner et programmation sonore avec Max 8. |
| Lucas Bonneau | Programmation sonore et gestion des interactions audio avec Max 8. |

### Répartition générale du travail

Le travail a été réparti entre trois principaux domaines :

- **Installation et mise en fonctionnement :** Zackary Warren, Delphine Gagnon et Jérémy Thériault ont participé à l'installation physique et technique du dispositif.
- **Développement visuel :** Vasile Dominique Sulici et Yasser El Fantroussi ont travaillé sur la création des visuels interactifs dans TouchDesigner.
- **Développement sonore :** Yasser El Fantroussi et Lucas Bonneau ont travaillé sur la programmation sonore et les interactions dans Max 8.

Zackary Warren était également responsable du lancement des différents logiciels afin de permettre le fonctionnement global de l'installation.

## 3. Matériel utilisé

L'installation comprend les équipements suivants :

- 1 ordinateur fonctionnant sous Windows.
- 1 projecteur fixé au plafond et dirigé vers un mur.
- 1 boîtier de conversion HDMI vers Ethernet.
- 2 haut-parleurs placés de chaque côté de la projection.
- 1 interface audio connectée à l'ordinateur et aux haut-parleurs.
- 3 spots lumineux RGB installés au plafond et dirigés vers le sol.
- 1 clavier permettant au public d'interagir avec l'installation.

## 4. Logiciels utilisés

| Logiciel | Fonction |
|---|---|
| TouchDesigner | Génération des effets visuels en temps réel. |
| Max 8 | Gestion et déclenchement aléatoire des sons interactifs. |
| OBS Studio | Réception et diffusion de l'image produite par TouchDesigner. |
| QLC+ | Gestion du contrôle lumineux et du pixel mapping. |
| Spout2 | Transmission des images entre les logiciels pour le contrôle lumineux. |

## 5. Fonctionnement de l'installation

L'installation fonctionne en continu et permet au public d'interagir librement avec le système.

Lorsqu'un visiteur appuie sur la barre d'espace du clavier :

1. Max 8 sélectionne et déclenche aléatoirement un son dans la banque sonore créée pour le projet.
2. TouchDesigner génère simultanément un effet visuel associé à l'interaction.
3. OBS Studio reçoit et diffuse l'image produite par TouchDesigner.
4. Les trois spots RGB reproduisent différentes informations de couleur provenant de l'image, grâce au système de pixel mapping.

Chaque pression sur la barre d'espace déclenche une nouvelle interaction sonore et visuelle.

Le public peut répéter cette action librement pendant toute la durée de fonctionnement de l'installation.

## 6. Architecture technique

### 6.1 Distribution vidéo

L'image est produite par TouchDesigner et transmise à OBS Studio.

La sortie vidéo de l'ordinateur est ensuite acheminée par HDMI vers un boîtier de conversion HDMI vers Ethernet. Un câble Ethernet relie ce boîtier au projecteur, qui affiche les visuels sur le mur du Grand Studio.

### 6.2 Distribution audio

Max 8 gère les sons interactifs et leur déclenchement aléatoire.

Le signal audio est envoyé de l'ordinateur vers une interface audio externe, qui distribue ensuite le son aux deux haut-parleurs situés de chaque côté de la projection.

### 6.3 Contrôle lumineux

Les trois spots RGB sont contrôlés en fonction des informations visuelles de l'installation.

Spout2 permet la transmission des images entre les logiciels. OBS Studio participe au traitement et à la diffusion des informations visuelles utilisées pour le contrôle lumineux dans QLC+.

Les trois spots fonctionnent simultanément, chacun représentant un pixel différent de l'image.

Les changements de couleur des spots suivent les informations lumineuses de la vidéo afin de prolonger visuellement l'expérience dans l'espace du studio.

## 7. Installation et démarrage

Pour mettre en fonction l'installation :

1. Vérifier les branchements de l'ordinateur, du projecteur et de l'interface audio.
2. Vérifier la connexion HDMI et Ethernet du système de projection.
3. Allumer les haut-parleurs et les trois spots RGB.
4. Démarrer TouchDesigner et charger le projet visuel.
5. Démarrer Max 8 et charger le projet sonore.
6. Ouvrir OBS Studio et vérifier la réception de l'image.
7. Vérifier la transmission Spout2 et le fonctionnement du contrôle lumineux dans QLC+.
8. Tester la barre d'espace afin de confirmer le déclenchement des sons et des effets visuels.

## 8. Procédure d'arrêt

1. Mettre fin aux interactions du public.
2. Arrêter la lecture et la diffusion des médias.
3. Fermer les logiciels utilisés.
4. Éteindre les spots lumineux.
5. Éteindre les haut-parleurs et le projecteur.
6. Arrêter l'ordinateur.

## 9. Contrôle de qualité

Avant l'ouverture de l'installation au public, vérifier les éléments suivants :

- [ ] Le projecteur affiche correctement l'image sur le mur.
- [ ] L'image est stable et correctement positionnée.
- [ ] Les deux haut-parleurs diffusent le son.
- [ ] La banque sonore fonctionne correctement.
- [ ] Chaque pression sur la barre d'espace déclenche un nouveau son.
- [ ] Les effets visuels apparaissent simultanément avec les sons.
- [ ] OBS Studio reçoit correctement l'image de TouchDesigner.
- [ ] Spout2 transmet correctement les informations visuelles.
- [ ] Les trois spots RGB reproduisent les couleurs attendues.
- [ ] L'installation fonctionne de manière continue sans interruption.

## 10. Dépannage

### Aucun son

- Vérifier la sortie audio de l'ordinateur.
- Vérifier les branchements de l'interface audio.
- Vérifier les connexions des haut-parleurs.
- Vérifier le fonctionnement de Max 8.

### Aucune image projetée

- Vérifier la sortie HDMI de l'ordinateur.
- Vérifier le boîtier de conversion HDMI vers Ethernet.
- Vérifier le câble Ethernet et le projecteur.
- Vérifier la sortie vidéo de TouchDesigner et OBS.

### Les lumières ne réagissent pas

- Vérifier que les trois spots RGB sont alimentés.
- Vérifier la transmission Spout2.
- Vérifier la configuration du contrôle lumineux dans QLC+.

### L'interaction ne fonctionne pas

- Vérifier que Max 8 et TouchDesigner sont ouverts.
- Vérifier la communication entre les deux logiciels.
- Vérifier que le clavier est fonctionnel et que la barre d'espace est reconnue.

## 11. Informations générales

- **Nom du projet :** Installation multimédia de la nuit
- **Type :** Installation interactive audiovisuelle
- **Lieu :** Grand Studio
- **Public cible :** Public général
- **Système d'exploitation :** Windows
- **Nombre de projecteurs :** 1
- **Nombre de haut-parleurs :** 2
- **Nombre de spots lumineux :** 3
- **Statut :** Projet terminé

## 12. Remarques et informations complémentaires

Les modèles exacts des équipements, les versions des logiciels, les formats des fichiers audio et vidéo ainsi que les paramètres techniques détaillés ne sont pas spécifiés dans cette documentation.

Ces informations pourront être ajoutées si elles sont disponibles.

Ce document sert de référence générale pour comprendre le fonctionnement, l'installation, l'exploitation et le dépannage de l'installation multimédia de la nuit.
