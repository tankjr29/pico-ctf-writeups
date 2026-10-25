# Writeups PicoCTF — Session 2
**Auteur :** Agbenonzan Kossivi Jacques Junior, Étudiant L3 RIST  
**Date :** 30 avril 2026  
**Catégories :** General Skills, Cryptography  
**Challenges résolus :** 5

Cette deuxième session vient consolider les bases et introduit de nouveaux réflexes : manipuler des flux de données, rechercher des motifs dans des fichiers, puis se connecter à des services réseau. Les défis sont très orientés Linux et sécurité système, avec un vrai travail de ligne de commande.

## 6. 2Warm — General Skills

### Énoncé
> "Can you convert the number 42 (base 10) to binary (base 2)?"

### Analyse détaillée
Ce défi élémentaire repose sur un mécanisme fondamental : la conversion d'un nombre de base 10 vers la base 2. On divise successivement le nombre par 2 et on lit les restes dans l'ordre inverse. C'est une opération simple, mais elle est omniprésente en informatique, surtout pour comprendre les bits, les masque et les valeurs binaires.

### Solution
```text
42 ÷ 2 = 21  reste 0
21 ÷ 2 = 10  reste 1
10 ÷ 2 = 5   reste 0
 5 ÷ 2 = 2   reste 1
 2 ÷ 2 = 1   reste 0
 1 ÷ 2 = 0   reste 1

→ 101010
```

### Flag
```text
picoCTF{101010}
```

### Leçon retenue
La base binaire est la structure la plus élémentaire du calcul informatique. Elle apparaît dans chaque système numérique, dans le stockage des données et dans les mécanismes de sécurité. Ce type de conversion est le premier réflexe à avoir en cybersécurité.

---

## 7. Caesar — Cryptography

### Énoncé
> "Decrypt this message."  
> Message : `rgdhhxcviwtgjqxrdcbxpotman`

### Analyse détaillée
Le chiffrement de César est un système très classique : chaque lettre est décalée d'un certain nombre de positions dans l'alphabet. Ici, il n'y a que 26 décalages possibles, donc la solution la plus simple est la force brute. On teste chaque décalage jusqu'à obtenir un message lisible.

### Solution
```python
ciphertext = "rgdhhxcviwtgjqxrdcbxpotman"

for shift in range(26):
    decoded = ""
    for char in ciphertext:
        if char.islower():
            decoded += chr((ord(char) - ord('a') - shift) % 26 + ord('a'))
        else:
            decoded += char
    print(f"Shift {shift}: {decoded}")
```

Résultat : décalage 15.

### Flag
```text
picoCTF{crossingtherubiconmiazexly}
```

### Leçon retenue
Le chiffre de César est un exemple parfait de cryptographie faible : l'espace des clés est très petit. En sécurité, cela souligne qu'une petite clé ou une petite superficie de recherche peut rendre un système vulnérable. Le vrai apprentissage ici est le principe de la force brute.

---

## 8. First Grep — General Skills

### Énoncé
> "Can you find the flag in the file? This would be really tedious to look through manually, something tells me there is a better way."  
> Un fichier volumineux est fourni.

### Analyse détaillée
Le message indique clairement que le fichier est trop volumineux pour être lu manuellement. Le bon outil est `grep`, qui permet de rechercher un motif exact dans un fichier. C'est l'approche standard lorsqu'on cherche un flag ou un mot-clé spécifique.

### Solution
```bash
grep "picoCTF" file
```

### Flag
```text
picoCTF{grep_is_good_to_find_things_29f42460}
```

### Leçon retenue
`grep` est essentiel pour la recherche rapide dans des fichiers, logs, code source, configs ou données de capture. C'est un outil central à la fois pour le CTF et pour l'analyse de systèmes en production.

---

## 9. Strings It — General Skills

### Énoncé
Trouver le flag caché dans un fichier binaire.

### Analyse détaillée
Les binaires ne montrent pas leur contenu brut dans un éditeur. La commande `strings` permet d'extraire les séquences ASCII lisibles à l'intérieur d'un exécutable. En filtrant ensuite avec `grep`, on isole le flag caché dans le binaire.

### Solution
```bash
strings fichier | grep "picoCTF"
```

### Leçon retenue
Le couple `strings | grep` est un classique du reverse engineering. Beaucoup de programmes contiennent du texte caché ou des identifiants en clair. Avant d'ouvrir un binaire avec des outils lourds, il faut toujours vérifier s'il expose des chaînes lisibles.

---

## 10. Plumbing — General Skills

### Énoncé
> "Sometimes you need to handle process data outside of a file. Can you find a way to keep the output of this program and search for the flag?"  
> Connexion : `fickle-tempest.picoctf.net 56934`

### Analyse détaillée
Le serveur envoie une quantité de texte inutile, ce qui masque le flag. La bonne technique consiste à se connecter au flux réseau puis à filtrer la sortie avec `grep`. On utilise `nc` (netcat) pour établir la connexion et `|` pour rediriger les données.

### Solution
```bash
nc fickle-tempest.picoctf.net 56934 | grep "picoCTF"
```

Le pipe `|` est crucial : il redirige la sortie de `nc` vers `grep`, qui ne garde que la ligne contenant le motif recherché.

### Leçon retenue
Ce défi illustre la puissance du modèle Unix : des programmes simples et spécialisés, combinés entre eux, peuvent résoudre des tâches complexes. Netcat et les pipes sont des compétences fondamentales, notamment pour l'analyse réseau et le debugging.

---

## Bilan Session 2

| # | Challenge | Catégorie | Technique | Statut |
|---|-----------|-----------|-----------|--------|
| 6 | 2Warm | General Skills | Conversion binaire | ✅ |
| 7 | Caesar | Cryptography | Force brute / César | ✅ |
| 8 | First Grep | General Skills | Commande grep | ✅ |
| 9 | Strings It | General Skills | strings + grep | ✅ |
| 10 | Plumbing | General Skills | netcat + pipe | ✅ |

**Compétences acquises :** conversions de bases, force brute sur César, grep, strings, netcat, pipes et redirections Linux.

**Prochaines étapes :** Base64, forensics (analyse de fichiers), Wireshark, introduction au Web Exploitation.

---

## Bilan Global (Sessions 1 & 2)

| Session | Challenges | Catégories couvertes |
|---------|------------|----------------------|
| Session 1 | 5 | General Skills, Cryptography (Vigenère, ROT13) |
| Session 2 | 5 | General Skills, Cryptography (César) |
| **Total** | **10** | **General Skills, Cryptography** |
