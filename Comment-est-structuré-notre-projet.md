

# Arborescence de fichiers

- main.dart : permet de lancer l'application
- model/Choice.dart : contient la classe et les méthodes des objets associés aux choix des candidats
- model/School.dart : contient la classe et les méthodes des objets associés aux écoles tirées de l'excel des écoles
- model/Student.dart : contient la classe et les méthodes des objets associés aux élèves tirées de l'excel des élèves
- model/Stats.dart : contient la classe et les méthodes de Stats qui est un objet créé dans l'objectif de réaliser la preview
- model/parser : contient la classe et les méthodes de parser, un objet permettant de parser les fichiers Excels d'entrées et de réaliser les excels de sorties
- `view/displayApplicants.dart` : Contient le code de la page affichant la liste des étudiants et leurs voeux
- `view/assemblyPreview.dart` : Contient le code de la page affichant la "première passe" de l'attribution des voeux, contient également le code logique derrière cette première attribution

# Comment le tout est architecturé

- L’application garde la même architecture pour toutes ses pages lorsqu’il s’agit de représenter les données qui nous sont données. Nous avons une Liste d’étudiants ainsi qu’une Liste d’écoles, où la liste d’étudiants contient plusieurs étudiants qui eux même ont un attribut contenant leur voeux. 
- Toutes les pages de l’applications se basent sur ces deux listes pour afficher les informations à l’écran et la majorité des méthodes ont été pensée avec ce couple de liste en tête.



## Questions fréquentes

- **Mon Excel de départ représentant les écoles à été modifié, je veux adapter le logiciel en conséquence, où aller ?**

    Vous devez aller dans le fichier `model/parser.dart` et dans la classe `SheetParser` modifier la méthode `parseSchools`

- **Mon Excel de départ représentant les étudiants à été modifié, je veux adapter le logiciel en conséquence, où aller ?**

    Vous devez aller dans le fichier `model/parser.dart` et dans la classe `SheetParser` modifier la méthode `extractStudents`

- **J'ai ajouté une nouvelle caractéristiques aux étudiants et j'aimerai que celle-ci apparaisse dans le logiciel, comment faire ?**

    Vous devez aller dans le fichier `model/Student.dart` et modifier la classe `Student` pour ajouter l'attribut, ou la méthode qui vous intéresse. Une fois cette modification ajoutée, vous pouvez aller dans `view/displayApplicants` pour ajouter l'information sous forme de Texte ou d'infographie dans la fonction `build` de la classe `_DisplayApplicantsState`

- **J'ai ajouté une nouvelle caractéristiques aux écoles et j'aimerai que celle-ci apparaisse dans le logiciel, comment faire ?**

    Vous devez aller dans le fichier `model/Schools.dart` et modifier la classe `Schools` pour ajouter l'attribut, ou la méthode qui vous intéresse. Une fois cette modification ajoutée, vous pouvez aller dans `view/displayApplicants` pour ajouter l'information sous forme de Texte ou d'infographie dans la fonction `build` de la classe `_DisplayApplicantsState`

- **Je souhaiterais changer l'apparence de l**’**Excel Exporté, comment faire ?** 

    Vous devez aller dans le fichier `model/parser.dart` et modifier la méthode `exportResult` de la classe `SheetParser` 

- **Je souhaiterai modifier l’apparence visuelle de la page contenant tout les étudiants et leurs voeux, comment faire  ?**

    Vous devez aller dans le fichier `view/displayApplicants.dart` et modifier la méthode `build()` de la classe `_DisplayApplicantState` 

- **Je souhaiterai modifier l'apparence visuelle de la page d'accueil**
- Vous devez aller dans le fichier `main.dart` et modifier la méthode `build()` de la classe `_MyAppState` 