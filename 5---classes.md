# Classes

L'ensemble des exercices qui vont suivre sont destinés à parcourir une grande diversités de concepts sur les classes. Ces exercices sont à faire dans l'ordre, et pour chaque exercice, vous repartirez du code réalisé dans l'exercice précédant.


1 - Créez une classe "Carre", prennant en paramètre un élément "côté", représentant la longueur d'un côté en cm.


2 - A la fin de votre fichier, ajouter une condition permettant d'exécuter le code qui sera dans la condition si le fichier de la classe est appelé directement. Afficher "carré" lors de l'exécution du script.

A noté que pour la suite des exercices, vous serez ammené à modifier cette partie afin de tester les fonctionnalités que vous aurez développé.

De même pour la simplification des énnoncés à venir, nous appellerons cette partie du code, la partie "test".


3 - Créez une méthode "perimeter" qui va retourner la valeur du périmètre. Ajouter un attibut "perimeter" qui sera défini lors de l'instanciation de la classe "carre".

Dans la partie "test", créer une instance de "carre" et afficher le périmètre calculé


4 - Créez une méthode "area" qui va retourner l'aire du carré. Ajouter un attribut "area" qui sera défini lors de l'instanciation de la classe "carre". Dans la partie "test", créer une instance de carre et afficher l'aide calculé


5 - Surchargez la méthode de représentation de la classe "Carre" pour afficher la phrase suivante : "Le carré à un côté d'une longueur de Xcm, une aire de Xcm2 et un périmètre de Xcm." grâce à la fonction "print()". Utilisez la fonction "print()" sur votre objet dans la partie "test".


6 - Créez une fonctino "factor", qui va permettre de retourner un carré "x" fois + grand que celui en cours.

Testez la fonctionalité


7 - Créez une fonction permettant d'aditionner 2 carré, de telle manière que la syntaxe suivante "Carre(2) + Carre(3)" donne une résultat de "Carre(5)"

Testez la fonctionnalité


8 - Refaire la même chose que pour l'exercice n°7, mais avec une soustraction


9 - Créer une fonction qui permet de retourner un entier lors de l'utilisation de la fonction "int(Carre(2))", de telle sorte que la longueur du côté soit retournée (dans notre cas "2")


10 - Surchargez la méthode permettant de réaliser l'opération suivante : "Carre(2) < Carre(3)", et qui retourne True ou False en se basant sur la longueur des côtés de chaque carré. Testez l'opérateur


11 - Recommencer pour tous les opérateurs suivants :

- ">"
- "<="
- ">="
- "=="
- "!="
Pour chacune de ces fonctions, testez les opérateurs


12 - Créer un attribut de classe "count" qui sera incrémenté à chaque instanciation de la classe "Carre". Dans la partie test, créer un objet "a" de la classe "Carre", afficher "count". Créer un deuxième objet "b" de la classe "Carre". Afficher "count" de l'objet "a".


# Tests unitaires

Pour cette partie, copiez / collez votre fichier exo_12.py et rennomez le "carre.py".


1 - Créez un fichier et une classe "CarreTest" qui contiendra nos tests unitaires. L'ensemble des exercices sera à faire dans ce fichier


2 - Testez les fonctions perimeter(), area() et factor().


3 - Testez les fonctions "+", "-", "int()", "<", "<=", ">", ">=", "==", "!="


4 - Executez l'ensemble des tests unitaires