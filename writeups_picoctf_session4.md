# Writeups PicoCTF — Session 4
**Auteur : AGBENONZAN Kossivi Jacques Junior — Étudiant L3 RIST**
**Date :** 30 avril 2026  
**Catégories :** Web Exploitation  
**Challenges résolus :** 5

La session 4 change radicalement de registre. On quitte le niveau système et on entre dans le web, où la logique principale est de comprendre les mécanismes HTTP, la structure des pages et les mécanismes de confiance côté client. Cette session met en évidence un point clé de la cyber : le navigateur est un outil d'analyse, pas un environnement fiable.

## 16. Insp3ct0r — Web Exploitation

### Énoncé
> "Kishor Balan nous a informés que le code suivant pourrait nécessiter une inspection."  
> URL fournie : `http://fickle-tempest.picoctf.net:53989`

### Analyse détaillée
Ce challenge repose sur le fait que le flag est split en plusieurs morceaux dans le code source. Les commentaires HTML, CSS et JavaScript contiennent souvent des indices de ce type. Faire `Ctrl+U` ou inspecter les fichiers statiques est le bon réflexe.

### Solution
```text
1. Ouvrir la page source
2. Vérifier les commentaires HTML
3. Ouvrir /style.css pour la partie CSS
4. Ouvrir /script.js pour la partie JS
5. Reconstituer le flag
```

### Flag
```text
picoCTF{tru3_d3t3ct1ve_0r_ju5t_lucky?302945a7}
```

### Leçon retenue
L'inspection du code source est une technique fondamentale en web exploitation. Les commentaires sont souvent un vrai trésor pour celui qui sait regarder au bon endroit. C'est aussi une bonne habitude dans le développement sécurisé : éviter de laisser des traces sensibles dans le front-end.

---

## 17. Where are the robots — Web Exploitation

### Énoncé
> "Can you find the robots?"  
> URL fournie : `http://fickle-tempest.picoctf.net:54677`

### Analyse détaillée
Le fichier `robots.txt` est souvent négligé, mais il peut exposer des chemins non publics ou simplement cachés. Le challenge montre que le site indique explicitement une page interdite de l'indexation. L'attaquant ne se contente pas de la respecter : il l'exploite pour trouver des chemins sensibles.

### Solution
```text
Ouvrir /robots.txt
Résultat : Disallow: /cc6b1.html
Visiter /cc6b1.html
```

### Flag
```text
picoCTF{ca1cu1at1ng_Mach1n3s_cc6b1}
```

### Leçon retenue
Les moteurs de recherche ne sont pas les seuls qui lisent `robots.txt`. Un attaquant le regarde aussi. Les fichiers de configuration du site peuvent révéler la structure interne sans nécessiter d'exploitation complexe.

---

## 18. Logon — Web Exploitation

### Énoncé
> "L'usine cache des choses à tous ses utilisateurs. Pouvez-vous vous connecter en tant que Joe et trouver ce qu'ils ont regardé ?"  
> URL fournie : `http://fickle-tempest.picoctf.net:60237`

### Analyse détaillée
Ce challenge illustre parfaitement le manque de confiance vis-à-vis des données côté client. Le site place un cookie `admin=false` dans le navigateur ; l'application se fie à cette valeur sans vérifier l'état réel de l'utilisateur côté serveur.

### Solution
```text
1. Se connecter avec n'importe quel identifiant
2. Ouvrir l'inspecteur de cookies
3. Modifier admin=false en admin=true
4. Recharger la page
```

### Flag
```text
picoCTF{th3_c0oki3_i5_@_l1e_3c22efa3}
```

### Leçon retenue
Un cookie n'est pas une preuve d'authentification. En production, les permissions doivent être validées côté serveur, jamais uniquement côté client. C'est un des principes fondamentaux de la sécurité des applications web.

---

## 19. Picobrowser — Web Exploitation

### Énoncé
> "This website can be rendered only by picobrowser, go and catch the flag!"  
> URL fournie : `http://fickle-tempest.picoctf.net:64797`

### Analyse détaillée
La vérification se fait sur le User-Agent, un champ de l'en-tête HTTP envoyé par le navigateur. C'est une mesure extrêmement faible, car cet en-tête peut être modifié facilement.

### Solution
```bash
curl -A "picobrowser" http://fickle-tempest.picoctf.net:64797
curl -A "picobrowser" http://fickle-tempest.picoctf.net:64797/flag
```

### Flag
```text
picoCTF{p1c0_s3cr3t_ag3nt_fba5c48f}
```

### Leçon retenue
Le User-Agent est un champ de métadonnées, pas un mécanisme de sécurité. Il faut toujours le considérer comme une donnée facilement manipulable. En pentest, cela permet de contourner plusieurs filtres très basiques.

---

## 20. GET aHEAD — Web Exploitation

### Énoncé
> "Find the flag being held on this server to get ahead of the competition."  
> URL fournie : `http://wily-courier.picoctf.net:52909/`

### Analyse détaillée
Le challenge repose sur la différence entre les méthodes HTTP. `GET` récupère une ressource, `HEAD` récupère seulement les entêtes sans le corps. Quand le flag est caché dans les headers, la méthode HEAD devient la bonne piste.

### Solution
```bash
curl -I http://wily-courier.picoctf.net:52909/
```

### Flag
```text
picoCTF{r3j3ct_th3_du4l1ty_8b13f07}
```

### Leçon retenue
Les headers HTTP contiennent des informations sensibles et utiles : versions, technologies, redirections, cookies et parfois même des données cachées. C'est un excellent point d'entrée pour une reconnaissance web.

---

## Bilan Session 4

| # | Challenge | Catégorie | Technique | Statut |
|---|-----------|-----------|-----------|--------|
| 16 | Insp3ct0r | Web Exploitation | Inspection code source | ✅ |
| 17 | Where are the robots | Web Exploitation | robots.txt | ✅ |
| 18 | Logon | Web Exploitation | Manipulation de cookies | ✅ |
| 19 | Picobrowser | Web Exploitation | Falsification User-Agent | ✅ |
| 20 | GET aHEAD | Web Exploitation | Méthodes HTTP / Headers | ✅ |

**Compétences acquises :** inspection code source, robots.txt, manipulation de cookies, User-Agent spoofing, méthodes HTTP, headers HTTP.

---

## Bilan Global (Sessions 1 à 4)

| Session | Challenges | Catégories |
|---------|------------|------------|
| Session 1 | 5 | General Skills, Cryptography |
| Session 2 | 5 | General Skills, Cryptography |
| Session 3 | 5 | General Skills |
| Session 4 | 5 | Web Exploitation |
| **Total** | **20** | **General Skills, Cryptography, Web Exploitation** |

**Prochaines étapes recommandées :** Forensics (Wireshark, analyse d'images, métadonnées), puis TryHackMe Jr Penetration Tester pour consolider tout ça en scénarios réels.
