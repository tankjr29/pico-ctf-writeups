# Writeups PicoCTF — Session 3
**Auteur :** AGBENONZAN Kossivi Jacques Junior, Étudiant L3 RIST  
**Date :** 01 Mai 2026  
**Catégories :** General Skills  
**Challenges résolus :** 5

La session 3 est un tournant dans le niveau de difficulté. On sort du simple décodage pour entrer dans la logique de reconnaissance Linux, d'escalade de privilèges et d'analyse de code binaire. C'est la première vraie session où la méthode devient aussi importante que la solution elle-même.

## 11. Based — General Skills

### Énoncé
> "To get truly 1337, you must understand different data encodings, such as hexadecimal or binary. Can you get the flag from this program?"  
> Connexion : `nc fickle-tempest.picoctf.net 65332`

### Analyse détaillée
Le défi repose sur des encodages de base. Le serveur donne des chaînes transformées en binaire, octal et hexadécimal. Le but est de reconnaître rapidement le format avant de les convertir vers le texte ASCII. Une erreur courante est de chercher le flag directement sans identifier la base utilisée.

### Solution
```python
# Binaire → texte
python3 -c "b='01100011 01101000'; print(''.join(chr(int(x,2)) for x in b.split()))"

# Octal → texte
python3 -c "o='o160 o151'; print(''.join(chr(int(x,8)) for x in o.split()))"

# Hexadécimal → texte
python3 -c "print(bytes.fromhex('70656172').decode())"
```

### Flag
```text
picoCTF{learning_about_converting_values_6c3Fb625}
```

### Leçon retenue
Les systèmes de représentation numérique (binaire, octal, hexadécimal) sont présents partout dans les défis et les systèmes réels. La capacité à les identifier rapidement est un habitude qui fait gagner du temps et évite des erreurs de logique.

---

## 12. Permissions — General Skills

### Énoncé
> "Can you read files in the root file?"  
> Connexion SSH fournie avec un compte utilisateur limité.

### Analyse détaillée
Ce type de challenge montre un principe fondamental : beaucoup de problèmes de sécurité viennent d'une mauvaise configuration de permissions. On commence toujours par vérifier les droits sudo disponibles avec `sudo -l`. Ici, un binaire permet une exécution de shell comme root via un éditeur de texte.

### Solution
```bash
sudo -l
sudo /usr/bin/vi
:!/bin/bash
cat /root/.flag
```

### Flag
```text
picoCTF{uS1ng_v1m_3dit0r_1cee9dcb}
```

### Leçon retenue
`sudo -l` est une commande essentielle dans un accès système. La liste de binaires exploitable en sudo est documentée dans GTFOBins. Cela montre qu'une mauvaise configuration de droits peut transformer un programme banal en outil d'escalade de privilèges.

---

## 13. Tab Tab Attack — General Skills

### Énoncé
Challenge d'autocomplétion Linux — naviguer dans une arborescence complexe en utilisant la touche Tab.

### Analyse détaillée
En environnement Linux, l'autocomplétion est une méthode de navigation rapide et fiable. Dans ce challenge, des dossiers profondément imbriqués sont cachés dans l'arborescence. En utilisant `Tab`, on évite de saisir des chemins entiers et on gagne du temps dans la reconnaissance du système.

### Solution
```bash
cd D<Tab><Tab>...
strings fichier | grep "picoCTF"
```

### Flag
```text
picoCTF{l3v3l_up!_t4k3_4_r35t!_fc588427}
```

### Leçon retenue
Le terminal n'est pas seulement une interface de commande, c'est aussi un outil d'exploration. L'autocomplétion et les commandes de navigation sont indispensables lorsqu'on travaille sur des systèmes inconnus.

---

## 14. Static ain't always noise — General Skills

### Énoncé
> "Can you look at the data in this binary?"  
> Fichiers fournis : `static` (binaire) et `ltdis.sh` (script de désassemblage)

### Analyse détaillée
Avant de lancer un reverse engineering lourd, il faut toujours vérifier si le flag est caché sous forme de chaînes lisibles. C'est exactement le rôle de `strings`. Si le texte n'est pas directement visible, on peut passer à un désassemblage plus profond.

### Solution
```bash
strings static | grep "pico"
# ou
chmod +x ltdis.sh
./ltdis.sh static
grep "pico" static.ltdis
```

### Flag
```text
picoCTF{d15a5m_t34s3r_20335e41}
```

### Leçon retenue
Quand on analyse un binaire, il faut toujours commencer par l'approche la plus simple. Souvent, le secret est simplement en clair dans le programme. Le reverse engineering devient nécessaire seulement quand cette piste est insuffisante.

---

## 15. Blame Game — General Skills

### Énoncé
> "Someone's commits are preventing the program from running. Who is it?"  
> Un fichier `challenge.zip` contenant un dépôt Git est fourni.

### Analyse détaillée
Ici, le point d'entrée est l'historique Git. Les commits peuvent contenir des informations cachées, notamment des changements de code ou des opérations malveillantes. L'objectif est d'identifier le commit problématique et l'auteur du changement.

### Solution
```bash
unzip challenge.zip
cd drop-in
git log --oneline
git show 05f26d1
git show 2466feb
```

### Flag
```text
picoCTF{@git_gudde_@_blaming_7492022f}
```

### Leçon retenue
Git est un outil central dans la vie d'un projet et une source précieuse pour la forensics. Les objets commités ou les messages de commit peuvent laisser des traces importantes, parfois plus utiles que le code lui-même.

---

## Bilan Session 3

| # | Challenge | Catégorie | Technique | Statut |
|---|-----------|-----------|-----------|--------|
| 11 | Based | General Skills | Conversions binaire/octal/hex | ✅ |
| 12 | Permissions | General Skills | Escalade de privilèges (GTFOBins) | ✅ |
| 13 | Tab Tab Attack | General Skills | Autocomplétion Linux | ✅ |
| 14 | Static ain't always noise | General Skills | strings + reverse engineering | ✅ |
| 15 | Blame Game | General Skills | Forensics Git | ✅ |

**Compétences acquises :** encodages (binaire/octal/hex), escalade de privilèges sudo, GTFOBins, autocomplétion terminal, analyse de binaires, forensics Git.

---

## Bilan Global (Sessions 1, 2 & 3)

| Session | Challenges | Techniques couvertes |
|---------|------------|----------------------|
| Session 1 | 5 | Fichiers, terminal, ROT13, Vigenère |
| Session 2 | 5 | Binaire, César, grep, strings, netcat |
| Session 3 | 5 | Encodages, privesc, GTFOBins, reverse, git |
| **Total** | **15** | **General Skills & Cryptography** |

**Prochaines étapes recommandées :** Web Exploitation (injection SQL, XSS), Forensics (Wireshark, analyse d'images), introduction à TryHackMe Jr Penetration Tester.
