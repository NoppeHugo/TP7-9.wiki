## Table des matières
- [Introduction](#introduction)
- [TP7 : Spécifications et implémentation](#tp7--spécifications-et-implémentation)
  - [Commentaires sur l'implémentation](#commentaires-sur-limplémentation)
  - [Spécifications](#spécifications)
  - [Lien vers le code](#lien-vers-le-code)
  - [Vidéo de démonstration](#vidéo-de-démonstration)
- [TP9 : Validation](#tp9--validation)
  - [Valeurs de test](#valeurs-de-test)
  - [Classe de tests unitaires](#classe-de-tests-unitaires)
  - [Code coverage](#code-coverage)
  - [Vidéo d'exécution des tests](#vidéo-dexécution-des-tests)
- [Conclusion](#conclusion)

---

## Introduction

Dans le cadre de ces travaux pratiques :
1. Le **TP7** portait sur la spécification et l'implémentation de la classe `Fraction` :
   - Spécifier les méthodes de la classe.
   - Implémenter les méthodes conformément aux spécifications.
   - Comprendre et démontrer les concepts de la POO (héritage, encapsulation, surcharge) ainsi que la gestion des erreurs avec des exceptions.

2. Le **TP9** portait sur la validation de la classe `Fraction` :
   - Écriture de tests unitaires couvrant les fonctionnalités principales.
   - Vérification de la couverture de code à l'aide d'outils.
   - Analyse des résultats pour prouver que les tests sont suffisants.

---

## TP7 : Spécifications et implémentation

### Commentaires sur l'implémentation

- La classe `Fraction` implémente les fonctionnalités standards liées aux fractions mathématiques : addition, soustraction, multiplication, division, conversion en nombre mixte, etc.
- Les fractions sont automatiquement réduites à leur forme la plus simple grâce à la méthode `_reduce()`.
- Les exceptions sont correctement gérées : 
  - Une `ValueError` est levée si le dénominateur est 0.
  - Une `ZeroDivisionError` est levée lors de la division par une fraction égale à zéro.
- L'encapsulation des données est respectée avec des propriétés pour le numérateur et le dénominateur.

---

### Spécifications

Les principales spécifications de la classe `Fraction` incluent :
- **Initialisation** : La classe accepte un numérateur et un dénominateur non nul, et réduit automatiquement la fraction.
- **Opérations arithmétiques** : Addition, soustraction, multiplication, et division de fractions.
- **Conversion** : Conversion en chaîne de caractères et en nombre mixte.
- **Propriétés** : Vérification si une fraction est un entier, une fraction propre, ou une unité.
- **Validation** : Méthode pour vérifier si deux fractions sont adjacentes (différence d'une unité).

---

### Lien vers le code

- **Classe spécifiée et implémentée** : [fractions.py](./fractions.py)

---

### Vidéo de démonstration

Voici une démonstration en vidéo expliquant les spécifications et l'implémentation, ainsi que le fonctionnement de la classe `Fraction` :
- [Lien vers la vidéo](#) (à insérer)

---

## TP9 : Validation

### Valeurs de test

Les valeurs de test identifiées pour chaque méthode sont résumées dans ce tableau :

| Méthode              | Cas de test                                                                                          |
|----------------------|------------------------------------------------------------------------------------------------------|
| `__init__`           | Fraction simple (3/4), négative (-2/4), dénominateur zéro (1/0), simplification automatique (6/8).   |
| `__str__`            | Conversion de fractions (3/4, -2/4, 0/1).                                                           |
| `as_mixed_number`    | Conversion en nombre mixte (7/3, -7/3, 6/3).                                                        |
| `__add__`            | Addition de fractions simples (1/2 + 1/3, 1/4 + -1/4).                                              |
| `__eq__`             | Égalité entre fractions équivalentes (2/3 == 4/6) et différentes (2/3 != 3/4).                       |
| `is_integer`         | Fractions entières (4/2) et non entières (3/2).                                                     |
| `is_proper`          | Fractions propres (1/2) et impropres (3/2).                                                         |
| `is_adjacent_to`     | Fractions adjacentes (1/2 et 1/3) et non adjacentes (1/2 et 2/3).                                    |

---

### Classe de tests unitaires

La validation de la classe `Fraction` repose sur les tests unitaires suivants :  
[Voir le fichier `test_fractions.py`](./test_fractions.py)

---

### Code coverage

La couverture de code a été calculée à l'aide de PyCharm Professional. Le résultat indique une couverture de **100 %** pour les méthodes implémentées.  
Voici une analyse des résultats :  
- Toutes les branches critiques (chemins d'exécution) ont été testées.  
- Les exceptions (`ValueError`, `ZeroDivisionError`) ont été correctement déclenchées et validées.  

---

### Vidéo d'exécution des tests

Une vidéo montrant l'exécution des tests unitaires est disponible ici :  
- [Lien vers la vidéo](#) (à insérer)

---

## Conclusion

Le travail réalisé dans le cadre des TP7 et TP9 démontre :
- Une implémentation correcte et conforme aux spécifications.
- Une validation robuste grâce aux tests unitaires.
- Une compréhension approfondie des concepts de programmation orientée objet et de gestion des erreurs.
