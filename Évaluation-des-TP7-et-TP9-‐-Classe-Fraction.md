## Introduction

Dans ces travaux pratiques :
1. Le **TP7** m'a permis de spécifier et d'implémenter une classe `Fraction` :
   - J'ai défini les méthodes principales de la classe.
   - J'ai implémenté ces méthodes en respectant les spécifications.
   - J'ai mis en pratique les concepts de la programmation orientée objet (POO), comme l'héritage, l'encapsulation et la surcharge, ainsi que la gestion des erreurs via des exceptions.

2. Le **TP9** m'a conduit à valider la classe `Fraction` :
   - J'ai écrit des tests unitaires couvrant l'ensemble des fonctionnalités.
   - J'ai vérifié la couverture de code grâce à des outils spécifiques.
   - J'ai analysé les résultats pour m'assurer de la robustesse des tests.

---

## TP7 : Spécifications et implémentation

### Commentaires sur l'implémentation

J'ai conçu la classe `Fraction` pour qu'elle respecte les principes de la POO. Voici quelques points clés :  
- La classe prend en charge les opérations standards sur les fractions : addition, soustraction, multiplication, division, conversion en nombre mixte, etc.
- Les fractions sont réduites automatiquement à leur forme simplifiée grâce à la méthode `_reduce()`.
- J'ai intégré une gestion d'erreurs efficace :
  - Une `ValueError` est levée si le dénominateur est égal à zéro.
  - Une `ZeroDivisionError` est levée lors d'une tentative de division par une fraction égale à zéro.
- Les données sont encapsulées à l'aide de propriétés pour garantir l'intégrité des objets.

---

### Spécifications

Voici les principales fonctionnalités que j'ai spécifiées pour la classe `Fraction` :
- **Initialisation** : Permet de créer une fraction avec un numérateur et un dénominateur, tout en simplifiant la fraction.
- **Opérations arithmétiques** : Addition, soustraction, multiplication et division entre fractions.
- **Conversion** : Conversion des fractions en chaînes de caractères ou en nombres mixtes.
- **Propriétés** : Détection si une fraction est un entier, une fraction propre ou une unité.
- **Validation** : Vérification si deux fractions sont adjacentes (différence d'une unité).

---

### Vidéo de démonstration


---

## TP9 : Validation

### Valeurs de test

Voici les valeurs de test que j'ai utilisées pour valider chaque méthode :

### Tableau des tests

| **Test**                     | **Valeur(s) d'entrée**          | **Résultat attendu**                     |
|-------------------------------|----------------------------------|------------------------------------------|
| **Initialisation**            | `Fraction(3, 4)`               | `"3/4"`                                  |
|                               | `Fraction(6, 8)`               | `"3/4"`                                  |
|                               | `Fraction(-2, 4)`              | `"-1/2"`                                 |
|                               | `Fraction(0, 1)`               | `"0"`                                    |
| **Addition**                  | `Fraction(1, 2) + Fraction(1, 3)` | `Fraction(5, 6)`                        |
|                               | `Fraction(1, 4) + Fraction(-1, 4)` | `Fraction(0, 1)`                        |
| **Multiplication**            | `Fraction(2, 3) * Fraction(3, 4)` | `Fraction(1, 2)`                        |
|                               | `Fraction(-1, 2) * Fraction(2, 3)` | `Fraction(-1, 3)`                       |
| **Division**                  | `Fraction(1, 2) / Fraction(2, 3)` | `Fraction(3, 4)`                        |
|                               | `Fraction(1, 2) / Fraction(0, 1)` | Exception `ZeroDivisionError`           |
| **Égalité**                   | `Fraction(2, 3) == Fraction(4, 6)` | `True`                                  |
| **Conversion en flottant**    | `float(Fraction(1, 2))`        | `0.5`                                    |
|                               | `float(Fraction(2, 3))`        | `0.6666666666666666`                     |
| **Propriétés** : entier       | `Fraction(4, 2).is_integer()`  | `True`                                   |
|                               | `Fraction(3, 2).is_integer()`  | `False`                                  |


---

### Vidéo d'exécution des tests

---

### Feedback graçe aux tests

Graçe aux tests j'ai pu me rendre compte que j'avais fait des erreurs de précision dans mon code et cela m'a permis de rendre mon code plus robuste. Comme : 

### 1. Méthode `as_mixed_number`
- **Problème :** Les fractions négatives n'étaient pas bien gérées.
- **Erreur :** 
  ```plaintext
  AssertionError: '-3 2/3' != '-2 1/3'

### 2. Méthode `is_adjacent_to`
#### Description du Problème
- **Problème :** Les fractions adjacentes n'étaient pas correctement identifiées.
- **Erreur Rencontrée :**
  ```plaintext
  AssertionError: False is not true


---

## Conclusion

Ces travaux pratiques m'ont permis de :
- Mettre en œuvre une classe fonctionnelle respectant les spécifications.
- Valider mon implémentation grâce à des tests unitaires complets.
- Approfondir mes compétences en programmation orientée objet et en gestion des erreurs.
