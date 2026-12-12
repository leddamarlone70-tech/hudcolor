# HUD Color (Fabric, Minecraft 1.21.11)

Mod client qui permet de changer la couleur du HUD avec un panneau de réglages.

## Ce que tu peux colorier
Hotbar, cœurs, faim, armure, bulles d'air, barre d'XP, viseur, inventaire et conteneurs, menus et boutons, texte blanc.
Chaque élément a son interrupteur et son sélecteur de couleur, plus une couleur globale pour tout changer d'un coup.

## Installation (jeu)
Dans le dossier `mods` de ton profil CurseForge, il faut :
1. Fabric Loader + **Fabric API** (1.21.11)
2. **Cloth Config** (Fabric, 1.21.11)
3. **Mod Menu** (pour ouvrir les réglages)
4. Le jar `hudcolor-1.0.0.jar`

Réglages : menu principal ou pause → **Mods** → **HUD Color** → bouton de configuration.
La config est aussi dans `config/hudcolor.json`.

## Compiler le jar
### Sans rien installer (GitHub), le plus simple
Mets ce dossier dans un dépôt GitHub. Le workflow `.github/workflows/build.yml`
compile le mod à chaque push : onglet **Actions** → dernier run → artefact `hudcolor-jar`
(dans le zip, prends `hudcolor-1.0.0.jar`, pas le `-sources.jar`).

### En local
Il faut Java 21 et Gradle 9.5.1 (ou plus récent) :

    gradle build

Le jar est dans `build/libs/`.

## Notes
- La couleur est une **teinte** : elle multiplie la texture. Les zones noires restent noires,
  les zones claires prennent la couleur choisie.
- Seules les couleurs blanches sont recolorées, donc le texte rouge, les dégâts, etc. gardent leur couleur.
- Ce projet n'a pas pu être compilé ni testé avant livraison. Si le build ou le jeu
  plante, envoie le message d'erreur (ou `logs/latest.log`) pour qu'on corrige.
