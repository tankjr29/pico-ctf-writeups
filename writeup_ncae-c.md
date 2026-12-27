# Writeup — NCAE-C Challenge Release

## Challenge 1 : Dead Letter Office (heist)

**Contexte** : une machine `crew@ssh_host` avec un service web local (`DeadLetterOffice/1.0` sur le port 8080) distribuant des indices cryptés pour un "casse".

### Étape 1 — Récupérer le drop
```
nc localhost 31337 | grep "drop"
```
révèle l'URL du drop et le premier morceau du flag :
```
piece 1 of 3: th3_h31st_cf_
```

### Étape 2 — Lire l'enveloppe, pas la lettre
Un `curl` simple sur `/drop` renvoie un message vide avec l'indice :
> "Amateurs read the letter. Professionals read the envelope."

En passant par `curl -i` (affiche les en-têtes HTTP), on découvre deux en-têtes custom :
- `X-Plans: /plans/blueprints.tar.gz`
- `X-Note: Our inside man hid a note in the plans. Look for his name on a file.`

**Leçon** : les en-têtes HTTP peuvent cacher des informations que le corps de la réponse ne montre pas.

### Étape 3 — Télécharger et explorer l'archive
```
curl -sO http://localhost:8080/plans/blueprints.tar.gz
tar -tvzf blueprints.tar.gz
```
Le listage (`-t`, sans extraire) révèle une arborescence de bureaux factice, truffée de fichiers `coffee_order.txt` / `camera_map.txt` / `guard_rotation.txt` quasi tous de même taille — sauf un : **`blueprints/basement/storage/crates/inside_man.txt`** (285 octets, nettement plus gros que les autres = signal fort).

Extraction puis lecture :
```
tar -xzf blueprints.tar.gz
cat blueprints/basement/storage/crates/inside_man.txt
```
Résultat :
```
It's me. The inside man.
Piece 2 of 3: w3nt_0ff_99b_

The vault is /vault. Nobody but root gets in... except somebody left a
lockpick on this machine that runs as root. It shouldn't. Find it.
(Hint: it has a very special permission bit.)
Then point it at the ledger: /vault/ledger.txt
```

### Étape 4 — Trouver le "lockpick" (binaire SUID)
`/vault/ledger.txt` appartient à `root` en lecture seule (`-r--------`), inaccessible en tant que `crew`.

L'indice "very special permission bit" désigne le bit **SUID** (octal `4000`) : un exécutable SUID s'exécute avec les droits de son **propriétaire**, pas de l'utilisateur qui le lance.

```
find / -perm -4000 -type f 2>/dev/null
```
Parmi les SUID classiques (`passwd`, `su`, `mount`, `chsh`, `gpasswd`, `newgrp`, `umount`, `ssh-keysign`), un intrus :
```
/usr/local/bin/lockpick
```
→ binaire laissé volontairement par l'inside man, exécutable avec les droits root.

**Statut** : piece 3 du flag non récupérée dans cette session (reste à exploiter `lockpick` pour lire `/vault/ledger.txt` et obtenir le flag complet `th3_h31st_cf_w3nt_0ff_99b_<piece 3>`).

---

## Challenge 2 : Night Shift Incident Response

**Contexte** : prise de poste `analyst@ssh_host`, un intrus a déjà compromis la machine. Log d'audit exposé via `http://localhost:8080/auth.log`.

### Étape 1 — Analyser les logs
```
curl http://localhost:8080/auth.log | grep "ERROR"
```
Lignes clés :
```
01:43:28 ERROR useradd: account 'nightowl' created outside change window by an unknown session
04:27:30 ERROR sudo: nightowl : user NOT in sudoers ; COMMAND=/bin/cat /srv/incident/flag.txt
```
→ compte intrus `nightowl`, créé hors fenêtre de changement, qui a tenté (sans succès) de lire le flag via `sudo`.

### Étape 2 — Retrouver les traces laissées par l'intrus
```
find / -user nightowl -type f 2>/dev/null
```
révèle un dossier caché : `/var/tmp/.n/` contenant :
- `todo.txt` : liste de tâches de l'attaquant (compromission compte fait, mot de passe du `responder` volé, lecture du flag échouée, nettoyage des logs "à faire plus tard")
- `keys.log` : capture de frappe sur un tty, montrant une session `responder` avec son mot de passe en clair :
```
responder> ssh responder@backup01
(password prompt) ir-c3364a92
responder> # same password everywhere, lol
```

### Étape 3 — Rebondir sur le compte compromis
Le mot de passe volé est celui de **`responder`** (pas `nightowl`), et il est réutilisé partout :
```
su responder
# password: ir-c3364a92
```
Puis exploration du dossier verrouillé :
```
cd /srv/incident
cat notes.txt
```

**Statut** : piste identifiée et mot de passe récupéré ; lecture finale du flag d'incident non confirmée dans cette session.

---

## Challenge 3 : New Hire — "Gossip is an attack vector" ✅ Résolu

**Contexte** : compte `newhire@ssh_host` fraîchement créé. Objectif : lire `/srv/vault/quarterly_report.txt`, réservé au groupe `vault`, accès refusé en direct (`Permission denied`).

### Étape 1 — Cartographier les comptes
```
ls -la /home/
```
révèle les comptes `dana`, `lena`, `marcus`, `priya`, `raj` — tous avec des permissions `750` sauf `marcus` (`755`, accessible en lecture par tous).

### Étape 2 — Exploiter l'accès ouvert
```
cd /home/marcus/desk
```
Structure en "bureau virtuel" : `inbox/`, `drawer/`, `lunch_menu.txt`. Dans `drawer/`, un fichier caché :
```
cat .sticky_note
```
```
raj's new password: f62402a3-vault-4cc2
he made me promise not to write it down. oops.
```
→ Marcus a noté par mégarde le mot de passe de Raj, membre du groupe `vault`.

### Étape 3 — Élévation vers Raj et lecture du coffre
```
su raj
# password: f62402a3-vault-4cc2
cd /srv/vault
cat quarterly_report.txt
```

### 🏁 Flag
```
academy{g0ss1p_1s_4n_4tt4ck_v3ct0r_b8077e75}
```

**Leçon** : l'ingénierie sociale et les fuites d'information internes (post-it, notes, mots de passe partagés) contournent souvent des contrôles d'accès techniques parfaitement corrects. Le contrôle Unix (`750` sur `/srv/vault`, groupe `vault`) était solide ; c'est l'erreur humaine (mot de passe noté quelque part de lisible) qui a cassé la sécurité.

---

## Récapitulatif des techniques utilisées

| Technique | Challenge(s) |
|---|---|
| Lecture des en-têtes HTTP (`curl -i`) | Dead Letter Office |
| Extraction / listage d'archive tar.gz | Dead Letter Office |
| Détection de fichiers anormaux (taille) | Dead Letter Office |
| Recherche de binaires SUID (`find -perm -4000`) | Dead Letter Office |
| Analyse de logs d'authentification | Night Shift |
| Recherche de fichiers par propriétaire (`find -user`) | Night Shift |
| Capture de frappe / réutilisation de mot de passe | Night Shift |
| Permissions de fichiers trop permissives | New Hire |
| Ingénierie sociale / fuite d'information (post-it) | New Hire |
| Changement d'utilisateur (`su`) et permissions de groupe | New Hire |
