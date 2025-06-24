# Commment compiler le tout

# Préparer l’environnement de développement

Afin de compiler l’application, vous aurez besoin des dépendances suivantes

- SDK Flutter
- (MacOS Uniquement) Xcode + Homebrew
- (Windows Uniquement) Visual Studio BuildTools et Chaine de développement de Bureau C++
- (Windows Uniquement) Visual Studio Code
- (Linux uniquement) Librairie de développement… : curl, unzip, xz-utils, zip, libglu1-mesa, clang, cmake, ninja-build, pkg-config, libgtk-3-dev, libstdc++-12-dev,
- Git 

## Installation des Dépendances 

### Sur Windows

- Si Git n’est pas installé, installez-le via l’adresse suivante : [Git for Windows](https://gitforwindows.org)
- Une fois git d’installé, téléchargez les outils de développements Visual Studio via l’adresse suivante : [Outil de développement Visual Studio](https://visualstudio.microsoft.com/fr/visual-cpp-build-tools/)
    - Une fois le fichier téléchargé, ouvrez l’installateur et un fois que celui-ci est correctement lancé, sélectionnez l’option suivante 

![Capture d’écran 2025-06-14 à 11.26.18.png](https://res.craft.do/user/full/619321b9-0ece-5e18-d63b-961d9f378f24/doc/466477CD-1A11-44C3-B305-CFFDD76AC968/707b46b8-e4c0-c960-b75a-8936bb9431d2/LhzlymuFxIEUdYtSViy8Zced3VVx7rlV1OuxC5dHqkQz/Capture%20decran%202025-06-14%20a%2011.26.18.png)

        Sélectionnez l’option : Développement Desktop en C++

    - Assurez vous que les éléments suivants sont bien sélectionnés (à droite de l’écran)
        - MSVC v142/v143
        - Windows 10 SDK ou Windows 11 SDK 
        - Ninja s’il apparait
- Une fois les Outils de Build installés, téléchargez et installez VSCode à l’adresse suivante : [Download Visual Studio Code](https://code.visualstudio.com/download)

Maintenant, vous avez tout installé, vous pouvez donc passer à l’installation du SDK Flutter

### Sur MacOS

- Si vous n’avez pas Homebrew d’installé (Gestionnaire de paquet sur MacOS), installez-le à à l’aide de la commande suivante : 

```dart
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

    Vous pouvez retrouver cette commande à l’adresse suivante : [brew.sh](https://brew.sh)

- Si vous avez un Mac à puce M, (Vous pouvez vérifier cela dans à propos de ce Mac), tapez la commande suivante

```dart
sudo softwareupdate --install-rosetta --agree-to-license 
```

- Une fois Homebrew d’installé, téléchargez Xcode, à travers l’App Store
    - Ouvrez l’app store
    - Ensuite recherchez « xcode » dans la barre de recherche », et sélectionnez le résultat suivant

![Capture d’écran 2025-06-24 à 15.42.16.png](https://res.craft.do/user/full/619321b9-0ece-5e18-d63b-961d9f378f24/doc/466477CD-1A11-44C3-B305-CFFDD76AC968/174C1BA8-8B19-4C2F-88D3-0F35C0701ECE_2/nMF8wNvkajy3sOK8njPCSFbGtggOxb1yxzIRgBLRbFUz/Capture%20decran%202025-06-24%20a%2015.42.16.png)

    - Une fois qu’Xcode est téléchargé, ouvrez le et ne sélectionnez que la plateforme MacOS pour le développement, et appuyez sur suivant
    - Laissez le logiciel installer les éléments nécessaire à son bon fonctionnement

Une fois cette étape terminée, vous pouvez passer à l’installation du SDK Flutter

### Sur Linux

- Afin de pouvoir compiler et développer des applications desktop sur Linux il faut installer les librairies suivantes
    - curl, unzip, xz-utils, zip, libglu1-mesa, clang, cmake, ninja-build, pkg-config, libgtk-3-dev, libstdc++-12-dev,

Voici la commande à taper sur votre terminal

- Pour les distributions basées sur Debian :

```dart
sudo apt update
sudo apt install -y curl unzip xz-utils zip libglu1-mesa clang cmake ninja-build pkg-config libgtk-3-dev libstdc++-12-dev
```

- Pour les distributions basées sur Arch

```dart
sudo pacman -Syu --noconfirm
sudo pacman -S --noconfirm curl unzip xz zip glu clang cmake ninja pkgconf gtk3 libstdc++5
```

- Pour les distributions basées sur OpenSuse

```dart
sudo zypper refresh
sudo zypper install -y curl unzip xz zip Mesa-libGLU1 clang cmake ninja pkg-config gtk3-devel libstdc++6-devel-gcc12
```

Une fois toutes ces dépendances d’installées, vous pouvez installer le SDK Flutter

## Installer le SDK Flutter

### Sur Windows

- Afin de simplifier l’installation, nous allons utiliser la méthode d’installation via Visual Studio Code, Voici les étapes à suivre 
- Tout d’abord, ouvrez VSCode, et téléchargez l’extension Flutter

![Image.png](https://res.craft.do/user/full/619321b9-0ece-5e18-d63b-961d9f378f24/doc/466477CD-1A11-44C3-B305-CFFDD76AC968/a94f7a16-eaed-3385-ef55-cb489f4c96f7/cdz0l1UUQyUJMK7H8Jzd3vMONl9tk3cCMRjRUSUNpW4z/Image.png)

- Une fois l’extension installée, tapez dans la « Command Palette » `flutter` (Raccourci pour faire apparaître la Commande Palette → `Control` + `Shift` + `P`)
- Sélectionnez ensuite l’option **« Flutter : New Project »**

![Image.png](https://res.craft.do/user/full/619321b9-0ece-5e18-d63b-961d9f378f24/doc/466477CD-1A11-44C3-B305-CFFDD76AC968/6838fe5d-b237-aa6b-e791-363bb3a40ad8/Pd1BdF2EsU3z8YuoN7FgX2Llj7ZCxRu71wvmbDmcOrYz/Image.png)

- Vous obtiendrez l’erreur suivante (en bas à droite de la fenêtre)

![Image.png](https://res.craft.do/user/full/619321b9-0ece-5e18-d63b-961d9f378f24/doc/466477CD-1A11-44C3-B305-CFFDD76AC968/a795a6bd-685f-29a3-7db5-993539d885aa/OehTlu25xOYwqxwlMmaeEBHFQOIHy991OouSIua6OS8z/Image.png)

- Sélectionnez l’option Download SDK
- Puis sélectionnez un dossier ou mettre le SDK Flutter

        >>> Je recommande de le mettre dans votre home pour ne pas créer de soucis, et de nommer le dossier `flutterSDK` (Ne surtout pas mettre d’espaces dans le nom du dossier)

    - L’extension va se mettre à télécharger le SDK Flutter (2Go environ) et l’installer
- Une fois l’installation terminée vous avez le message suivant : «  Do you want to add the Flutter SDK to PATH so it's accessible in external terminals? »

    Sélectionnez l’option « **Add SDK to PATH** »

- Maintenant, une fois la configuration terminée, avec le message « The Flutter SDK was Added to your PATH », fermez vscode et tout terminal PowerShell.
- Réouvrez ensuite un terminal PowerShell et tapez la commande `flutter doctor`

    Il s’agit d’une commande qui vérifie votre installation du SDK Flutter et s’assure que tout à été correctement installé

- Vous devriez avoir + ou - le résultat suivant

![Image.png](https://res.craft.do/user/full/619321b9-0ece-5e18-d63b-961d9f378f24/doc/466477CD-1A11-44C3-B305-CFFDD76AC968/594464df-7a87-694c-f757-9844bb609522/PAraj2BbOjrr0wyMBFqRf6nSbrlBbjqnGX684CygdgEz/Image.png)

Les éléments qui ne doivent pas être avec un **X** sont les suivants

- **Flutter** 
- **Windows Version**
- **Visual Studio - develop Windows apps**
- **VSCode**
- **Network 

Maintenant, vous pouvez cloner le GIT du projet et l’ouvrir dans vscode

### Sur MacOS 

- Afin d’installer MacOS, il suffit de taper la commande suivante : 

```dart
brew install --cask flutter
```

- Afin de vous assurer que tout est bien installé, tapez la commande suivante

```dart
flutter doctor
```

Assurez vous que les éléments suivants n’ont pas de **X**

- Flutter
- Xcode - develop for iOS and macOS
- Network resources

Voilà, vous êtes prêts à utiliser Flutter et à cloner le Repo Git pour compiler le projet

### Sur Linux 

- Afin d’installer le SDK flutter sur une distribution GNU/Linux, vous devez taper la commande suivante en fonction de votre distribution
- Pour les distributions basées sur Debian

```dart
sudo snap install flutter --classic
```

- Pour les distributions basées sur Arch

```dart
sudo pacman -S flutter
```

- Une fois cette étape passée, tapez la commande suivante pour vous assurer de la bonne installation du SDK Flutter

```dart
flutter doctor 
```
Les éléments suivants ne devrait pas avoir de **X**

- Flutter
- Linux toolchain - develop for Linux desktop
- Network resources 

Si tout est bon pour vous, vous pouvez désormais passer à la compilation du projet

## Compiler le programme

- Tout d’abord, clonez le dépôt git à l’aide de la commande suivante

```shell
git clone "http://github.com/tkdev1755/mobinsa"
```

- Une fois le dépot cloné, allez dans le dossier racine du projet

```shell
cd mobinsa ; # Ou le nom du dossier racine qui contient le projet
```

- Ensuite, vous pouvez directement taper la commande suivante en fonction de votre plateforme

```shell
# Pour compiler sur macos
flutter build macos
# Résultat dans le dossier suivant -> build/macos/Build/Products/Release/mobinsa.app

# Pour compiler sur windows
flutter build windows
# Résultat dans le dossier suivant -> build\windows\x64\runner\Release\mobinsa.exe

# Pour compiler sur GNU/Linux
flutter build linux
# Résultat dans le dossier suivant ->  build/linux/x64/release/bundle/mobinsa
```

- Il est a noter que pour Windows&Linux, il faut prendre le dossier entier pour pouvoir faire fonctionner le binaire

    C’est à dire que le contenu complet de 

    `build/linux/x64/release/bundle` ou 

    `build\windows\x64\runner\Release`

    Doit être copié avec le binaire généré pour qu’il puisse fonctionner correctement

