# 🚂 Train Duplo – télécommande à la manette

Une page web pour piloter un train LEGO® DUPLO® connecté en Bluetooth, à l'écran ou avec une manette PS5.

👉 **Ouvrir la télécommande : https://justtanguy.github.io/train-duplo/**

## Trains compatibles

- Trains DUPLO 2025 (10427 Train d'aventure interactif, 10428 Grand train interactif) : vitesse, lumière (11 couleurs) et klaxon.
- Anciens trains DUPLO connectés (10874, 10875) : vitesse, lumière et les 5 sons.

## Navigateurs

| Appareil | Navigateur |
| --- | --- |
| PC / Mac | Google Chrome ou Microsoft Edge |
| iPad / iPhone | **Bluefy – Web BLE Browser** (Safari et Chrome sur iPad ne gèrent pas le Bluetooth des pages web) |
| Android | Google Chrome |

## Utilisation

1. Ferme l'appli LEGO DUPLO : le train n'accepte qu'une seule connexion à la fois.
2. Allume le train (bouton vert) : il est connectable tant que sa lumière clignote en blanc (environ 30 secondes).
3. Clique sur **Connecter le train** et choisis-le dans la liste. Au premier branchement, accepte l'association Bluetooth.

## ⚠️ Manette sur iPad : mets la page en plein écran

Sur iPad, iPadOS utilise aussi la manette pour naviguer dans les pages et les applis (défilement, sélection, retour…).
**La solution : mettre la page en plein écran.** La manette ne pilote alors plus que le train.
La page propose aussi un **mode manette** (écran fixe, sans défilement) qui s'active tout seul quand une manette est détectée sur une tablette.

Le bouton PS ramène toujours à l'écran d'accueil de l'iPad ; il peut être désactivé dans Réglages › Général › Manette de jeu.

## Commandes de la manette PS5

| Touche | Action |
| --- | --- |
| R2 / L2 | Conduite en direct : avancer / reculer selon la pression, arrêt dès qu'on relâche |
| Joystick gauche | Régulateur : pousse jusqu'à la vitesse voulue puis relâche, le train la garde (avant ou arrière) |
| Clic joystick gauche | Coupe le régulateur |
| ✕ | Klaxon |
| ○ | Stop (coupe aussi le régulateur) |
| L1 / R1 | Couleur de la lumière précédente / suivante |
| □ / △ / ↑ | Eau / vapeur / départ (anciens trains seulement) |

## Bon à savoir

- En dessous d'environ 25 % de puissance, le moteur n'a pas assez de force pour démarrer.
- La vitesse maximum est réglable sur la page (60 % par défaut).
- Le train se met en veille après environ 30 secondes sans rouler : appuie sur son bouton vert puis reconnecte-le.
- L'option « Priorité à la manette » empêche les briques d'action posées sur les rails d'arrêter le train.
- Le son perso de la brique violette s'enregistre uniquement avec l'appli officielle LEGO DUPLO.

## Codes des briques d'action (trains 2025)

Le code vient de la **couleur** de la brique, pas de son logo. Une brique imprimée en 3D de la bonne couleur donne donc le même code.

| Code | Brique | Couleur LEGO officielle | Set d'origine | Ce que fait le train |
| --- | --- | --- | --- | --- |
| 1 | Blanc – Ampoule | White | 10425 | Allume les phares, joue un son, pause de 3 s puis repart |
| 21 | Rouge – Stop | Bright Red | 10426 | S'arrête (feux rouges), recule un peu, joue un son puis repart plus vite |
| 37 | Vert – Éclair | Bright Green | 10428 | Recharge : pause de 3 s puis repart |
| 119 | Vert citron – Arbre | Bright Yellowish Green | 10427 | S'arrête et joue un son |
| 191 | Jaune – Clé | Flame Yellowish Orange | 10428 | Réparation : s'arrête et se balance d'avant en arrière |
| 321 | Bleu – Goutte d'eau | Dark Azur | 10428 | Lavage : 5 va-et-vient puis repart |
| 324 | Mauve – Étoile | Medium Lavender | 10427, 10428 | Joue l'action choisie dans l'appli LEGO DUPLO puis repart |
| 353 | Corail – Maison | Vibrant Coral | 10427 | S'arrête et joue un son |
| 402 | Orange – Horloge | Reddish Orange | 10428 | S'arrête et attend (feux rouges et son) |

Codes et réactions relevés par [ha-duplo-train](https://github.com/KostaMadorsky/ha-duplo-train).

## Protocole

La page utilise le Bluetooth Web et le protocole LEGO Wireless Protocol 3.0 (LWP3).
Pour les trains 2025 : moteur sur la prise `0x32`, lumière et klaxon via la prise `0x34`, d'après les travaux de
[stasfeelin/duplo-train](https://github.com/stasfeelin/duplo-train), [codecat](https://codecat.io/projects/lego-train/)
et [ha-duplo-train](https://github.com/KostaMadorsky/ha-duplo-train).

---
LEGO® et DUPLO® sont des marques du groupe LEGO, qui ne soutient pas ce projet.
