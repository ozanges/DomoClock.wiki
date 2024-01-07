# Erreur de compilation

## Collect32.exe

Message d'erreur à la comilation : `collect2.exe: fatal error: CreateProcess: No such file or directory`

Cela vient de la ligne de commande juste au dessus dans les logs de compilation Arduino IDE `[...]/bin/arm-none-eabi-g++" "-LC:[...]` [dépassant les 32k](https://community.nxp.com/t5/MCUXpresso-IDE/Problem-during-linker-phase-quot-collect2-exe-fatal-error/td-p/1586523) caractères. C'est une limitation liée à collect32.exe sous Windows.

### Précompilation des librairies 
#### LVGL

Source : https://wiki.seeedstudio.com/Software-Static-Library/

Dans Arduino IDE
- Cocher les cases `File > Preferences... > Show verbose output duing` : `compile` et `upload`.
- Ouvrir le fichier `<dépôt>\src\libraries\lvgl\library.properties`
  - Ajouter `dot_a_linkage=true`
- Compiler le sketch avec l'erreur ou créer un sketch vide avec l'include `#include <lvgl.h>` (pensez à bien référencer le bon répertoire de librairie dans `File > Preferences... > Sketchbook location`, cf. [Setup](./Setup.md))
- Rechercher dans les logs de compilation Arduino IDE le terme `-mcpu` et noter la valeur correspondante, ici `cortex-m0plus`
  - Ouvrir le répertoire `<dépôt>\src\libraries\lvgl\src`
    - créer le répertoire `cortex-m0plus` pour avoir `<dépôt>\src\libraries\lvgl\src\cortex-m0plus`
- Rechercher dans les logs de compilation Arduino IDE le terme `.ino.elf`
  - Ouvrir le répertoire temporaire correspondant au fichier, par exemple `C:\Users\diony\AppData\Local\Temp\arduino\sketches\A328A3646BE0C19665C06187D4C497C8/`
    - Naviguer vers `<temp folder>\libraries\lvgl`
    - Copier le fichier `<temp folder>\libraries\lvgl\lvgl.a` vers `<dépôt>\src\libraries\lvgl\src\cortex-m0plus`
    - Dans `<dépôt>\src\libraries\lvgl\src\cortex-m0plus`, renomer le fichier `lvgl.a` par `liblvgl.a`
- Ouvrir le fichier `<dépôt>\src\libraries\lvgl\library.properties`
  - Supprimer `dot_a_linkage=true`
  - Ajouter `precompiled=true` et `ldflags=-llvgl`
  - Supprimer tous les fichier *.c du répertoire `<dépôt>\src\libraries\lvgl\src`
    - Rechercher avec [Everything](https://www.voidtools.com/downloads/) la valeur suivante `"<dépôt>\src\libraries\lvgl\src" *.c`
    - Supprimer tous les résultats de la recherche
- Recompiler le sketch, l'erreur disparait et la compilation est plus rapide.
- Renouveler l'opération pour les autres librairies, si nécessaire.


  
