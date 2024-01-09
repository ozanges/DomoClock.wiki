Cette page indique les éléments nécessaires au développement de ce dépôt.

# Windows

## pre-requis
- Avoir un appareil [Waveshare RP2040 Touch LCD 1.28](https://www.waveshare.com/wiki/RP2040-Touch-LCD-1.28)
- Installer [Arduino IDE 2.2.1](https://support.arduino.cc/hc/en-us/articles/360019833020-Download-and-install-Arduino-IDE) ou supérieur
- Installer [SquareLine Studio 1.3.4](https://squareline.io/downloads) ou supérieur
- Installer [git 2.43.0](https://www.git-scm.com/downloads) ou supérieur
- Cloner le dépôt `git clone https://github.com/ozanges/DomoClock.git` dans le répertoire votre choix

> [!NOTE]
> SquareLine Studio est en utilisation gratuite pour 30 jours. [Certaines fonctionnalités](https://squareline.io/pricing/licenses) sont ensuite restreintes.

> [!NOTE]
> Préférer cloner le dépôt dans un répertoire à faible profondeur, ex : `d:\dev\<dépôt>`.
>
> Dans la suite de ce wiki le chemin du dépôt en local que vous aurez choisi sera noté `<dépôt>\`.

## Configuration Arduinbo IDE

- Lancer Arduino IDE
- Ouvrir `<dépôt>\src\ui\ui.ino`
- Cliquer sur le menu `File > Preferences...`
- Remplacer la valeur présente dans `Sketchbook location` par `<dépôt>\src`
- Saisir (ou ajouter) la chaine `https://dl.espressif.com/dl/package_esp32_index.json,https://github.com/earlephilhower/arduino-pico/releases/download/global/package_rp2040_index.json` dans le champ `Additionnal boards manager URLs`
- Cliquer sur me menu `Tools > Board > Raspberry Pi Pico/RP2040 > Waveshare RP2040 LCD 1.28`
- Brancher en USB le `Waveshare RP2040 Touch LCD 1.28`
- Sélectionner le port correspondant avec le menu `Tools > Port > COM<XX>`
- Tester en cliquant sur le bouton `Upload`

> [!IMPORTANT]
> Pensez bien à remplacer la valeur du champ `Sketchbook location` !
>
> Si vous revenez à un développement différent sous Arduino IDE, il faudra pensez à remettre à la valeur d'origine et vice-versa.

> [!CAUTION]
> Sous Windows, en développant avec LVGL et TFT_eSPI il peut très vite arriver l'erreur de compilation suivante : `collect2.exe: fatal error: CreateProcess: No such file or directory`. Cela vient de la ligne de commande juste au dessus `[...]/bin/arm-none-eabi-g++" "-LC:[...]` [dépassant les 32k](https://community.nxp.com/t5/MCUXpresso-IDE/Problem-during-linker-phase-quot-collect2-exe-fatal-error/td-p/1586523) caractères. C'est une limitation liée à collect32.exe sous Windows.
>
> Deux solutions de contournement : 
> - développer sous linux et compiler avec `arduino-cli`. Par exemple en utilisant le setup DevContainer ci-dessous. Mais il faudra trouver un moyen de copier le fichier .uf2 sur l'appareil
> - [précompiler](https://wiki.seeedstudio.com/Software-Static-Library/) les librairies LVGL et TFT_eSPI pour diminuer leur empreinte à la compilation. Cela augmentera la vitesse de compilation mais nécéssitera d'executer la manipulation à change mmise à jour, cf [troubleshoot](./Troubleshoot.md#précompilation-des-librairies).

## Configuration de SquareLine Studio

- Lancer SquareLine Studio
- (Optionnel) Cliquer sur `Continue with trial`
- Clicuer sur `Import project`
- Sélectionner `<dépôt>\design\xxx.spj`
- CLiquer sur le visuel qui a été ajouté dans l'onglet `Open`
- Vérifier et corriger si nécessaire :
  - `File > Project settings > Project Export Root` doit correspondre à `<dépôt>\src\`
  - `File > Project settings > UI File Export Path` doit correspondre à `<dépôt>\src\libraries\ui\src`

> [!CAUTION]
> Contrairement à Arduino IDE, SquareLine Studio doit être redémarré et recharger le projet lorsque des modifications sont faites à l'extérieur de SquareLine Studio, par ex : changement de branche git, suppression/ajout de fichiers utilisés dans le logiciel, ...

# DevContainer

## pre-requis

 - Git [2.43.0+](https://www.git-scm.com/downloads)
 - Visual Studio Code [1.85.1+](https://code.visualstudio.com/download)
 - Visual Studio Code extensions : 
   - Remote-SSH [0.107.1+](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh) et/ou WSL [0.81.8](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-wsl)
   - Dev Container [0.329.0+](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)
   - Optionnels :
     - GitLens - Git supercharged [2024.1.604](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens)
     - GitHub Actions [0.26.2](https://marketplace.visualstudio.com/items?itemName=GitHub.vscode-github-actions)
     - Material Icon Theme [4.33.0](https://marketplace.visualstudio.com/items?itemName=PKief.material-icon-theme)

## Execution

 - Ouvrir Visual Studio Code
 - Si `docker` et sur une machine distante, s'y connecter avec l'extension correspondante (Remote-SSH ou WSL)
 - Fenêtre `Terminal` : cloner le dépôt `git clone https://github.com/ozanges/DomoClock.git`
 - `Ctrl + Shift + P > Dev Containers: Rebuild and Reopen in Container`
 - penser à configurer 