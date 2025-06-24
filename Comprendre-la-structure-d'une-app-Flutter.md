
# Explication de l’arborescence de fichiers

Un projet flutter contient différents dossiers qui remplissent chacun un rôle précis.

- `build` contient tout les binaires produit par la commande `flutter build <platform>`
- `macos`, `linux`, `windows`, sont les dossiers spécifiques au plateformes, ils contiennent généralement les éléments de configuration nécessaire pour compiler vers ces plateformes
- `assets` contient les images/polices d'écriture qui vont être réutilisées dans le code de l'application, on y retrouve généralement le logo de l'app, où la police d'écriture de l'interface utilisateur
- `lib` contient tout le code que nous avons rédigé durant ce projet, c'est la que vous retrouverez toutes les classes et vues de l'application
- `pubspec.yaml` est le fichier qui contient toutes les dépendances du projets, notamment les différents packages qui ont pu être utilisés durant celui-ci

    >> Les autres fichiers ici n’ont que très peu d’importance dans la compréhension du projet et ne sont que des éléments de configuration nécessaire à un projet flutter

# Structure d’une application Flutter

**Sauf indication contraire, tout les fichiers cités ici sont dans le dossier `lib` du projet**

- Une application flutter fonctionne de la manière suivante
    - Plusieurs pages, dites « vues » qui représentent le contenu affiché à l’écran
    - Du code métier qui est appelé par les vues pour traiter et transmettre la donnée au vues citées précédemment
- Il existe un point d’entrée qui ici est le fichier `main.dart` et qui contient la première page affichée à l'écran lorsque vous lancez l'application

**Afin de comprendre le code qui sert à l'affichage des pages, je vous recommande d'avoir lu le guide du langage Dart, qui explique brièvement les concepts de base du langage, même si celui-ci ressemble énormément à Java ou C**

## Structure d’une de nos Page 

Une page flutter est toujours écrite sous forme de classe, généralement de la manière suivante

```dart
import 'package:flutter/material.dart';

class MyApp extends StatelessWidget {
  const MyApp({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Welcome to Flutter',
      home: Scaffold(
        appBar: AppBar(
          title: const Text('Welcome to Flutter'),
        ),
        body: const Center(
          child: Text('Hello World'),
        ),
      ),
    );
  }
}
```

- Ici `MyApp` sera le nom de notre page lorsqu’on aura besoin de l’appeler dans d’autres parties de l’applications
- `StatelessWidget` est la classe mère de notre classe et indique la manière dont notre page gère les évènement. 

    Ici `StatelessWidget` indique que celle-ci est statique, elle ne réagis donc pas au changement qui peuvent être opérés au niveau du modèle et sont obligés d'être totalement "reconstruits" si un changement doit être opéré sur la page

    Pour rendre une page dynamique on utilise la classe mère `StatefulWidget` et on écrit le code suivant

```dart
class MyApp extends StatefulWidget {
  const MyApp({Key? key}) : super(key: key);

  @override
  State<MyApp> createState() => _MyAppState();
}

class _MyAppState extends State<MyApp> {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Welcome to Flutter',
      home: Scaffold(
        appBar: AppBar(
          title: const Text('Welcome to Flutter'),
        ),
        body: const Center(
          child: Text('Hello World'),
        ),
      ),
    );
  }
}
```

- `Widget build(BuildContext context){}` est de loin la fonction la plus importante ici, il s'agit de la fonction qui «dessine» ce qui va être affiché à l'écran, et qui sera appelée par le moteur de rendu de Flutter. C'est donc ici que vous retrouverez tout le contenu affiché à l'écran
    - Flutter utilise un paradigme déclaratif, dans lequel vous décrivez ce qui est affiché à l’écran en fonction des données du modèle, et derrière, Flutter s’occupe de tout dessiner à l’écran.
    - Vous trouverez dans cette fonction alors un Arbre de Widgets (éléments d’interface graphique) qui décrirons ce que vous voyez à l’écran
    - Voici un exemple d’un arbre de widget

```dart
MaterialApp( // MaterialApp est un Wrapper qui joue le rôle de Page à l'écran
  home : Scaffold( // Un Scaffold représente la base d'une page pour pouvoir afficher plusieurs widgets à l'écran
      body : Text("Hello World") // Text lui permet d'afficher du texte sur la page en question
  )
)
```

Voici les Widgets que nous avons le plus utilisés durant ce projet

- `Text("")` → Affiche du texte sur la page en question
- `ElevatedButton(onPressed : (){}, child : …)` → Affiche un bouton à l'écran avec ce qui est contenu à l'intérieur de son enfant, exécute la fonction passée à `onPressed` lorsqu’on appuie dessus
- `IconButton(onPressed:(){}, icon : Icon())` → Affiche un bouton à l’écran avec l'icône passée à `icon` et exécute la fonction passée à onPressed lorsqu'on appuie dessus,
- `Container(child : `…`)`→ Affiche un conteneur qui contient le widget passé à `child` peut être stylisé pour afficher un élément spécifique à l'écran
- `Column(children :[])`, Affiche la liste de widgets passé à `children` verticalement, de haut en bas
- `Row(children : [])`, Affiche la liste de widgets passé à children horizontalement, de gauche à droite
- `Padding(padding : EdgeInsets.all(20), child: ...)` → Affiche un espace autour du widget passé à `child` en fonction de la valeur passé à `padding`
- `ListView.builder` → Widget permettant d'afficher une liste de Widget selon une direction précise en fonction d'une liste d'éléments passée en paramètre. Possède un paramètre ItemBuilder qui décrit la fonction qui sera appelée pour « dessiner » le widget lié à l'élément courant de la liste
- `Expanded(child …)` : → Widget prenant un enfant et qui va prendre toute la place disponible sur la page pour l'afficher
- `Card(child : ...)` → Permet d'afficher un sorte de carré au bords arrondis et avec une ombre pour y afficher des informations à l'intérieur
- `Spacer()` → Affiche un espace flexible entre 2 autre widgets dans une `Row()` ou `Column()`
- `Dialog(child : ..)` → Affiche une boîte de dialogue modale au dessus de l'interface principale, généralement utilisée pour afficher un message d'erreur et utilisée avec la fonction `showDialog()`

    