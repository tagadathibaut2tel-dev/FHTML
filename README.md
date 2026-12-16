# FHTML

**FHTML** est un langage de programmation destiné à simplifier la création de sites web. Son objectif est de rendre le développement web plus accessible grâce à une syntaxe en français, tout en conservant les possibilités du HTML, du CSS et du JavaScript.
il sert aussi à ce que ma mère comprenne quand je lui explique ce que je fait 

## Présentation

FHTML cherche à réunir plusieurs technologies web dans un seul langage :

- **HTML** 
- **CSS** 
- **JavaScript** 

Le langage utilise des instructions en français et ressemble à du Python dans les grandes lignes.

## Objectifs du projet

- Proposer une syntaxe simple et compréhensible.
- Permettre de créer des pages web sans maîtriser directement HTML, CSS et JavaScript.
- Éviter l'installation de logiciels supplémentaires.
- Fonctionner directement dans un navigateur.
- Permettre une utilisation hors ligne.
- Compiler les fichiers FHTML en fichiers HTML classiques.

## Point négatifs
il ne doit pas être franchement très pratique pour ceux qui parlent pas français

## Fonctionnement prévu

Le fonctionnement repose sur deux éléments :

1. Un fichier `.fhtml` contenant le code source.
2. Un compilateur qui transforme ce code en HTML, CSS et JavaScript.

Le résultat pourra ensuite être ouvert dans un navigateur comme n'importe quelle page web.

## Aperçu de la syntaxe

### Variables

```fhtml
nom = ("Tibo").
age = (23).
```

### Affichage

```fhtml
afficher = ("Bonjour !").
alerte = ("Bienvenue !").
journal = ("Message de test").
```

- `afficher` affiche un message sur la page.
- `alerte` ouvre une fenêtre d'alerte.
- `journal` écrit un message dans la console.

### Conditions

```fhtml
si = (note >= 15)
    afficher = ("c'est bien").
sinon
    afficher = ("c'est moins bien").
fin
```

Les conditions peuvent également utiliser `sinon si`, ainsi que les opérateurs `ET`, `OU` et `NON`.
mais aussi les conditions basiques tels que `<` , `>` , `>=` , `!=` etc ...

### Boucles

```fhtml
répéter = (5)
    afficher = ("Bonjour").
fin
```

```fhtml
tant_que = (Points_de_vie > 0)
    afficher = ("En jeu").
fin
```

```fhtml
nombres = ([1, 2, 3])

pour chaque nombre dans (nombres)
    afficher = (nombre).
fin
```

### Fonctions

```fhtml
fonction dire_bonjour (nom)
    afficher = ("Bonjour " + nom).
fin

saluer("Tibo").
```

### Retourner une valeur

L'instruction `retourner` permet de renvoyer une valeur et de terminer l'exécution de la fonction.

```fhtml
fonction calculer()
    resultat = (10).
    retourner resultat.
fin

nombre = (calculer()).
```

### Sortir des variables 

L'instruction `sortir` permet de rendre accessibles à l'extérieur d'une fonction des variables créées à l'intérieur de celle-ci. 

```fhtml
fonction preparer() 
    score = (100). 
    niveau = (5). 
    pseudo = ("Tibo"). 
 
    sortir = (score, niveau, pseudo). 
fin 
 
preparer(). 
 
afficher = (score). 
afficher = (niveau). 
afficher = (pseudo).
```

Une variable ne peut être sortie qu'une seule fois dans une même fonction. Elle doit également avoir été définie dans cette fonction. 

Si une variable sortie porte le même nom qu'une variable globale existante, sa valeur globale est remplacée. 

### Intégration JavaScript 

FHTML prévoit une intégration hybride de JavaScript : 

- Des commandes simplifiées en français pour les opérations courantes. 

- La possibilité d'écrire directement du JavaScript pour les fonctionnalités plus avancées. 

### Architecture prévue du compilateur 

Le compilateur est conçu autour de plusieurs étapes : 

Lexer : analyse les caractères et reconnaît les instructions. 

- Parser : vérifie la structure et construit une représentation du programme. 

- Analyse sémantique : vérifie les variables, les fonctions et les règles du langage. 

- Génération : produit le HTML, le CSS et le JavaScript. 

- Exportation : génère le fichier HTML final. 

### État du projet 

FHTML est actuellement en phase de développement. 

La syntaxe et l'architecture du langage va peut être changer . Les exemples montré dans ce README sont des exemples de règles définies et peuvent ne pas fonctionner dans le compilateur etant donné que celui ci n'est pas encore fini ( il est en conception .). 

### Technologies qui seront utilisé . 

Le compilateur est prévu pour fonctionner avec : 

- HTML 

- CSS 

- JavaScript natif 

L'objectif est de limiter les dépendances externes afin de faciliter son utilisation sur différents ordinateurs. 

### Licence 

MIT

en gros vous pouvez :

- Utiliser FHTML gratuitement.
- Modifier le code. (créer un fork et l'editer . Bon après c'est un peut le principe de l'open source )
- Créer vôtre propre version.
- Redistribuer vôtre version.
- Utiliser FHTML même dans des projets commerciaux.
 

FHTML — Le développement web en français. 

 
