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

### Vidéo d'exécution des tests

---

## Conclusion

Ces travaux pratiques m'ont permis de :
- Mettre en œuvre une classe fonctionnelle respectant les spécifications.
- Valider mon implémentation grâce à des tests unitaires complets.
- Approfondir mes compétences en programmation orientée objet et en gestion des erreurs.
