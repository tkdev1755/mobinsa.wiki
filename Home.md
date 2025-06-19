# Ébauche de documentation
Ce document vise à expliquer le fonctionnement de l’application

# Accès à la documentation
Pour retrouver toute la documentation qui informe l'utilisateur, via la notice utilisateur, ou l'administrateur, via la notice administrateur, [veuillez cliquer ici](https://docs.craft.do/editor/d/619321b9-0ece-5e18-d63b-961d9f378f24/466477CD-1A11-44C3-B305-CFFDD76AC968?s=Sd786BJkohaaHZJPLkCkDDN33sE2F8GjFgZTFhk63Dof)

# Fichiers importants
> Tout les fichiers cités ici sont dans le dossier lib à la racine du projet

* main.dart : permet de lancer l'application

* model/Choice.dart : contient la classe et les méthodes des objets associés aux choix des candidats
* model/School.dart : contient la classe et les méthodes des objets associés aux écoles tirées de l'excel des écoles
* model/Student.dart : contient la classe et les méthodes des objets associés aux élèves tirées de l'excel des élèves
* model/Stats.dart : contient la classe et les méthodes de Stats qui est un objet créer dans l'objectif de réaliser la preview
* model/parser : contient la classe et les méthodes de parser, un objet permettant de parser les excels d'entrées et de réaliser les excels de sorties


Les fichiers dans le dossier view n'introduisent que des éléments d'affichage et font appels aux fonctions des fichiers cités plus haut

# Fonctionnement de l’application
## Au démarrage
Un fichier éxecutable sera fourni à l'utilisateur qui n'aura plus que à cliquer dessus puis se laisser guider par l'application et [la notice utilisateur](https://docs.craft.do/editor/d/619321b9-0ece-5e18-d63b-961d9f378f24/466477CD-1A11-44C3-B305-CFFDD76AC968/b/E2C7E607-37AE-480D-8C1E-7F5DC4492A96/Notice-Utilisateur?s=Sd786BJkohaaHZJPLkCkDDN33sE2F8GjFgZTFhk63Dof).
Si, l'utilisateur se révèle être un administrateur qui a besoin au code alors il le trouvera via cette repository publique. Pour comprendre, analyser et modifier le code et sutout comprendre les modifications qui seront alors apportées à l'éxecutalbe Mob'INSA, il est important de se munir de [la notice contributeur](https://docs.craft.do/editor/d/619321b9-0ece-5e18-d63b-961d9f378f24/466477CD-1A11-44C3-B305-CFFDD76AC968/b/0DD4A62E-5A93-4B95-9562-370E4FF1974D/Notice-Contributeur?s=Sd786BJkohaaHZJPLkCkDDN33sE2F8GjFgZTFhk63Dof)

## A l'arrêt

Pour arrêter l'application Mb'INSA, rien de plus simple, il faut d'abord exporter les résultats ainsi obtenus avec le bouton "exporter" qui va alors créer un fichier Excel avec plusieurs pages (un récapitulatif général, un récapitulatf pour les étudiants ayant un voeu accepté et un récapitulatif pour les étudiants n'ayant aucune propositions). Après cela, pour terminer, on peut fermer l'application de manière classique et voilà, l'utilisation de Mob'INSA est fini pour le jury en cours.






## A l'arrêt
