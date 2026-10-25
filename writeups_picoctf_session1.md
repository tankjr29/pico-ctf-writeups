# Writeups PicoCTF — Session 1
**Auteur :** Agbenonzan Kossivi Jacques Junior, Étudiant L3 RIST  
**Date :** 30 avril 2026  
**Catégories :** General Skills, Cryptography  
**Challenges résolus :** 5

Cette première session est très pédagogique : elle pose les bases de la logique CTF. Les défis ne sont pas compliqués, mais ils introduisent des réflexes essentiels : lire attentivement l'énoncé, manipuler le terminal, reconnaître les différentes bases numériques et comprendre la différence entre un message lisible et un message chiffré.

## 1. Obedient Cat — General Skills (1 pt)

### Énoncé
> "This file has a flag in plain sight (aka in-the-clear)."

Un fichier `flag` est fourni en téléchargement.

### Analyse détaillée
Le mot-clé ici est "in plain sight" : le challenge nous dit explicitement que le flag est visible sans transformation. Cela veut dire qu'il ne s'agit ni d'un chiffrement complexe ni d'un binaire à décompiler. Le bon réflexe est de regarder directement le fichier, sans aller chercher un outil exotique.

### Solution
```bash
# Télécharger le fichier
# Ouvrir le fichier avec un éditeur de texte ou un navigateur
# Lire le contenu
```

### Flag
```text
picoCTF{s4n1ty_v3r1f13d_9b8fa0bc}
```

### Leçon retenue
Le premier réflexe en CTF est de lire l'énoncé comme une piste. Quand le texte dit "in the clear" ou "plain sight", il faut comprendre que le secret n'est pas masqué. C'est une bonne manière d'entrer dans le mode de pensée sécurité : on regarde la simplicité avant la complexité.

---

## 2. Wave a Flag — General Skills

### Énoncé
Utilisation d'un binaire en ligne de commande pour extraire le flag.

### Analyse détaillée
Ce type de défi sert à familiariser le joueur avec l'environnement Linux. Les fichiers binaires ne sont pas toujours exécutables par défaut ; il faut souvent rendre le fichier exécutable puis tester les options disponibles, surtout `-h` ou `--help`.

### Solution
```bash
chmod +x warm
./warm -h
```

### Leçon retenue
Dans un terminal Linux, les options `-h`, `--help` et `man` sont souvent des portes d'entrée vers la solution. C'est un réflexe très utile en sécurité offensive comme en sécurité défensive : tester le comportement du programme avant de supposer quoi que ce soit.

---

## 3. Warmed Up — General Skills

### Énoncé
Conversion d'un nombre hexadécimal en décimal.

### Analyse détaillée
L'hexadécimal est un système de numération très utilisé en informatique. Chaque chiffre correspond à une puissance de 16. Ici, `0x3D` signifie 3 × 16 + 13 = 61. Ce défi prépare à la lecture des valeurs mémoire, des addresses réseau et des représentations de données utilisées dans les challenges plus avancés.

### Solution
```text
0x3D = 3×16 + 13 = 48 + 13 = 61
```

### Leçon retenue
La compréhension des bases numériques est fondamentale. Les valeurs hexadécimales apparaissent dans les fichiers binaires, les hash, les adresses mémoire et les payloads. Savoir convertir entre bases est un vrai atout.

---

## 4. Mod 26 / ROT13 — Cryptography

### Énoncé
Déchiffrer un message chiffré avec ROT13.

### Analyse détaillée
ROT13 est un cas particulier du chiffrement de César. Un décalage de 13 sur l'alphabet est utilisé, puis l'opération est appliquée de manière circulaire. On peut voir cela comme un calcul modulo 26 : on avance de 13 positions dans l'alphabet puis on revient au début si nécessaire.

### Solution
```bash
echo "MESSAGE_CHIFFRE" | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

### Leçon retenue
ROT13 est un bon point d'entrée vers la cryptographie. Il illustre le concept de modulo, qui est central dans les systèmes modernes comme RSA, AES et les courbes elliptiques. Le but n'est pas de casser un cryptage fort, mais de montrer comment un mécanisme trivial peut être compris et exploité.

---

## 5. Easy1 (Vigenère) — Cryptography

### Énoncé
> "The one time pad can be cryptographically secure, but not when you know the key."  
> Message chiffré : `UFJKXQZQUNB`  
> Clé : `SOLVECRYPTO`  
> Une table de Vigenère est fournie.

### Analyse détaillée
Contrairement à ROT13, Vigenère ne repose pas sur un décalage unique. Chaque lettre du message est chiffrée en fonction d'une lettre de clé, ce qui rend le chiffrement beaucoup plus complexe. Ici, la clé est connue, donc il suffit d'appliquer la logique inverse lettre par lettre.

**Déchiffrement lettre par lettre :**

| # | Chiffré | Clé | Déchiffré |
|---|---------|-----|-----------|
| 1 | U | S | C |
| 2 | F | O | R |
| 3 | J | L | Y |
| 4 | K | V | P |
| 5 | X | E | T |
| 6 | Q | C | O |
| 7 | Z | R | I |
| 8 | Q | Y | S |
| 9 | U | P | F |
| 10 | N | T | U |
| 11 | B | O | N |

### Solution
La table de Vigenère permet d'aligner chaque lettre de la clé avec chaque lettre du texte. En prenant la ligne correspondant à la clé et la colonne correspondant au texte chiffré, on obtient la lettre claire.

### Flag
```text
picoCTF{CRYPTOISFUN}
```

### Leçon retenue
Vigenère introduit une idée importante : un chiffrement n'est pas seulement une question d'algorithme, mais aussi de gestion de clé. Avec une clé inconnue ou répétée, le système devient vulnérable. C'est un premier pas vers la vraie cryptographie moderne et vers la distinction entre chiffrement et sécurité réelle.

---

## Bilan de la session

| Challenge | Catégorie | Technique | Statut |
|-----------|-----------|-----------|--------|
| Obedient Cat | General Skills | Lecture de fichier | ✅ |
| Wave a Flag | General Skills | Terminal Linux | ✅ |
| Warmed Up | General Skills | Conversion de base | ✅ |
| Mod 26 | Cryptography | ROT13 / César | ✅ |
| Easy1 | Cryptography | Chiffre de Vigenère | ✅ |

**Compétences acquises :** manipulation de fichiers, terminal Linux, bases numériques, arithmétique modulaire, cryptographie classique (César, ROT13, Vigenère).

**Prochaines étapes :** Base64, chiffrement XOR, introduction au réseau (Wireshark, nmap).
