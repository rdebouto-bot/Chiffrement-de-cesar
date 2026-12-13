# Chiffrement de César en C

Programme en C qui chiffre un texte avec le chiffre de César : chaque lettre
est décalée dans l'alphabet d'un nombre de places donné (la clé).

Projet réalisé pendant ma formation Big Data & IA à l'IMeN.

## Exemple

Texte `Suii` avec une clé de 7 :

```
Suii  ->  Zbpp
```

Les majuscules et les minuscules sont conservées, et seules les lettres
sont décalées.

## Lancer le projet

Avec Code::Blocks : ouvrir `A_cesar.cbp` puis appuyer sur F9.

## Organisation du code

| Fichier | Rôle |
|---|---|
| `main.c` | Programme principal (exemple avec le texte `Suii` et la clé 7) |
| `ft_cesar_encode.c` | Chiffrement |
| `ft_cesar_decode.c` | Déchiffrement |
| `ft_is_alpha.c`, `ft_is_lower.c`, `ft_is_upper.c` | Fonctions qui testent si un caractère est une lettre, une minuscule ou une majuscule |
| `cesar.h` | Déclarations des fonctions |

## Ce que j'ai appris

- Manipuler les caractères et le code ASCII
- Découper un programme en petites fonctions
- Recoder des fonctions de test de caractères

## Pistes d'amélioration

- Demander le texte et la clé à l'utilisateur
- Utiliser la fonction de déchiffrement dans le programme principal
