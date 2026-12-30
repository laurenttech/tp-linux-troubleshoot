---
id: "ISSUE-001"
title: "Commandes de base, Arborescence Commandes de base, Arborescence Titre court et precis Liens symboliques de l'incident ou du sous-probleme Liens symboliques"
module: "M01-fs-links"
type: "incident"
severity: "high"
status: "open"
assignee: "laurent LARKAN (@laurenttech)"
---

# ISSUE-001 — Commandes de base, Arborescence Titre court et precis Liens symboliques

## 1. Problemes constates & Symptomes (Observation / Instrumentation)

> Regle d'or : ne jamais deviner, toujours mesurer. Collez les messages d'erreur exacts et les sorties brutes des premieres commandes de diagnostic (`systemctl status`, `journalctl`, `ps`, `ls -la`, `ss`, etc.).

- **Contexte** : 
Environnement : VM Elementary OS sous VMWare
Répertoire de travail :/opt/tp-linux/6f52a3/m01/
modul M01 déployé. L'environnement contient les répertoires archive/, release/ et staging/.
- **Symptome observe** :
Deux liens symboliques présentent des chemins de destination incorrects :
current pointe vers releases/v99-missing.
etc_link pointe vers /nonexistent/legacy/app.conf
les 2 destinations semblent inexistantes et nécessitent une investigation.

```bash
# Commande(s) d'observation et sortie brute
ls -la /opt/tp-linux/6f52a3/m01/
resultat :
current ->  releases/v99-missing
etc_link -> /noexistent/legacy/app.conf
inventaire des versions :

ls -la releases/

Deux repertoires sont présents : v1/ et v2/.

Inventaire du répertoire staging :

ls - la staging/

3 fichiers sont présents :
keep.conf
orphan_1.tmp
orphan_2.tmp

recherche des configurations :

find . -name "app.conf"

resultats:

./releases/v2/app.conf
./releases/v1/app.conf
```

## 2. Hypotheses & Journal d'investigation (Impasses incluses !)

> Listez chronologiquement chaque hypothese testee (`H1`, `H2`, ...), y compris les commandes qui ont echoue ou mene a une fausse piste. Expliquez pourquoi chaque piste a ete ecartee ou retenue.

### H1 — (Intitule de la premiere hypothese)

- **Commande(s) testee(s)** :
```bash
# Commande(s) executee(s), y compris erreurs ou impasses
```
ls -la releases/
ls -la staging/
find . -name "app.conf"

Vérification complémentaire du lien etc_link:
readlink etc_link


- **Resultat & Conclusion** : (Ecartee / Confirmee — pourquoi ?)

les commandes ont été exécutées depuis le répertoire /tp-linux-troubleshoot au lieu du répertoire de travail du module M01.
les deux commandes ls ont retournné une erreur indiquant que les répertoires recherchés étaient introuvables.
Cette 1er recherche n'a pas permis d'obtenir les infos recherchées. le problème provenait du répertoire courant et non d'un anomalie de plus du module.
le commande cd /opt/tp-linux/6f52a3/m01/ a ensuite permis de se placer dans le bon répertoire et de reprendre le diagnostic.

Résultat: /nonexistent/legacy/app.conf
Le lien etc_link point également vers un chemin incorrect. sa cible doit encore être identifiée.
## H2 — (Intitule de la deuxieme hypothese)

- **Commande(s) testee(s)** :

```bash
# Commande(s) executee(s)
```
cat releases/v1/app.conf
cat releases/v2/app.conf
- **Resultat & Conclusion** : (Ecartee / Confirmee — pourquoi ?)
version v1:
VERSION=1.0-deprecated

version v2:
VERSION=2.0-6f52a3
MODE=production

L'examen des feux fichiers de configuration montre que la version v1 est obsolète, tandis que la version v2 correspond a la version 2.0 en mode production.
L'identifiant 6f52a3 présent dans la configuration v2 correspond a l'identifiant de l'équipe.
La version v2 est donc retenue comme cible correcte du lien symbolique current.
## 3. Cause racine identifiee (Root Cause Analysis)

> Expliquez techniquement et precisement pourquoi la panne se produisait (ou les contraintes architecturales pour un module de construction).

(A completer)

## 4. Solution appliquee & Justification

> Indiquez les commandes exactes, extraits de configuration ou diffs appliques, et justifiez la proprete et la perennite du choix (respect des bonnes pratiques Linux, pas de `chmod 777`).

```bash
# Commandes / extraits de configuration appliques
```
sudo ln -sfn releases/v2 current

sudo ln -sfn releases/v2/app.conf etc_link

sudo rm staging/*.tmp
- **Justification technique** : (A completer)
utilisation de sudo pour disposer de droits nécessaires a la modification du lien symbolique.
## 5. Verification & Tests de non-recurrence

> Prouvez par des commandes concretes que le probleme est resolu et survit a un rechargement ou redemarrage.

```bash
# Commandes de verification post-resolution et sorties
```
readlink current
resultat: releases/v2/.
readlink etc_link
resultat: release/v2/app.conf.

ls -la staging/
indique que keep.conf est conservé et que les deux fichiers .tmp ont disparu
## 6. Divulgation IA & References (Pandoc)

### Usage de l'IA sur ce ticket

> Indiquez soit `Aucun LLM utilise sur ce ticket`, soit le modele utilise, le blocage exact soumis, les pistes proposees (meme erronees) et comment vous les avez validees sur votre VM.

- **Modele utilise** : (Aucun LLM utilise sur ce ticket / Nom du modele)
- **Blocage soumis** : (A completer si applicable)
- **Pistes proposees & validation sur VM** : (A completer si applicable)

### References bibliographiques (`references.bib`)

> Citez toute documentation utilisee avec la syntaxe Pandoc `[@cle_citation]` et declarez chaque cle dans `references.bib` a la racine du depot.

- Exemple : Documentation consulte pour la gestion des services [@man_systemd_service].
