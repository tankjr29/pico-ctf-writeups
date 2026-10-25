# Writeups CyLab Security Academy — Session 5
**Auteur : AGBENONZAN Kossivi Jacques Junior — Étudiant Master 1 RIST**
**Date :** 25 octobre 2026
**Catégories :** General Skills, Cryptography
**Challenges résolus :** 5

La session 5 présente une montée en complexité significative. Elle mélange des bases de données de données encodées, des manipulations terminales en SSH, et surtout des attaques cryptographiques plus avancées comme des César hybrides et un cas simplifié de RSA. Cela montre comment les CTF introduisent progressivement les notions qui seront utiles en sécurité réelle.

## 21. Lets Warm Up — General Skills

### Énoncé
> "Si je vous disais qu'un mot commence par 0x70 en hexadécimal, par quoi commencerait-il en ASCII ?"

### Analyse détaillée
Un défi de niveau très simple mais très utile : convertir un octet hexadécimal en caractère ASCII. Cela montre la correspondance entre la valeur hexadécimale et le code du caractère dans la table ASCII.

### Solution
```python
python3 -c "print(chr(0x70))"
# Résultat : p
```

### Flag
```text
picoCTF{p}
```

### Leçon retenue
La table ASCII est une base de la programmation et du CTF. Très souvent, les flags sont construits à partir de caractères dont les valeurs hexadécimales ou décimales sont remarquables.

---

## 22. Magikarp Ground Mission — General Skills

### Énoncé
Navigation dans un système de fichiers via SSH. Le flag est splitté en plusieurs parties cachées dans différents répertoires.

### Analyse détaillée
Ce challenge illustre la reconnaissance de système. Le flag n'est pas donné d'un coup, il faut visiter les répertoires, utiliser `ls` et lire les fichiers successifs. La clé est la méthode de collecte, pas l'astuce unique.

### Solution
```bash
ssh ctf-player@wily-courier.picoctf.net -p [PORT]
ls
cd [répertoire]
cat [fichier]
```

### Leçon retenue
L'exploration d'un système Linux est un travail de patience et de méthode. Le flag est souvent réparti dans plusieurs emplacements, parfois peu évidents. On procède par navigation structurée et observation du système de fichiers.

---

## 23. Interencode — Cryptography

### Énoncé
> `YidkM0JxZGtwQlRYdHFhR3g2YUhsZmF6TnFlVGwzWVROclgyZzBOMm8yYXpZNWZRPT0nCg==`

### Analyse détaillée
Ce challenge est une série de transformations successives. La chaîne se termine par `==`, ce qui indique clairement du Base64. Une fois décodée, le résultat est encore une chaîne en Base64, puis il faut enfin reconnaître un message chiffré avec César.

### Solution
```bash
echo "YidkM0JxZGtwQlRYdHFhR3g2YUhsZmF6TnFlVGwzWVROclgyZzBOMm8yYXpZNWZRPT0nCg==" | base64 -d
# -> d3BqdkpBTXtqaGx6aHlfazNqeTl3YTNrX2g0N2o2azY5fQ==

echo "d3BqdkpBTXtqaGx6aHlfazNqeTl3YTNrX2g0N2o2azY5fQ==" | base64 -d
# -> wpjvJAM{jhlzhy_k3jy9wa3k_h47j6k69}
```

```python
ciphertext = "wpjvJAM{jhlzhy_k3jy9wa3k_h47j6k69}"
for shift in range(26):
    decoded = ""
    for char in ciphertext:
        if char.islower():
            decoded += chr((ord(char) - ord('a') - shift) % 26 + ord('a'))
        elif char.isupper():
            decoded += chr((ord(char) - ord('A') - shift) % 26 + ord('A'))
        else:
            decoded += char
    print(f"Shift {shift}: {decoded}")
```

### Flag
```text
picoCTF{caesar_d3cr9pt3d_a47c6d69}
```

### Leçon retenue
Les tâches de cryptographie en CTF passent souvent par des couches de transformation successives. Le réflexe est de les traiter une par une, sans chercher à tout résoudre d'un seul coup. C'est aussi une manière de rappeler que les encodages ne sont pas des chiffrement sécurisés.

---

## 24. New Caesar — Cryptography

### Énoncé
> "We found a brand new type of encryption, can you break the secret code? (Wrap with academy{})"
> Ciphertext : `cbdabldadbplblcnpfpnpapapecpcn`

### Analyse détaillée
Ce défi mélange deux idées : un alphabet restreint de 16 lettres et un chiffrement proche du César. On applique ensuite un encodage Base16 en plus. L'objectif est de reconnaitre la structure et de bruteforcer la clé sur un espace très réduit.

### Solution
```python
import string

ALPHABET = string.ascii_lowercase[:16]


def b16_decode(enc):
    plain = ""
    for i in range(0, len(enc), 2):
        t1 = ALPHABET.index(enc[i])
        t2 = ALPHABET.index(enc[i+1])
        binary = f"{t1:04b}{t2:04b}"
        plain += chr(int(binary, 2))
    return plain


def unshift(c, key):
    offset = ord('a')
    return ALPHABET[(ord(c)-offset - (ord(key)-offset)) % len(ALPHABET)]

ciphertext = "cbdabldadbplblcnpfpnpapapecpcn"

for key in ALPHABET:
    result = "".join(unshift(c, key) for c in ciphertext)
    decoded = b16_decode(result)
    if decoded:
        print(f"Key {key}: {decoded}")
```

### Flag
```text
academy{et_tu?_a91448ca}
```

### Leçon retenue
La sécurité repose en grande partie sur la taille de l'espace des clés. En réduisant l'alphabet, on réduit aussi la complexité de la brute force. Ce défi montre que la transformation de données est souvent plus simple qu'elle n'en a l'air.

---

## 25. Mini RSA — Cryptography

### Énoncé
> "Que se passe-t-il si vous avez un petit exposant ?"
> `e = 3`, `N` très grand, `c` donné

### Analyse détaillée
Ce défi introduit un cas simplifié d'attaque RSA. Lorsque `e = 3` et que le message est mal padding, il est possible d'extraire le message en calculant la racine cubique du chiffré. On n'a pas besoin de factoriser `N` ni de calculer la clé privée.

### Solution
```python
import gmpy2

c = 5709720175026317841944505166332182779419760031115432215563425901875620052791608163398750297304277886495537367793006288112991932717211066611899319963701838062828209254458935983141207100322897221021063116398621664612418813778554568264340430225832578419510188716272485416847020031786240493474216219976022230869888952027678216917573096647103329007747318226924546155390806085120914969452892742334587155888067115809741247942520249413550823776542714197976954393983964547415885494497967317041948018762619837565110934913856322148114605081220228082382496419481186347789827332766319099768385339675485674098729928722491454024819209643705436617193628436345338680537047177323301194162660757103489761598885882853346119600569195748535459069143523542108427003139728980057083066664641150644821647353430627540846457261643465679095174704766947857556896761656169629741900371937539062751103533758611539748595561989792317060484717828643461989154370495487728398479845553917495920818130003766392290200672893336450122809476169268494312

m, exact = gmpy2.iroot(c, 3)
print(m.to_bytes((m.bit_length()+7)//8, 'big').decode())
```

### Flag
```text
academy{sma11_N_n0_g0od_a3ac7152}
```

### Leçon retenue
Le défi montre pourquoi le padding RSA est vital. Dans les systèmes réels, on utilise des mécanismes comme OAEP pour empêcher ce type d'attaque. Un petit exposant ou un mauvais padding peut rendre un système cryptographique complètement vulnérable.

---

## Bilan Session 5

| # | Challenge | Catégorie | Technique | Statut |
|---|-----------|-----------|-----------|--------|
| 21 | Lets Warm Up | General Skills | Conversion hex/ASCII | ✅ |
| 22 | Magikarp Ground Mission | General Skills | Navigation SSH/Linux | ✅ |
| 23 | Interencode | Cryptography | Base64 multicouche + César | ✅ |
| 24 | New Caesar | Cryptography | Base16 + César alphabet réduit | ✅ |
| 25 | Mini RSA | Cryptography | Cube Root Attack | ✅ |

**Compétences acquises :** conversion ASCII/hex, navigation SSH, décodage multicouche, Base64, César avancé, RSA (attaque par racine cubique, factorisation).

---

## Bilan Global (Sessions 1 à 5)

| Session | Challenges | Catégories |
|---------|------------|------------|
| Session 1 | 5 | General Skills, Cryptography |
| Session 2 | 5 | General Skills, Cryptography |
| Session 3 | 5 | General Skills |
| Session 4 | 5 | Web Exploitation |
| Session 5 | 5 | General Skills, Cryptography (RSA) |
| **Total** | **25** | **General Skills, Cryptography, Web Exploitation** |

**Prochaines étapes recommandées :** Forensics (Wireshark, métadonnées, stéganographie), puis attaques RSA avancées (Wiener, Coppersmith).
