# FHTML

**FHTML** est un langage de programmation destiné à simplifier la création de sites web. Son objectif est de rendre le développement web plus accessible grâce à une syntaxe en français, tout en conservant les possibilités du HTML, du CSS et du JavaScript.
il sert aussi a ce que ma mère comprenne quand je lui explique ce que je fait 

## Présentation

FHTML cherche à réunir plusieurs technologies web dans un seul langage :

- **HTML** pour structurer les pages.
- **CSS** pour gérer leur apparence.
- **JavaScript** pour ajouter des fonctionnalités et de l'interactivité.

Le langage utilise des instructions en français et s'inspire notamment de Python pour certaines de ses constructions.

## Objectifs du projet

- Proposer une syntaxe simple et compréhensible.
- Permettre de créer des pages web sans maîtriser directement HTML, CSS et JavaScript.
- Éviter l'installation de logiciels supplémentaires.
- Fonctionner directement dans un navigateur.
- Permettre une utilisation hors ligne.
- Compiler les fichiers FHTML en fichiers HTML classiques.

## Fonctionnement prévu

Le fonctionnement repose sur deux éléments :

1. Un fichier `.fhtml` contenant le code source.
2. Un compilateur qui transforme ce code en HTML, CSS et JavaScript.

Le résultat pourra ensuite être ouvert dans un navigateur comme n'importe quelle page web.

## Aperçu de la syntaxe

### Variables

```fhtml
nom = ("Tibo").
age = (15).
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
si = (age >= 15)
    afficher = ("Tu as 15 ans ou plus").
sinon
    afficher = ("Tu as moins de 15 ans").
fin
```

Les conditions peuvent également utiliser `sinon si`, ainsi que les opérateurs `ET`, `OU` et `NON`.

### Boucles

```fhtml
répéter = (5)
    afficher = ("Bonjour").
fin
```

```fhtml
tant_que = (vie > 0)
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
fonction saluer(nom)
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

L'instruction `sort
